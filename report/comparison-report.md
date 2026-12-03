# AI Gateway Comparison Report

**Project:** AI Gateway Comparison  
**Platforms:** LiteLLM, Portkey, Kong AI Gateway, Cloudflare AI Gateway  
**Status:** Research in progress  
**Date:** December 2026

---

## 1. Executive Summary

To be completed.

## 2. Introduction

### 2.1 What Is an AI Gateway?

### 2.2 Why Organisations Use AI Gateways

### 2.3 AI Gateway Architecture

## 3. Evaluation Criteria

### 3.1 Request Routing and Provider Fallback

### 3.2 Response Caching

### 3.3 Budget Management and Rate Limiting

### 3.4 Observability and Monitoring

### 3.5 Self-Hosting and Deployment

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

Its product materials advertise integrations with more than 1,600 models and 50+ providers, including hosted and self-hosted deployments.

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
| **Budget enforcement** | Global, team and user budgets; team/user enforcement requires PostgreSQL. | Virtual-key and usage policies provide cost controls; verify the specific enforcement capability and plan. | AI Rate Limiting Advanced can enforce token- and cost-based limits. AI Cost Management budgets are for tracking and alerts, not request blocking. | Spend limits can block subsequent requests when supported budget thresholds are reached. |
| **Cost tracking and alerts** | Usage and cost tracking with configurable budget controls. | Usage and cost analytics, with policy-based controls. | Cost dashboards and AI Cost Management budgets for monitoring and alerts. | Cost analytics and configurable spend limits. |
| **Rate limiting** | RPM, TPM and concurrency controls; Redis can coordinate distributed deployments. | Configurable request and usage limits. | Advanced rate-limiting policies, including token and cost-related limits. | Request-volume rate limiting with configurable windows. |
| **Observability** | Integrations including Prometheus, OpenTelemetry, Langfuse and Datadog. | Request logs, traces, latency, usage and cost analytics; OpenTelemetry support. | Logs, metrics, AI dashboards and OpenTelemetry integrations. | Request logs, analytics, latency, token usage, cost and cache information. |
| **Security and access control** | Virtual keys, teams, model access controls and guardrails. | API-key management, access controls, guardrails and data-protection features. | AI Consumers, Consumer Groups, access policies, prompt protection and PII controls. | Gateway authentication, API-key handling, DLP and guardrails. |
| **Deployment model** | Self-hosted, including Docker and Kubernetes, or managed options. | Hosted and self-hosted deployment options. | Konnect-managed control plane with customer-hosted data planes, or self-managed deployment. | Cloudflare-managed service integrated with its edge platform. |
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

### 6.3 Additional Routing or Observability Example

## 7. Recommendations by Team Size

### 7.1 Small Teams

### 7.2 Medium-Sized Teams

### 7.3 Large Enterprises

## 8. Limitations and Trade-offs

## 9. Conclusion

## 10. References
