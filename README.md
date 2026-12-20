<div align="center">

# DesignNova

### An Adaptive Design Operating System for Landing Pages

**Release `0.1.0` — MVP Showcase**

![Version](https://img.shields.io/badge/release-0.1.0%20MVP-111827?style=for-the-badge)
![Status](https://img.shields.io/badge/status-private%20beta-2563EB?style=for-the-badge)
![Type](https://img.shields.io/badge/engine-multi--agent%20%2B%20deterministic%20gate-0F766E?style=for-the-badge)

*Describe a business in plain language. Receive a self-contained, production-ready landing page that looks intentionally designed—and proves it before you ever see it.*

[Showcase Repository](https://github.com/AY-community/DesignNova0.1.0-showcase) · [What Makes It Different](#what-makes-it-different) · [How It Works](#how-it-works) · [MVP Highlights](#mvp-010-highlights)

</div>

---

## Overview

Most AI website builders ask a single model to improvise raw HTML and hope it looks good. The result is usually predictable templates, inconsistent spacing, low contrast, and broken layouts.

**DesignNova** is built on a different idea: **an adaptive design operating system, not a prompt wrapper.**

A customer writes a short paragraph about their business. DesignNova turns that brief into one complete, self-contained landing page—copy, visual direction, color palette, typography, grid, motion, and responsive behavior—and runs every page through a strict multi-width design gate before it is ever shown.

> **Core Philosophy**  
> *Generation is optimistic. Verification is mandatory.*

---

## What Makes It Different

### The AI Directs. Deterministic Systems Build.
Instead of letting a language model freestyle fragile markup and inline colors, DesignNova separates **creative intent** from **engineering execution**.

- **Creative decisions** (brand identity, narrative, tone, visual archetype, art direction, copy, facts, section plan) are handled by specialized AI agents operating under a clear authority hierarchy.
- **Deterministic execution** (design tokens, contrast resolution, responsive layout, spacing scales, typography pairings, motion choreography, compilation, verification) guarantees structural reliability and visual discipline.

### Authority-Ordered Multi-Agent Design
DesignNova models how a real creative studio works. Every creative role has strict ownership and clear boundaries:

1. **Creative Direction** — sets the emotional north star and creative intent.
2. **Brand Strategy** — defines positioning, voice, tone, audience, and industry context.
3. **Visual Archetype** — establishes the visual grammar and mood.
4. **Color System** — crafts harmonious palettes tuned for WCAG 2.1 AA contrast across light and dark grounds.
5. **Typography System** — pairs disciplined typefaces with harmonic scale ratios and readable line heights.
6. **Layout Architecture** — plans section rhythm, spacing, grid structure, and responsive rules.
7. **Design Critic** — independently evaluates the finished design against a strict quality rubric and triggers targeted regeneration when something falls short.

No downstream agent can override a higher-authority creative decision, keeping every page cohesive from hero to footer.

### True Visual Variety Across Seeds
Regenerating the same brief should not return the same layout with a slightly different shade of blue.

DesignNova partitions key design dimensions—**color, typography, layout structure, motion intensity, structural signature, and imagery mode**—into disjoint creative lanes controlled by the generation seed. The model creates freely inside each assigned lane, and the system enforces those boundaries so two runs from the same brief produce genuinely distinct pages:

- **6 of 6** axes varied in live side-by-side seed comparisons.
- **98.07%** of pairs across the seed space differ on **4 or more of 6** axes (19,900 pairs measured).

### Mandatory Multi-Width Design Gate
No output is trusted automatically. Before a page reaches the user, it is rendered and audited across **8 viewport widths** for:

- Surface-aware color contrast and accessibility
- Typography scale, tracking, and readability
- Spacing rhythm and visual hierarchy
- Section composition, balance, and visual mass
- Chrome, navigation, footer, and motion safety (`prefers-reduced-motion`)
- Zero ungrounded claims and clean copy hygiene

Pages that fail quality checks are rejected or repaired automatically—never handed to the customer broken.

---

## How It Works

```mermaid
flowchart LR
    A["Plain-Language Brief"] --> B["Creative Direction & Brand Strategy"]
    B --> C["Seeded Art Direction & Design System"]
    C --> D["Deterministic Composition"]
    D --> E["Multi-Width Design Gate (8 Viewports)"]
    E -->|Pass| F["Self-Contained Landing Page"]
    E -->|Fail| G["Targeted Repair & Re-Check"]
    G --> E
```

---

## MVP `0.1.0` Highlights

- **Release:** `0.1.0` (MVP)
- **End-to-end generation** from a single business paragraph to a standalone landing page
- **Dual generation modes:** a structured **Compose** workflow (primary customer path) for high reliability and deterministic quality, alongside a raw creative **Kit** path
- **Multi-genre design awareness** spanning *modern-minimal*, *editorial*, *atmospheric*, and *playful* aesthetics
- **Authentic product surfaces** rendered as real UI (application views, dashboards, code, tables, terminals) rather than generic stock filler
- **Deterministic design token layer** managing spacing rhythm, radius scales, surface-aware accent ink, and contrast against both light and dark grounds
- **Lane-certified component variation** so reusable visual blocks adapt their skin, typography, and layout to the page's own design language—and are automatically excluded if any variant hurts legibility
- **Zero-fail gate benchmark:** verified clean (`0 FAIL`) across a 12-cell matrix of densities, structural signatures, and ledger arrangements, plus a `0 FAIL` chrome pass

---

## Current Status & Notice

DesignNova `0.1.0` is an active **private MVP**. This repository is a **public showcase** presenting the product vision, design philosophy, architecture highlights, and release milestones.

Source code, internal implementation, and proprietary pipelines remain private in the core organization repository.

---

<div align="center">

**DesignNova `0.1.0` — MVP**  
Built by **AY-community**

</div>
