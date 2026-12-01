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

### 4.3 Kong AI Gateway

### 4.4 Cloudflare AI Gateway

## 5. Feature Comparison Matrix

| Feature | LiteLLM | Portkey | Kong | Cloudflare |
|---|---|---|---|---|
| Routing | To research | To research | To research | To research |
| Fallback | To research | To research | To research | To research |
| Caching | To research | To research | To research | To research |
| Budgets | To research | To research | To research | To research |
| Rate limits | To research | To research | To research | To research |
| Observability | To research | To research | To research | To research |
| Self-hosting | To research | To research | To research | To research |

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
