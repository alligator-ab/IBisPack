# BrokerIBis MCP Server

This guide describes the MCP server integrated into BrokerIBis and the local `BrokerIBisMcpProxy`. The server exposes BrokerIBis operations to clients that support the Model Context Protocol (MCP), using JSON-RPC 2.0.

> Tools can read account and market data and manage orders. Carefully verify parameters and the TWS/IB Gateway account in use. Start with a paper-trading account: some operations can have real effects.

## Prerequisites

- BrokerIBis must be running.
- TWS or IB Gateway must be running and connected when an operation requires the Interactive Brokers API.
- Enable the required MCP transports in `BrokerIBis.cfg`.
- For the local `stdio` and named-pipe transports, the proxy must be able to reach BrokerIBis over HTTP.

## Architecture

The MCP server exposes BrokerIBis operations through JSON-RPC 2.0. Native TCP, HTTP, and WebSocket requests converge on the same dispatcher and engine; local `stdio` and named-pipe clients reach that HTTP path through the proxy.

```text
MCP clients
    |-- TCP (newline-delimited) ----------------------+
    |-- HTTP POST /mcp -------------------------------+
    |-- WebSocket -------------------------------------+--> MCPServer --> McpDispatcher --> IBisEngine
    |-- stdio --> BrokerIBisMcpProxy --> HTTP --------+
    |-- named pipe --> HttpRelay --> HTTP ------------+

COM/OLE client --------------------------------------------------------------> IBisEngine
```

The COM/OLE interface bypasses `McpDispatcher` and calls `IBisEngine` directly, preserving BrokerIBis' existing architecture.

### `MCPServer`

`MCPServer` is a singleton that initializes the native transports enabled in the configuration. It gives each transport the same request handler, which forwards requests to `McpDispatcher::handle_request`. Thus TCP, HTTP, and WebSocket share the same dispatcher and validation rules.

### `McpDispatcher`

`McpDispatcher` validates the JSON-RPC envelope, handles MCP methods (`initialize`, `tools/list`, and `tools/call`), maps BrokerIBis operations exposed as tools, normalizes method and parameter names, calls the corresponding `IBisEngine` methods, and builds the JSON-RPC response. `tools/list` supplies the available tools and their input schemas.

### `BrokerIBisMcpProxy`

The proxy is a local adapter; it does not reimplement MCP methods. Its `HttpRelay` forwards JSON-RPC requests to BrokerIBis' HTTP transport, which then invokes the same `McpDispatcher` as native clients.

In `stdio` mode, a proxy process is normally launched for each MCP client. In named-pipe mode, the proxy can remain running: each pipe connection gets its own relay and HTTP MCP session, and disconnecting closes the associated session.

## Configuration

MCP transports are disabled by default in the source configuration, although packaged configurations may enable TCP. Add the required settings to `BrokerIBis.cfg` in the BrokerIBis directory, then restart the application:

```ini
TCPServer=0
TCPServerPort=724

HTTPServer=1
HTTPPort=8086
HTTPBindAddress=127.0.0.1

WebSocketServer=0
WebSocketPort=8088

; Optional: shared secret for the HTTP transport
MCPAuthToken=replace-with-a-secret
```

| Setting | Purpose | Default |
|---|---|---|
| `TCPServer` | Enables the newline-delimited MCP-over-TCP transport (`1` or `0`). | disabled |
| `TCPServerPort` | TCP listening port. The listener binds to `127.0.0.1` only. | `724` |
| `HTTPServer` | Enables the HTTP transport (`1` or `0`). | disabled |
| `HTTPPort` | HTTP listening port. | `8086` |
| `HTTPBindAddress` | HTTP listening address. | `127.0.0.1` |
| `WebSocketServer` | Enables the WebSocket transport (`1` or `0`). | disabled |
| `WebSocketPort` | WebSocket listening port. | `8088` |
| `MCPAuthToken` | When non-empty, requires a Bearer token on HTTP requests. | empty (authentication disabled) |

Enable only the transports you need. TCP and HTTP listen on the local interface by default. TCP has no authentication or TLS and is deliberately restricted to loopback. The current WebSocket server does not allow choosing a bind address; protect its port with the system firewall and do not expose it to an untrusted network.

## Built-in transports

### HTTP

The standard endpoint is `POST /mcp`. Requests use `Content-Type: application/json`, `Accept: application/json, text/event-stream`, and a JSON-RPC 2.0 envelope. Start with `initialize` and an ID; the response includes an `Mcp-Session-Id` and the selected protocol version. Send `notifications/initialized` with that ID before making normal MCP requests, and include both the ID and `MCP-Protocol-Version` on every subsequent POST and DELETE. BrokerIBis currently selects `2024-11-05`; a missing or mismatched version is rejected. The session is maintained until `DELETE /mcp` or its timeout.

