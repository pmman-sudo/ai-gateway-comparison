# LiteLLM Research Notes

## 1. Overview

LiteLLM is an open-source AI gateway and Python SDK that provides a unified interface for communicating with multiple Large Language Model (LLM) providers.

The LiteLLM Proxy provides an OpenAI-compatible API endpoint, allowing applications to communicate with different LLM providers through a common interface.

## 2. Routing and Fallback

LiteLLM uses a Router to select model deployments.

Supported capabilities include:

- Load balancing across model deployments.
- Request retries.
- Provider and model-group fallbacks.
- Deployment cooldowns.
- Configurable retry policies.

A retry attempts the same model group again, while a fallback moves the request to another model group.

## 3. Caching

LiteLLM supports:

- Redis caching.
- Valkey caching.
- Redis semantic caching.
- Qdrant semantic caching.
- In-memory caching.
- Disk caching.
- S3 and Google Cloud Storage caching.

Exact-match caching reuses responses for matching requests. Semantic caching uses embeddings to identify semantically similar prompts.

## 4. Budget Management and Rate Limiting

LiteLLM provides:

- Global spending limits.
- Team-level budgets.
- Individual user budgets.
- Requests-per-minute (RPM) limits.
- Tokens-per-minute (TPM) limits.
- Maximum parallel request limits.

Team and user budget enforcement requires a connected PostgreSQL database.

Redis can be used for coordinating rate-limit counters across multiple gateway instances.

## 5. Observability

LiteLLM supports integrations with:

- Prometheus.
- OpenTelemetry.
- Langfuse.
- Datadog.

It provides request logging, token usage tracking, cost tracking and monitoring integrations.

## 6. Self-Hosting and Deployment

LiteLLM supports self-hosted deployments.

Deployment options include:

- Docker.
- Kubernetes using Helm.
- Terraform-supported infrastructure workflows.

This allows organisations to operate the gateway within infrastructure they control.

## 7. Security and Access Control

LiteLLM provides:

- Virtual API keys.
- Team-level access management.
- Model access restrictions.
- Guardrails.
- Usage and spending controls.

## 8. Acumen Integration Assessment

This section assesses how LiteLLM could fit into Springer's Capital Acumen environment. It distinguishes documented LiteLLM capabilities from deployment approaches that would need to be validated in Acumen's infrastructure.

### Keycloak SSO and identity integration

LiteLLM documents OpenID Connect (OIDC) single sign-on for its Admin UI and JWT-based authentication for API callers.

Its JWT configuration supports multiple trusted issuers and configurable claim mapping. A Keycloak realm can be represented by its issuer URL, with claims such as `sub`, `email`, and `groups` mapped to LiteLLM users and teams.

Important licensing considerations:

- The current JWT-based authentication and identity-mapping documentation identifies these capabilities as Enterprise features.
- Admin UI OIDC SSO also has licensing conditions. The documentation states that, from v1.76.0, SSO is free for up to five users; larger deployments require an Enterprise licence.
- LiteLLM's documentation reviewed for this assessment does not establish native SCIM user provisioning. SCIM support must therefore be treated as unverified.

**Acumen assessment:** Keycloak integration is technically plausible through OIDC and JWT, but the required licence, claim mappings, group synchronisation and user lifecycle workflow must be confirmed. Do not assume SCIM provisioning is available.

### Nomad deployment and supporting services

LiteLLM documents Docker deployment and production architectures using PostgreSQL and Redis. Its deployment documentation focuses on Kubernetes, Terraform and cloud environments; no dedicated Nomad integration or official Nomad operator was identified in the reviewed documentation.

A possible Acumen deployment would use:

- One or more LiteLLM proxy instances as Nomad Docker tasks or supported process workloads.
- Existing PostgreSQL infrastructure for persistent gateway state, teams, keys and spend records.
- Existing Redis infrastructure for shared caching and distributed coordination.
- Nomad service discovery and health checks to register and monitor proxy instances.
- The organisation's existing secret-management process for provider credentials and gateway secrets.

This is an architectural proposal, not a vendor-provided Nomad deployment recipe. Acumen would need to validate container networking, health checks, persistent configuration, rolling upgrades, database connectivity, Redis availability and recovery behaviour.

No Kubernetes operator is inherently required for a Nomad-based deployment. However, Acumen would own the deployment lifecycle and operational integration.

### Prometheus, OpenTelemetry and Loki

LiteLLM provides several observability integration paths.

**Prometheus**

- LiteLLM exposes Prometheus metrics through a scrapeable `/metrics` endpoint when the Prometheus callback is enabled.
- A dedicated metrics port is also documented, allowing metric scraping to be separated from inference traffic in supported versions.
- Metrics include request, latency, token, cost and guardrail-related measurements.
- Metric labels and cardinality should be reviewed before production deployment, particularly where user, team or end-user identifiers are enabled.

**OpenTelemetry**

- LiteLLM documents OpenTelemetry callbacks for exporting telemetry.
- Its logging integration supports OTLP HTTP and gRPC collector destinations.
- The exact telemetry signals and attributes should be checked against the deployed LiteLLM version and collector configuration.

**Loki**

No native direct Loki exporter was established by the documentation reviewed for this assessment. A practical integration would be to route supported logs through an OpenTelemetry Collector or another compatible logging pipeline before storing them in Loki.

