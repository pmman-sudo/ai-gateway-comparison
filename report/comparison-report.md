# AI Gateway Comparison Report

**Project:** AI Gateway Comparison
**Platforms:** LiteLLM, Portkey, Kong AI Gateway, Cloudflare AI Gateway
**Status:** Completed — research and documentation; configuration examples are illustrative and not production-deployed
**Date:** December 2026

---

## 1. Executive Summary

This report evaluates four AI gateway platforms: LiteLLM, Portkey, Kong AI Gateway, and Cloudflare AI Gateway. The comparison focuses on provider integration, request routing, fallback mechanisms, response caching, budget management, rate limiting, observability, security, deployment, and operational complexity.

The platforms address similar requirements but differ significantly in deployment models and areas of strength. LiteLLM provides a flexible, developer-oriented gateway with extensive provider integration and self-hosting options. Portkey offers gateway functionality alongside managed observability, routing, caching, and governance capabilities. Kong AI Gateway builds on Kong's API management ecosystem and provides advanced traffic management, consumer controls, and enterprise integration. Cloudflare AI Gateway provides a managed service closely integrated with Cloudflare's wider infrastructure. Feature availability, enforcement behaviour, and deployment options may vary by product edition, subscription plan, and configuration.

There is no universally best platform. Smaller teams may prefer a managed service to reduce infrastructure overhead, while teams requiring deployment control and customisation may favour LiteLLM or Kong. Portkey is attractive where gateway functionality and AI-specific observability are important. The final selection should depend on workload requirements, governance needs, deployment constraints, budget, and operational capacity.


## 2. Introduction

### 2.1 What Is an AI Gateway?

An AI gateway is an intermediary layer between an application and one or more large language model (LLM) providers. Instead of integrating separately with every provider, an application sends requests through a common gateway interface.

The gateway can handle provider authentication, model selection, request routing, retries, fallback, caching, rate limiting, usage tracking, and observability. It can also apply security policies and organisational controls before requests reach an upstream model provider.

An AI gateway therefore acts as a central control point for managing how applications consume AI services.

### 2.2 Why Organisations Use AI Gateways

Organisations use AI gateways to simplify integration with multiple model providers and to manage AI usage consistently across applications and teams.

Key benefits include:

- **Provider flexibility:** Applications can switch between providers or models without rewriting every integration.
- **Reliability:** Retries, load balancing, and fallback routes can reduce the impact of provider outages or request failures.
- **Cost management:** Usage tracking, budgets, caching, and model selection help control expenditure.
- **Performance:** Caching and routing can reduce unnecessary upstream calls and improve response times.
- **Governance and security:** Centralised authentication, access policies, guardrails, and audit capabilities improve control.
- **Observability:** Centralised logs, metrics, and traces help teams investigate latency, errors, token consumption, and cost.

These benefits depend on the capabilities and configuration of the selected gateway. Not every platform enforces every control in the same way.

### 2.3 AI Gateway Architecture

A typical AI gateway architecture contains five main components:

1. **Client application:** Sends an AI request to the gateway using an API key or other supported authentication mechanism.
2. **Gateway layer:** Authenticates the request and applies routing, policy, caching, and rate-limit rules.
3. **Model providers:** One or more upstream services, such as OpenAI, Anthropic, Google, or self-hosted models.
4. **State and supporting services:** Where required, databases, caches, configuration stores, and policy services supporting gateway operation.
5. **Observability platform:** Receives logs, metrics, and traces for monitoring and analysis.

A request generally travels from the application to the gateway, then to the selected model provider. The gateway returns the response to the application and may record usage, latency, errors, and cost information. Depending on the platform, a failed request may be retried or routed to an alternative provider.

The exact architecture differs between self-hosted gateways and managed services. Self-hosted deployments require the organisation to operate supporting infrastructure, while managed services reduce some operational responsibilities but introduce service and deployment dependencies.

![AI Gateway Architecture](../diagrams/ai-gateway-architecture.png)

*Figure 1: High-level architecture of an AI gateway and its connected model providers.*

## 3. Evaluation Criteria

### 3.1 Request Routing and Provider Fallback

This criterion evaluates how a gateway selects an upstream model provider and responds when a request fails.

The comparison considers provider coverage, model aliases, routing strategies, load balancing, retries, timeouts, fallback chains, and the ability to route requests based on cost, latency, availability, or other conditions.

A useful fallback implementation should distinguish between retrying a failed request against the same provider and switching to a different provider. Teams should also consider provider compatibility, model capability differences, error handling, and the possibility of increased cost from repeated attempts.

![AI Gateway Request Routing and Fallback](../diagrams/request-routing-fallback.png)

*Figure 2: Request processing, retry decisions, and provider fallback flow.*

Fallback is not guaranteed to preserve identical model behaviour, output quality, latency, or pricing across providers.

### 3.2 Response Caching

Caching stores eligible responses so that repeated requests can be served without another upstream model call.

The evaluation distinguishes exact-match caching from semantic caching. Exact-match caching generally requires a matching request or cache key. Semantic caching uses embeddings or similarity search to identify requests with sufficiently similar meaning.

Important considerations include cache-key design, time-to-live (TTL), similarity thresholds, namespace isolation, invalidation, privacy, and whether caching is enabled by default. Caching can reduce latency and provider expenditure, but incorrect cache reuse may return an unsuitable response.

### 3.3 Budget Management and Rate Limiting

Budget management controls expenditure over a defined period or scope, while rate limiting restricts request or token consumption over shorter intervals.

The evaluation considers whether limits can be applied to users, teams, consumers, API keys, models, or providers. It also distinguishes hard enforcement from monitoring, alerts, and reporting.

Teams should verify database and plan requirements, supported limit dimensions, reset periods, distributed enforcement behaviour, and how concurrent requests affect limits. A cost dashboard or alert should not be assumed to block additional requests.

### 3.4 Observability and Monitoring

