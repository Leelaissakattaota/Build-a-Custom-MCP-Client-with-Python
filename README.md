# 🛠️ Build a Custom MCP Client with Python

![Language](https://img.shields.io/badge/Language-Python%203.11-3776AB?style=flat-square&logo=python&logoColor=white)
![Framework](https://img.shields.io/badge/Framework-FastMCP-0052CC?style=flat-square)
![Protocol](https://img.shields.io/badge/Protocol-Model%20Context%20Protocol-6A0DAD?style=flat-square)
![Transport](https://img.shields.io/badge/Transport-STDIO-00897B?style=flat-square)
![Interface](https://img.shields.io/badge/Interface-CLI-FF7C00?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-MCP%20Client%20Development-2E7D32?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)

---

## 📌 Project Overview

This project demonstrates how to build a **minimal, fully functional 
Model Context Protocol (MCP) client from scratch** using Python.

It provides a hands-on implementation of MCP's core communication 
patterns — connecting to an MCP server via **STDIO transport** and 
interacting with all three MCP primitives: **Tools, Resources, 
and Prompts** — through a clean command-line interface.

**Domain:** Agentic AI — MCP Client Development  
**Language:** Python 3.11  
**Transport:** STDIO (Standard Input/Output)  
**Interface:** Interactive CLI  

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│            Host Process                      │
│   Orchestrates client & manages security    │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│         MCP Client (mcp_client.py)           │
│                                             │
│  MCPClient Class                            │
│  ├── connect()      → Initialize session    │
│  ├── list_tools()   → Discover tools        │
│  ├── call_tool()    → Execute tools         │
│  ├── list_resources() → Discover resources  │
│  ├── read_resource()  → Read by URI         │
│  ├── list_prompts()   → Discover prompts    │
│  └── get_prompt()     → Render template     │
│                                             │
│  CLI Commands: tools | call | resources     │
│               read | prompts | prompt | quit│
└──────────────────┬──────────────────────────┘
                   │  STDIO Transport
┌──────────────────▼──────────────────────────┐
│         MCP Server (mcp_server.py)           │
│                                             │
│  🔧 Tools                                   │
│  ├── echo(text)      → Echo input text      │
│  └── write_file(path, content) → Save file  │
│                                             │
│  📦 Resources                               │
│  └── file://resources/{filename}            │
│                                             │
│  💬 Prompts                                 │
│  └── review_file(filename)                  │
└─────────────────────────────────────────────┘
```

---

## 📂 Project Structure

```
mcp-client-lab/
│
├── mcp_client.py          # Full MCP client with CLI interface
├── mcp_server.py          # FastMCP server — tools, resources, prompts
│
├── resources/             # Resource files accessible via MCP
│   ├── test.txt           # Sample test file
│   ├── notes.txt          # Lab notes on MCP concepts
│   └── project_info.txt   # Project metadata
│
└── README.md
```

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Language | Python 3.11 |
| MCP Protocol | Model Context Protocol 1.16.0 |
| MCP Framework | FastMCP |
| Transport | STDIO (StdioServerParameters) |
| Session | ClientSession (JSON-RPC 2.0) |
| Async | asyncio + AsyncExitStack |
| Interface | Interactive CLI |

---

## 🔧 MCP Server Capabilities

### Tools (2 total)
| Tool | Arguments | Description |
|---|---|---|
| `echo` | `text: str` | Echoes input text back |
| `write_file` | `path: str, content: str` | Writes content to a file |

### Resources
| URI Template | Description |
|---|---|
| `file://resources/{filename}` | Read any file from resources directory |

### Prompts
| Prompt | Arguments | Description |
|---|---|---|
| `review_file` | `filename: str` | Generates file review prompt |

---

## 🚀 MCP Client — CLI Commands

```bash
=== MCP Client ===
Commands: tools | call | resources | read | prompts | prompt | help | quit

> tools          # List all available tools with descriptions
> call           # Invoke a tool with JSON arguments
> resources      # List all resource URI templates
> read           # Read a resource by URI
> prompts        # List all prompt templates
> prompt         # Get a rendered prompt
> help           # Show all commands
> quit           # Exit client
```

---

## ⚙️ How to Run

**Step 1 — Create virtual environment:**
```bash
python3.11 -m venv mcp_client_env
source mcp_client_env/bin/activate   # Linux/Mac
mcp_client_env\Scripts\activate      # Windows
```

**Step 2 — Install dependencies:**
```bash
pip install mcp==1.16.0 fastmcp
```

**Step 3 — Start the client (connects to server automatically):**
```bash
python mcp_client.py mcp_server.py
```

**Step 4 — Try these commands:**
```bash
> tools
  • echo: Echo back the input text
  • write_file: Write content to a file

> call
  Tool name: echo
  Arguments: {"text": "Hello MCP!"}
  Result: Echo: Hello MCP!

> resources
  • file://resources/{filename}

> read
  URI: file://resources/notes.txt
  Lab Notes
  - MCP uses JSON-RPC 2.0
  ...
```

---

## 🔄 MCP Lifecycle Implementation

This project strictly follows the **three mandatory MCP phases:**

```
Phase 1 — INITIALIZATION
   client.connect(server_script)
   → stdio_client() establishes STDIO transport
   → ClientSession created
   → session.initialize() completes handshake

Phase 2 — OPERATION
   → list_tools() / call_tool()
   → list_resources() / read_resource()
   → list_prompts() / get_prompt()

Phase 3 — SHUTDOWN
   → client.cleanup()
   → exit_stack.aclose()
   → All connections gracefully closed
```

---

## 📝 Key Concepts Demonstrated

| Concept | Implementation |
|---|---|
| STDIO Transport | `StdioServerParameters` + `stdio_client()` |
| Session Management | `ClientSession` with `AsyncExitStack` |
| Tool Discovery | `session.list_tools()` |
| Tool Invocation | `session.call_tool(name, args)` |
| Resource Templates | URI pattern `file://resources/{filename}` |
| Resource Reading | `session.read_resource(uri)` |
| Prompt Discovery | `session.list_prompts()` |
| Prompt Rendering | `session.get_prompt(name, args)` |
| JSON-RPC 2.0 | Handled internally by ClientSession |

---

## 🎓 Skills Demonstrated

- Model Context Protocol (MCP) client implementation from scratch
- STDIO transport communication pattern
- MCP session lifecycle management (Init → Operate → Shutdown)
- Tool discovery and invocation via JSON-RPC 2.0
- Resource template URI pattern handling
- Prompt template discovery and rendering
- Async Python — asyncio, AsyncExitStack
- Interactive CLI application development
- FastMCP server with tools, resources & prompts
- Error handling for MCP protocol operations

---

## 📜 Certifications

| Certification | Issuer | Platform |
|---|---|---|
| IBM Data Science Professional Certificate | IBM | Coursera |
| IBM Generative AI Professional Certificate | IBM | Coursera |
| IBM Agentic AI with RAG Certificate | IBM | Coursera |
| IBM RAG and Agentic AI Professional Certificate | IBM | Coursera |

---

## 🤝 Connect with Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Leela%20A-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/leela-a)
[![Gmail](https://img.shields.io/badge/Gmail-attotaleelaissak@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:attotaleelaissak@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Leelaissakattaota-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Leelaissakattaota)
