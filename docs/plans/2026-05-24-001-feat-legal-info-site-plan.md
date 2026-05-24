---
title: Anno Yearly Planner — Legal & Info Site
type: feat
status: completed
date: 2026-05-24
---

# Anno Yearly Planner — Legal & Info Site

## Overview

Create a new project at `/Users/veronicaminciuna/anno-yearly-planner/` that hosts the public-facing legal and contact pages required for the Anno iOS app's App Store submission. It is a static HTML/CSS site (no framework, no build step) deployed to Vercel, modeled directly on the existing `/Users/veronicaminciuna/femme-facts-privacy/` project. The site surfaces three sections from a single hub page: Terms of Use (outbound link to Apple's standard EULA), Privacy Policy, and Contact Us.

The visual identity is Anno's, not Femme Facts's: Midnight / Cream / Brass palette, Fraunces display serif with italic emphasis, Inter for body and UI. The structural pattern — header wordmark, intro paragraph, numbered nav cards, footer — carries over.

## Problem Frame

The Anno iOS app needs publicly accessible URLs for Terms of Use, Privacy Policy, and Contact information before App Store submission. Apple's review process requires these to be reachable from a stable URL, and the Privacy Policy URL must be entered into App Store Connect.

There is no existing legal site for Anno. A neighboring project, `femme-facts-privacy`, solves the same problem for a different Bru-Labs app with a minimal static-HTML pattern that has shipped successfully. The cleanest path is to clone that pattern, restyle for Anno's brand, and rewrite the copy to match Anno's actual data practices (local-first SwiftData with private iCloud sync, no account, no analytics, no third-party SDKs in v1).

## Requirements Trace

- **R1.** Public landing page that introduces the site and links to three sections, modeled on `femme-facts-privacy/public/index.html`.
- **R2.** A "Terms of Use" entry on the landing page that links out to `https://www.apple.com/legal/internet-services/itunes/dev/stdeula/` in a new tab.
- **R3.** A Privacy Policy page hosted on the site itself, accurately reflecting Anno's data practices (local SwiftData, private iCloud sync, no third-party processors in v1).
- **R4.** A Contact Us page that surfaces `info.brulabs@gmail.com` with a `mailto:` link.
- **R5.** Visual design rendered in Anno's brand (Midnight `#0F1E3D`, Cream `#F8F5EE`, Brass `#B8946A`; Fraunces + Inter), not Femme Facts's rose/cream palette.
- **R6.** Deployable to Vercel as a static site with clean URLs (`/privacy`, `/contact`).
- **R7.** All copy avoids em-dashes — periods, commas, or " — " visual approximations are not used in the rendered text. (Anno house style.)

## Scope Boundaries

**In scope**
- Three HTML pages: `index.html`, `privacy.html`, `contact.html`.
- A single shared stylesheet for the site.
- A `vercel.json` that mirrors the femme-facts deployment shape.
- Brand assets sufficient for a wordmark (text-only or a simple inline SVG mark).

**Out of scope / non-goals**
- No JavaScript runtime, no client-side framework, no build pipeline.
- No analytics, cookies, or third-party scripts of any kind. (Doing so would force the Privacy Policy to disclose them.)
- No CMS, no markdown rendering, no i18n. English only, hand-edited HTML.
- No marketing landing content for the app itself (screenshots, download button, feature reel). This site exists for legal/contact, not promotion.
- No back-end form for the Contact page. A `mailto:` link is sufficient.
- No DNS or domain purchase work — the plan stops at "deployable to a `*.vercel.app` URL." Custom domain attachment is a separate, post-plan operational task.

## Context & Research

### Relevant Code and Patterns

- **Inspiration site (verified, plain static HTML):** `/Users/veronicaminciuna/femme-facts-privacy/`
  - `public/index.html` — hub page with header wordmark, intro paragraph, three `nav-card` links numbered 01/02/03, footer with centered SVG mark. ~300 lines including inline `<style>`.
  - `public/privacy.html` — full Privacy Policy body. ~400 lines.
  - `public/contact.html` — Contact page. ~330 lines.
  - `vercel.json` — `{ "buildCommand": null, "outputDirectory": "public", "cleanUrls": true }`. No framework, no `package.json` required.
  - CSS conventions to mirror: CSS variables in `:root` for the palette, `clamp()` for responsive type, soft radial gradient via `body::before`, hairline borders using `rgba()` of the accent color, hover lifts on nav cards via border-color + box-shadow.
