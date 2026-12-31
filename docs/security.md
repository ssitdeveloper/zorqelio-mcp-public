# Security and safe-use notes

This public repository contains documentation and discovery metadata for the hosted Zorqelio service. It is not the application's private source repository.

## Data handling

- Send only the data required for the operation.
- Do not submit passwords, payment credentials, signing keys, or unrelated personal data as business-record fields.
- Review your organization's data-processing and retention requirements before sending customer or regulated data.
- Avoid placing sensitive payloads in logs, tickets, public prompts, or issue reports.

## Decision boundaries

Zorqelio outputs should be treated as decision-support signals:

- Validation does not prove source truth or completeness.
- Freshness does not prove correctness.
- A policy outcome does not replace the caller's authorization model.
- A guarded handoff does not necessarily execute a destination-side write.

The integrating application remains responsible for authentication, authorization, destination-side validation, idempotency, audit trails, and human approval where required.

## Payment safety

The x402 catalogue and payment-enabled HTTP routes are distinct from ordinary MCP connection and invocation. Before paying for any service, retrieve the current catalogue and independently verify the amount, asset, network, recipient, request parameters, and applicable terms. Require explicit payer consent and enforce limits in the wallet or calling application. Stop if the quote or payment details differ from what the user approved.

## Reporting a security issue

Do not publish credentials, exploit details, or sensitive customer data in a public issue. Use the contact or security-reporting channel published on the official Zorqelio website.
