# AI Gateway Comparison

A technical research project comparing four AI gateway platforms:

1. LiteLLM
2. Portkey
3. Kong AI Gateway
4. Cloudflare AI Gateway

## Project Objective

Research and compare AI gateways that sit between applications and Large Language Model (LLM) providers.

The project evaluates:

- Provider integration, request routing, and fallback
- Exact-match and semantic response caching
- Budget management and rate limiting
- Observability and monitoring integrations
- Security and governance capabilities
- Self-hosting, managed deployment, and operational complexity

## Deliverables

1. Technical feature comparison matrix covering all four platforms.
2. LiteLLM provider fallback configuration.
3. LiteLLM per-team budget and rate-limit API example.
4. Kong AI Gateway OpenTelemetry policy example.
5. Recommendations for small teams, medium-sized teams, and large enterprises.
6. Technical report covering platform analysis, evaluation criteria, limitations, trade-offs, and references.

## Project Structure

- `report/` — Main technical comparison report.
- `configs/` — Configuration examples.
- `diagrams/` — Architecture and request-flow diagrams:
  - `ai-gateway-architecture.mmd` — Mermaid source for the overall AI gateway architecture.
  - `ai-gateway-architecture.png` — Rendered architecture diagram.
  - `request-routing-fallback.mmd` — Mermaid source for request routing, retries, and provider fallback.
  - `request-routing-fallback.png` — Rendered request-flow diagram.
- `references/` — Platform research and supporting sources.

## Technologies

- LiteLLM
- Portkey
- Kong AI Gateway
- Cloudflare AI Gateway
- YAML
- JSON
- Git

## Configuration Notes

The configuration examples are illustrative. They have not all been deployed or tested against live gateway services.

- LiteLLM fallback YAML: syntax-validated.
- LiteLLM team-limits JSON: JSON-validated; requires a running LiteLLM Proxy and database-backed budget enforcement.
- Kong OpenTelemetry policy: uses Kong-specific `kongctl` YAML tags and requires validation in a Kong environment.

## Status

Technical research, platform comparison, documentation, architecture diagrams, and illustrative configuration examples completed.

Live provider integration testing, production deployment, and performance benchmarking across the four gateways remain outside the scope of this project.
