# How to Connect GitHub MCP Server

This guide provides steps for connecting the GitHub Model Context Protocol (MCP) server for both remote and local configurations.

## 1. Remote GitHub MCP Server (Recommended)
GitHub provides a managed endpoint that eliminates the need for local Docker or token management.

- **Endpoint:** `https://api.githubcopilot.com/mcp/`
- **Authentication:** OAuth (one-click sign-in)

### Setup in VS Code:
1.  Open the **Command Palette** (`Ctrl+Shift+P` or `Cmd+Shift+P`).
2.  Run the command: `> GitHub MCP: Install Remote Server`.
3.  Complete the **OAuth flow** in your browser to connect your GitHub account.
4.  **Restart** the server/IDE to finalize the setup.
5.  Toggle **Agent mode** in the Copilot Chat panel to start using the tools.

---

## 2. Local GitHub MCP Server (Docker)
If you prefer to run the server locally, use the official Docker image.

### Prerequisites:
- **Docker** installed and running.
- **GitHub Personal Access Token (PAT):** Generate one at [GitHub Settings > Developer Settings](https://github.com/settings/tokens). Ensure it has scopes for `repo`, `workflow`, and `gist`.

### Configuration (VS Code `settings.json`):
```json
"mcp": {
  "servers": {
    "github": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "GITHUB_PERSONAL_ACCESS_TOKEN",
        "ghcr.io/github/github-mcp-server"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "your_token_here"
      }
    }
  }
}
```

---

## 3. Setup for Claude Desktop
To use the GitHub MCP server with Claude Desktop, modify your configuration file:
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

### Configuration:
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "your_token_here"
      }
    }
  }
}
```

## Key Features & Toolsets
- **Repository Intelligence:** Search code, read files, and list repository contents.
- **Issue/PR Automation:** Create, list, and comment on issues and pull requests.
- **CI/CD Visibility:** Inspect GitHub Actions workflow runs and fetch logs.
