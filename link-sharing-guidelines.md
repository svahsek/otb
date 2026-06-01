### Solution Approach:
Oof, the classic "hardcoded absolute link" trap. It’s the documentation equivalent of casting code references in concrete. It feels manageable when a team is small, but the moment you need to refactor your Information Architecture (IA), everything breaks, and suddenly you're playing a high-stakes game of digital Whac-A-Mole.

First, take a breath. You are dealing with a incredibly common legacy issue. The best documentation and engineering teams don't avoid this problem entirely; they build systems to abstract it away.

Here is how top-tier teams solve this permanently, along with an immediate action plan for you.

---

## How Top Teams Solve This (The Strategy)

Modern docs-as-code and product teams solve this by separating the **user-facing URL** from the **source file location**, and by using **indirection**.

### 1. Vanity URLs / Permalinks (Global Redirect Layer)

Instead of linking directly to a deeply nested file like `docs.company.com/v2/enterprise/security/auth-setup.html`, teams use short, static permalinks or alias redirects managed at the router/CDN level (like Cloudflare, Netlify, or AWS CloudFront) or via the SSG (Static Site Generator).

* **The link in marketing/code:** `docs.company.com/l/auth-setup`
* **Where it points today:** `/v2/enterprise/security/auth-setup.html`
* **Where it points after your IA change:** `/knowledge-base/security/authentication`

### 2. Global Link Aliases (Docs-as-Code approach)

If you use a system like Sphinx, Docusaurus, or Hugo, top teams use internal referencing syntax (e.g., `{@site/docs/page}` or standard Markdown relative links) for *internal* docs, and a centralized `links.json` or `config.yaml` file for *external* links used in code repos.

---

## Your Action Plan: How to Handle It Now

Since the damage is already done in marketing collaterals and external GitHub/GitLab READMEs, you need a multi-phased approach: **Stop the bleeding, map the damage, and route around it.**

### Phase 1: Establish a "Never-Break" Redirect Policy (Server-Side)

Do not try to force marketing to reprint PDFs or engineering to rewrite git history. It's a losing battle. Instead, handle this at the documentation portal's hosting/server level.

* **Create a Redirect Map:** Before you change a single folder or file name for your new IA, create a spreadsheet mapping every **Old Absolute URL** to its **New IA URL**.
* **Implement 301 Redirects:** Configure permanent 301 redirects on your web server (e.g., Nginx, Apache) or your documentation platform (ReadMe, GitBook, Docusaurus all have redirect plugins).

> **Why this works:** When a customer clicks an old link in a 3-year-old marketing PDF, the server instantly sends them to the new page. The user sees no error, and your IA is free to evolve.

### Phase 2: Audit and Clean Up the Code Repos

While redirects handle the *traffic*, you still want to clean up the code repos so engineers stop copying bad examples.

* **Run a Global Grep/Search:** Work with an engineering lead to run a regex search across the organization's repositories for your docs domain (e.g., `grep -r "docs.yourcompany.com"`).
* **Introduce a "Redirect Registry" or Config File:** If engineers *must* hardcode links in code for error messages or UI buttons, have them pull from a single localized configuration file or API endpoint rather than pasting strings in the UI code.
* **Mass PR:** Open automated or batch Pull Requests to update those READMEs to either relative links (if within the same repo ecosystem) or the new permalinks.

### Phase 3: Educate and Automate For the Future

To ensure this nightmare doesn't return, you need to change the culture and the tooling.

* **Linters for Code Repos:** Introduce a markdown linter (like `markdown-link-check`) into the CI/CD pipelines of your product repos. It can catch broken or absolute links before code is merged.
* **The "Marketing Handshake":** Establish a rule with the marketing team: **Never give marketing a raw doc URL.** Create a dedicated vanity URL redirect for them (e.g., `go.company.com/feature-docs`) that *you* control. If you move the page, you just update the redirect, and their collateral never breaks.

---

## Your Immediate Next Step

Before you touch your Information Architecture, look into your **hosting platform's capabilities for bulk redirects**. Can you upload a `_redirects` file or a JSON map?

Once you know *how* your system handles redirects, you can plan your new IA with total freedom, knowing that a robust 301 redirect strategy will catch anyone leaping off the old cliffs.

Are you using a specific Static Site Generator (like Docusaurus, Sphinx) or a CMS platform (like ReadMe, Zendesk, Confluence) for your docs portal? Knowing your tech stack can help me suggest the exact redirect tools available to you.



# Also:
If you are looking for architectural permission—**no, it is absolutely a bad practice and a violation of documentation-as-code principles.** If you are looking for organizational permission—**it happens all the time because non-writers usually don't know any better.** To help you articulate why this shouldn't be "allowed" to your engineering and marketing leaders, here is a formal breakdown of why this practice breaks modern software and content pipelines, alongside the industry-standard alternatives.

---

## The Technical Reality: Why Absolute Links are an Anti-Pattern

In modern technical architecture, hardcoding absolute URLs across external systems is considered a **brittle dependency**.

### 1. For Engineering (Code Repositories & UI Error Logs)

* **The Violation:** Hardcoding an absolute URL like `https://docs.company.com/v2/arch/setup` inside a GitHub README or a product UI violates the **Separation of Concerns**. The codebase shouldn't need to know *where* the documentation is hosted or how its folders are structured.
* **The Industry Standard:** Product code and internal READMEs should use **Relative Paths** (if the docs live in the same mono-repo) or reference a **Static Link Registry / API** (if they live externally).

### 2. For Marketing (Collaterals & PDFs)

* **The Violation:** Marketing collaterals are often immutable (like downloaded PDFs) or deeply cached. Giving them a raw, deep URL bypasses the company's traffic routing. If that content moves, the asset is permanently broken.
* **The Industry Standard:** Marketing must *only* be permitted to use **Vanity URLs / Redirect Gateways** (e.g., `company.com/go/get-started`). This keeps the control of the final destination entirely in the hands of the technical writing team.

---

## How to Articulate this to Leadership (Policy Language)

If you want to propose a formal governance policy that restricts this behavior, you can use the following text:

> ### Draft Policy: Documentation URL Governance & Deep-Linking Restrictions
> 
> 
> **Purpose:** To decouple our product source code and marketing assets from the underlying Information Architecture (IA) of the documentation portal, ensuring zero-downtime content migrations and preventing broken user experiences.
> **Policy Directives:**
> 1. **Code Repositories:** Internal READMEs and in-product UI strings are prohibited from using absolute, deep-nested documentation URLs. Teams must utilize relative markdown mapping or reference the centralized global link configuration file.
> 2. **Marketing & External Collaterals:** Marketing assets may not feature direct URLs to documentation sub-pages. All external references must go through a managed redirect service (e.g., a `go/` or `/l/` shortcut link) controlled by the documentation team.
> 
> 
> **Reasoning:** Treating documentation URLs as permanent, static strings paralyzes our ability to optimize content discoverability, introduces massive technical debt during product updates, and directly harms customer self-service success when links break.

---

## The Verdict

You have every right as a Senior Technical Writer to put your foot down on this.

It isn't just an inconvenience for you; it is **technical debt** that threatens the user experience. The best teams explicitly forbid absolute deep-linking from outside the docs ecosystem because URLs are mutable interfaces—they *will* change, and the system needs to be built to handle that change gracefully.