BrokerIBis does not implement Server-Sent Events. `GET /mcp` returns `405 Method Not Allowed` with `Allow: POST, DELETE`. POST with a content type other than `application/json` returns `415 Unsupported Media Type`; an `Accept` header that does not include both `application/json` and `text/event-stream` returns `406 Not Acceptable`.

For Origin protection, requests without an `Origin` header are allowed (for non-browser clients). If the header is present, only `http` or `https` origins on `localhost`, `127.0.0.1`, or `[::1]` are accepted; other or malformed origins receive `403 Forbidden`. This check applies to `/mcp`, `/mcp/legacy`, GET, and session DELETE. It is not a CORS policy; browser clients may also require CORS handling, which this server does not provide.

> **Compatibility warning:** `/mcp/legacy` deliberately skips the MCP initialization and session lifecycle. Use it only for clients that depend on the old stateless behavior; new MCP clients should use `/mcp`.

Example: begin the MCP session.

```powershell
curl.exe http://127.0.0.1:8086/mcp `
    -H "Content-Type: application/json" `
    -H "Accept: application/json, text/event-stream" `
    --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05"}}' `
    -i
```

Use the returned session ID in the `Mcp-Session-Id` header and the returned protocol version in `MCP-Protocol-Version` for `notifications/initialized` and subsequent requests. Include the same headers when deleting the session. Valid JSON-RPC notifications have no `id` and receive no MCP response; over HTTP, BrokerIBis returns status `202 Accepted` with an empty body.

Valid JSON-RPC responses (`result` or `error` with an `id`) posted by a client also receive `202 Accepted` with an empty body, as required by Streamable HTTP. BrokerIBis does not currently initiate JSON-RPC requests, so it has no server request to correlate with or act on such a response.

For compatibility with the local MCP proxy, `/mcp` also accepts `Mcp-Session-Mode: stateful`; the header is optional for other clients. Requests before `notifications/initialized`, requests without the session ID, and unknown or expired IDs are rejected. A session can be ended with `DELETE /mcp` and the `Mcp-Session-Id` header. All sessions are removed when the server stops.

```http
Mcp-Session-Id: <ID returned by initialize>
MCP-Protocol-Version: 2024-11-05
```

### Legacy stateless HTTP compatibility

**Endpoint: `POST /mcp/legacy`.** This route preserves the earlier HTTP behavior for integrations that cannot perform MCP initialization or manage sessions. Each request is handled independently by the same JSON-RPC dispatcher as `/mcp`.

- No `initialize` exchange is required; `tools/list`, `tools/call`, and other JSON-RPC methods can be sent directly.
- The server does not create, return, or track an MCP session on this endpoint. Sending `initialize` here does not create a session for later requests.
- Do not send `Mcp-Session-Id` or `Mcp-Session-Mode`; requests containing either header are rejected.
- Authentication is unchanged: when `MCPAuthToken` is configured, every request still needs the HTTP authorization header.
- Requests use the same JSON content type and Accept negotiation as `/mcp`.
- Notifications without an ID and valid JSON-RPC responses receive HTTP `202 Accepted` with an empty response body.

Example: list tools without initializing a session.

```powershell
curl.exe http://127.0.0.1:8086/mcp/legacy `
    -H "Content-Type: application/json" `
    -H "Accept: application/json, text/event-stream" `
    --data '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

> **Trading risk:** the following examples submit live order-management requests. Verify the selected TWS/IB Gateway account and use a paper-trading account when testing. Add the HTTP authorization header if `MCPAuthToken` is configured.

#### Submit a 100-share AAPL market buy (GTC)

This request asks BrokerIBis to transmit a market buy order for 100 AAPL shares with `GTC` time-in-force. The returned order ID is included in the tool result.

```powershell
curl.exe http://127.0.0.1:8086/mcp/legacy `
    -H "Content-Type: application/json" `
    -H "Accept: application/json, text/event-stream" `
    --data '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"placeorder","arguments":{"ticker":"AAPL","action":"BUY","type":"MKT","quantity":100,"timeinforce":"GTC","transmit":true}}}'
```

#### Cancel an order by ID

Replace `123456` with the known order ID to cancel:

```powershell
curl.exe http://127.0.0.1:8086/mcp/legacy `
    -H "Content-Type: application/json" `
    -H "Accept: application/json, text/event-stream" `
    --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"cancelorder","arguments":{"orderid":123456}}}'
