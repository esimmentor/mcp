# Installing the eSIM Mentor MCP server

This is a remote server. Nothing to install or build, and no API key.

Add this to the client's MCP settings:

```json
{ "mcpServers": { "esim-mentor": { "url": "https://esimmentor.com/mcp" } } }
```

Transport is Streamable HTTP. Check it works by calling the `find_destination` tool with `{"query": "Japan"}`.