Observability refers to the ability to understand gateway and upstream model behaviour through logs, metrics, and traces.

The comparison considers request outcomes, error information, latency, token usage, cost, cache activity, provider performance, and integration with external monitoring platforms. OpenTelemetry support is particularly useful where an organisation already operates a central observability stack.

Sensitive prompts, responses, credentials, and personal information should be handled according to the organisation's retention, access-control, and data-protection requirements.

### 3.5 Self-Hosting and Deployment

Deployment flexibility affects operational control, infrastructure cost, security boundaries, and maintenance effort.

The evaluation considers self-hosted, managed, and hybrid deployment options; container and Kubernetes support; configuration management; database and cache dependencies; upgrades; scaling; and the operational skills required.

Self-hosting can provide greater control over data paths and infrastructure but transfers responsibility for availability, security updates, scaling, and monitoring to the organisation. Managed services reduce some of that burden but create reliance on the vendor's platform, availability, pricing, and supported deployment model.

## 4. Platform Analysis

### 4.1 LiteLLM

LiteLLM is an open-source AI gateway and Python SDK
that provides a unified interface for accessing multiple
LLM providers.

Its gateway uses an OpenAI-compatible API and supports
provider routing, load balancing, retries and fallbacks.

It supports Redis, Valkey, Qdrant, local and disk caching.
Semantic caching is available through supported vector
search integrations.

For usage governance, LiteLLM provides team budgets,
user budgets, RPM limits and TPM limits. Team and user
budget enforcement requires PostgreSQL.

It integrates with Prometheus, OpenTelemetry, Langfuse
and Datadog for observability.

Deployment options include Docker, Kubernetes/Helm and
Terraform-supported workflows.

**Advantages:**
- Open-source and self-hostable.
- Broad LLM provider support.
- Flexible routing and fallback.
- Team-level usage controls.
- Multiple caching options.

**Limitations:**
- Requires infrastructure management when self-hosted.
- PostgreSQL is required for team budget enforcement.
- Redis may be needed for distributed rate-limit coordination.
- Semantic caching requires careful configuration.

**Preliminary assessment:**
LiteLLM is suitable for teams that value infrastructure
control, flexible provider routing and customisation.

### 4.2 Portkey

Portkey is an AI Gateway that provides a unified interface for applications accessing multiple large language model providers. It centralises model integration, request routing, reliability controls, caching, observability and usage governance.

Portkey provides integrations with a broad range of hosted and self-hosted models and providers.

**Routing and reliability:**

Portkey supports configurable provider and model routing, load balancing, conditional routing, retries, timeouts and fallback strategies. It also supports canary testing, allowing teams to introduce new models or configurations to a limited portion of traffic before wider adoption.

**Caching:**

Portkey supports both exact-match caching and semantic caching. Exact caching reuses responses for matching requests, while semantic caching can reuse responses for requests with similar meanings.

Semantic caching requires careful similarity-threshold configuration. Cache isolation using appropriate user, organisation or session metadata is also important to prevent responses from being reused across inappropriate security boundaries.

**Usage governance and rate limiting:**

Portkey provides virtual-key budgets, usage tracking, cost attribution and request-, token- and cost-related policies described in its Gateway 2.0 materials.

However, usage visibility and alerts should not automatically be interpreted as hard request-blocking budget enforcement. The exact enforcement behaviour should be verified against the selected product version and subscription plan.

**Observability:**

Portkey provides request and response logs, traces, token usage, cost tracking, latency and error monitoring. Custom metadata, filtering, analytics dashboards, feedback collection and OpenTelemetry-compatible tracing help teams investigate failures and understand model usage.

**Security and deployment:**

Security capabilities include centralised credential management, role-based access control, guardrails, PII redaction and enterprise governance controls. Some advanced capabilities depend on the hosted or enterprise offering.

Portkey provides an open-source gateway for self-hosting, as well as hosted and enterprise deployment options. Self-hosting offers infrastructure control but makes the organisation responsible for availability, scaling, updates, monitoring and security operations.

**Advantages:**
- Broad multi-provider and model integration.
- Built-in routing, retries, fallbacks and load balancing.
- Exact-match and semantic caching options.
- Centralised usage, cost and request observability.
- API-key management, guardrails and enterprise access controls.
- Open-source self-hosting option.

**Limitations:**
- Advanced features may depend on paid or enterprise plans.
- Self-hosting introduces infrastructure and maintenance responsibilities.
- Semantic caching requires threshold testing and appropriate cache isolation.
- Budget visibility must be distinguished from hard request enforcement.
- Log retention and recording limits may affect monitoring requirements.
- Palo Alto Networks' acquisition and Prisma AIRS integration may affect future branding, packaging, licensing and procurement decisions.

**Ownership and product direction:**

Palo Alto Networks completed its acquisition of Portkey on May 29, 2026. Portkey technology is being integrated into the Prisma AIRS platform. This is relevant when evaluating its longer-term enterprise product direction.

**Preliminary assessment:**

Portkey is a potential fit for small teams evaluating a hosted gateway, medium-sized teams requiring multi-provider routing and observability, and large enterprises prioritising centralised governance and security. Its suitability depends on the required feature tier, deployment model and future product direction.

### 4.3 Kong AI Gateway

Kong AI Gateway extends Kong's API gateway platform to AI and LLM workloads. Its current 2.x architecture introduces AI Model Providers, AI Models, AI Consumers, and AI Consumer Groups. This entity-based approach is important when configuring current versions because it differs from the older plugin-centric model.

**Provider integration:** Kong supports multiple providers, including OpenAI, Azure OpenAI, Amazon Bedrock, Anthropic, Google Gemini, Cohere, Mistral, DeepSeek, and self-hosted models. This allows organisations to manage access to different model providers through a central gateway.

