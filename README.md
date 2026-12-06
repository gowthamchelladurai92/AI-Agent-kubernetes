# **AI-Agent-kubernetes**
  Kubernetes troubleshooting agent

## Prototype to **PRODUCTION**

1. Agent Evaluation - Provided by GEMINI to be used on PROD
2. Agent Runtime to be used  -  GEMINI
3. Memory  Bank - previous incidents/investigation -  GEMINI
4. Agent Identity + SPIFFE - Identity of the agent. 
5. Google Cloud  - Observability + Cost (GEMINI - Model Garden)

## Deployment Process

```mermaid
graph TD
    Agent[Gemini AI Agent] -->|mTLS Via SPIFFE| SPIRE[SPIRE Server]
    Agent -->|Fetch Metrics| GCloud[Google Cloud Model Garden]
```

> [!NOTE]
> Blue box: Good for general architecture notes.

> [!TIP]
> Green box: Good for deployment optimizations.

> [!WARNING]
> Yellow box: Perfect for security warnings (like SPIFFE rotation failure).

> [!CAUTION]
> Red box: Critical production warnings.
