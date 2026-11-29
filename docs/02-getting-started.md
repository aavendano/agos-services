# Getting started

Install the reusable Django gateway and enable its governed MCP transport.

```mermaid
flowchart LR
  I["Install from Git"] --> A["INSTALLED_APPS"]
  A --> M["migrate"]
  M --> S["ASGI mount"]
  S --> P["Provision client + grants"]
```

## Compatibility decision

The [accepted Django baseline decision](07-decisions/0004-django-52-compatibility.md) targets Django 5.2+ for a **future** compatibility release. The following steps describe the current released source's dependency requirements, not an already delivered 5.2 migration. Do not treat the architecture decision as permission to ignore the package's declared constraints.

## Before you start

The AGOS-platform development baseline is Python 3.14.x and Django 5.2.x (tested with 3.14.4 and 5.2.19). The reusable package now declares this range. AAD-docs is not a runtime requirement; the host owns documentation rendering.

## Steps

1. Install a reviewed commit (replace `<sha>` with a verified full commit SHA).

   ```bash
   python -m pip install "git+https://github.com/AADigitalBusiness/agos-services.git@<sha>"
   ```

2. Add the gateway components to the host `settings.py`.

   ```python
   INSTALLED_APPS += [
       "rest_framework",
       "oauth2_provider",
       "agos_services.apps.channels.apps.ChannelsConfig",
       "agos_services.apps.mcp_server.apps.McpServerConfig",
   ]
   MCP_AUTH_REQUIRED = True
   AGOS_ENABLE_SHOPIFY_TOOLS = False
   ```

   Enable Shopify only when required: add `agos_services.apps.shopify_api.apps.ShopifyApiConfig`, `agos_services.apps.auth.apps.AuthConfig` and set `AGOS_ENABLE_SHOPIFY_TOOLS = True`.

3. Apply models and existing grants.

   ```bash
   python manage.py migrate
   ```

4. Mount optional Django administrative and Shopify routes from your host's `urls.py`.

   ```python
   from django.urls import include, path
   urlpatterns += [path("agos/", include("agos_services.urls"))]
   ```

5. Mount the MCP SSE transport in the host's `asgi.py`.

   ```python
   import os
   os.environ.setdefault("DJANGO_SETTINGS_MODULE", "myproject.settings")
   from django.core.asgi import get_asgi_application
   from agos_services.asgi import mount_mcp
   application = mount_mcp(get_asgi_application())
   ```

6. Provision an active `MCPClient` with explicit `ToolPermission` grants in Django Admin. Grant names such as `shopify.products.list`, not legacy `get_products`.

## Result

Run `python manage.py check`; call `/mcp/sse` with a valid client token to test the transport. Missing grants must be denied. Run the complete suite before exposing endpoints on the network.

## Next

Read [Architecture](03-architecture.md), then [Operations](08-operations.md) for security and deployment caveats.