**Routing and reliability:** Kong supports several routing strategies, including round-robin, weighted routing, consistent hashing, least connections, lowest latency, lowest usage, semantic routing, and priority routing. It also provides retries, configurable timeouts, cross-provider fallback, and circuit-breaker behaviour. These features help applications continue operating when a provider or model becomes unavailable.

**Caching:** Kong supports exact-match and semantic caching. Its AI Semantic Cache can use Redis vector search or PostgreSQL with pgvector to identify semantically similar requests. Semantic caching requires additional embedding and storage infrastructure. Cache scope must also be configured carefully: a globally shared semantic cache can potentially return one user's cached response to another user. AI Consumer or AI Consumer Group scoping can help isolate cached responses.

**Budget management and rate limiting:** Kong has two distinct mechanisms that should not be confused:

- AI Rate Limiting Advanced can enforce limits based on total tokens, prompt tokens, completion tokens, and calculated request cost. It can reject subsequent requests with HTTP 429 when configured limits are reached.
- AI Cost Management provides spend tracking, cost attribution, budgets, dashboards, and notifications. Its documented budgets are observational and do not independently block requests after a spending threshold is exceeded.

Token and cost enforcement also has a timing limitation: actual usage is generally determined after the upstream model responds. A request that crosses a limit may therefore complete, and concurrent requests may cause temporary overshoot. AI Cost Management is a Konnect capability rather than an on-premises feature.

**Observability:** Kong provides AI-specific logging and analytics, including model and provider information, token usage, latency, errors, cache activity, and request costs. OpenTelemetry support allows metrics, traces, and logs to be exported to compatible monitoring systems. Available dashboards and retention depend on the deployment and service offering.

**Security and governance:** AI Consumers and Consumer Groups support centralised authentication, access control, and shared policies. Additional capabilities include model restrictions, prompt validation, PII detection and sanitisation, content-safety controls, and audit logging. Availability of some advanced policies depends on licensing and deployment configuration.

**Deployment:** Kong supports Konnect-managed control planes with customer-hosted data planes, self-managed Kong Gateway deployments, Docker-based installations, Kubernetes deployments, and dedicated cloud gateway options. This flexibility is useful for organisations with specific infrastructure requirements, but self-managed deployments introduce additional operational responsibilities.

**Advantages:**
- Extensive multi-provider routing and load-balancing options.
- Cross-provider fallback and configurable reliability controls.
- Token- and cost-based rate-limit enforcement.
- Consumer Groups for team-level policy management.
- Exact and semantic caching options.
- AI observability and OpenTelemetry integration.
- Flexible deployment models and an established API gateway foundation.

**Limitations:**
- The 2.x entity model differs from older plugin-based configurations.
- Some advanced capabilities require specific editions or licensing.
- Semantic caching adds infrastructure requirements and must be scoped carefully.
- AI Cost Management budgets provide tracking and alerts rather than hard request blocking.
- Token- and cost-based enforcement can experience threshold overshoot.
- Self-managed deployments require operational expertise.
- Some cost-management capabilities are limited to Konnect.

**Preliminary suitability assessment:**
- **Small teams:** Most attractive when Kong is already in use or when API gateway capabilities justify the additional operational complexity.
- **Medium-sized teams:** A strong candidate when multi-provider routing, centralised authentication, rate limiting, and observability are important.
- **Large enterprises:** Particularly relevant for organisations requiring enterprise API management, team-level governance, deployment flexibility, and centralised AI traffic controls.

The final choice should account for licensing, infrastructure requirements, operational skills, and differences between Konnect and self-managed deployments.

### 4.4 Cloudflare AI Gateway

Cloudflare AI Gateway is a managed gateway service that provides a centralised interface for routing, monitoring, and managing requests to AI models. It integrates with Cloudflare's AI infrastructure and external providers, including OpenAI, Anthropic, and Google. Its managed-service approach reduces the need to operate a separate gateway infrastructure.

**Provider integration:** Cloudflare supports connections to multiple model providers, including Cloudflare Workers AI and external AI services. It provides a unified interface for making requests and managing provider credentials. Its BYOK (Bring Your Own Key) and Unified Billing options support different approaches to provider authentication and payment.

**Routing and reliability:** Cloudflare provides model aliases and routing options that allow applications to use configured models without directly depending on individual provider endpoints. Default-order routing and Smart Routing/Auto Router capabilities can help direct requests between available models or providers. Dynamic routing and retry policies improve resilience when an upstream provider experiences errors. The documented retry mechanism supports up to five attempts with backoff.

**Caching:** Cloudflare supports exact-match response caching. Matching requests can reuse previously stored responses, reducing repeated model calls, latency, and provider costs. Cache behaviour can be configured using TTLs, custom cache keys, and per-request controls. Response headers provide information about cache behaviour. However, caching is disabled by default, and the documented response cache is exact-match rather than semantic caching. It does not provide the same built-in semantic vector-search approach as gateways with dedicated semantic cache policies.

**Budget management and rate limiting:** Cloudflare provides spend limits and usage controls for supported models and billing arrangements. Configured spending limits can prevent subsequent requests when a limit is reached. Rate limiting and access controls can also be implemented through Cloudflare's wider platform capabilities. Organisations should distinguish gateway usage analytics and spending controls from independently configured rate-limiting policies.

**Observability:** Cloudflare provides analytics for request volume, model usage, latency, errors, costs, and cache activity. Logs and dashboards help teams understand how applications use AI providers and identify performance or spending trends. Data availability and retention depend on the service and configuration.

**Security and governance:** Cloudflare provides controls for managing provider credentials, monitoring AI traffic, and applying security policies. Its wider security platform includes data-loss prevention and other governance capabilities that can help organisations manage sensitive information in AI requests. The availability of particular controls depends on the selected Cloudflare services and configuration.

**Deployment:** Cloudflare AI Gateway is primarily a managed service integrated into the Cloudflare platform. Teams do not need to operate a separate gateway control plane and infrastructure in the same way they might with a self-hosted solution. This simplifies initial adoption but creates a dependency on Cloudflare's service environment and supported integrations.

