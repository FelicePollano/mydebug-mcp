# mydebug-mcp

**An MCP (Model Context Protocol) server that lets AI agents debug .NET applications by driving a running Visual Studio instance.**

Let Claude Code, GitHub Copilot, Cursor, or any MCP-compatible client set breakpoints, start the debugger, step through code, inspect variables and read the call stack: using the real Visual Studio debugger you already use.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![.NET 10](https://img.shields.io/badge/.NET-10-512BD4)
![Platform: Windows](https://img.shields.io/badge/platform-Windows-0078D4)
![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-black)

> **Topics:** `mcp` · `model-context-protocol` · `mcp-server` · `visual-studio` · `debugger` · `debugging` · `dotnet` · `csharp` · `envdte` · `ai-agents` · `llm-tools` · `claude-code` · `breakpoints` · `tracepoints`

---

## Why?

AI coding agents are great at reading and writing code, but when something goes wrong at runtime they are mostly blind: they add `Console.WriteLine`, rebuild, rerun, and guess. Human developers reach for the debugger instead.

**mydebug-mcp** gives agents that same ability. Instead of re-implementing a debugger, it automates the **Visual Studio instance that is already open on your machine** (through the `EnvDTE` COM automation API), so the agent debugs with:

- your real solution, startup project, launch profiles and settings
- the full Visual Studio debugger (managed, mixed-mode, async, etc.)
- no instrumentation or code changes: **tracepoints** log values without touching your source

You stay in control: you can watch the agent debug live in the Visual Studio window, and take over at any moment.

## Features

| Tool | What it does |
| --- | --- |
| `ListInstances` | Discover running Visual Studio instances (PID, version, open solution, debugger mode) |
| `OpenSolution` | Open a `.sln` / `.slnx` file |
| `StartDebugging` | Start debugging the startup project (like F5) |
| `Break` | Pause the running program |
| `Continue` | Resume from a breakpoint |
| `Step` | Step `over`, `into` or `out` |
| `StopDebugging` | End the debug session |
| `AddBreakpoint` / `RemoveBreakpoint` | Manage breakpoints by `file:line` |
| `AddTracepoint` / `RemoveTracepoint` | Log a message (with `{expressions}` and optional condition) without stopping execution |
| `ListBreakpoints` | List breakpoints and tracepoints |
| `Evaluate` | Evaluate an expression or variable in break mode |
| `CallStack` | Get the current thread's call stack |
| `ReadOutput` / `ListOutputPanes` | Read the Debug / Build output panes |
| `ExecuteCommand` | Run any Visual Studio command (e.g. `Build.BuildSolution`, `File.SaveAll`) |

Every tool accepts an optional `processId`, so it works with several Visual Studio instances open at once.

## Requirements

- Windows
- Visual Studio 2022 or later, **already running**
- [.NET 10 SDK](https://dotnet.microsoft.com/download) (to build and run the server)
- The server and Visual Studio must run **in the same user session and with the same elevation level** (both normal, or both as Administrator); otherwise COM automation cannot see the instance.

## Getting started

```powershell
git clone https://github.com/FelicePollano/mydebug-mcp.git
cd mydebug-mcp
dotnet run
```

The server listens on `http://0.0.0.0:6971` and exposes the MCP **Streamable HTTP** endpoint at:

```
http://localhost:6971/mcp
```

### Connect a client

**Claude Code**

```powershell
claude mcp add --transport http visualstudio-debugger http://localhost:6971/mcp
```

**Generic MCP client config** (`mcp.json` and similar)

```json
{
  "mcpServers": {
    "visualstudio-debugger": {
      "type": "http",
      "url": "http://localhost:6971/mcp"
    }
  }
}
```

**Try it with the MCP Inspector**

```powershell
npx @modelcontextprotocol/inspector
```

Then connect to `http://localhost:6971/mcp` using the *Streamable HTTP* transport.

## Typical workflow

1. `ListInstances` to find the Visual Studio process (pass its PID as `processId` if several are open)
2. `OpenSolution` if needed
3. `AddBreakpoint` or `AddTracepoint` where you want to look
4. `StartDebugging`
5. When the debugger hits a breakpoint: `Evaluate`, `CallStack`, then `Step` / `Continue`
6. `ReadOutput` to see Debug/Build output (tracepoint messages appear in the *Debug* pane)
7. `StopDebugging`

### Example prompts

> "Open `C:\src\MyApp\MyApp.sln`, put a breakpoint at `OrderService.cs` line 42, start debugging and tell me the value of `order.Total` when it hits."

> "Add a tracepoint in `Cart.cs:88` logging `item = {item.Name}, qty = {qty}`, run the app, then summarize the output."

> "The app crashes on startup. Debug it and find out why."

## How it works

```
┌────────────┐  MCP (HTTP)   ┌──────────────┐  COM / EnvDTE   ┌───────────────┐
│ AI agent / │ ────────────▶ │ mydebug-mcp  │ ──────────────▶ │ Visual Studio │
│ MCP client │ ◀──────────── │ (ASP.NET)    │ ◀────────────── │  (debugger)   │
└────────────┘               └──────────────┘                 └───────────────┘
```

The server finds running Visual Studio instances through the Windows **Running Object Table**, and marshals every call onto a dedicated STA thread to keep COM happy. It is built with the official [ModelContextProtocol C# SDK](https://github.com/modelcontextprotocol/csharp-sdk) and ASP.NET Core.

## Security notes

- The server can execute arbitrary Visual Studio commands and evaluate expressions in your debugged process. **Treat access to it like access to your machine.**
- It binds to all interfaces on port `6971` (to support Docker port publishing) and has **no authentication**. Use a firewall rule or change the URL in `Program.cs` to `localhost` if you do not need remote access.

## Contributing

Issues and pull requests are welcome. Ideas: watch expressions, thread/locals listing, exception settings, attach-to-process, support for other IDEs.

## License

[MIT](LICENSE)
