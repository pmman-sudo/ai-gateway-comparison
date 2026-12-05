

# Kong AI Gateway Research



## 1. Overview



Kong AI Gateway extends Kong's API gateway capabilities to AI and LLM workloads. It provides a centralised layer for connecting applications to AI model providers, routing requests, applying governance policies, managing usage, and monitoring AI traffic.



Kong's current AI Gateway 2.x architecture uses entities such as AI Model Providers, AI Models, AI Consumers, and AI Consumer Groups. This replaces the earlier plugin-centric configuration model.



## 2. Core Features



### 2.1 Model and Provider Integration



Kong supports integration with multiple AI providers, including:



- OpenAI

- Azure OpenAI

- Amazon Bedrock

- Anthropic

- Google Gemini and Vertex AI

- Cohere

- Mistral

- Hugging Face

- DeepSeek

- Ollama

- vLLM and other self-hosted models



The gateway provides a standardised interface for proxying requests to supported providers and managing provider credentials.



### 2.2 Routing and Reliability



Kong supports several model-routing and load-balancing strategies:



- **Round-robin:** Distributes requests across targets using configured weights.

- **Consistent hashing:** Routes requests with matching header values to the same target.

- **Least connections:** Selects targets with fewer active connections.

- **Lowest latency:** Routes towards models with the lowest observed response latency.

- **Lowest usage:** Selects targets based on token consumption or cost.

- **Semantic routing:** Selects models based on similarity between prompts and model descriptions.

- **Priority routing:** Uses preferred target groups first and falls back to lower-priority groups when necessary.



Reliability capabilities include:



- Configurable retries.

- Connection, read, and write timeouts.

- Cross-provider fallback.

- Configurable failover criteria.

- Circuit-breaker behaviour for unhealthy targets.



Fallback criteria can include errors and timeouts, with additional HTTP error codes such as 429 and 502 configurable.



### 2.3 Caching



Kong documents exact and semantic caching capabilities.



- **Exact caching:** Reuses stored responses for matching requests.

- **Semantic caching:** Uses embeddings and vector similarity to identify requests with similar meanings.



The AI Semantic Cache policy supports Redis-based vector search and PostgreSQL with pgvector.



Semantic caching can reduce repeated model calls, latency, and provider costs. However, it requires additional storage and embedding infrastructure.



Cache isolation is an important security consideration. Kong's documentation warns that a globally configured semantic cache can return a matching cached response across different users. Where separation is required, configure the cache at the appropriate AI Consumer or AI Consumer Group scope.



Some older plugin-based semantic caching functionality requires an AI Gateway Enterprise license. Verify the applicable version and edition.



### 2.4 Budgets and Rate Limiting



Kong provides two distinct cost-management mechanisms.



**A. AI Rate Limiting Advanced**



This policy can enforce limits based on:



- Total tokens.

- Prompt tokens.

- Completion tokens.

- Calculated request cost.



Policies can be scoped to AI Consumers, AI Consumer Groups, IP addresses, headers, paths, models, and providers.



The policy supports local, cluster, and Redis strategies.



When a configured limit is reached, subsequent requests can be rejected with HTTP 429.



An important limitation is that actual model usage and cost are generally known only after the upstream response. Therefore, the request that crosses a limit can complete, and concurrent requests may exceed the configured threshold before enforcement takes effect.



**B. AI Cost Management budgets**



AI Cost Management provides:



- Organisation-wide spend tracking.

- Team and user cost attribution.

- Pooled and individual budgets.

- Configurable spending windows.

- Budget thresholds and notifications.

- Cost dashboards and usage exports.



Important distinction: AI Cost Management budgets are observational. They track spending and send alerts, but do not block requests after the budget is exceeded.



For actual request enforcement, use the applicable AI Rate Limiting Advanced policy rather than relying on a spend dashboard or budget alert.



AI Cost Management is a Konnect capability and its current budget documentation specifies a minimum AI Gateway version of 2.3. It is not available for on-premises deployment.



### 2.5 Observability



Kong provides AI-specific observability features, including:



- Request and response logs.

- Model and provider information.

- Input and output token usage.

- Request latency and errors.

- Cache hit and miss information.

- Request cost tracking.

- AI traffic dashboards.

- Custom analytics and filtering.



Kong also supports OpenTelemetry for metrics, distributed traces, and logs. These can be exported to compatible external observability platforms.



The Konnect observability interface provides dashboards, an explorer, and searchable logs. Availability and retention depend on the deployment and service offering.



### 2.6 Security and Access Control



