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

When `MCPAuthToken` is empty, no authorization header is required:

```powershell
curl.exe http://127.0.0.1:8086/mcp `
    -H "Content-Type: application/json" `
    -H "Accept: application/json, text/event-stream" `
    --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05"}}' `
    -i
```

When `MCPAuthToken` is configured, send its value as a Bearer token on every HTTP request, including this initial request:

```powershell
curl.exe http://127.0.0.1:8086/mcp `
    -H "Content-Type: application/json" `
    -H "Accept: application/json, text/event-stream" `
    -H "Authorization: Bearer replace-with-a-secret" `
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

**Endpoint: `POST /mcp/legacy?command=<method>`.** This compatibility route invokes one BrokerIBis API method per HTTP request without MCP initialization or a session. The method name is provided in the `command` query parameter; the JSON request body, when present, is the method's arguments object directly (equivalent to `arguments` in an MCP `tools/call`). The server adapts the request internally for the shared dispatcher and returns its `result` value as raw JSON, without a JSON-RPC envelope.

- No `initialize` exchange is required. Each request invokes exactly one API method; this endpoint does not accept MCP methods such as `initialize`, `tools/list`, or `tools/call`.
- The request body must be a JSON object. If a method takes no arguments, the body may be omitted or sent as `{}`.
- Do not send `Mcp-Session-Id` or `Mcp-Session-Mode`; requests containing either header are rejected.
- When `MCPAuthToken` is configured, send it as a Bearer token in the `Authorization` header on every request.
- Every request must use `Accept: application/json, text/event-stream`; when a body is present, use `Content-Type: application/json`.
- Errors return an HTTP error status and a JSON body containing an `error` message. Unknown commands return `404`; invalid arguments return `400`; internal errors return `500`.

Example: check connection status (no arguments).

```powershell
curl.exe "http://127.0.0.1:8086/mcp/legacy?command=is_connected" `
    -H "Content-Type: application/json" `
    -H "Accept: application/json, text/event-stream" `
    --data '{}'
```

> **Trading risk:** the following examples submit live order-management requests. Verify the selected TWS/IB Gateway account and use a paper-trading account when testing. Add the HTTP authorization header if `MCPAuthToken` is configured.

#### Submit an untransmitted 100-share AAPL market buy (GTC)

This request submits a 100-share AAPL market buy order with `GTC` time-in-force, but `transmit:false` keeps it untransmitted in TWS. The response includes the order ID, which can be used in the cancellation example below. Use a paper-trading account when testing.

```powershell
curl.exe "http://127.0.0.1:8086/mcp/legacy?command=placeorder" `
    -H "Content-Type: application/json" `
    -H "Accept: application/json, text/event-stream" `
    -H "Authorization: Bearer replace-with-a-secret" `
    --data '{"ticker":"AAPL","action":"BUY","type":"MKT","quantity":100,"timeinforce":"GTC","transmit":false}'
```

Replace `123456` with the order ID returned by the previous request, then send it with `command=cancelorder` to cancel the order:

```powershell
curl.exe "http://127.0.0.1:8086/mcp/legacy?command=cancelorder" `
    -H "Content-Type: application/json" `
    -H "Accept: application/json, text/event-stream" `
    -H "Authorization: Bearer replace-with-a-secret" `
    --data '{"orderid":123456}'
```

To use the standard MCP HTTP lifecycle instead, send `initialize` to `/mcp`, retain the returned `Mcp-Session-Id`, send `notifications/initialized`, and include the session ID on subsequent requests. Use `DELETE /mcp` to close the session when finished.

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

For `placeorder`, `tools/list` describes these required properties: `ticker`, `action`, `type`, and `quantity`. Optional properties are `orderid`, `ordertype`, `limitprice`, `stopprice`, `timeinforce`, `tif`, `transmit`, `ticksize`, `parentid`, `ocagroup`, `ocatype`, `attributes`, `faparams`, and `account`. `ordertype` and `tif` are legacy aliases for `type` and `timeinforce`. `transmit` defaults to `false`: the order is still submitted to TWS, with its IB `transmit` field set to `false`; set it to `true` to request transmission. In the JSON Schema, required properties appear in both `properties` and `required`; optional properties appear only in `properties`.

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

## Available MCP tools and input schemas

The tool names below are the canonical names returned by `tools/list` (lowercase, without underscores). Each tool has one line for required parameters and one for optional parameters. Types and required/optional status reflect the input schemas exposed by the MCP server. Optional defaults are shown where defined. All tools allow additional properties; unlisted properties are not part of the documented input schema.

### Contracts and market data

`contractdetails`
Required: `ticker` (string), `fields` (string)
Optional: `forcerequest` (integer, default `0`)

`execdetails`
Required: `orderid` (integer)
Optional: none

`stats`
Required: `ticker` (string), `options` (string), `length` (number)
Optional: none

`headtimestamp`
Required: `ticker` (string), `whattoshow` (string)
Optional: none

