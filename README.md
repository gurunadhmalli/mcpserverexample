# MCP Server Deep Dive Deployment 🔧

## Installation ✅

To install the `mcp-server` resource using `uvx`, run the following command in your terminal (ensure `uvx` is installed and available in your PATH):

```bash
uvx --from git+https://github.com/gurunadhmalli/mcpserverexample.git mcp-server
```

Alternatively, here is the same installation represented as JSON (useful when including it in automation or configuration):

```json
{
  "mcpServers": {
    "Resources": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/gurunadhmalli/mcpserverexample.git",
        "mcp-server"
      ]
    }
  }
}
```

**Notes:**
- Make sure `uvx` is installed and you have network access to fetch the package.
- Run the command from the folder where you want the resource installed or from your project root.

---

If you'd like, I can also add the same Installation snippet to other project READMEs in this workspace. 🔁