**Advantages:**
- Managed gateway with reduced infrastructure and maintenance requirements.
- Integration with Cloudflare Workers AI and external model providers.
- Model aliases and routing options.
- Retry and backoff mechanisms for upstream failures.
- Exact-match caching with configurable TTLs and cache keys.
- Usage, cost, latency, and cache analytics.
- Integration with Cloudflare's wider security and governance platform.
- Spend controls for supported models and billing arrangements.

**Limitations:**
- The managed-service model offers less deployment flexibility than self-hosted gateways.
- Documented response caching is exact-match rather than semantic.
- Caching is disabled by default and must be configured.
- Spend-control capabilities depend on supported models and billing arrangements.
- Advanced governance capabilities may require additional Cloudflare services.
- Organisations may become more dependent on Cloudflare's platform and service configuration.

**Preliminary suitability assessment:**
- **Small teams:** Attractive for teams seeking a managed gateway with minimal infrastructure overhead and straightforward access to multiple AI providers.
- **Medium-sized teams:** A good candidate for teams that prioritise managed routing, caching, usage analytics, and integration with Cloudflare's wider platform.
- **Large enterprises:** Relevant for organisations already using Cloudflare and seeking managed AI traffic controls, although deployment flexibility, advanced governance requirements, and integration needs should be evaluated carefully.

Cloudflare is particularly compelling when operational simplicity and integration with its existing platform are priorities. Teams requiring self-hosting or built-in semantic caching may prefer to evaluate alternatives.

## 5. Feature Comparison Matrix

The following matrix compares the platforms based on their documented capabilities and deployment models. Feature availability may vary by product version, configuration and subscription plan.

| Feature | LiteLLM | Portkey | Kong AI Gateway | Cloudflare AI Gateway |
|---|---|---|---|---|
| **Provider integration** | Broad provider support through a unified OpenAI-compatible interface. | Unified API supporting multiple LLM providers. | Supports major hosted providers and self-hosted models through its AI Gateway integrations. | Supports Workers AI and multiple external model providers. |
| **Routing and load balancing** | Model routing, load balancing and deployment selection. | Configurable routing, conditional routing and load balancing. | Advanced routing, including weighted, latency-based, usage-based and semantic strategies. | Model aliases, default-order routing, Smart Routing and dynamic routing. |
| **Retries and fallbacks** | Configurable retries, cooldowns and fallback deployments. | Configurable retries, timeouts and fallback strategies. | Retries, timeouts, provider failover and configurable failure criteria. | Configurable retries, backoff and fallback paths in dynamic routing. |
| **Exact-match caching** | Supported through configured cache backends. | Supported. | Supported through AI Gateway caching features. | Supported; response caching is disabled by default. |
| **Semantic caching** | Supported through vector-search integrations such as Qdrant. | Supported, subject to configuration and plan availability. | Supported through semantic caching integrations; availability depends on edition and configuration. | Not provided by its documented standard response-cache feature. |
| **Budget enforcement** | Global, team and user budgets are supported. Budget enforcement requires a configured PostgreSQL database; Redis supports shared spend counters across workers and replicas | Virtual-key and usage policies provide cost controls; verify the specific enforcement capability and plan. | AI Rate Limiting Advanced can enforce token- and cost-based limits. AI Cost Management budgets are for tracking and alerts, not request blocking. | Spend limits can block subsequent requests when supported budget thresholds are reached. |
| **Cost tracking and alerts** | Usage and cost tracking with configurable budget controls. | Usage and cost analytics, with policy-based controls. | Cost dashboards and AI Cost Management budgets for monitoring and alerts. | Cost analytics and configurable spend limits. |
| **Rate limiting** | RPM, TPM and concurrency controls; Redis can coordinate distributed deployments. | Configurable request and usage limits. | Advanced rate-limiting policies, including token and cost-related limits. | Request-volume rate limiting with configurable windows. |
| **Observability** | Integrations including Prometheus, OpenTelemetry, Langfuse and Datadog. | Request logs, traces, latency, usage and cost analytics; OpenTelemetry support. | Logs, metrics, AI dashboards and OpenTelemetry integrations. | Request logs, analytics, latency, token usage, cost and cache information. |
| **Security and access control** | Virtual keys, teams, model access controls and guardrails. | API-key management, access controls, guardrails and data-protection features. | AI Consumers, Consumer Groups, access policies, prompt protection and PII controls. | Gateway authentication, API-key handling, DLP and guardrails. |
| **Deployment model** | Self-hosted, including Docker and Kubernetes, or managed options. | Hosted and self-hosted deployment options. | Konnect-managed control plane with customer-hosted data planes, or self-managed deployment. | Cloudflare-managed service integrated with its edge platform. |
| **Keycloak identity integration** | JWT and OIDC-related options are documented; validate Keycloak issuer, claim mapping and admin SSO requirements. SCIM support is not confirmed. | Confirm SSO, OIDC, user provisioning and SCIM capabilities with the selected plan. | Evaluate Kong identity and OIDC options, consumer mapping and licensing. | Keycloak federation may be possible through Cloudflare Zero Trust; validate the complete identity flow. |
| **Nomad deployment** | Self-hosted proxy can be evaluated as a Nomad workload with PostgreSQL and Redis as supporting services. No dedicated Nomad operator is assumed. | Confirm whether the selected self-hosted offering supports the required Nomad deployment model. | Self-managed components can be evaluated as Nomad workloads; validate topology and dependencies. | Cloudflare-managed gateway; it is not deployed as a Nomad workload. |
| **Prometheus, OpenTelemetry and Loki** | Prometheus metrics and OpenTelemetry integrations are documented; Loki integration can use an OpenTelemetry Collector pipeline. | Validate telemetry export formats and collector integration for the selected plan. | OpenTelemetry policy and AI metrics are documented; validate export to the existing collector and onward to Loki and Prometheus. | Uses Cloudflare-managed analytics and logs; validate export and retention requirements. |
| **Apache APISIX coexistence** | Can be evaluated behind APISIX as an upstream AI gateway. Define ownership of authentication, rate limits, retries and logging. | Can be evaluated behind APISIX if the selected deployment exposes the required API; validate routing and identity propagation. | Can coexist behind APISIX or be assessed as a potential replacement. Avoid overlapping policy ownership. | Can be called directly or routed through APISIX; validate network path and authentication. |
| **Security and guardrails** | Supports configurable guardrail integrations; test PII detection, prompt-injection controls, content safety and failure behaviour. | Validate guardrails, data protection, policy enforcement and audit capabilities against Acumen requirements. | Evaluate prompt protection, PII controls, policy enforcement and licensing requirements. | Evaluate DLP and guardrail coverage, enforcement and data handling across provider paths. |
| **Migration and portability** | Virtual keys, routing configuration, logs, prompts, policies and cache contents may need mapping or transformation. | Assess portability of virtual keys, logs, prompt templates, routing policies and analytics. | AI-specific policies and consumer mappings require migration work even where Kong configuration is reusable. | Plan for exporting logs and rebuilding provider routing and policies elsewhere. |
| **Operational complexity** | Medium to high when self-hosted; infrastructure and supporting services require management. | Depends on whether hosted or self-hosted; self-hosting adds operational responsibility. | Medium to high, particularly for self-managed deployments and advanced configurations. | Generally lower gateway infrastructure burden because Cloudflare operates the service. |

