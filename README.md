# TAVARDT SEO Guard Action: CI/CD Search Regression Prevention

[![TAVARDT](https://img.shields.io/badge/TAVARDT-Technical%20Audit-5b3cf5.svg)](https://tools.tavardt.com/meta-tags/)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933.svg)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

***

Automated CI/CD search regression prevention and static HTML auditor engineered by **TAVARDT**, designed to protect production web builds (Next.js SSG, Astro, Hugo, Gatsby, Nuxt, Vite) from silent organic traffic loss.

In continuous deployment pipelines, accidental staging flags (`noindex`), stripped canonical tags, or missing metadata frequently reach production unnoticed. SEO Guard inspects every exported HTML file before deployment and halts the build if critical search regressions are detected.

***

## Core Capabilities and Audit Controls

* **Accidental Noindex Defense**: Halts deployment immediately if `<meta name="robots" content="noindex">` leaks into production HTML.
* **Canonical Tag Integrity**: Verifies presence and valid non-empty `href` attributes in `<link rel="canonical">`.
* **Title & Meta Description Guardrails**: Enforces length boundaries (10-70 chars for `<title>`, 40-165 chars for descriptions) and blocks empty tags.
* **OpenGraph & Social Graph Validation**: Audits `og:title` and `og:image` tags for clean previews on LinkedIn, X, and messaging apps.
* **Image Accessibility & Structured Data**: Flags `<img>` elements missing `alt` attributes and validates `<script type="application/ld+json">` Schema.org syntax.

***

## Implementation and CI/CD Usage

### 1. GitHub Actions Workflow (`.github/workflows/deploy.yml`)

```yaml
name: Production Build & SEO Audit

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run TAVARDT SEO Guard
        uses: TAVARDT-USA/seo-guard-action-usa@v1
        with:
          html-dir: './out'
          fail-on-error: 'true'
```

### 2. Local CLI Execution

```bash
node guard.js ./out
node --test test.js
```

***

[Official GitHub Marketplace Action maintained by TAVARDT USA.](https://ag.tavardt.com/)
