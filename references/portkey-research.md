

# Portkey AI Gateway Research



## 1. Overview



Portkey is an AI Gateway that provides a unified interface between applications and multiple large language model (LLM) providers. It centralizes model access, routing, reliability controls, caching, observability, and governance.



The gateway has an open-source implementation, alongside hosted and enterprise offerings.



### Ownership and product direction



Palo Alto Networks completed its acquisition of Portkey on May 29, 2026. Portkey technology is being integrated into the Prisma AIRS platform, including its AI Gateway offering.



For this comparison, Portkey remains the subject because it is one of the four gateways specified in the project. The acquisition is an important consideration when assessing its current enterprise direction.



## 2. Core Features



### 2.1 Model and Provider Integration



- Provides a unified gateway interface for multiple LLM providers.

- Supports hosted and self-hosted model deployments.

- Abstracts differences between provider APIs.

- Current product materials advertise support for more than 1,600 models and 50+ providers.



### 2.2 Routing and Reliability



Portkey provides several mechanisms for improving request reliability:



- **Fallbacks:** Redirect requests to alternative models or providers when configured failures occur.

- **Automatic retries:** Retry failed requests, with configurable retry behaviour and exponential backoff.

- **Load balancing:** Distribute requests across model deployments or provider credentials.

- **Conditional routing:** Select a model or provider based on configured request conditions.

- **Request timeouts:** Terminate requests that exceed configured time limits.

- **Canary testing:** Introduce new models or configurations to a limited portion of traffic before wider adoption.



These features reduce the need to implement provider-specific failure-handling logic in every application.



### 2.3 Caching



Portkey supports two relevant caching approaches:



- **Simple caching:** Reuses responses for matching requests.

- **Semantic caching:** Uses semantic similarity to identify requests with similar meanings, potentially reusing responses even when the wording differs.



Semantic caching requires careful configuration. An overly permissive similarity threshold can cause an inappropriate response to be reused.



Cache isolation is also important. Cached responses should be partitioned using suitable user, organisation, or session metadata where data separation is required.



Cache availability and configuration options can vary by deployment and product edition.



### 2.4 Budgets and Rate Limits



Portkey provides usage and cost-management capabilities, including:



- Virtual-key budget limits.

- Usage tracking and cost attribution.

- Request-, token-, and cost-level usage policies described in Gateway 2.0 materials.

- Rate-limit handling through retries, load balancing, and alternative-provider fallbacks.

- Usage visibility through logs and analytics.



**Important distinction:** A usage dashboard or alert is not equivalent to a hard request-blocking budget. The enforcement mechanism and availability must be checked for the selected gateway version and plan.



### 2.5 Observability



Portkey provides observability features such as:



- Request and response logs.

- Request traces.

- Token usage and cost tracking.

- Latency and error monitoring.

- Custom metadata and filtering.

- Feedback collection.

- Analytics dashboards.

- OpenTelemetry-compatible tracing capabilities described in current product materials.



These capabilities help teams investigate failed requests, understand model usage, and attribute costs to applications or teams.



### 2.6 Security and Access Control



Security-related capabilities include:



- Centralised API-key and credential management.

- Role-based access control (RBAC).

- Guardrails for input and output validation.

- Personally identifiable information (PII) redaction.

- Access policies and enterprise governance controls.

- Additional enterprise security and compliance features.



Advanced access-management and security capabilities may depend on the hosted or enterprise offering.



### 2.7 Deployment Options



Portkey provides:



- An open-source gateway that can be self-hosted.

- Hosted gateway options.

- Enterprise deployment and custom infrastructure options.



Self-hosting provides more control over infrastructure and deployment, but transfers responsibility for availability, scaling, updates, monitoring, and security operations to the organisation.



## 3. Strengths



1. Broad multi-provider and model integration.

2. Built-in fallbacks, retries, load balancing, and conditional routing.

3. Simple and semantic caching options.

4. Cost and usage visibility.

5. Centralised access management and guardrails.

6. Open-source self-hosting option.

7. Integration with the wider Prisma AIRS enterprise security direction following the acquisition.



## 4. Limitations and Trade-offs



1. Advanced capabilities may require paid or enterprise plans.

2. Self-hosting introduces infrastructure and maintenance responsibilities.

3. Semantic caching requires threshold testing and proper cache isolation.

4. Budget visibility must be distinguished from hard budget enforcement.

5. Hosted-plan log retention and recording limits may affect monitoring and audit requirements.

6. The acquisition and integration into Prisma AIRS may affect future product branding, packaging, licensing, and procurement decisions.



## 5. Preliminary Suitability Assessment



- **Small teams:** The hosted free tier can support prototyping and evaluation. The free plan has documented log limits and is explicitly not intended for production workloads.

- **Medium teams:** Portkey may suit teams needing multi-provider routing, observability, caching, and centralised management without building those capabilities independently.

- **Large enterprises:** The enterprise offering and Prisma AIRS direction may be attractive where governance, security, private deployments, and broader enterprise controls are priorities.



These are preliminary assessments, not final recommendations. They should be compared against LiteLLM, Kong AI Gateway, and Cloudflare AI Gateway.



## 6. Sources
The following sources were consulted on 2026-12-05. Features, pricing and licensing should be rechecked against the current documentation and selected deployment plan.



1. Portkey Gateway GitHub repository: https://github.com/Portkey-AI/gateway

2. Portkey AI Gateway features: https://portkey.ai/features/ai-gateway

3. Portkey pricing: https://portkey.ai/pricing

4. Portkey Gateway 2.0 announcement: https://portkey.ai/blog/gateway-2-0/

5. Portkey caching guidance: https://portkey.ai/blog/implementing-frugalgpt-smarter-llm-usage-for-lower-costs/

6. Portkey semantic caching thresholds: https://portkey.ai/blog/semantic-caching-thresholds/

7. Palo Alto Networks acquisition announcement: https://www.paloaltonetworks.com/company/press/2026/palo-alto-networks-completes-acquisition-of-portkey-to-secure-ai-agents

8. Prisma AIRS AI Gateway overview: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/ai-gateway-overview