### 5.1 Important Comparison Notes

- **Caching:** Exact-match caching reuses responses for matching requests. Semantic caching attempts to reuse responses for meaningfully similar requests. These approaches have different accuracy and configuration considerations.
- **Budget enforcement:** Cost dashboards and budget alerts should not be treated as equivalent to hard request enforcement. Kong's AI Cost Management budgets provide monitoring and alerts, while its AI Rate Limiting Advanced policy provides enforcement.
- **LiteLLM dependencies:** PostgreSQL is required for team and user budget enforcement. Redis may be needed for shared rate-limit coordination across distributed deployments.
- **Cloudflare caching:** Its documented standard response caching is exact-match caching, not semantic similarity-based caching.
- **Kong enforcement timing:** Token and cost usage may only be known after an upstream request completes. Requests that cross a threshold and concurrent requests can therefore create overshoot.
- **Plan and version differences:** Some advanced features depend on product editions, subscription plans or gateway versions. Confirm availability before making procurement or architecture decisions.

## 6. Configuration Examples

### 6.1 Provider Fallback Chain

LiteLLM can provide automatic provider failover through its routing configuration. In this example, an application sends requests to the `reliable-chat` model group. LiteLLM first attempts the OpenAI deployment and uses the Anthropic deployment as a fallback when the primary group cannot successfully serve the request.

The configuration is stored in `configs/litellm-fallback.yaml`.

**Request flow:**

1. The application sends a request using the `reliable-chat` model name.
2. LiteLLM attempts the OpenAI `gpt-4o-mini` deployment.
3. LiteLLM allows one retry within the primary model group.
4. If the primary group still fails, LiteLLM attempts `reliable-chat-fallback`, which uses Anthropic's Claude model.
5. If the fallback also fails, the request returns an error to the application.

**Important configuration settings:**

- `model_list` defines the provider deployments and their model-group names.
- `fallbacks` maps the primary model group to its alternative.
- `num_retries: 1` allows one retry within the primary model group before fallback.
- `retry_after: 1` establishes a minimum delay for backoff retries.
- `general_settings.master_key` protects access to the LiteLLM proxy.

API credentials are referenced through environment variables rather than stored directly in the configuration file. The proxy must have the corresponding environment variables configured before startup.

**Limitations and considerations:**

- Provider fallback does not guarantee uninterrupted service. Both providers must be operational and accessible.
- The fallback model may produce different responses or have different pricing and capabilities.
- Retry attempts and fallback requests can increase latency and cost.
- The example requires valid provider credentials and model availability.
- The YAML file passed a syntax validation check using PyYAML. Runtime compatibility and provider connectivity require separate testing.

### 6.2 Per-Team Budgets and Rate Limits

The example file `configs/litellm-team-limits.json` contains an illustrative request body for creating a LiteLLM team through the team-management API.

The example defines:

- Team alias: `platform-engineering`
- Allowed model: `reliable-chat`
- Maximum budget: USD 500
- Budget duration: 30 days
- Request limit: 1,200 requests per minute
- Token limit: 200,000 tokens per minute
- Maximum parallel requests: 20

The payload is intended for the LiteLLM Proxy team-creation endpoint, such as `/team/new`, and must be submitted using an authorised proxy master key. It is not a standalone proxy configuration file. The team limits must be supported by the deployed LiteLLM version and configuration.

**Important deployment requirement:** LiteLLM budget enforcement requires a configured database. A deployment without the required database should not be assumed to enforce team budgets correctly. The example has been checked as valid JSON, but it has not been submitted to a live LiteLLM Proxy.

Kong AI Gateway provides another approach through its AI Rate Limiting Advanced policy. It can apply token- and cost-based limits across supported consumer and request dimensions. Teams should distinguish this enforcement policy from Kong AI Cost Management, which provides cost tracking and alerting rather than equivalent request blocking. Because usage is measured after an upstream response, concurrent requests can cause temporary limit overshoot.

### 6.3 Additional Routing or Observability Example

The file `configs/kong-opentelemetry-policy.yaml` illustrates a Kong AI Gateway OpenTelemetry policy configured to export metrics to an OpenTelemetry Collector.

The example enables AI-specific metrics, latency metrics, request metrics, and bandwidth metrics. It sets a push interval of 10 seconds and uses an OTLP HTTP metrics endpoint at `http://otel-collector:4318/v1/metrics`.

