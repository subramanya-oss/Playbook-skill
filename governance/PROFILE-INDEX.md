# Project Profile Selection

Select one primary profile and any relevant overlays. Multiple profiles may apply (for example, a SaaS admin console can use both `saas` and `admin-dashboard`).

| Profile | Typical evidence |
|---|---|
| `saas.md` | Multi-tenant hosted product, subscriptions, tenant boundaries |
| `ecommerce.md` | Catalog, product variants, cart, checkout, orders, returns |
| `admin-dashboard.md` | Internal operations, CRUD, data tables, moderation, controls |
| `enterprise-portal.md` | Enterprise identity, workflows, integrations, auditability |
| `developer-tools.md` | APIs, SDKs, CLI, IDE, build/test/deployment workflows |
| `mobile-web-app.md` | Mobile-first responsive web application, touch interactions |

## Selection rules

1. Use repository evidence, not just the user's shorthand.
2. Select a primary profile only when there is enough evidence.
3. Apply overlays only for relevant subsystems.
4. Do not assume a SaaS profile means multi-tenancy unless the architecture confirms it.
5. If no profile fits, use core standards and describe the gap. Do not invent a new profile automatically.
6. Profile constraints never override explicit user requirements, legal obligations or verified existing contracts without discussion.
