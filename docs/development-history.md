# Technical notes and development history

This document summarizes selected commit messages from the private original repository and its application package manifest and operations-agent README. It does not reproduce the production code or expose private repository links. Commit references below are historical short identifiers, not clickable public commits.

| Date (UTC) | Original commit | Development milestone |
| --- | --- | --- |
| 2026-08-25 | `d9c9a98` | Initialize repository |
| 2026-08-25 | `7185836` | Add V1 product specification |
| 2026-08-25 | `f71c6f7` | Record locked MVP decisions |
| 2026-08-25 | `f69967a` | Add deterministic size-run scoring engine |
| 2026-08-25 | `662b3fa` | Add Shopify read-only query templates |
| 2026-08-25 | `3928756` | Add Shopify scan-to-score pipeline |
| 2026-08-25 | `07317e4` | Add exception-only digest selection logic |
| 2026-08-25 | `6178eca` | Add production data model |
| 2026-08-25 | `8fafcec` | Add minimal Shopify read-only config |
| 2026-10-22 | `fb61097` | Add autonomous read-only SizeGuard Ops Agent |

## Operations agent

The original operations agent was a dependency-free Python program designed to run on GitHub Actions. Its documented scope included public landing-page HTTP checks, robots.txt-aware research, Shopify signal detection, observation of mixed public variant availability and JSON/Markdown reporting. Offline unit tests used the Python standard library.

This was a read-only research and monitoring workflow, not an autonomous sales company. It did not send emails, add personal contact data, make payments, publish social posts or modify Shopify Admin data. The current operation of the historical workflow has not been verified.

## Application stack

The application manifest identifies React, React Router, TypeScript, Shopify App Bridge, Shopify application libraries, Prisma, Vite, and Vercel integration tooling. This record describes the project's original dependencies rather than claiming that the production deployment is currently running.

## Publication boundaries

No API keys, environment files, store identifiers, merchant records, contact information, credentials, production data, or original code are included. No commercial performance or inventory improvement metrics are claimed. The public gallery contains the original historical Shopify listing images and demonstration screenshots. Test email and store identifiers have been redacted in the settings screenshot.