The `AI_GATEWAY_ID` environment variable is a placeholder that must resolve to the target AI Gateway ID. The collector hostname and endpoint must also be changed to match the deployment environment and must be reachable from the Kong data plane.

This example uses Kong-specific `kongctl` YAML tags (`!lookup` and `!env`). It is therefore not a generic YAML configuration and has not been validated or deployed with a live Kong environment. The example demonstrates the intended policy structure rather than a production-ready deployment.

**Tooling requirement:** This policy format uses kongctl declarative tags and requires decK or kongctl tooling to apply, not plain kubectl apply. Use the compatible Kong declarative workflow for the specific resource and deployment type.

## 7. Recommendations by Team Size

### 7.1 Small Teams

**Suggested starting point: Cloudflare AI Gateway or LiteLLM.**

Cloudflare AI Gateway is worth considering when a team wants a managed gateway with limited infrastructure administration and already uses, or is comfortable adopting, Cloudflare services. Its managed model reduces the need to operate a separate gateway stack.

LiteLLM is a strong alternative for teams that prefer an open-source, self-hosted solution and want broad provider support. However, the team must be prepared to operate the proxy and supporting database and cache infrastructure where required.

The decision should balance operational simplicity against deployment control and customisation.

### 7.2 Medium-Sized Teams

**Suggested starting point: LiteLLM or Portkey.**

LiteLLM is suitable for teams that need flexible provider routing, custom integrations, self-hosting, and control over infrastructure. Its budget and team controls can support shared usage management when the required database infrastructure is configured.

Portkey is attractive where managed gateway capabilities, centralised observability, routing policies, caching, and governance are priorities. Teams should confirm which features are available in their selected deployment and commercial plan.

A medium-sized organisation should evaluate integration effort, operational ownership, cost visibility, access control, and the ability to scale across multiple applications.

### 7.3 Large Enterprises

**Suggested starting point: Kong AI Gateway or Portkey, subject to enterprise requirements.**

Kong AI Gateway is a strong candidate for organisations already invested in Kong's API management ecosystem or requiring advanced traffic policies, consumer and group controls, and integration with enterprise infrastructure. Its deployment and licensing model should be assessed against operational requirements.

Portkey may be appropriate where AI-specific routing, observability, governance, and managed capabilities align with enterprise needs. Its acquisition by Palo Alto Networks in May 2026 is also relevant when assessing vendor strategy and product direction.

Large organisations should conduct a proof of concept covering security, identity integration, auditability, data residency, high availability, performance, support arrangements, pricing, and policy enforcement under concurrent load. No platform should be selected solely on feature count.

### 7.4 Springer's Capital Acumen: Environment-Specific Assessment

For Springer's Capital Acumen, the gateway decision should account for the existing or proposed Nomad, PostgreSQL, Redis, Keycloak, APISIX, Prometheus and Loki environment. These are evaluation assumptions, not confirmation that every integration is already deployed or configured.

**Initial recommendation: evaluate LiteLLM first in a controlled proof of concept.**

LiteLLM is a reasonable first candidate because its self-hosted proxy can be assessed alongside PostgreSQL and Redis, it documents Prometheus metrics and OpenTelemetry integrations, and it supports configurable routing, fallback, budgets and guardrails. This makes it a practical candidate for testing within a Nomad-based environment without immediately replacing the existing API gateway.

The proof of concept must validate the following before production selection:

1. **Nomad deployment:** Run the proxy as a Nomad workload and validate health checks, service discovery, secrets, rolling updates, scaling and recovery. Test PostgreSQL and Redis connectivity, persistence and failure behaviour.
2. **Keycloak integration:** Validate OIDC or JWT issuer configuration, token validation, claim mapping, role or team mapping and administrative SSO. Do not assume SCIM provisioning is available.
3. **APISIX coexistence:** Test the request path `Application → APISIX → LiteLLM → Model Provider`. Decide which gateway owns authentication, rate limiting, retries, routing and request logging to avoid duplicated or conflicting policies.
4. **Monitoring:** Export gateway metrics and traces through the chosen Prometheus and OpenTelemetry pipeline. Confirm whether logs can reach Loki through an OpenTelemetry Collector, and test dashboards, alerting and retention.
5. **Security:** Test PII detection, prompt-injection controls, content-safety policies, audit logging and failure behaviour. Document whether each control fails open or closed.
6. **Reliability and cost:** Exercise provider failures, fallback behaviour, rate limits, budget enforcement, concurrent requests and realistic token volumes. Measure latency and operational overhead.

**Alternative candidates**

- **Kong AI Gateway:** Evaluate if Acumen wants to consolidate AI traffic controls with broader Kong API management. Compare the migration effort and operational implications of introducing Kong alongside, or instead of, APISIX.
- **Portkey:** Keep on the shortlist if its selected commercial or self-hosted offering meets identity, deployment, telemetry, security and data-governance requirements. Confirm plan-specific features before selection.
- **Cloudflare AI Gateway:** Include as a managed-service benchmark for operational simplicity and external-provider routing. It does not meet a requirement to run the gateway itself as a Nomad workload.

**Decision:** Do not select a production platform based on feature count alone. Complete the integration and workload tests above, compare total operating cost and engineering effort, and then decide whether to retain APISIX with an AI gateway behind it or replace part of the existing gateway layer.

### 7.5 Springer's Capital Acumen: Indicative Cost Model

This model estimates the gateway-related cost of processing 100,000 AI requests per month across two model providers. It assumes that Acumen can reuse its existing or proposed Nomad, PostgreSQL, Redis, Keycloak, APISIX, Prometheus and Loki environment. These are evaluation assumptions, not verified infrastructure capacity or zero-cost resources.

#### Scenario assumptions

