# MCP with AutoGen — Integrating AI Agents with Notion

Build AI agents that use external tools through the **Model Context Protocol (MCP)** and **Microsoft AutoGen**. The main project connects an AutoGen agent to the official **Notion MCP server** so it can search, summarize, and create pages in a Notion workspace from natural language.

## 📁 Structure

```
.
├── Pre-requisite - MCP/                 # Learning the MCP basics
│   ├── gmail_mcp.py                     # Minimal REST client showing how an MCP server serves tools
│   ├── gmail_tools.py
│   └── test/
│       └── mcp_basic.py                 # First MCP agent using McpWorkbench + time server
└── Project - Notion MCP Agent with Autogen/
    ├── notion_mcp_agent.py              # AutoGen agent that drives the Notion MCP server
    ├── mcp_in_autogen.py                # MCP tools inside an AutoGen workbench
    ├── HLD Project.pdf                  # High-level design
    └── *.lua                            # Example MCP tool-output / Notion page logs
```

## 🚀 What's Inside

### 1. MCP Basics (Pre-requisite)
- **`mcp_basic.py`** — Connects an AutoGen `AssistantAgent` to an MCP **time server** via `McpWorkbench`, then asks natural-language questions like *"What time is it now in Tehran?"*
- **`gmail_mcp.py`** — A minimal REST client showing how an MCP server exposes and serves tools (`list_tools`, `get_tool`).

### 2. Notion MCP Agent (Main Project)
- **`notion_mcp_agent.py`** — An AutoGen agent connected to the official [Notion MCP server](https://developers.notion.com/docs/get-started-with-mcp). It can search, summarize, and create pages, wrapped in a `RoundRobinGroupChat` team with a `TextMentionTermination("TERMINATE")` condition.
- **`mcp_in_autogen.py`** — Loads MCP tools into an AutoGen workbench with `reflect_on_tool_use`.

## 🛠️ Tech Stack

- [AutoGen](https://github.com/microsoft/autogen) (`autogen-agentchat`, `autogen-ext`)
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)
- OpenAI models (`gpt-4o`, `o4-mini`)
- Notion MCP Server (via `npx mcp-remote`)
- Python `asyncio`

## ⚙️ Setup

```bash
pip install "autogen-agentchat" "autogen-ext[openai,mcp]" requests
# Node.js + npx required for the Notion MCP server
# uv / uvx required for the time MCP server (mcp-server-time)
```

Set the required environment variables:

```powershell
# PowerShell
$env:OPENAI_API_KEY = "your-openai-api-key"
$env:NOTION_API_KEY = "your-notion-integration-secret"
```

## ▶️ Run

```bash
# MCP basics — ask an agent about the time
python "Pre-requisite - MCP/test/mcp_basic.py"

# Notion MCP agent — create a page from natural language
python "Project - Notion MCP Agent with Autogen/notion_mcp_agent.py"
```

## 📌 Notes

- API keys are read from environment variables — **never commit real secrets**.
- These are learning projects; expect experimentation and rough edges.

## 📚 References

- [Get Started with MCP (Notion)](https://developers.notion.com/docs/get-started-with-mcp)
- [Notion MCP Server](https://github.com/makenotion/notion-mcp-server)
- [Microsoft AutoGen](https://microsoft.github.io/autogen/)
