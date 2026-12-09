# SizeGuard | Retail Inventory Intelligence

**A personal product development project by Santiago Bruni · 2026**

SizeGuard was a Shopify application designed to bring practical, size-level inventory planning tools to smaller footwear and apparel retailers. I built it as a side project, out of curiosity and for the enjoyment of learning—not with the ambition of building a profitable startup.

> **Project status:** Historical portfolio showcase. The application was published on Shopify, but is not currently being offered or maintained as an active product. This repository documents the project; it is not an installable copy of the original application.

## Why I built it

My experience operating a small Shopify e-commerce business, Socks and Beyond, gave me firsthand exposure to the challenges of managing retail with limited resources. Later, during my Inventory Planning internship at DICK'S Sporting Goods, I gained a different perspective on retail planning at scale.

I wondered whether some general inventory planning principles could be made accessible to smaller merchants that do not have dedicated inventory analysts or sophisticated planning systems. SizeGuard was my attempt to explore that question independently, using AI-assisted development to learn and build outside my business and management background.

## Product concept

A product can have inventory available overall while important sizes are out of stock. SizeGuard was designed to help merchants identify these broken size runs, prioritize inventory exceptions and make better-informed replenishment decisions.

The original project included:

- Read-only Shopify inventory queries and a scan-to-score pipeline.
- A deterministic size-run scoring engine.
- An exception-focused digest selection mechanism.
- A data model and Shopify-integrated application.
- A separate, read-only operations agent for public storefront research and monitoring.

## Product gallery

Original product materials and application screenshots from the Shopify listing. The screenshots use demonstration-store data, not customer results.

![SizeGuard promotional image](assets/sizeguard-hero.webp)

### Inventory dashboard

![SizeGuard inventory dashboard](assets/sizeguard-dashboard.webp)

Automatic size-run monitoring combines Shopify inventory with a 60-day order-demand window. The snapshot highlights variants analyzed, size runs, exceptions and unavailable demand. Scoring is deterministic, and Shopify access is read-only.

### Actionable inventory exceptions

![SizeGuard size-run exception example](assets/sizeguard-alert-example.webp)

In this demonstration, size L accounts for 40% of observed demand but has no available inventory. The application surfaces the exception alongside demand share, days of cover and reorder guidance for each size.

### Store-specific email alerts

![SizeGuard email alert settings](assets/sizeguard-settings.webp)

Merchants could configure an alert destination, enable or disable email notifications and send a test email. The test email address and store identifier are redacted for this public showcase.

## Technical architecture

| Component | Technology / approach |
| --- | --- |
| Application | React, React Router, TypeScript, Node.js |
| Shopify integration | Shopify App Bridge, Shopify application libraries and read-only query templates |
| Data layer | Prisma ORM and session storage |
| Build and deployment | Vite, Vercel, GitHub |
| Research and monitoring | Python standard library, GitHub Actions, JSON and Markdown reports |

```mermaid
flowchart LR
  A[Shopify inventory data] --> B[Read-only scan]
  B --> C[Size-run scoring]
  C --> D[Inventory exceptions]
  D --> E[Merchant-facing analysis]
  D --> F[Exception digest selection]
  G[Public storefronts] --> H[Read-only Python operations agent]
  H --> I[GitHub Actions reports]
```

*Simplified conceptual architecture based on the original project; the diagram is documentation, not a live system.*

## Development milestones

| Date | Milestone |
| --- | --- |
| August 25, 2026 | Initial repository, V1 product specification and MVP decisions |
| August 25, 2026 | Size-run scoring engine, read-only Shopify query templates and scan-to-score pipeline |
| August 25, 2026 | Exception digest selection and production data model |
| October 22, 2026 | Read-only autonomous operations agent, GitHub Actions workflow and offline tests |

See [technical notes and development history](docs/development-history.md) for a more detailed record of the original work.

## Product references

- [Original Shopify App Store listing](https://apps.shopify.com/kipline-sizeguard-app) — historical reference; installation may no longer be available.
- [Historical product listing](https://pickyourapp.com/products/kipline-sizeguard-app) — third-party catalog reference; availability may change.

The original production repository remains private. This public showcase deliberately excludes credentials, customer data, private configurations and proprietary production code. The gallery contains original historical product materials and screenshots using demonstration data; test-store identifiers have been redacted.

## What I learned

This project gave me an opportunity to connect business problem identification, product design, inventory analytics, software development, automation and AI-assisted learning. The goal was to see how far I could take an idea and potentially help smaller businesses along the way.

Not every project needs to become a business. Sometimes learning, curiosity and building something useful are enough.