- Monthly gateway requests: 100,000.
- Model providers: 2.
- Illustrative traffic distribution: 50,000 requests per provider. Actual traffic may be uneven.
- Existing infrastructure: Nomad, PostgreSQL, Redis, Keycloak, APISIX, Prometheus and Loki.
- Average input tokens, average output tokens, model selection and provider prices: not yet established.
- Currency: USD, before taxes, foreign-exchange costs and any applicable payment fees.

#### Published gateway pricing

| Platform | Published pricing relevant to this scenario | Acumen cost consideration |
|---|---|---|
| LiteLLM Open Source | $0 licence fee for self-hosting. Enterprise pricing is quote-based. | Reuse of Nomad, PostgreSQL and Redis may reduce incremental infrastructure requirements, but compute, storage, backups, monitoring, upgrades and engineering time must still be costed. |
| Portkey Production | $49/month, including 100,000 recorded logs per month. The pricing page lists $9/month for each additional 100,000 requests, up to 3 million requests. Enterprise pricing is custom. | Confirm whether the selected deployment, log retention, security, SSO and data-residency requirements require an Enterprise plan or a different commercial arrangement. |
| Kong Konnect AI Management Plus | Published Plus pricing starts at $25/month plus usage and includes 1 million AI Gateway requests per month. Additional volume is listed at $200/month per additional million requests. Hybrid AI Gateway control planes cost $200/month each. AI models proxied through paid AI plugins are listed at $100/month per model. Fully self-hosted AI Gateway pricing is custom. | The 100,000-request scenario is below the advertised request allowance. A hybrid deployment starts with a $200/month control-plane charge before additional applicable costs. Acumen must also account for any paid plugins, model-proxy charges, support and APISIX coexistence requirements. |
| Cloudflare AI Gateway | Core gateway access and Unified Billing are distinct pricing considerations. Unified Billing adds a 5% fee to credits purchased through that billing option; provider inference is charged at the applicable provider rates. Other services, such as log export or guardrail inference, may have separate charges. | Include the 5% fee only if Acumen elects Unified Billing, and calculate it against credits purchased rather than gateway request volume. Confirm current logging, retention, export and guardrail charges for the intended configuration. |

Published prices are indicative and can change. They are not equivalent deployment offers: managed, hybrid and self-hosted options have different commercial and operational terms. Confirm the selected plan, metering basis, feature entitlements, retention, support and deployment model with each vendor before procurement.

#### Model inference cost

Gateway fees must be separated from model-provider inference charges. Estimate inference cost using actual token usage and the selected models:

Monthly inference cost:

Sum across providers of:

- (Monthly requests to provider × average input tokens per request ÷ 1,000,000 × input price per million tokens)
- plus (Monthly requests to provider × average output tokens per request ÷ 1,000,000 × output price per million tokens).

For an illustrative 50/50 request split, each provider receives 50,000 requests per month. The input and output token averages and the model prices must be obtained from Acumen workload measurements and current provider pricing. Do not treat the two providers as having identical token prices or response lengths unless measured evidence supports that assumption.

For Cloudflare Unified Billing, the additional billing fee is:

5% × value of credits purchased through Unified Billing.

This fee is separate from the underlying inference cost and should only be included when Acumen chooses that billing method.

#### Total cost of ownership

A fair comparison should include more than the gateway subscription or licence:

1. **Gateway charges:** Subscription, request-volume charges, enterprise licence, paid plugins and support.
2. **Inference charges:** Input and output tokens billed by each model provider, including any provider-specific discounts or commitments.
3. **Infrastructure:** Incremental Nomad CPU and memory, PostgreSQL storage and backups, Redis capacity, network traffic, log retention and monitoring. Existing infrastructure should not be treated as free if it requires additional capacity.
4. **Engineering effort:** Initial deployment, Keycloak integration, APISIX routing, telemetry integration, security testing, upgrades and ongoing incident response. Estimate this in engineering days and apply Acumen's internal daily cost rate.
5. **Migration and exit:** Configuration translation, virtual-key recreation, prompt and guardrail migration, historical log export and cache rebuilding.

A practical monthly comparison is:

Gateway and platform charges + model inference + incremental infrastructure + monthly operational engineering cost.

One-time implementation and migration effort should be reported separately, then amortised over an explicitly chosen evaluation period if a fully loaded monthly figure is required.

#### Preliminary cost interpretation

- **LiteLLM:** Potentially attractive where self-hosting and reuse of existing infrastructure are priorities. The absence of a licence fee does not eliminate infrastructure or engineering costs.
- **Portkey:** Provides a clear published Production entry price, but Acumen should verify the required enterprise security, identity, deployment and data-governance features before treating $49/month as a viable production estimate.
- **Kong:** The published Konnect Plus request allowance is above this scenario's volume. However, the appropriate deployment model, paid plugins and the cost of coexistence with APISIX need confirmation.
- **Cloudflare:** Offers a managed option that avoids running the gateway as a Nomad workload. Include the 5% Unified Billing fee only if that billing option is selected, along with any separately priced observability exports or guardrail inference.

**Recommendation:** Do not declare a lowest-cost platform until Acumen measures average input and output tokens, provider traffic distribution, model prices, required plan features and incremental infrastructure use. Run the same representative workload through each shortlisted platform and compare monthly gateway charges, inference spend, operational effort and migration exposure.

**Pricing sources (accessed 5 December 2026):**

1. LiteLLM pricing: https://www.litellm.ai/pricing
2. LiteLLM Enterprise: https://docs.litellm.ai/docs/enterprise
3. Portkey pricing: https://portkey.ai/pricing
4. Kong Konnect pricing: https://konghq.com/pricing
5. Cloudflare AI Gateway Unified Billing: https://developers.cloudflare.com/ai-gateway/features/unified-billing/
6. Cloudflare AI Gateway pricing: https://developers.cloudflare.com/ai-gateway/reference/pricing/

## 8. Limitations and Trade-offs