`historicalschedule`
Required: `ticker` (string), `enddatetime` (string), `duration` (string)
Optional: none

`marketrule`
Required: `ticker` (string), `exchangelist` (string)
Optional: none

`wshmetadata`
Required: none
Optional: none

`wsheventdata`
Required: `conid` (integer), `from` (string), `to` (string), `filter` (string), `max` (integer)
Optional: none

`historicaldata`
Required: `ticker` (string), `enddatetime` (string), `durationstring` (string), `barsizesetting` (string), `whattoshow` (string)
Optional: `userth` (boolean, default `true`), `formatdate` (integer, default `1`), `keepuptodate` (boolean, default `false`), `destfilename` (string, default `""`)

`histogramdata`
Required: `ticker` (string), `period` (string)
Optional: `userth` (boolean, default `false`), `refresh` (boolean, default `false`)

`scanner`
Required: `subscription` (string), `options` (string), `filter` (string)
Optional: `snapshot` (boolean, default `false`)

### Orders

`placeorder`
Required: `ticker` (string), `action` (string), `type` (string), `quantity` (number)
Optional: `orderid` (integer, default `0`), `ordertype` (string, default `""`), `limitprice` (number, default `0`), `stopprice` (number, default `0`), `timeinforce` (string, default `"GTC"`), `tif` (string, default `"GTC"`), `transmit` (boolean, default `false`), `ticksize` (number, default `0`), `parentid` (integer, default `0`), `ocagroup` (string, default `""`), `ocatype` (integer, default `0`), `attributes` (string, default `""`), `faparams` (string, default `""`), `account` (string, default `""`)

`modifyorder`
Required: `ticker` (string), `action` (string), `type` (string), `quantity` (number), `orderid` (integer)
Optional: `ordertype` (string, default `""`), `limitprice` (number, default `0`), `stopprice` (number, default `0`), `timeinforce` (string, default `"GTC"`), `tif` (string, default `"GTC"`), `transmit` (boolean, default `false`), `ticksize` (number, default `0`), `parentid` (integer, default `0`), `ocagroup` (string, default `""`), `ocatype` (integer, default `0`), `attributes` (string, default `""`), `faparams` (string, default `""`), `account` (string, default `""`)

`placeorderex`
Required: `order` (string), `contract` (string)
Optional: none

`placebatchorders`
Required: `orders` (string)
Optional: `opt` (integer, default `0`), `delay` (integer, default `25`)

`placebracketorder`
Required: `action` (string), `size` (number), `ticker` (string), `entrytype` (string), `entryprice` (number), `stopprice` (number), `targetprice` (number)
Optional: `delay` (integer, default `0`)

`transmit`
Required: `orderid` (integer)
Optional: none

`cancelorder`
Required: `orderid` (integer)
Optional: `manualordercanceltime` (string, default `""`)

`cancelallpendingorders`
Required: none
Optional: `ticker` (string, default `""`)

`closeallopenpositions`
Required: none
Optional: `ticker` (string, default `""`)

`globalcancel`
Required: none
Optional: none

`whatif`
Required: `order` (string), `ticker` (string)
Optional: `fields` (string, default `""`), `forcerecompute` (boolean, default `false`)

`getlasterror`
Required: `orderid` (integer)
Optional: none

`hedge`
Required: `parentid` (integer), `parentaction` (string), `ticker` (string), `hedgetype` (string)
Optional: `hedgeparam` (string, default `""`)

`spread`
Required: `ticker1` (string), `ticker2` (string)
Optional: `ratio1` (integer, default `1`), `ratio2` (integer, default `1`), `ics` (boolean, default `false`)

### Accounts, lists and order status

`setaccount`
Required: `account` (string)
Optional: none

`setinfoaccount`
Required: `account` (string)
Optional: `cleartab` (boolean, default `false`)

`saveaccount`
Required: `filename` (string), `accounts` (string), `fields` (string)
Optional: none

`getaccountvalue`
Required: `name` (string)
Optional: `curr` (string, default `""`), `acc` (string, default `""`)

`getaccountsummary`
Required: `group` (string)
Optional: `tags` (string, default `""`)

`getpendinglist`
Required: none
Optional: `type` (integer, default `0`), `filter` (string, default `""`)

`getexeclist`
Required: none
Optional: `type` (integer, default `0`), `filter` (string, default `""`)

`getpositionlist`
Required: none
Optional: none

`getorderslist`
Required: `field` (string)
Optional: `filter` (string, default `""`)

`getmetaorderslist`
Required: none
Optional: `type` (integer, default `0`)

`getmetaordersinfo`
Required: `orderid` (integer)
Optional: `fields` (string, default `""`)

`getpnl`
Required: none
Optional: `account` (string, default `""`), `ticker` (string, default `""`), `field` (string, default `"PnL"`)

`getpendingorderstatus`
Required: `orderid` (integer)
Optional: `inclfilled` (boolean, default `false`)

