# 🛠️ Build a Custom MCP Client with Python

![Python Version](https://img.shields.io/badge/python-3.11+-blue.svg)
![MCP Version](https://img.shields.io/badge/MCP-1.16.0-green.svg)
![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)
![License](https://img.shields.io/badge/license-MIT-orange.svg)

## 📖 Overview
This project demonstrates the implementation of a minimal, fully functional **Model Context Protocol (MCP)** client using Python. It provides a hands-on example of how to connect to an MCP server via **STDIO transport** and interact with core primitives like tools, resources, and prompts through a command-line interface.

---

## 🚀 Key Features
* **STDIO Transport:** Secure, low-latency local communication via standard input and output, perfect for development.
* **ClientSession Management:** Handles all protocol details including JSON-RPC 2.0 formatting and message IDs.
* **Dynamic Discovery:** Automatically queries the server to discover available tools, resource templates, and prompts.
* **Lifecycle Handling:** Strictly follows the three mandatory phases: **Initialization**, **Operation**, and **Shutdown**.
* **Resource Templates:** Uses URI patterns (e.g., `file://resources/{filename}`) to dynamically expose multiple data sources.

---

## 🏗️ Technical Architecture
The client follows a structured three-layer architecture:
1.  **Host Process:** Orchestrates client instances and manages security.
2.  **MCP Client:** Acts as a protocol translator maintaining a one-to-one connection with the server.
3.  **MCP Server:** Exposes specialized capabilities through tools, resources, and prompts.

---

## 🛠️ Setup & Installation

### 1. Create a Virtual Environment
```bash
python3.11 -m venv mcp_client_env
source mcp_client_env/bin/activate
