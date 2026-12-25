---
name: design-inspiration-index
description: Inspiration for a UI, saying which curated gallery, registry or MCP server to pull references from. Use when you need visual references before designing a hero, landing page, navbar, CTA, motion idea, brand or rebrand, component or icon.
---

# Design inspiration index

A retrieval map: "I need inspiration for X, so go to source Y." It is an index of public galleries and registries, not a design authority; once you have references, build with the `ui` skill and check the result with `anti-slop`. Per-site detail (access, format, filters, retrieval tips) is in `references/galleries.md`. Design engineers whose sites and open-source work are worth studying: `references/people.md`.

## When you need X, go to Y

| You need | Go to | Notes |
|---|---|---|
| A complete website to admire (broad taste input) | collected.li (shuffle), siteofsites.co (filterable), unmatchedstyle.com (editorial), recent.design (daily) | collected shows 8 random sites; siteofsites filters by platform; unmatchedstyle has trend articles |
| A hero or full-page layout | landing.love (motion), craftwork.design/inspiration/websites (broad) | landing.love records full-page video |
| A landing page in motion | landing.love | filter by the GSAP, WebGL or ThreeJS collections |
| A SaaS marketing site or one SaaS page type | saaspo.com | filter by page type (pricing, features) and industry |
| A pricing page | saaspo.com (page type) and cta.gallery (the CTA block) | |
| A navbar, header or mega menu | navbar.gallery | filter by sticky, mega menu, sidebar, full-screen |
| A call to action, signup or newsletter block | cta.gallery | filter by industry and by button, form, newsletter, modal |
| A motion or micro-interaction idea | 60fps.design (the motion), designspells.com (the idea and why) | designspells explains one delightful detail, mobile and desktop |
| A delightful detail, easter egg or "magic" touch | designspells.com | tags: easter egg, confetti, transition, 404 |
| Real product UI: page types, flows, UX patterns (web) | refero.design | filter by page type, flow, pattern, element or font; has an optional MCP server |
| OG images, App Store screenshots, app icons | recent.design | dedicated tabs few others have |
| A logo, brand identity or rebrand | rebrand.gallery | the only branding source here |
| How to build or name a UI component | component.gallery | cross-system reference with name aliases (Accordion = Collapse = Disclosure) |
| Component code to drop in (React) | shadcn/ui, mapcn (maps) | start with what the project already uses |
| Pre-built app blocks (forms, auth, sidebars, tables) | blocks.so | free, copy and paste |
| Pre-built marketing and landing blocks | tailark.com (curated), shadcnblocks.com (large, freemium), shadcnspace.com | freemium |
| A complex composite widget (Gantt, Kanban, editor, table) | kibo-ui.com | free, shadcn CLI registry |
| Animated component or micro-interaction code | smoothui.dev, ui-layouts.com | Motion or GSAP based |
| Theme generation for shadcn | shadcnstudio.com | free community tier |
| A retro or pixel-art look | 8bitcn.com | shadcn restyle, niche by design |
| Accessible components on React Aria (not Radix) | intentui.com | does not mix cleanly with Radix-based shadcn |
| A component kit matched to the product's tone | bencho.dev (playful, consumer), design.how (general purpose), coss.com/ui (work, enterprise) | one kit per product; take its real code and states, restyle to the project's tokens |
| An icon or SVG | hugeicons.com (playful: filled, rounded), phosphoricons.com (work, enterprise), reicon.dev, react-icons, lucide.dev | choose by the product's tone; Lucide is the shadcn default, so `anti-slop` tell 10 flags it unless the project chose it; react-icons bundles many sets including brand logos; Reicon has outline and filled; Hugeicons is freemium |
| Mobile app flows and screens | Mobbin | login required; use its MCP server if you have it, otherwise the site |
| A famous brand's design system written out | the awesome-design-md repo (github.com/VoltAgent/awesome-design-md) | read two or three before defining a design language |
| A named UX principle for a review finding | lawsofux.com | cite the law by name: Fitts, Hick, Jakob, Peak-End |
| Component search or generated UI variants | 21st.dev | search before hand-writing novel UI |

Free component libraries that ship their own registry are worth checking before you write a block by hand. Adapt anything you import to the project's tokens and accessibility rules.

## Mobbin and Refero: optional MCP servers

Both need a login and are best queried through an MCP server if you have one connected. Mobbin exposes screen, flow and section search; Refero's server is at `https://api.refero.design/mcp` (docs: https://doc.refero.design/mcp/getting-started) and returns real product screens. If you have neither, browse the sites by hand. Do not scrape.

## Access cheat sheet

Verify before relying; sites change.

- Open and free, no login: landing.love, navbar.gallery, cta.gallery, 60fps.design, collected.li, siteofsites.co, unmatchedstyle.com, recent.design, designspells.com, lucide.dev, reicon.dev, phosphoricons.com, component.gallery, saaspo.com.
- Freemium (browse free, pay for assets or the full library): craftwork.design, rebrand.gallery, hugeicons.com, refero.design.
- Login or MCP: Mobbin, refero.design.

Several of these (saaspo.com, component.gallery, landing.love, designspells.com) block automated fetches with a 403 or 429 but open fine in a normal browser. godly.website now redirects to recent.design. To pull from a blocked site programmatically, drive a real browser (for example with a Playwright MCP, if installed) rather than a plain HTTP fetch.