Kong's AI governance features include:



- AI Consumer authentication and access management.

- Model access restrictions.

- Consumer Group-based policies.

- Prompt validation and prompt guards.

- Personally identifiable information (PII) detection and sanitisation.

- Content safety and filtering.

- Audit logging.

- Usage and cost attribution.



AI Consumer Groups allow organisations to apply shared policies to teams or categories of users instead of configuring every consumer individually.



Some advanced governance and security policies depend on licensing and deployment configuration.



### 2.7 Deployment Options



Kong documents several deployment approaches:



- Konnect-managed control plane with data planes running in customer environments.

- Self-managed deployment using Kong Gateway.

- Docker-based on-premises installation.

- Kubernetes deployment using Kong Operator.

- Dedicated Cloud Gateway options.



The control-plane and data-plane architecture provides flexibility, but introduces operational and configuration complexity compared with a fully managed gateway.



Some Konnect services, including the documented AI Cost Management budgets, are not available in on-premises deployments.



### 2.8 Declarative Configuration Tooling

The example in configs/kong-opentelemetry-policy.yaml uses Kong declarative YAML extensions, including !lookup and !env. These tags are not standard YAML features understood by Kubernetes tooling.

This policy format uses kongctl declarative tags and requires decK or kongctl tooling to apply, not plain kubectl apply. Use the compatible Kong declarative workflow for the specific resource and deployment type. Do not treat this file as a Kubernetes manifest.

## 3. Strengths



1. Extensive routing and load-balancing strategies.

2. Cross-provider fallback and configurable reliability controls.

3. AI-specific token and cost-based rate limiting.

4. Consumer Groups for centralised team-level policies.

5. Semantic caching and vector database integration.

6. Detailed AI observability and OpenTelemetry support.

7. Strong API gateway and enterprise governance foundations.

8. Multiple deployment models, including self-managed infrastructure.



## 4. Limitations and Trade-offs



1. The newer AI Gateway 2.x entity model differs from the older plugin-based architecture, requiring careful version-aware configuration.

2. Some advanced capabilities require enterprise licensing.

3. Semantic caching introduces vector database and embedding infrastructure requirements.

4. Poorly scoped semantic caching can create cross-user data exposure risks.

5. AI Cost Management budgets provide alerts rather than hard request blocking.

6. Token- and cost-based enforcement can allow threshold overshoot because usage is measured after the model responds.

7. Self-managed deployments require infrastructure operations, monitoring, scaling, and maintenance.

8. Some cost-management features are limited to Konnect rather than on-premises installations.



## 5. Preliminary Suitability Assessment



- **Small teams:** Kong may be more operationally involved than a lightweight hosted gateway. It is attractive when the team already uses Kong or needs its API gateway foundation.

- **Medium teams:** Kong is a strong option for teams that need multi-provider routing, centralised authentication, rate limiting, observability, and structured governance.

- **Large enterprises:** Kong is particularly relevant for organisations requiring enterprise API management, team-level policy controls, multiple deployment models, and centralised AI governance.



These are preliminary assessments. Final recommendations should consider licensing, deployment requirements, operational skills, and the differences between Konnect and self-managed offerings.



## 6. Sources
The following sources were consulted on 2026-12-05. Features, pricing and licensing should be rechecked against the current documentation and selected deployment plan.



1. Kong AI Gateway documentation: https://developer.konghq.com/ai-gateway/

2. AI Gateway architecture: https://developer.konghq.com/ai-gateway/architecture/

3. Load balancing: https://developer.konghq.com/ai-gateway/load-balancing/

4. AI Models: https://developer.konghq.com/ai-gateway/entities/ai-model/

5. AI Consumer Groups: https://developer.konghq.com/ai-gateway/entities/ai-consumer-group/

6. AI Rate Limiting Advanced: https://developer.konghq.com/ai-gateway/policies/ai-rate-limiting-advanced/

7. AI Cost Management: https://developer.konghq.com/ai-cost-management/

8. Budgets in AI Cost Management: https://developer.konghq.com/ai-cost-management/budgets/

9. Model cost management: https://developer.konghq.com/ai-gateway/model-cost-management/

10. AI Semantic Cache: https://developer.konghq.com/ai-gateway/policies/ai-semantic-cache/

11. AI Management observability: https://developer.konghq.com/ai-management/observability/

12. AI Data Governance: https://developer.konghq.com/ai-gateway/ai-data-gov/

13. AI Gateway deployment documentation: https://developer.konghq.com/index/ai-gateway/




