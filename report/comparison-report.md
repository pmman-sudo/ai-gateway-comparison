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

### 4.4 Cloudflare AI Gateway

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

### 6.2 Per-Team Budgets and Rate Limits

### 6.3 Additional Routing or Observability Example

## 7. Recommendations by Team Size

### 7.1 Small Teams

### 7.2 Medium-Sized Teams

### 7.3 Large Enterprises

## 8. Limitations and Trade-offs

## 9. Conclusion

## 10. References
