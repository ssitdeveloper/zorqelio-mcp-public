# Zorqelio overview

Zorqelio is a hosted service intended to help AI agents and business applications evaluate data before relying on it in automated workflows.

## Core workflow areas

- **Validation:** evaluate submitted business data against configured expectations.
- **Freshness:** assess whether data is recent enough for a particular use.
- **Quality policies:** apply workspace-defined rules and surface outcomes.
- **Guarded decisions:** provide decision support before a separate system carries out a consequential action.
- **Service discovery:** inspect the public catalogues for separately exposed API and payment-enabled services.

The exact tools and operations available to a client can depend on authentication, workspace context, permissions, and plan. Discover the current MCP tool surface with the MCP `tools/list` method after initializing a session. Do not rely on a copied tool list as authoritative.

## Typical integration pattern

1. Discover and connect to the hosted MCP endpoint.
2. Authenticate using the current product instructions if the requested operation requires it.
3. Discover available tools and read their input schemas.
4. Submit only the minimum data needed for the requested evaluation.
5. Inspect the complete result, including warnings, freshness context, and any policy decision.
6. Let the calling application enforce its own authorization and destination-side checks before taking action.

## What a result does not mean

A successful validation does not prove that the upstream source is accurate, complete, or uncompromised. A freshness assessment does not establish business correctness. An ALLOW-style decision is not a credential, legal authorization, or proof that an external write has occurred.

## Public endpoints

- Product: https://zorqelio.xyz/
- Agent overview: https://zorqelio.xyz/agents/
- MCP: https://zorqelio.xyz/mcp
- MCP guide: https://zorqelio.xyz/docs/mcp/
- REST catalogue: https://zorqelio.xyz/api/v1/catalog
- x402 catalogue: https://zorqelio.xyz/api/x402/v1/catalog
