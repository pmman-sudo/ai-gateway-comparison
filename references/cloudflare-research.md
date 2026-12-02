

\# Cloudflare AI Gateway Research



\## 1. Overview



Cloudflare AI Gateway is a managed gateway service that provides a unified control layer between AI applications and model providers. It enables applications to route requests through Cloudflare while gaining access to caching, rate limiting, spend limits, retries, logging, analytics, and security controls.



It supports Cloudflare Workers AI and multiple third-party AI providers, including OpenAI, Anthropic, and Google. Applications can authenticate using provider API keys supplied in request headers, securely stored keys through Bring Your Own Keys (BYOK), or Cloudflare Unified Billing for supported providers.



Unlike self-hosted gateway solutions, Cloudflare operates the gateway infrastructure as part of its managed platform.



\## 2. Core Features



\### 2.1 Provider Integration



\- Provides a common gateway endpoint for Cloudflare Workers AI and supported third-party AI providers.

\- Supports REST API integration and OpenAI SDK-compatible endpoints.

\- Supports BYOK, allowing provider API keys to be stored securely through Cloudflare.

\- Offers Unified Billing for supported providers and Workers AI through prepaid credits.

\- Supports custom provider credentials through request headers.

\- Provides model access through a single gateway integration.



\### 2.2 Routing and Reliability



Cloudflare provides several routing capabilities:



\- \*\*Model aliases:\*\* Allow applications to use a stable model name while the gateway controls the underlying model selection.

\- \*\*Default-order routing:\*\* Attempts models in a configured order and falls back to another model when one fails.

\- \*\*Smart routing / Auto Router:\*\* Selects models based on routing preferences and cost considerations.

\- \*\*Dynamic routing:\*\* Supports conditional branches, percentage-based traffic splits, and fallback paths.

\- \*\*Request retries:\*\* Supports automatic retries when upstream providers fail.

\- \*\*Configurable backoff:\*\* Supports constant, linear, and exponential retry strategies.



Gateway-level retries support up to five attempts. Retry delay and backoff can be configured, and per-request headers can override retry settings.



Dynamic routes can also define per-model timeouts and retries. However, the documented dynamic-route request format currently accepts OpenAI chat-completions-shaped requests.



\### 2.3 Caching



Cloudflare AI Gateway supports response caching to reduce repeated provider calls, latency, and inference costs.



Key capabilities include:



\- Exact-match caching of identical requests.

\- Configurable cache expiration through Time To Live (TTL).

\- Custom cache keys using request headers.

\- Per-request cache controls to bypass caching or override cache settings.

\- Cache status information through response headers.



Important limitations:



\- The current caching documentation describes exact-request caching rather than semantic similarity caching.

\- Changes to the request body, model, endpoint, or other cache-key inputs can produce a different cache entry.

\- Caching is disabled by default.

\- Simultaneous identical requests may both reach the provider if the first response has not yet populated the cache.



\### 2.4 Budgets and Rate Limiting



Cloudflare provides two distinct usage-control mechanisms:



\*\*Spend limits\*\*



\- Set cost-based budgets for AI Gateway requests.

\- Support rolling or fixed time windows.

\- Can be scoped by model, provider, or custom metadata.

\- Support per-team, per-user, and per-application budget designs using metadata dimensions.

\- Block further requests with HTTP 429 when the applicable budget is reached.



Spend limits apply to Unified Billing and BYOK requests for models with known pricing. Cost tracking is an estimate based on token usage and model pricing, so it may differ from the provider's final invoice.



\*\*Rate limiting\*\*



\- Controls request volume over a configured time window.

\- Supports fixed-window and sliding-window techniques.

\- Helps prevent excessive request traffic and quota exhaustion.

\- Can be configured at gateway or request-routing level.



\### 2.5 Observability



Cloudflare AI Gateway provides built-in logging and analytics.



Available information includes:



\- Request and response information.

\- Model and provider details.

\- Request timestamps and status.

\- Token usage and estimated cost.

\- Request duration and latency.

\- Cache status and other request metadata.

\- DLP and guardrail evaluation information where enabled.



Logs can be inspected through the Cloudflare dashboard and retrieved through supported APIs.



Logging can also be configured to avoid storing request and response payloads while retaining selected metadata, which is useful when handling sensitive prompts.



Log retention and storage limits depend on the customer's gateway creation date and applicable Workers Logs or legacy logging arrangements.



