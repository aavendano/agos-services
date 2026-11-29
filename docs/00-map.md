# Documentation map

Find the operational and application documentation for django-agos-services.

```mermaid
flowchart LR
  R["README.md"] --> S["02-getting-started.md"]
  R --> A["03-architecture.md"]
  R --> O["08-operations.md"]
  A --> Q["requirements/ · Functional acceptance"]
  A --> D["07-decisions/ · Approved architecture"]
  A --> C["channels/docs"]
  A --> M["mcp_server/docs"]
  A --> P["shopify_api/docs"]
  A --> H["auth/docs"]
```

| Question | Source |
|---|---|
| Which architecture decisions have been approved? | [Modular boundaries](07-decisions/0001-modular-python-boundaries.md), [independent execution](07-decisions/0002-transport-independent-execution.md), [initial deployment](07-decisions/0003-single-process-sse-deployment.md), [Django baseline](07-decisions/0004-django-52-compatibility.md) |
| Which functional modules are planned and what must they prove? | [Module requirements](requirements/00-scope.md) |
| What evidence is required for accepting a module? | [Validation matrix](requirements/09-validation-matrix.md) |
| How are identity, execution and transport requirements separated? | [Security](requirements/02-security.md), [Execution](requirements/03-execution.md), [Transports](requirements/04-transports.md) |
| How do I install AGOS into Django? | [Getting started](02-getting-started.md) |
| How does the MCP privilege boundary work? | [Architecture](03-architecture.md) |
| How do I run and verify the service? | [Operations](08-operations.md) |
| Which service names and permission rules are authoritative? | [MCP server documentation](../agos_services/apps/mcp_server/docs/01-overview.md) |
| How are client grants stored? | [Channels overview](../agos_services/apps/channels/docs/01-overview.md) |
| What Shopify operations exist? | [Shopify adapter overview](../agos_services/apps/shopify_api/docs/01-overview.md) |
| Where are Shopify OAuth sessions managed? | [Auth overview](../agos_services/apps/auth/docs/01-overview.md) |
| Why are canonical namespaces required? | [Accepted decision 0001](../agos_services/apps/mcp_server/docs/07-decisions/0001-service-namespaces.md) |
| What is proposed for app-local discovery? | [Proposed decision 0002](../agos_services/apps/mcp_server/docs/07-decisions/0002-explicit-app-service-discovery.md) |

## Next

Start with [Getting started](02-getting-started.md).

Development evidence: [G0/G1 compatibility validation](g0-g1-validation.md).
