# Inventory preflight: integration pattern

Zorqelio's public x402 catalogue has advertised an inventory-preflight service. This is a separately exposed HTTP/payment flow, not a claim that inventory-preflight is an MCP tool.

- Catalogue: https://zorqelio.xyz/api/x402/v1/catalog
- Product overview: https://zorqelio.xyz/agents/

## Safe integration sequence

1. Retrieve the live x402 catalogue immediately before use.
2. Confirm the exact route, HTTP method, required request schema, price, payment asset, network, recipient, and any expiry or settlement requirements from the live response.
3. Present the payment amount and destination details to the payer or enforce an explicitly approved spending policy.
4. Submit only the required inventory data.
5. Verify the returned decision and supporting freshness/validation details.
6. If the result is BLOCK, ambiguous, stale beyond policy, malformed, or unavailable, stop the downstream operation and escalate according to your business rules.
7. Before any inventory write, re-check authorization and current stock at the destination system.

## Important

This document deliberately does not include a fixed payment amount, wallet address, request body, or signing instructions. Those values must come from the live service response and be independently checked at the time of payment. Never pay using copied or cached recipient details.