\### 2.6 Security and Access Control



Cloudflare provides several security capabilities:



\- Gateway authentication to control access to gateway endpoints.

\- BYOK for securely storing provider API credentials.

\- Data Loss Prevention (DLP) to detect sensitive information in prompts and responses.

\- DLP policies that can flag or block matching requests and responses.

\- Guardrails to evaluate and block unsafe prompts or model responses.

\- Logging and metadata controls to support monitoring and auditing.



DLP can inspect requests, responses, or both, depending on policy configuration.



\### 2.7 Deployment and Pricing



\- Cloudflare operates AI Gateway as a managed service.

\- It is available across Cloudflare plans.

\- Core features such as analytics, caching, and rate limiting are currently offered without a separate AI Gateway charge.

\- Provider inference costs and applicable Cloudflare services remain separate considerations.

\- Unified Billing uses prepaid credits for supported providers.

\- BYOK allows customers to retain their provider relationships and credentials.



This managed model reduces the need to operate gateway infrastructure, although customers remain dependent on Cloudflare's platform, service limits, and feature availability.



\## 3. Strengths



\- Managed gateway infrastructure with minimal operational overhead.

\- Straightforward integration with supported AI providers.

\- Built-in analytics, logging, caching, and rate limiting.

\- Dynamic routing and fallback capabilities.

\- Cost-based spend limits that can block requests after budgets are reached.

\- BYOK and DLP capabilities for security and data governance.

\- Integration with Cloudflare's global network.

\- Core gateway features available across Cloudflare plans.



\## 4. Limitations and Trade-offs



\- Current response caching uses exact request matching rather than semantic similarity.

\- Applications requiring semantic caching need a separate solution.

\- The managed service creates a dependency on Cloudflare's platform and availability.

\- Unified Billing has account and gateway usage limits that should be reviewed before production use.

\- Spend tracking is based on estimated model pricing and token usage, not necessarily the provider's final invoice.

\- Dynamic routes currently require OpenAI chat-completions-shaped requests.

\- Log storage and retention depend on the applicable logging system and account configuration.

\- Customers have less control over gateway infrastructure than with a self-hosted solution.



\## 5. Preliminary Suitability Assessment



\*\*Small teams and startups\*\*



Cloudflare AI Gateway is attractive for small teams that want a managed gateway without operating additional infrastructure. Its core analytics, caching, and rate-limiting capabilities provide a relatively accessible starting point.



\*\*Medium-sized teams\*\*



Medium-sized teams can benefit from model aliases, dynamic routing, spend limits, BYOK, and custom metadata for application or team-level usage tracking.



\*\*Large enterprises\*\*



Larger organizations can use Cloudflare's routing, DLP, guardrails, and observability capabilities. However, they should evaluate service limits, logging retention, governance requirements, and dependence on the Cloudflare platform before adopting it as a central AI gateway.



\## 6. Sources



1\. Cloudflare AI Gateway Overview: https://developers.cloudflare.com/ai-gateway/

2\. Getting Started: https://developers.cloudflare.com/ai-gateway/get-started/

3\. Manage Gateways: https://developers.cloudflare.com/ai-gateway/configuration/manage-gateway/

4\. Routing: https://developers.cloudflare.com/ai-gateway/features/routing/

5\. Model Aliases: https://developers.cloudflare.com/ai-gateway/features/routing/model-aliases/

6\. Dynamic Routing: https://developers.cloudflare.com/ai-gateway/features/routing/dynamic-routing/

7\. Caching: https://developers.cloudflare.com/ai-gateway/features/caching/

8\. Spend Limits: https://developers.cloudflare.com/ai-gateway/features/spend-limits/

9\. Rate Limiting and Features: https://developers.cloudflare.com/ai-gateway/features/

10\. Logging: https://developers.cloudflare.com/ai-gateway/observability/logging/

11\. BYOK: https://developers.cloudflare.com/ai-gateway/configuration/bring-your-own-keys/

12\. Data Loss Prevention: https://developers.cloudflare.com/ai-gateway/features/dlp/set-up-dlp/

13\. Guardrails: https://developers.cloudflare.com/ai-gateway/features/guardrails/set-up-guardrail/

14\. Pricing: https://developers.cloudflare.com/ai-gateway/reference/pricing/

15\. Limits: https://developers.cloudflare.com/ai-gateway/reference/limits/