This comparison is based on documented platform capabilities and configuration examples. Features, names, deployment options, pricing, and plan availability can change between product versions. Some capabilities may require specific editions, plugins, managed services, or supporting infrastructure.

The configuration examples are illustrative rather than production deployments. The LiteLLM JSON payload was validated for JSON syntax, but it was not submitted to a live proxy. The Kong OpenTelemetry policy has not been validated with `kongctl` or deployed against a live gateway and collector. The LiteLLM fallback example was syntax-checked, but syntax validation does not establish provider connectivity or successful runtime failover.

The platforms also differ in important ways:

- Self-hosted deployments provide control but require infrastructure operations, upgrades, security maintenance, and monitoring.
- Managed services reduce operational overhead but create vendor, service availability, and pricing dependencies.
- Budget monitoring and hard budget enforcement are not interchangeable.
- Exact-match caching and semantic caching have different correctness and privacy implications.
- Provider fallback does not guarantee equivalent model behaviour, response quality, or pricing.
- Usage-based limits may be affected by concurrent requests and the timing of usage measurement.
- Product documentation describes supported capabilities, but actual behaviour should be verified against the deployed version and plan.

### 8.1 Migration Cost and Vendor Lock-in

Moving between AI gateway platforms involves more than changing an API endpoint. Although many gateways expose OpenAI-compatible APIs, gateway-specific configurations and operational data are not automatically portable.

The main migration considerations include:

- **Virtual keys and credentials:** Recreate virtual keys, service accounts, provider credentials, access policies and associated permissions. Secrets should be transferred through an approved secrets-management process rather than copied into configuration files.
- **Routing and fallback policies:** Map model aliases, provider priorities, retry rules, fallback chains, load-balancing settings and model-specific parameters to the destination platform.
- **Logs and analytics:** Export and retain logs, usage records, audit trails and cost reports where supported. Confirm export formats, retention periods and whether historical analytics can be imported into the replacement platform.
- **Prompt templates and guardrails:** Rebuild or translate prompt templates, PII detection rules, prompt-injection controls, content-safety policies and other platform-specific policies. Test behaviour because equivalent feature names do not guarantee equivalent enforcement.
- **Caching:** Treat cache contents and cache keys as implementation-specific unless compatibility is demonstrated. Plan for cache invalidation or gradual cache warming after migration.
- **Operational integration:** Recreate dashboards, alerts, telemetry pipelines, health checks, deployment configuration, access controls and incident-response procedures.

A migration assessment should identify which assets can be exported, which require transformation and which must be recreated. Acumen should maintain gateway configuration in version control, document provider-independent interfaces, retain required audit data independently where practical, and test an exit procedure before committing to a platform.

### 8.2 When an AI Gateway Is Not Necessary

An AI gateway may be unnecessary for a small application that uses one model provider, has straightforward authentication, and does not need centralized routing, provider fallback, shared budgets, governance or cross-application observability.

In that situation, calling the provider directly through its SDK can reduce infrastructure, configuration and operational complexity. Introducing a gateway adds another network hop, service dependency and potential failure domain that must be monitored and maintained.

A gateway becomes more valuable when multiple applications or providers need shared policy enforcement, centralized usage controls, consistent observability, provider flexibility or governance. The decision should be based on those requirements rather than adopting a gateway by default.

A production evaluation should include realistic workloads, failure scenarios, security testing, load testing, and a review of the vendor's current documentation and commercial terms.

## 9. Conclusion

AI gateways provide a common layer for managing model-provider access, routing, reliability, caching, usage controls, security, and observability. LiteLLM, Portkey, Kong AI Gateway, and Cloudflare AI Gateway all address these needs, but their deployment models and strengths differ.

LiteLLM stands out for open-source flexibility and self-hosted provider integration. Portkey combines gateway capabilities with AI-focused observability and governance. Kong is compelling for organisations seeking advanced API management and enterprise traffic controls. Cloudflare offers a managed gateway integrated with its wider network and developer platform.

The most appropriate choice depends on the organisation's technical environment, team size, operational capacity, governance requirements, and cost model. A proof of concept using representative workloads is recommended before making a production decision.

## 10. References

The following official documentation and announcements support the platform analysis and configuration examples. Documentation should be rechecked against the exact product version and plan used during implementation.

1. LiteLLM Documentation — Proxy reliability and fallbacks: https://docs.litellm.ai/docs/proxy/reliability
2. LiteLLM Documentation — Proxy users, teams, budgets, and limits: https://docs.litellm.ai/docs/proxy/users
3. LiteLLM Documentation — Proxy configuration: https://docs.litellm.ai/docs/proxy/configuration/api
4. Portkey Gateway — Official source repository and feature documentation: https://github.com/Portkey-AI/gateway
5. Portkey Documentation: https://docs.portkey.ai/docs/
6. Palo Alto Networks — Completion of Portkey acquisition, 29 May 2026: https://paloaltonetworks.gcs-web.com/news-releases/news-release-details/palo-alto-networks-completes-acquisition-portkey-secure-ai
7. Kong AI Gateway — OpenTelemetry policy: https://developer.konghq.com/ai-gateway/policies/opentelemetry/
8. Kong AI Gateway — AI Rate Limiting Advanced policy: https://developer.konghq.com/ai-gateway/policies/ai-rate-limiting-advanced/
9. Kong AI Gateway — AI metrics: https://developer.konghq.com/ai-gateway/ai-otel-metrics/
10. Cloudflare AI Gateway — Routing: https://developers.cloudflare.com/ai-gateway/features/routing/
11. Cloudflare AI Gateway — Caching: https://developers.cloudflare.com/ai-gateway/features/caching/
12. Cloudflare AI Gateway — Spend limits: https://developers.cloudflare.com/ai-gateway/features/spend-limits/
13. Cloudflare AI Gateway — Gateway configuration and retries: https://developers.cloudflare.com/ai-gateway/configuration/manage-gateway/