**Acumen assessment:** Prometheus scraping is a documented integration. OpenTelemetry provides a route into an existing collector-based observability architecture. Loki integration should be treated as an indirect pipeline requiring configuration and validation, not a built-in direct exporter.

### Coexistence with Apache APISIX

LiteLLM does not necessarily need to replace APISIX.

A possible request path is:

`Application -> APISIX -> LiteLLM -> Model Provider`

APISIX could remain responsible for existing API gateway functions such as external routing, TLS termination, network-facing access controls and general API policies. LiteLLM could provide AI-specific functions such as model routing, provider fallback, virtual keys, model-level budgets, token accounting and AI guardrails.

This approach can reduce migration risk and preserve existing APISIX investment. It also introduces another network hop and an additional service to operate.

Before adopting this architecture, Acumen should define ownership for authentication, rate limits, retries, request logging and error handling. Duplicate enforcement at both gateways can create confusing limits, unexpected retries and inconsistent observability.

A replacement of APISIX should not be assumed necessary merely to introduce LiteLLM.

### Security, PII and prompt-injection controls

LiteLLM supports virtual keys, user and team permissions, model access restrictions, authentication controls and configurable guardrails.

Its guardrail documentation includes capabilities and policies for areas such as:

- PII detection and masking.
- Prompt-injection detection.
- Toxicity and content-safety filtering.
- Applying different guardrail policies to different teams, keys or models.

The presence of a guardrail integration does not by itself establish that every threat is prevented. Detection quality, false positives, fail-open or fail-closed behaviour, data handling and policy coverage must be tested.

Acumen should evaluate:

1. Whether sensitive prompts and provider responses are retained in logs.
2. Whether PII is masked before data reaches external model providers.
3. Whether guardrails execute on both input and output paths where required.
4. How requests behave when a guardrail provider is unavailable.
5. Whether audit records can be retained in the organisation's existing logging environment.
6. Whether model and key permissions match the organisation's internal access policies.

### Migration, portability and lock-in

LiteLLM's OpenAI-compatible interface can reduce application changes when moving between supported model providers. It does not make every gateway configuration portable.

The following items require migration planning:

- **Virtual keys:** LiteLLM key identifiers, permissions, budgets and metadata need to be mapped to the destination platform's identity and credential model.
- **Routing and fallback:** Model aliases, deployment names, provider priorities, retries and fallback rules may need to be rewritten.
- **Logs and analytics:** Historical usage, cost and request records may require export and transformation. Do not assume another gateway can import them directly.
- **Prompt templates:** Application-managed prompts may be portable, but gateway-managed prompt features and associated metadata need separate migration assessment.
- **Guardrails:** Provider-specific guardrail integrations and policy definitions may not have equivalent implementations elsewhere.
- **Caching:** Cache keys, stored responses, similarity thresholds and vector indexes should not be assumed portable between backends.

Keeping model configuration in version-controlled YAML, maintaining application-level model aliases and exporting important operational data can reduce migration effort.

### When LiteLLM may not be appropriate

For a single application using one model provider, a direct provider SDK integration may be simpler. An AI gateway adds another service, operational dependency and potential failure mode; its value is strongest when centralised routing, governance, provider choice, cost controls or observability justify that complexity.

## 9. Advantages

- Open-source gateway.
- Supports many LLM providers.
- OpenAI-compatible API.
- Flexible routing and fallback mechanisms.
- Team-level budget and rate-limit controls.
- Multiple caching options.
- Self-hosting flexibility.
- Integration with monitoring platforms.

## 10. Limitations and Considerations

- Self-hosting requires infrastructure management.
- Team and user budgets require PostgreSQL.
- Distributed rate-limit coordination may require Redis.
- Semantic caching requires careful similarity-threshold configuration.
- Organisations must manage gateway security, upgrades and availability.

## 11. Preliminary Assessment

LiteLLM is a strong candidate for engineering teams that want flexibility, multi-provider support and control over their AI gateway infrastructure.

Its operational overhead and database requirements should be considered when evaluating it for smaller teams.

## 12. Official References

The following official LiteLLM documentation pages were consulted on 2026-12-05. Features and licensing should be rechecked against the exact LiteLLM version and plan selected for deployment.

1. LiteLLM Proxy overview: https://docs.litellm.ai/docs/simple_proxy
2. Router reliability, retries and fallbacks: https://docs.litellm.ai/docs/router/learn/reliability
3. Caching and supported backends: https://docs.litellm.ai/docs/proxy/caching
4. Authentication methods and identity integration: https://docs.litellm.ai/docs/proxy/authentication
5. OIDC Admin UI SSO and licensing: https://docs.litellm.ai/docs/proxy/admin_ui_sso
6. JWT authentication and issuer configuration: https://docs.litellm.ai/docs/proxy/jwt_auth_reference
7. Budgets and spend limits: https://docs.litellm.ai/docs/proxy/budgets
8. Rate limits and distributed enforcement: https://docs.litellm.ai/docs/proxy/rate_limits
9. Prometheus metrics: https://docs.litellm.ai/docs/proxy/prometheus
10. OpenTelemetry and logging integrations: https://docs.litellm.ai/docs/proxy/logging
11. Guardrail policies: https://docs.litellm.ai/docs/proxy/guardrails/guardrail_policies
12. Deployment options and production operations: https://docs.litellm.ai/docs/proxy/deploy
