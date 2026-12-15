<p align="center">
  <a href="https://tools.tavardt.com/meta-tags-checker/">
    <img src="https://ag.tavardt.com/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# SEO Guard Action: CI/CD Search Regression Prevention

[![Technical Audit](https://img.shields.io/badge/TAVARDT-Technical%20Audit-5b3cf5.svg)](https://tools.tavardt.com/meta-tags-checker/)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933.svg)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

***

Production-ready static HTML auditor and automated CI/CD search regression guard engineered by **TAVARDT**, designed to protect web builds (Next.js SSG, Astro, Hugo, Gatsby, Nuxt, Vite) against silent organic traffic loss.

To prevent catastrophic de-indexing, integrate this Action directly into your deployment workflow prior to publishing artifacts. Automated verification blocks staging `noindex` leaks, broken canonical tags, and stripped metadata before they reach production.

***

## Core Capabilities and Defensive Architecture

* **Accidental Noindex Defense**: Halts deployment immediately if `<meta name="robots" content="noindex">` leaks into production HTML.
* **Canonical Tag Integrity**: Verifies the presence and non-empty `href` attributes of `<link rel="canonical">` across all exported pages.
* **Title & Meta Description Guardrails**: Enforces length thresholds (10-70 chars for `<title>`, 40-165 chars for descriptions) and rejects empty tags.
* **OpenGraph & Social Graph Validation**: Audits `og:title` and `og:image` tags for accurate previews on LinkedIn, X, and messaging apps.
* **Image Accessibility & Schema.org**: Flags `<img>` elements missing `alt` attributes and validates `<script type="application/ld+json">` structured data.

***

## Threat Vectors and Operational Impact

Deploying static web builds without automated SEO gates exposes organizations to sudden organic ranking collapse and broken social previews. SEO Guard mitigates four critical operational risks:

* **Accidental Staging Noindex Leak**: Staging directives pushed to production silently de-index entire sites from Google and Bing.
* **Broken or Missing Canonical Links**: Duplicate URL indexing and diluted search authority across trailing-slash or parameterized routes.
* **Stripped Metadata During Refactors**: Template updates removing `<title>` or `<meta name="description">`, destroying SERP click-through rates.
* **Malformed JSON-LD Structured Data**: Syntax errors in Schema.org blocks invalidating rich results in search engines.

***

## Implementation and Integration Guide

Add the verification step to `.github/workflows/deploy.yml` right after your static build command:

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

### Local CLI Execution

```bash
node guard.js ./out
node --test test.js
```

***

## Frequently Asked Technical Questions

### Why does SEO Guard treat meta robots noindex as a critical build failure?

A single staging noindex directive leaked to production can remove key landing pages or an entire domain from search engine indexes within days. Halting the pipeline prevents silent revenue loss.

### Does this Action work with Next.js static export, Astro, and Hugo?

Yes. SEO Guard inspects any exported HTML directory (such as ./out, ./dist, or ./build) without framework-specific plugins or external API calls.

### How are 404 pages and redirect stubs handled during auditing?

Standard 404 pages, _not-found templates, verification files, and meta-refresh redirect stubs are automatically excluded so legitimate redirects do not trigger false failures.

### Can I run SEO Guard without failing the pipeline on warnings?

Yes. Critical issues (missing title, accidental noindex, invalid JSON-LD) fail the build when fail-on-error is true, while length or OpenGraph advisories are logged as warnings.

### How can teams verify metadata across live URLs after deployment?

Pair this CI/CD gate with the TAVARDT Meta Tags Checker online diagnostic tool to inspect live HTTP responses and rendered metadata.

***

## Useful Links

* **Corporate Portal:** https://ag.tavardt.com/
* **Meta Tags Diagnostic Tool:** https://tools.tavardt.com/meta-tags-checker/
* **Diagnostic Suite:** https://tools.tavardt.com/
* **Technical Contact:** https://ag.tavardt.com/contact/

***

### License
Released under the MIT License. See [LICENSE](LICENSE) for full details.

***

© 2026 TAVARDT. All rights reserved.
