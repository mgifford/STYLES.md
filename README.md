# STYLES.md

A machine-readable style standard for human and AI collaboration.

Your style guide should be a file, not a PDF. Put it at your repo root where
every developer, reviewer, and AI coding agent can find it.

## What is STYLES.md?

STYLES.md is an open format for writing down how your project communicates —
voice, tone, design tokens, and AI agent constraints — in a single Markdown file
that both humans and machines can read, follow, and automate against.

It is part of a three-pillar ecosystem:

| Standard | Purpose |
| :--- | :--- |
| [ACCESSIBILITY.md](https://github.com/mgifford/ACCESSIBILITY.md) | Foundational inclusion requirements and contributor guardrails |
| [SUSTAINABILITY.md](https://github.com/mgifford/sustainability.md) | Environmental and compute-efficiency constraints |
| [STYLES.md](https://github.com/mgifford/STYLES.md) | Voice, design tokens, and AI agent style rules |

## Why does this exist?

In an era of AI-assisted development, a style guide that lives as a PDF or a
Figma board is invisible to the tools doing the work. STYLES.md makes your
standards explicit, version-controlled, and testable.

- **Humans** get a clear, plain-language reference at the repo root.
- **AI agents** get a machine-readable constraint file they can follow without guessing.
- **Reviewers** get a checklist they can verify in CI.

## How to replicate this

1. **Fork** this repository or copy [STYLES-template.md](./STYLES-template.md) into your project root.
2. **Choose an example** from the [examples](./examples/) folder close to your context.
3. **Customize** — replace every `[PLACEHOLDER]` with your project's real values.
4. **Connect the pillars** — add [ACCESSIBILITY.md](https://github.com/mgifford/ACCESSIBILITY.md) and [SUSTAINABILITY.md](https://github.com/mgifford/sustainability.md) for a full governance baseline.
5. **Wire it up** — reference `STYLES.md` in your `AGENTS.md` and LLM system prompts.

## Repository contents

| File / folder | Purpose |
| :--- | :--- |
| [STYLES.md](./STYLES.md) | This project's own style implementation (two-surface: site + docs) |
| [STYLES-template.md](./STYLES-template.md) | Minimal skeleton to copy and customize |
| [llms.txt](./llms.txt) | Structured index of this project's documentation for LLMs and AI crawlers |
| [examples/](./examples/) | Worked examples: formal-gov, tech-minimal, low-bandwidth, navigation-menus |
| [templates/](./templates/) | Blank scaffolds for starting from scratch |
| [_includes/components/](./_includes/components/) | Reusable Jekyll component partials used by the homepage |
| [templates/brand-pack/](./templates/brand-pack/) | Copy-ready brand portability kit: tokens, component contracts, and instruction snippets |
| [templates/brand-packs/](./templates/brand-packs/) | Multi-brand starter profiles for projects that need more than one reusable style system |
| [AGENTS.md](./AGENTS.md) | Operational instructions for AI coding agents |
| [ACCESSIBILITY.md](./ACCESSIBILITY.md) | Foundational accessibility commitment |
| [SUSTAINABILITY.md](./SUSTAINABILITY.md) | Environmental and efficiency constraints |

## GitHub Pages

This project publishes a browsable site at
[mgifford.github.io/STYLES.md](https://mgifford.github.io/STYLES.md) built with
Jekyll from `index.md`, `_layouts/`, and `assets/`.

The homepage is assembled from reusable partials in `_includes/components/` so
new sections can reuse existing layout and styling patterns.

## Brand portability

To maintain the same brand across repositories, start from
[templates/brand-pack/](./templates/brand-pack/):

1. Copy the folder into your new repository.
2. Merge `tokens.css` into your site stylesheet.
3. Add the AGENTS and STYLES snippets to enforce brand rules for humans and AI agents.
4. Keep token names and component contracts stable as your brand evolves.

For downstream adoption from another repository, copy that project's dedicated
`brand-pack/` first, then adapt values intentionally. This preserves the original
style fingerprint better than regenerating from prose alone.

## AI disclosure

This section lists every AI tool known to have contributed to this project, what it was used for, and where it operates. AI tools that were not used are not listed.

| AI tool | Role | Where it operates |
| :--- | :--- | :--- |
| GitHub Copilot (Claude Sonnet) | Used to draft and refine documentation, including this disclosure section and related `AGENTS.md` instructions | Build-time / authoring only — not present at runtime or in the browser |
| GitHub Copilot (Claude Sonnet 4.5) | Used to expand the framework section (`section-framework.html`), add sections 2.5–2.7 and section 6 to `STYLES.md`, and update `assets/css/site.css` for new layout classes | Build-time / authoring only — not present at runtime or in the browser |
| GitHub Copilot (Claude Sonnet 4.6) | Used to integrate Opquast Digital Quality presentation rules into `STYLES.md` sections 3, 4, and 7 | Build-time / authoring only — not present at runtime or in the browser |
| GitHub Copilot (Claude Sonnet 4.6) | Used to add usability heuristics section (§ 3.5) and corresponding reference to `STYLES.md` | Build-time / authoring only — not present at runtime or in the browser |
| GitHub Copilot (Claude Sonnet 4.5) | Used to add light/dark mode toggle (sun/moon icons, `localStorage` persistence, OS preference sync) to `_layouts/default.html` and `assets/css/site.css` | Build-time / authoring only — not present at runtime or in the browser |
| GitHub Copilot (Claude Sonnet 4.6) | Used to align light/dark toggle `aria-label` with the ACCESSIBILITY.md reference site and restore the AI disclosure entry that was dropped in the PR #14 merge | Build-time / authoring only — not present at runtime or in the browser |
| GitHub Copilot (Claude Sonnet 4.6) | Used to fix theme toggle button visibility by improving border contrast in `assets/css/site.css` (changed border from `var(--line)` to `var(--muted)` to meet WCAG 3:1 non-text contrast requirement) | Build-time / authoring only — not present at runtime or in the browser |
| GitHub Copilot (Claude Sonnet 4.6) | Used to create `examples/navigation-menus/README.md` synthesizing accessible, responsive navigation menu best practices from W3C WAI, NNGroup, and practitioner sources | Build-time / authoring only — not present at runtime or in the browser |
| GitHub Copilot (Claude Sonnet 4.6) | Used to add § 5.1 "Making standards LLM-ready" to `STYLES.md`, expand § 7 References with attributed LLM+design system sources, and create `llms.txt` at the repo root | Build-time / authoring only — not present at runtime or in the browser |
| GitHub Copilot (Claude Sonnet 4.6) | Used to add frontend coding conventions (code formatting, naming cases, CSS class prefixes, property order) to `examples/tech-minimal/STYLES.md`, `examples/navigation-menus/README.md`, and `examples/formal-gov/STYLES.md` | Build-time / authoring only — not present at runtime or in the browser |
| Claude Code (Claude) | Used to repair dead links and fix the link and plain-language checks in `.github/` | Build-time / authoring only — not present at runtime or in the browser |
| Claude Code (Claude) | Used to give the examples and templates index pages working addresses and to replace unlabeled checkboxes in `examples/navigation-menus/README.md` with a plain list | Build-time / authoring only — not present at runtime or in the browser |
| GitHub Copilot (Claude Sonnet 4.6) | Used to research and document the comparison between STYLES.md and DESIGN.md (Google Labs), and add the "Comparison with DESIGN.md" section and recommendation to `README.md` | Build-time / authoring only — not present at runtime or in the browser |
| Claude Code (Claude) | Used to replace the Pa11y scan with an axe-core site check in `.github/workflows/accessibility-scan.yml` and update `ACCESSIBILITY.md` to match | Build-time / authoring only — not present at runtime or in the browser |

**Runtime AI:** No AI model runs at runtime. This project is a static documentation site served by GitHub Pages. No server-side or client-side AI inference occurs when the site is loaded.

**Browser-based AI:** No browser-based AI is enabled. The site contains no JavaScript that invokes an AI API, no on-device model, and no AI-powered browser extension is required or assumed.

**How to keep this current:** When an AI tool contributes a change, the contributor (human or AI agent) must update this table. See `AGENTS.md` for the AI disclosure requirement that governs this section.

## Comparison with DESIGN.md

[DESIGN.md](https://github.com/google-labs-code/design.md) is a Google Labs format for encoding visual identity as a machine-readable file so that AI coding agents can generate consistent UI. It combines YAML front matter (structured design tokens) with Markdown prose sections (brand rationale). It ships with an npm CLI for linting, diffing, and exporting tokens.

STYLES.md and DESIGN.md address overlapping problems from different angles. The table below documents the key differences.

| Dimension | STYLES.md | DESIGN.md |
| :--- | :--- | :--- |
| **Primary purpose** | Broad style governance: voice, content, design, accessibility, sustainability, and AI agent constraints | Narrow visual identity: design tokens and rationale for AI-generated UI |
| **Token format** | CSS custom properties documented in Markdown tables | Typed YAML front matter (`colors`, `typography`, `rounded`, `spacing`, `components`) |
| **Token interoperability** | Standalone CSS; no export tooling | Exports to Tailwind theme config and W3C DTCG `tokens.json` |
| **CLI tooling** | None | `npx @google/design.md lint`, `diff`, `export`, `spec` |
| **Voice and content rules** | Yes — plain language, grammar, spelling, citation, document types | None |
| **Accessibility** | Full pillar via [ACCESSIBILITY.md](./ACCESSIBILITY.md); integrated constraints throughout | WCAG contrast-ratio linting in CLI only |
| **Sustainability** | Full pillar via [SUSTAINABILITY.md](./SUSTAINABILITY.md) | None |
| **AI agent behavioral constraints** | Yes — explicit guardrails in [AGENTS.md](./AGENTS.md) and § 5 of STYLES.md | No — the file is consumed as design context, not as agent behavioral rules |
| **Component tokens** | Prose-based component contracts | Typed `components` map with token references (`{colors.primary}`) |
| **Governance model** | Three-pillar ecosystem (accessibility, sustainability, style) | Single file; spec is currently in alpha |
| **Maturity** | Production use across repos | Alpha; spec and CLI under active development |

### Where they overlap

Both formats share a core insight: style guidance that lives as a readable, version-controlled file is more useful than a PDF or a Figma board that agents cannot access. Both encourage pairing tokens with prose rationale so that the *why* is preserved alongside the *what*.

### Recommendation

Use both formats together. They are complementary, not competing.

- **Use DESIGN.md** for the visual identity layer — precise color, typography, spacing, and component tokens that AI coding tools (IDE agents, Stitch, etc.) can consume directly. Its typed YAML tokens, linter, and export commands make it the right choice for design-system-to-code workflows.
- **Use STYLES.md** for the governance layer — voice, tone, plain language, accessibility, sustainability, and agent behavioral constraints. These concerns apply across documentation and code, not just to visual output.

A project using both would place `DESIGN.md` at the repo root for visual tokens and `STYLES.md` alongside it for writing and governance standards. Reference both in `AGENTS.md` and in LLM system prompts so agents know which file governs which decisions. For projects that adopt DESIGN.md, the `components` section in DESIGN.md can replace or complement the component contracts described in § 5.1 of STYLES.md, as both serve the same goal of giving agents explicit, machine-parseable component rules.

## Related projects

- [ACCESSIBILITY.md](https://github.com/mgifford/ACCESSIBILITY.md)
- [SUSTAINABILITY.md](https://github.com/mgifford/sustainability.md)
- [AGENTS.md](https://agents.md)
- [DESIGN.md](https://github.com/google-labs-code/design.md) — Google Labs format for visual identity tokens