`getstatus`
Required: `orderid` (integer)
Optional: `inclfilled` (boolean, default `true`)

`getorderstatus`
Required: `orderid` (integer)
Optional: none

`getbatchorderstatus`
Required: `orderid` (integer)
Optional: `fields` (string, default `""`)

`getcompletedorders`
Required: `ordersidlist` (string)
Optional: none

`getpositionsize`
Required: `ticker` (string)
Optional: none

`isorderpending`
Required: `orderid` (integer)
Optional: none

`getexecinfo`
Required: `orderid` (integer), `field` (string)
Optional: none

`getorderinfo`
Required: `orderid` (integer), `filter` (string)
Optional: none

`getpositioninfo`
Required: `ticker` (string), `field` (string)
Optional: none

### Real-time data

`subscriberealtimebars`
Required: `ticker` (string), `barsize` (integer), `what` (string)
Optional: `rth` (boolean, default `true`)

`realtimebars`
Required: `tickerid` (integer), `ticker` (string), `numlastbars` (integer)
Optional: none

`cancelrealtimebars`
Required: `tickerid` (integer), `ticker` (string)
Optional: none

`getrtdata`
Required: `ticker` (string), `fields` (string), `genericticks` (string)
Optional: none

`subscribemktdata`
Required: `ticker` (string), `fields` (string), `clientid` (integer)
Optional: none

`cancelmktdata`
Required: `ticker` (string), `fields` (string), `clientid` (integer)
Optional: none

`getmktdata`
Required: `ticker` (string), `fields` (string), `clientid` (integer)
Optional: none

`runtape`
Required: `ticker` (string), `length` (number), `minsize` (number), `separator` (string), `clientid` (integer)
Optional: none

`stoptape`
Required: `ticker` (string), `clientid` (integer)
Optional: none

`marketdepth`
Required: `ticker` (string)
Optional: `numrows` (integer, default `10`), `issmartdepth` (boolean, default `false`)

`cancelmarketdepth`
Required: `ticker` (string)
Optional: none

`subscribertvolume`
Required: `ticker` (string), `clientid` (integer)
Optional: none

`getrtvolume`
Required: `ticker` (string), `clientid` (integer)
Optional: none

`cancelrtvolume`
Required: `ticker` (string), `clientid` (integer)
Optional: none

### Options

`secdefoptparams`
Required: `undersymbol` (string), `exchange` (string), `undersectype` (string), `underconid` (integer)
Optional: none

`exerciseoptions`
Required: `ticker` (string), `action` (integer), `quantity` (number), `account` (string)
Optional: `override` (boolean, default `false`)

`impliedvolatility`
Required: `ticker` (string), `optionprice` (number), `underprice` (number), `ivoptions` (string)
Optional: none

`optionprice`
Required: `ticker` (string), `volatility` (number), `underprice` (number), `optpriceoptions` (string)
Optional: none

`optionchain`
Required: `underlyingsymbol` (string), `exchange` (string), `underlyingsectype` (string), `conid` (integer)
Optional: none

### Utilities, messaging and news

`matchingsymbols`
Required: `ticker` (string)
Optional: none

`softdollartiers`
Required: `name` (string)
Optional: none

`receivemessage`
Required: `dest` (string)
Optional: none

`sendmessage`
Required: `dest` (string), `message` (string)
Optional: none

`storedata`
Required: `key` (string), `value` (string)
Optional: `append` (integer, default `0`)

`adddata`
Required: `key` (string), `value` (string)
Optional: none

`fetchdata`
Required: `key` (string)
Optional: `remove` (boolean, default `false`)

`replacefa`
Required: `fadatatype` (string), `faxmldata` (string)
Optional: none

`requestfa`
Required: `fadatatype` (string)
Optional: none

`clearlist`
Required: `listno` (integer)
Optional: none

`lasterrors`
Required: `num` (integer), `what` (string)
Optional: none

`subscribebroadtapenews`
Required: `newsprovider` (string)
Optional: `topic` (string, default `""`)

`cancelbroadtapenews`
Required: none
Optional: `newsprovider` (string, default `""`)

`subscribenews`
Required: `ticker` (string), `newsprovider` (string)
Optional: none

`cancelnews`
Required: `ticker` (string), `newsprovider` (string)
Optional: none

`newsarticle`
Required: `articleid` (string)
Optional: none

`headlines`
Required: `limit` (integer)
Optional: `symbolorarticleid` (string, default `""`), `providercode` (string, default `""`)

`exec`
Required: `command` (string)
Optional: none

`calljson`
Required: `request` (string or object)
Optional: none

`reconnect`
Required: none
Optional: none

`isconnected`
Required: none
Optional: none

#### Notes

`placeorderex.contract` is passed to the engine as its contract/ticker selector.
`getorderslist.field` must name one Orders-tab column.
`modifyorder.orderid` is required as an integer; the schema does not impose a positivity constraint.
`calljson.request` accepts either a JSON object or a JSON-encoded string.
