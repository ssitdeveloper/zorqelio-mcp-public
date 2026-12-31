# Connect to Zorqelio

Zorqelio exposes a hosted remote MCP endpoint:

`https://zorqelio.xyz/mcp`

The advertised transport is **Streamable HTTP**. Use an MCP client that supports remote Streamable HTTP servers.

## Example client configuration

The following is a generic example. Client configuration formats differ, so adapt it to the client you use.

```json
{
  "mcpServers": {
    "zorqelio": {
      "url": "https://zorqelio.xyz/mcp"
    }
  }
}
```

## Connect and discover

1. Add the endpoint to your MCP client.
2. Initialize the MCP session using the client's normal connection flow.
3. Call `tools/list` and inspect each tool's description and input schema.
4. Start with read-only or evaluation operations where possible.
5. Supply workspace credentials only through the MCP client's supported secure credential mechanism, and only when required by the current product instructions.

## Authentication and access

Do not assume that every operation is anonymous. Some tools or workspace operations may require a token, account context, permissions, or a qualifying subscription. Authentication requirements can change; consult the live [MCP guide](https://zorqelio.xyz/docs/mcp/) and the response returned by the service.

Never place API keys, bearer tokens, passwords, or other secrets in a public configuration file, source control, issue, prompt, or shared log.

## Troubleshooting

- **Connection fails:** verify the endpoint URL and that your client supports remote Streamable HTTP.
- **No tools appear:** reconnect, initialize the session, then request `tools/list`.
- **Authentication error:** follow the current product guide; do not guess header names or token formats.
- **Permission or plan error:** verify the workspace identity and access level with the account owner.
- **Tool input error:** use the live input schema returned by the server rather than an old example.

Product documentation: https://zorqelio.xyz/docs/mcp/
