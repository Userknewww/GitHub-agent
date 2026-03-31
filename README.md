# GitHub Agent

## What is the Model Context Protocol (MCP)?

The **Model Context Protocol (MCP)** is an open standard that lets AI assistants (like Claude, ChatGPT, Cursor, etc.) connect to external tools and services in a safe, structured way.

Think of it like a **universal adapter** — instead of every AI needing custom code to talk to every app, MCP provides one standard way for them all to communicate.

---

## Why Does MCP Exist?

Without MCP, connecting an AI to tools like GitHub, Slack, or a database requires custom code for each one. MCP solves this by creating a single protocol that any AI and any tool can use.

**Before MCP:**
- AI ↔ GitHub (custom code)
- AI ↔ Slack (different custom code)
- AI ↔ Database (yet another custom code)

**With MCP:**
- AI ↔ **MCP** ↔ Any Tool (one standard for all)

---

## How MCP Works (Simple Version)

MCP has three main parts:

### 1. MCP Client (the AI side)
This is the AI assistant — like Cursor, Claude Desktop, or any app that wants to use external tools. It sends requests through MCP.

### 2. MCP Server (the tool side)
This is a small program that wraps an external service (like GitHub, a database, etc.) and exposes it through MCP. It receives requests and returns results.

### 3. Capabilities (what the server offers)

MCP servers can offer three types of capabilities:

| Capability | What It Does | Example |
|-----------|-------------|---------|
| **Tools** | Actions the AI can perform | Create a GitHub repo, send a Slack message |
| **Resources** | Data the AI can read | Read a file from a repo, get user profile info |
| **Prompts** | Pre-built prompt templates | A template for writing a bug report |

---

## Real-World Example

Here is what happens when you ask Cursor to "create a GitHub repo" using MCP:

1. **You** type: "Create a repo called my-project"
2. **Cursor** (MCP Client) sends a request to the **GitHub MCP Server**
3. The **GitHub MCP Server** calls the GitHub API to create the repo
4. GitHub **responds** with the new repo details
5. The **MCP Server** sends the result back to **Cursor**
6. **Cursor** shows you: "Repo created!"

```
You → Cursor (Client) → MCP Server → GitHub API
                    ←              ←          ←
```

---

## Why MCP Matters

- **Safer** — AI tools get structured, limited access instead of full account control
- **Reusable** — Build one MCP server, any AI client can use it
- **Open standard** — Anyone can build MCP clients or servers
- **Growing ecosystem** — GitHub, Slack, databases, file systems, and more already have MCP servers

---

## Getting Started with MCP in Cursor

1. Open Cursor Settings
2. Go to **Tools & MCP**
3. Add an MCP server (like GitHub) by clicking **Connect** or configuring `~/.cursor/mcp.json`
4. Once connected, the AI can use that server's tools directly in chat

---

## Learn More

- [MCP Specification (official docs)](https://modelcontextprotocol.io)
- [MCP GitHub Organization](https://github.com/modelcontextprotocol)
- [Cursor MCP Documentation](https://docs.cursor.com)