```

This endpoint is a project-specific compatibility mode, not the standard MCP HTTP lifecycle. To migrate, send `initialize` to `/mcp`, retain the returned `Mcp-Session-Id`, send `notifications/initialized`, and include the session ID on subsequent requests. Use `DELETE /mcp` to close the session when finished.

### WebSocket

The client sends text messages containing JSON-RPC documents to the configured port. Each connection has its own session: send `initialize` first, then use MCP methods and tools. Calls before initialization are rejected. Binary messages are ignored, and the session is removed when the connection closes.

### TCP

Set `TCPServer=1` to enable MCP over TCP. The listener binds only to `127.0.0.1` on `TCPServerPort` (default `724`). Each connection is an independent MCP session. Send one compact JSON-RPC document per line, ending each request with a newline; each request that expects a response receives one JSON-RPC response line. Notifications do not receive a response. Send `initialize` with an ID first on each connection, then follow the normal MCP lifecycle. Requests are limited to 1 MiB per line, and the server accepts at most 16 simultaneous clients.

This transport has no authentication or TLS; it is intended only for local clients. TCP clients must implement this line-oriented MCP framing; it is not the former raw command protocol.

## MCP lifecycle and tools

A typical client follows this sequence:

1. Send `initialize` with an ID.
2. Send the `notifications/initialized` notification without an ID.
3. Call `tools/list` to discover tools and their input schemas.
4. Call a tool with `tools/call`.

Example initialization:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": { "name": "my-client", "version": "1.0" }
  }
}
```

BrokerIBis reports protocol version `2024-11-05` and the `tools` capability. Example tool call:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "isconnected",
    "arguments": {}
  }
}
```

Use the canonical names returned by `tools/list`. Tool names are normalized to lowercase with spaces and underscores removed; for example, `is_connected` becomes `isconnected`. Parameter names are normalized the same way. Supply parameters in the `arguments` object. The tools and schemas returned by `tools/list` are authoritative for the running version.

Tools cover order management, accounts and positions, market and historical data, contracts and options, scanners, news, and BrokerIBis administration. Tool results are returned as MCP text content containing the JSON representation of the result or error.

## Proxy for `stdio` and named pipes

`BrokerIBisMcpProxy` adapts `stdio` or a Windows named pipe to HTTP. It does not replace BrokerIBis: the application and its HTTP server must remain available. The proxy defaults to address `127.0.0.1` and port `8086`.

### `stdio`

Use this mode with an MCP client that launches a local process:

```powershell
BrokerIBisMcpProxy.exe --transport stdio --addr 127.0.0.1 --port 8086
```

The proxy reads one JSON request per line from `stdin` and writes responses to `stdout`. Logs go to `stderr` so they do not corrupt the MCP stream.

### Named pipe

To listen on a Windows named pipe:

```powershell
BrokerIBisMcpProxy.exe `
    --transport pipe `
    --addr 127.0.0.1 `
    --port 8086 `
    --pipe-name "\\.\pipe\BrokerIBis-MCP"
```

The default pipe name is `\\.\pipe\BrokerIBis-MCP`. Requests and responses are newline-delimited. The proxy creates a stateful HTTP session for each pipe connection and closes it when the client disconnects.

Use `--transport both` to enable `stdio` and the named pipe simultaneously. In `pipe`-only mode, the proxy remains running and waits for pipe connections.

Supported options:

| Option | Description | Default |
|---|---|---|
| `--transport stdio\|pipe\|both` | Local transport to expose. | `stdio` |
| `--addr <address>` | BrokerIBis HTTP address. | `127.0.0.1` |
| `--port <port>` | BrokerIBis HTTP port. | `8086` |
| `--auth <token>` | Sends the token in the HTTP `Authorization` header using the Bearer scheme. | none |
| `--pipe-name <name>` | Windows named-pipe name. | `\\.\pipe\BrokerIBis-MCP` |
| `--help` | Displays help. | — |

The proxy manages stateful HTTP sessions automatically. In `stdio` mode, normally run one proxy instance per MCP client.

## Authentication and security

When `MCPAuthToken` is configured, HTTP requests and session-deletion requests must provide the `Authorization` header using the Bearer scheme. The proxy adds it when `--auth` is specified. Missing or incorrect credentials are rejected with HTTP status `401`. Do not put real tokens in a repository, shared file, or command that will remain in shell history.

This authentication applies to HTTP only. TCP and WebSocket do not check this token; TCP is loopback-only, but has no TLS. The proxy's `stdio` and named-pipe streams are not encrypted. HTTP does not provide TLS. For remote access, bind the server to a private interface, filter traffic with a firewall, and, if needed, put a TLS- and authentication-configured reverse proxy in front of HTTP. Do not expose the WebSocket port directly to an untrusted network.

Order operations can transmit transactions to Interactive Brokers. Restrict access to the process, HTTP port, and named pipe to trusted users.

## Errors

Protocol errors use standard JSON-RPC codes: `-32700` (parse error), `-32600` (invalid request), `-32601` (method not found), `-32602` (invalid parameters), and `-32603` (internal error). HTTP authentication uses `-32001`; session errors use `-32000`. An error from a tool invoked through `tools/call` is returned inside the result with `isError: true`.

## Building the proxy

From the repository root, with CMake and Visual Studio 2022 installed:

```powershell
cmake -S BrokerIBisMcpProxy -B BrokerIBisMcpProxy/build -G "Visual Studio 17 2022" -A Win32
cmake --build BrokerIBisMcpProxy/build --config Release
```

The executable is generated at `BrokerIBisMcpProxy/build/Release/BrokerIBisMcpProxy.exe`.
