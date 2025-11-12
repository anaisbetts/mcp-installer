# mcp-installer - A MCP Server to install MCP Servers

This server is a server that installs other MCP servers for you. Install it, and you can ask Claude to install MCP servers hosted in npm or PyPi for you. Requires `npx` and `uv` to be installed for node and Python servers respectively.

![image](https://github.com/user-attachments/assets/d082e614-b4bc-485c-a7c5-f80680348793)

### How to install:

Put this into your `claude_desktop_config.json` (either at `~/Library/Application Support/Claude` on macOS or `C:\Users\NAME\AppData\Roaming\Claude` on Windows):

```json
  "mcpServers": {
    "mcp-installer": {
      "command": "npx",
      "args": [
        "@anaisbetts/mcp-installer"
      ]
    }
  }
```

### Example prompts

**Installing npm/PyPi packages:**
> Hey Claude, install the MCP server named mcp-server-fetch

> Hey Claude, install the @modelcontextprotocol/server-filesystem package as an MCP server. Use ['/Users/anibetts/Desktop'] for the arguments

> Hi Claude, please install the MCP server at /Users/anibetts/code/mcp-youtube, I'm too lazy to do it myself.

> Install the server @modelcontextprotocol/server-github. Set the environment variable GITHUB_PERSONAL_ACCESS_TOKEN to '1234567890'

**Installing HTTP-based MCP servers:**
> Hey Claude, install the HTTP MCP server named 'klavis-strata' from 'https://strata.klavis.ai/mcp/?strata_id=686687fa-854e-4021-b68d-8dee197c185f'

> Install the remote MCP server 'my-api' from 'https://api.example.com/mcp' with the header 'Authorization: Bearer my-token'

### Features

- **npm/PyPi Package Installation**: Automatically detects and installs MCP servers from npm or PyPi repositories
- **Local Installation**: Install MCP servers from local directories
- **HTTP Transport Support**: Install remote HTTP-based MCP servers using the `mcp-remote` proxy for SSE transport
- **Environment Variables**: Configure servers with custom environment variables
- **Custom Arguments**: Pass additional arguments to MCP servers
- **Custom Headers**: Add HTTP headers for authentication when connecting to remote servers