- **Anno brand source of truth:** `/Users/veronicaminciuna/anno/` (Xcode project) and the HTML prototype at `/Users/veronicaminciuna/Downloads/anno.html` referenced in project memory. Read both at the start of Unit 2 to verify the palette, fonts, and wordmark treatment are still current before authoring the design system. Memory is 25 days old and must be treated as a hint, not as ground truth.
- **Font availability:** Fraunces and Inter are both on Google Fonts and load over the standard `fonts.googleapis.com` CDN, matching how femme-facts loads Cormorant Garamond + DM Sans. Local font files exist at `/Users/veronicaminciuna/Downloads/Fraunces,Inter/` if a self-hosted approach is ever preferred, but CDN is simpler for v1.

### Institutional Learnings

- No relevant entries in `docs/solutions/` for this repo (the repo does not exist yet). The pattern itself is the institutional learning: `femme-facts-privacy` is the known-good template for Bru-Labs legal sites.
- From feedback memory: clarity over cleverness, descriptive naming, no unnecessary duplication. Translation for this plan: extract shared CSS to a single file rather than inlining a `<style>` block in each page as femme-facts did. The benefit (single source of truth for palette and type) outweighs the cost (one extra `<link>` per page).
- From project memory: Anno copy never uses em-dashes. Reviewer must spot-check copy after authoring.

### External References

Not gathered. The codebase pattern (femme-facts-privacy) is strong, complete, and already shipped. External docs would add nothing beyond what is already directly observable in the inspiration site. Apple's standard EULA URL is a stable, well-known link.

## Key Technical Decisions

- **Plain static HTML/CSS, no JS toolchain.** Confirmed with the user. Matches femme-facts exactly. Zero ceremony, zero maintenance surface.
- **Shared stylesheet (`public/styles.css`) instead of per-page inline `<style>`.** Diverges from femme-facts on purpose — three pages sharing a palette, typography, header, footer, and nav-card pattern is enough duplication to justify extraction. Honors the user's "no unnecessary duplication" standard. Cost is one HTTP request and a `<link>` tag per page.
- **Google Fonts via CDN** for Fraunces + Inter, with `preconnect` to keep first paint fast. Same loading pattern as femme-facts.
- **Vercel config mirrors femme-facts**: `outputDirectory: "public"`, `cleanUrls: true`, no build command. `/privacy.html` becomes `/privacy`, `/contact.html` becomes `/contact`. The hub remains at `/`.
- **No `package.json` required.** Vercel detects the static layout from `vercel.json` alone. Adding one (just for scripts like `dev`) is optional and can be deferred to execution if the implementer wants a `vercel dev` workflow.
- **Wordmark treatment:** Use a text wordmark — "Anno" set in Fraunces italic — in the header and footer. If the implementer finds a finished SVG mark in `anno/` or the HTML prototype, prefer that. Avoid hand-designing a new logo as part of this work.
- **Privacy Policy content reflects Anno's actual data flow.** No account collection, data stored locally via SwiftData and synced through the user's private iCloud container, no third-party analytics or advertising SDKs, contact for privacy requests is `info.brulabs@gmail.com`. Re-verify against `/Users/veronicaminciuna/anno/` before finalizing copy — if the app's data practices have changed since the memory was written, the policy must follow what the app actually does.

## Open Questions

### Resolved During Planning

- **Stack choice:** Plain static HTML/CSS, no framework. (User-confirmed.)
- **Shared styles vs inline `<style>` per page:** Shared stylesheet. (See Key Technical Decisions.)
- **Where the plan and project live:** `/Users/veronicaminciuna/anno-yearly-planner/`, parallel to `femme-facts-privacy` and `anno`.

### Deferred to Implementation

- **Exact Privacy Policy wording.** Draft from the femme-facts policy as a structural skeleton, then rewrite every clause to describe Anno's actual data behavior. Final wording is an authoring task, not a planning decision.
- **Wordmark SVG vs text-only.** Implementer decides after looking at `/Users/veronicaminciuna/Downloads/anno.html` and any assets in `/Users/veronicaminciuna/anno/Anno/Assets.xcassets/`. Default to a Fraunces-italic text wordmark if no SVG mark is readily available.
- **Whether to include a `package.json`.** Only worth adding if the implementer wants `vercel dev` locally. Not required for deployment.
- **Custom domain.** Out of scope; will be wired up in App Store Connect or via Vercel's dashboard separately.

## Implementation Units

- [x] **Unit 1: Scaffold project and Vercel config**

**Goal:** Create the project skeleton at `/Users/veronicaminciuna/anno-yearly-planner/` with a working Vercel static-site configuration.

**Requirements:** R6

**Dependencies:** None

