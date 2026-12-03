# IBisPack

**IBisPack** is a distribution of **IBis** (BrokerIBis.exe), a relay between TWS (Interactive Brokers desktop trading software) and client applications. 
It includes the IBis program, documentation, libraries, integration tools, and AFL scripts illustrating how to use IBis from AmiBroker. 
IBis can be used from a variety of clients, including [AmiBroker](https://www.amibroker.com/), but is independent of AmiBroker. It provides access to the [Interactive Brokers TWS API](https://www.interactivebrokers.com/campus/ibkr-api-page/twsapi-doc/#api-introduction) through a **COM** API. 
It's intended to replace [IBController](https://gitlab.com/amibroker/ibcontroller) and extend its API to use all of TWS API (up to v1030 included).
IBis also provides alternative ways to access TWS API, such as named-pipe, TCP, and HTTP servers, as well as an experimental MCP server.

---

## 🚀 Features

- COM server to access TWS API from any COM client
- HTTP server to access the TWS API easily from any HTTP client
- extended ticker syntax to simplify instrument specification
- AFL wrapper library (IBis.afl) for easy access to IBis COM API
- Tests and samples to illustrate IBis usage
- Custom version of TWSSocketClient.dll to handle edge cases of (wrong) prices rounding for instruments requiring 8+ decimals
- Compatible with AmiBroker 6.3+ (6.93+ recommended)
- x64 static version (linked with static runtime libraries) of BrokerIBis.exe to avoid dependency issues
- experimental MCP server

---

## 📦 Contents

- `Scripts/` — library (IBis.afl) and sample scripts
- `Doc/` — documentation and usage
- `Doc/IBisMCP Server.md` — MCP server documentation and usage
- `BrokerIBis.cfg` — configuration file
- `BrokerIBis.exe` — IBis program
- `BrokerIBis.reg` — .reg file to register BrokerIBis.exe as a COM server
- `INSTALL CONFIG USAGE` — you guess
- `TwsSocketClient.dll` — custom version of TWS Client library to handle edge cases (not mandatory)
- `x64Static/BrokerIBis.exe` — 64 bits static version of BrokerIBis.exe

---

## 🛠️ Requirements

- Interactive Brokers account
- TWS installed
- Windows 10+ (64 bits aka x64) OS

Optionally:

- AmiBroker 6.3+ installed (Windows)
- Basic knowledge of AFL scripting

---

## 📚 Getting Started

1.Clone the repository:

```bash
   git clone https://github.com/your-username/IBisPack.git
```

2.Read "INSTALL CONFIG USAGE"

3.Experiment with sample scripts and understand code

---

## Contact

- Use github for technical/code issues only
- Contact *alligator* in [Amibroker forum](https://forum.amibroker.com/) for usage
or general questions
