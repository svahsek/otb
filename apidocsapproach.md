Here is the complete, consolidated blueprint of our strategic plan. It blends the architectural options, the division of labor between you and the developers, versioning strategies, and the integration of Antora into a single, cohesive, and comprehensive document that you can copy and use directly.

---

# Strategic Blueprint: Unified API & Developer Docs Portal

**Target Audience:** Engineering Leadership, Component Leads, DevOps, and Technical Writing

## Executive Summary

Our current approach—using GitHub Actions to convert individual OpenAPI YAML/JSON files into static HTML and hosting them on GitHub Pages—is unmaintainable at our scale of microservices and Component-Based Architecture (CBA). It creates fragmented documentation, lacks cross-repository search, and breaks the Developer Experience (DX).

To fix this, we must shift from **statically generating individual HTML files per repo** to **centrally aggregating or dynamically routing our schemas** under a unified portal that supports both interactive API testing (Swagger) and narrative, multi-repo technical guides (Antora).

---

## Part 1: Architectural Options for the Portal

### Approach 1: The Unified Swagger UI Aggregator (Lowest Friction)

Instead of converting YAML to HTML inside every individual repo, we keep the raw OpenAPI specs in their respective repositories but use a single, central Swagger UI instance to dynamically fetch and aggregate them.

* **The Workflow:** When a microservice or component deploys, a GitHub Action copies its raw `openapi.json` or `openapi.yaml` to a central cloud storage bucket (e.g., AWS S3).
* **The Portal:** A single containerized instance of Swagger UI is deployed. It is configured using the native `urls` configuration array.
* **The DX:** Developers visit one URL and use a top-right dropdown menu to instantly switch specs (e.g., "Platform APIs", "Component A APIs").
* **Why it works:** It completely decouples the component teams from the hosting logic and preserves the interactive "Try it out" feature out of the box.

### Approach 2: Dedicated Developer Portals (Backstage or Redocly)

If we want a premium portal that handles search, access controls, and markdown documentation alongside Swagger, we can use a dedicated portal framework.

* **Option A (Backstage):** Spotify’s open-source tool uses a "Software Catalog" concept. Every repo includes a `catalog-info.yaml` pointing to its OpenAPI spec. Backstage crawls the GitHub Organization, registers them, and aggregates them automatically.
* **Option B (Redocly / Bump.sh):** Dedicated SaaS/On-Prem tools where a GitHub Action simply runs a CLI command (e.g., `redocly push`) to stream the spec to a highly polished, managed developer hub.

### Approach 3: API Gateway Discovery (Runtime Approach)

If our microservices already sit behind an API Gateway (e.g., Kong, Apisix, AWS API Gateway), we can bypass CI/CD aggregation entirely.

* **The Workflow:** Each service exposes its live spec at a local runtime endpoint (e.g., `/api-docs`). The API Gateway maps these to public/internal routes (e.g., `api.company.com/services/component-a/swagger.json`).
* **The Portal:** A central Swagger UI instance points directly to these gateway endpoints.
* **Why it works:** The docs are inherently tied to the live running code. If the service is running, the documentation is perfectly accurate to that environment.

---

## Part 2: Leveraging Antora for Conceptual Documentation

While Swagger is excellent for an interactive API *reference*, it is fundamentally flawed for **conceptual documentation** (e.g., Tutorials, Multi-component Workflows, Authentication Guides, and Release Notes). To solve this, we can introduce **Antora** as the comprehensive documentation shell.

### The "Three-Tier" Architecture

Antora uses **AsciiDoc** and natively excels at multi-repo aggregation. We can make Antora the primary documentation hub and embed Swagger inside it.

```
[ Your Antora Portal Site ]
 ├── Getting Started & Overviews (AsciiDoc)
 ├── Authentication & Architecture (AsciiDoc)
 └── Interactive API Reference 
      └── (Option A: Embedded Swagger UI Aggregator via iframe)
      └── (Option B: Native rendering via Antora OpenAPI extensions)

```

### Why Antora Natively Solves Our Multi-Repo Problem:

1. **Built-in Content Aggregation:** Antora reads a single configuration file (`site-playbook.yml`) where we list all our component repositories and branches. When Antora builds, it reaches into those repos, grabs the docs, and compiles them into a single searchable site.
2. **Native Docs-as-Code Versioning:** If a component repository has branches for `v1.0` and `v2.0`, Antora automatically builds a version-picker dropdown in the page UI without any custom scripting.

---

## Part 3: Division of Labor (Tech Writer & Engineering Partnership)

To successfully execute this, the Senior Technical Writer owns the **Information Architecture, Standards, and Usability**, while the Developers own the **Plumbing, Automation, and Code Integrity**.

### What to Delegate to the Developers:

* **Infrastructure Setup:** Provisioning the servers/containers for Swagger UI, Antora pipelines, or the chosen developer portal.
* **CI/CD Automation:** Writing the unified GitHub Actions workflows to validate and transport OpenAPI files to our central storage/hub.
* **Code-First Generation:** Transitioning from manual, error-prone YAML writing to using backend framework decorators (e.g., *Swashbuckle* for .NET, *Springdoc* for Java, *FastAPI* docs). This ensures the OpenAPI spec updates automatically when backend routing code changes.
* **Automated Linting:** Integrating tools like **Spectral** into the local development build loop to catch malformed specs before they are committed.

### What the Senior Technical Writer Owns:

* **The Definition of Done (DoD):** Enforcing that no API code passes review unless the OpenAPI metadata includes meaningful text in `summary`, robust details in `description`, complete parameter definitions, and *realistic, production-like* JSON payload `examples`.
* **High-Level Contextual Writing:** Creating the end-to-end integration stories, auth flows, and cross-component guides within the Antora framework that tie individual microservices together.

---

## Part 4: Managing API Versioning and Changes

In a decoupled Component-Based Architecture, components update asynchronously. We must **decouple the versioning of individual components from the portal itself.**

### 1. Versioning at the Portal Level

* **Minor/Patch Changes (Non-Breaking):** When a developer adds an optional field or an endpoint, the CI/CD pipeline overwrites the existing major version spec file (e.g., updating `v1.json`). The portal updates instantly and seamlessly with zero overhead.
* **Major Changes (Breaking):** When a breaking change occurs, the developers must expose a new major path in code (e.g., `/api/v2/...`) and generate a separate `v2.json`. The portal displays this as an explicitly distinct choice in the Swagger dropdown or Antora version selector.

### 2. The Automated Change Safeguard

To guarantee documentation reliability, developers must add **API breaking change detection** tools (like `oasdiff` or `openapi-changes`) to their GitHub Actions pull request checks.

* If a developer attempts to commit a breaking change (such as deleting or renaming a response property) *without* incrementing the major version of the API contract, **the build must fail.** This protects the documentation portal from breaking silently and forces communication before code hits production.