**Files:**
- Create: `/Users/veronicaminciuna/anno-yearly-planner/vercel.json`
- Create: `/Users/veronicaminciuna/anno-yearly-planner/public/` (directory)
- Create: `/Users/veronicaminciuna/anno-yearly-planner/.gitignore`
- Create: `/Users/veronicaminciuna/anno-yearly-planner/README.md` (brief: what this site is, how to deploy)

**Approach:**
- Mirror `femme-facts-privacy/vercel.json` verbatim: no build, `outputDirectory: "public"`, `cleanUrls: true`.
- `.gitignore` covers `.vercel/`, `.DS_Store`, `node_modules/` (defensive, node modules aren't expected but the entry is cheap).
- `README.md` is short: one paragraph on what the site is, one on how `vercel deploy` works against this layout.
- Initialize git in the project root, wire up the existing remote, and push `main`:
  - `git init`
  - `git remote add origin https://github.com/verospace/anno-yearly-planner.git`
  - `git branch -M main`
  - After Units 1 through 5 have content to commit: `git add . && git commit -m "feat: scaffold Anno legal and info site"` then `git push -u origin main`.
  - The remote already exists on GitHub (created by the user), so the first push wires Vercel's GitHub integration to it directly.

**Patterns to follow:**
- `/Users/veronicaminciuna/femme-facts-privacy/vercel.json` — exact shape to copy.

**Test scenarios:**
- `vercel.json` is valid JSON and matches the femme-facts shape.
- The `public/` directory exists and is empty (or contains only Unit 2+ output).

**Verification:**
- Running `vercel deploy --prebuilt=false` (or simply pushing to a Vercel-connected repo) on an empty `public/` directory produces a 404, not a build error. Configuration is correct; only content is missing.

---

- [x] **Unit 2: Design system and shared stylesheet**

**Goal:** Establish the visual foundation — palette, typography, layout primitives, nav-card pattern, header, footer — in a single shared stylesheet that all three pages consume.

**Requirements:** R5, R7

**Dependencies:** Unit 1

**Files:**
- Create: `/Users/veronicaminciuna/anno-yearly-planner/public/styles.css`

**Approach:**
- Before writing any CSS, read `/Users/veronicaminciuna/anno/` (look for `Assets.xcassets` color sets) and `/Users/veronicaminciuna/Downloads/anno.html` to verify the current palette and typography. If the values diverge from the memory snapshot (Midnight `#0F1E3D`, Cream `#F8F5EE`, Brass `#B8946A`, Fraunces, Inter), use what the source of truth says.
- Declare the palette as CSS custom properties on `:root`. Include semantic aliases (`--ink`, `--ink-soft`, `--ink-muted`, `--bg`, `--bg-elevated`, `--accent`, `--accent-soft`, `--border`) so page-level rules read clearly.
- Body sets `font-family: 'Inter', system-ui, sans-serif`. Display-serif rule (`.display`, `h1`, `.wordmark-text`, `.nav-card-title`) sets `font-family: 'Fraunces', serif` with `font-style: italic` for emphasis where the femme-facts site used `<em>`.
- Layout primitives: `header`, `main` (max-width ~720px, centered, generous vertical padding), `footer`. Soft radial background on `body::before` tinted with Brass at low opacity, matching the femme-facts ambient gradient.
- `.nav-cards` is a vertical flex stack; `.nav-card` is a flex row with `.nav-card-number` (Fraunces italic, Brass), `.nav-card-content` (title + description), and `.nav-card-arrow` (inline SVG, animates `translateX` on hover).
- Hairline borders use `rgba(184, 148, 106, 0.2)` (Brass at 20% alpha) on Cream backgrounds to keep the calm tone.
- Responsive: `clamp()` for headline sizes; `@media (max-width: 600px)` reduces padding.

**Patterns to follow:**
- `/Users/veronicaminciuna/femme-facts-privacy/public/index.html` lines 10–221 — the entire `<style>` block. Lift the structural rules; substitute the palette and font choices.

**Test scenarios:**
- Opening any HTML page that links to `styles.css` shows the correct palette in both light and a viewport-narrowed mobile width.
- Fraunces italic renders on `.display` and Inter renders on body copy. (If a font fails to load, the system fallback is acceptable but visually obvious — confirm fonts are loading from Google Fonts in DevTools.)
- No em-dashes anywhere in any selector content or pseudo-element `content:` property.

**Verification:**
- Visual inspection in a browser side-by-side with `femme-facts-privacy/public/index.html` shows the same structural shape (header → intro → nav cards → footer) with Anno's palette and typography substituted cleanly. No leftover Femme Facts rose tones, no Cormorant Garamond, no DM Sans.

---

- [x] **Unit 3: Hub page (`index.html`)**

**Goal:** The landing page that introduces the site and links to the three sections.

**Requirements:** R1, R2, R7

**Dependencies:** Unit 2

**Files:**
- Create: `/Users/veronicaminciuna/anno-yearly-planner/public/index.html`

**Approach:**
- Document `<head>` includes: charset, viewport, `<title>Anno</title>`, Google Fonts preconnect + Fraunces + Inter stylesheet, `<link rel="stylesheet" href="/styles.css">`.
- Header contains the wordmark (text-only "Anno" in Fraunces italic, with optional SVG mark if pulled from the anno project) and an `<h1>` title. The title styling can use the same display-serif treatment as the wordmark, scaled up.
- `<main>` contains an intro paragraph describing Anno in one or two calm sentences and pointing the visitor at the three sections.
- Three `<a class="nav-card">` entries numbered 01 / 02 / 03:
  - **01 — Terms of Use:** `href="https://www.apple.com/legal/internet-services/itunes/dev/stdeula/"`, `target="_blank"`, `rel="noopener noreferrer"`. Description: "Apple's standard licensed application end-user agreement."
  - **02 — Privacy Policy:** `href="/privacy"`. Description: a short calm line describing what the policy covers.
  - **03 — Contact Us:** `href="/contact"`. Description: "Get in touch for questions, support, or privacy requests."
- Footer mirrors femme-facts: centered mark (or omitted if no SVG is used) plus `© 2026 Anno. All rights reserved.` (or `© 2026 Bru-Labs. All rights reserved.` — defer to whichever attribution matches the App Store listing.)

**Patterns to follow:**
- `/Users/veronicaminciuna/femme-facts-privacy/public/index.html` lines 223–298 — the body structure.

**Test scenarios:**
- The Terms of Use card opens Apple's EULA in a new tab and does not leak the opener.
- The Privacy and Contact cards navigate to `/privacy` and `/contact` (clean URLs thanks to `vercel.json`), and locally to `privacy.html` / `contact.html` when opened with `file://`.
- Copy contains zero em-dashes. Search the rendered text for `—` and `–` before declaring done.

**Verification:**
- Opening `public/index.html` directly in a browser shows three legible nav cards on Anno-branded background with working hover states (border color shifts to Brass, arrow shifts right). Mobile width (375px) does not introduce horizontal scroll.

---

- [x] **Unit 4: Privacy Policy page (`privacy.html`)**

**Goal:** A complete Privacy Policy that accurately describes Anno's data handling.

**Requirements:** R3, R7

**Dependencies:** Unit 2 (and ideally Unit 3 so the wordmark/header pattern is settled)

**Files:**
- Create: `/Users/veronicaminciuna/anno-yearly-planner/public/privacy.html`

**Approach:**
- Re-read `/Users/veronicaminciuna/anno/` source to confirm: no analytics SDK, no third-party tracking, no account system, SwiftData persisted on-device, sync via the user's private iCloud container (`iCloud.com.brulabs.anno`). If anything in the actual codebase contradicts that, the policy follows the code, not the memory.
- Reuse the femme-facts privacy page structure as a skeleton: header, eyebrow / last-updated date, prose body with `<section>` blocks and `<h2>` headings, footer.
- Sections to cover, written in plain Anno-tone English:
  1. **What Anno is** — short framing of the app and the privacy posture.
  2. **Information we collect** — explicit "none" for personal identifiers; explain that all task / goal data lives on the device and in the user's private iCloud container, which is not accessible to Bru-Labs.
  3. **iCloud sync** — mention that sync is handled entirely by Apple's CloudKit through the user's iCloud account; Bru-Labs has no access to that data and does not operate any server-side database.
  4. **Third parties** — explicit statement: no third-party analytics, advertising, attribution, or telemetry SDKs in v1.
  5. **Children** — standard "not directed at children under 13" clause.
  6. **Your rights** — how to reach Bru-Labs about a privacy concern (`info.brulabs@gmail.com`).
  7. **Changes to this policy** — short note that the page may be updated and the date will reflect that.
  8. **Contact** — link back to `/contact`.
- "Last updated" date should be the actual deploy date, not a placeholder.

**Patterns to follow:**
- `/Users/veronicaminciuna/femme-facts-privacy/public/privacy.html` — section structure and tone calibration. Substitute every Femme Facts-specific clause with Anno's actual behavior.

**Test scenarios:**
- Every claim in the policy is true of the current Anno codebase. Spot-check at least the "no third-party SDKs" claim by grepping the Xcode project for known SDK names (Firebase, Sentry, Mixpanel, RevenueCat — RevenueCat is explicitly v2 per project memory, so v1 should be clean).
- Page renders correctly via clean URL `/privacy` after deploy.
- No em-dashes anywhere in body copy.
- Reading the page top to bottom, no clause leaks Femme Facts framing or copy.

**Verification:**
- A reader unfamiliar with Anno can finish the page and correctly answer: "What data does the app collect about me?" with "Effectively none — everything lives on my device and in my private iCloud."

---

- [x] **Unit 5: Contact page (`contact.html`)**

**Goal:** A simple Contact Us page that surfaces `info.brulabs@gmail.com` as the support and privacy contact.

**Requirements:** R4, R7

**Dependencies:** Unit 2

**Files:**
- Create: `/Users/veronicaminciuna/anno-yearly-planner/public/contact.html`

**Approach:**
- Same header / footer pattern as the other two pages.
- Body content: short calm paragraph inviting questions (support, feedback, privacy requests), then a prominent email link.
- Email rendered as a `mailto:` anchor: `<a href="mailto:info.brulabs@gmail.com">info.brulabs@gmail.com</a>`. Style it with the Brass accent and an underline so it reads as an actionable link.
- Optional secondary line acknowledging response cadence ("We read every message and reply when we can.") to set expectations without committing to an SLA.
- No HTML form, no JS, no third-party widget.

**Patterns to follow:**
- `/Users/veronicaminciuna/femme-facts-privacy/public/contact.html` — structure and tone, substituting Anno's email.

**Test scenarios:**
- Clicking the email link opens the system mail composer addressed to `info.brulabs@gmail.com`.
- The email address appears as readable text (so users can copy it manually if the `mailto:` handler is broken).
- Copy contains zero em-dashes.

**Verification:**
- The page is reachable at `/contact` after Vercel deploy with clean URLs. The email opens correctly on macOS and on iOS Safari.

---

- [x] **Unit 6: Browser verification and deploy** (deploy pending — site committed, Vercel link-up is the next manual step)

**Goal:** Confirm the three pages render correctly together and the site is deployable to Vercel.

**Requirements:** R6

**Dependencies:** Units 1–5

**Files:** None created. Verification only.

**Approach:**
- Open `public/index.html` directly in a browser. Walk all three nav-card destinations. Confirm hover, focus, and tap states.
- Repeat at mobile width (375px) and tablet width (768px).
- Push to a Vercel-connected git remote (or run `vercel deploy`) and confirm the preview URL serves all three pages and that `/privacy` and `/contact` work as clean URLs.
- Confirm Apple EULA link opens in a new tab from the deployed site.
- Confirm the `mailto:` link works from the deployed site.

**Verification:**
- A reviewer who has never seen the project can land on the deployed URL, find all three sections, and complete the "what data does Anno collect" mental model in under 30 seconds.

## Risks & Dependencies

- **Stale brand details.** The Anno project memory is 25 days old; palette and font tokens may have shifted. Mitigation: Unit 2 explicitly re-reads `anno/` and the HTML prototype before writing any CSS.
- **Privacy Policy accuracy drifting from the codebase.** If Anno later adds analytics or a third-party SDK, the policy will silently lie. Mitigation: include the "last updated" date prominently; commit to re-reviewing this site at every Anno release that touches data flow. (Operational, not in scope for this plan.)
- **Em-dash leakage.** Femme Facts copy uses em-dashes freely. Reusing structure without scrubbing copy will violate Anno's house style. Mitigation: explicit grep check in each content unit's verification.
- **Custom domain wiring.** Not in scope here, but App Store Connect will need a stable URL. Deploying to a `*.vercel.app` URL is sufficient for review; attach a custom domain post-launch.

## Documentation / Operational Notes

- The `README.md` from Unit 1 is the only documentation needed for this repo. It should answer two questions for a future visitor: "what is this site?" and "how do I deploy it?"
- The Privacy Policy URL produced by this project will need to be entered into App Store Connect when Anno is submitted. That is an operational step, not part of this plan.

## Sources & References

- Inspiration site: `/Users/veronicaminciuna/femme-facts-privacy/`
- Anno project root: `/Users/veronicaminciuna/anno/`
- Anno HTML prototype (visual/copy source): `/Users/veronicaminciuna/Downloads/anno.html`
- Anno fonts on disk: `/Users/veronicaminciuna/Downloads/Fraunces,Inter/`
- GitHub remote: `https://github.com/verospace/anno-yearly-planner.git`
- Apple standard EULA: https://www.apple.com/legal/internet-services/itunes/dev/stdeula/
- Contact email: `info.brulabs@gmail.com`
