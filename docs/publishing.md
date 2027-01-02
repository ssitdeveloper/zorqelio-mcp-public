# Publishing to the official MCP Registry

This repository describes the hosted Zorqelio MCP service; it does not contain the private server implementation.

## Manual publication workflow

The workflow at [publish-mcp.yml](../.github/workflows/publish-mcp.yml) is manual by design:

1. Open the repository's **Actions** tab.
2. Select **Publish Zorqelio to MCP Registry**.
3. Choose **Run workflow** on the `main` branch.
4. First run with `publish_now=false` to validate the manifest only.
5. If the live endpoint is publicly reachable and the manifest is correct, run it again with `publish_now=true` to authenticate through GitHub OIDC and publish.

The workflow requests a short-lived GitHub Actions OIDC identity token only in the publishing job. It does not use a stored personal access token or repository secret. The publisher binary is pinned to v1.8.65 and verified with its Sigstore bundle before execution. Publication uses `--skip-existing`: an identical already-published version is treated as a safe no-op; a version collision with different metadata still fails and requires a new unique version.

## Listing identity

- Registry name: `io.github.ssitdeveloper/zorqelio`
- Remote endpoint: `https://zorqelio.xyz/mcp`
- Transport: Streamable HTTP
- Metadata version: `1.3.1`

The registry name uses the GitHub personal namespace for the account that owns this repository. The registry verifies namespace ownership at publish time. The public repository is a documentation/discovery companion; it does not prove control of the remote endpoint. Confirm the endpoint and product version before publishing.

## After publication

Search the official registry for `io.github.ssitdeveloper/zorqelio` and verify the returned server name, version, remote URL, and website URL. Downstream directories may ingest official registry entries on their own schedules; registry publication does not guarantee inclusion in every marketplace.

Official instructions:
- https://modelcontextprotocol.io/registry/quickstart
- https://modelcontextprotocol.io/registry/github-actions
- https://modelcontextprotocol.io/registry/authentication
