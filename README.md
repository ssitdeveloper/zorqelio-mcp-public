# Zorqelio — Data Reliability for AI Agents

Zorqelio is a hosted service for AI agents and the applications that coordinate them. It helps teams assess data quality and freshness, apply quality policies, and make more informed decisions before automated workflows proceed.

- Website: https://zorqelio.xyz/
- Agent overview: https://zorqelio.xyz/agents/
- Remote MCP endpoint: https://zorqelio.xyz/mcp
- MCP connection guide: https://zorqelio.xyz/docs/mcp/
- REST service catalogue: https://zorqelio.xyz/api/v1/catalog
- x402 service catalogue: https://zorqelio.xyz/api/x402/v1/catalog
- Pricing: https://zorqelio.xyz/pricing/

## Connect with an MCP client

Zorqelio provides a hosted remote MCP endpoint over Streamable HTTP. A compatible client may use a configuration similar to:

```json
{
  "mcpServers": {
    "zorqelio": {
      "url": "https://zorqelio.xyz/mcp"
    }
  }
}
```

Client configuration and authentication support vary. After connecting, initialize the MCP session and call `tools/list` to discover the tools currently exposed to that client. Some operations may require workspace credentials, permissions, or an eligible plan. Follow the current [MCP connection guide](https://zorqelio.xyz/docs/mcp/) for the authoritative setup details.

## What it is for

Depending on the workspace and available permissions, Zorqelio can support workflows such as:

- Validating incoming business data against defined expectations.
- Assessing whether data is sufficiently fresh for a downstream decision.
- Applying quality policies and surfacing validation outcomes.
- Supporting guarded workflow decisions before a separate system performs an action.
- Discovering separately exposed services through the public catalogues.

The live service catalogue and MCP `tools/list` response are authoritative for current capabilities. This repository intentionally does not maintain a hard-coded tool inventory that could become stale.

## Important safety boundaries

A validation or freshness result is evidence for a decision, not proof that an upstream source is truthful or complete. A policy decision or guarded handoff does not, by itself, authorize or perform a write in a customer's external system. Integrators remain responsible for authorization, destination-side validation, idempotency, and human approval where appropriate.

Payment-enabled services, including any x402 flow, are separate from ordinary MCP connection and tool invocation. Before initiating a payment, inspect the live service catalogue and independently verify the current price, network, asset, recipient, request requirements, and refund/settlement terms. Do not treat an example or cached listing as payment instructions. Require explicit payer approval and enforce spending limits in the calling system.

## About this repository

This is a public documentation and discovery companion for the hosted Zorqelio service. It is not the Zorqelio application source repository. It contains no private implementation, customer data, credentials, API keys, signing keys, deployment configuration, or payment receiver configuration.

For current product information and support, use https://zorqelio.xyz/.
