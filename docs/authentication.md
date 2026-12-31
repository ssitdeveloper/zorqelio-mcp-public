# Authentication guidance

Authentication requirements are operation- and workspace-dependent. This repository intentionally does not publish a guessed header name, token format, or credential value.

## For operators

1. Follow the current instructions at https://zorqelio.xyz/docs/mcp/.
2. Create or obtain credentials only through the official Zorqelio account or workspace flow.
3. Store credentials in your MCP host's supported secret store or environment-specific secure configuration.
4. Grant the minimum permissions needed for the workflow.
5. Rotate or revoke credentials when exposure is suspected or access is no longer required.

## For agent developers

- Do not ask users to paste secrets into public prompts or issues.
- Do not log authorization headers, bearer tokens, API keys, or full credential-bearing configuration.
- Do not silently reuse credentials across unrelated workspaces or tenants.
- Treat authentication failures as a stop condition; do not attempt credential guessing or bypasses.
- Confirm the active workspace and permission scope before invoking write-capable or consequential operations.

## Access may vary

The available tools and operations can depend on identity, workspace membership, role, plan, and service configuration. Discover the current tool list and follow the live product documentation. This file is security guidance, not a promise that any specific endpoint or operation is anonymously accessible.
