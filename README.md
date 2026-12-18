<div align="center">

<img src="assets/banner.svg" alt="Website Effects Library — 58 live effects, 296 copy-paste AI prompts" width="100%"/>

# Website Effects Library

**Try 58 premium website effects live in your browser — then copy the exact prompt to build each one with an AI builder.**

[![Effects](https://img.shields.io/badge/live_effects-58-0e9f8a?style=for-the-badge)](index.html)
[![Prompts](https://img.shields.io/badge/copy--paste_prompts-296-0a2a44?style=for-the-badge)](PROMPTS.md)
[![Creators](https://img.shields.io/badge/source_creators-3-2ee6c8?style=for-the-badge)](#credits)
[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)

[▶ Live demo](https://qudoos35-cmd.github.io/website-effects-library/) · [📋 All 296 prompts](PROMPTS.md) · [📊 CSV version](prompts.csv) · [⭐ Credits](#credits)

</div>

---

## Why this exists

Great websites feel expensive because of small things: how a tab pill glides, how a button presses, how a page transition wipes. Designers share these techniques in short videos every day — but a video is hard to build from.

This library turns those techniques into two things you can actually use:

1. **A live demo** — every effect running in your browser, so you can feel the timing before you commit to it.
2. **Copy-paste prompts** — a detailed, production-minded prompt for each technique, ready for Claude, Cursor, v0 or any AI builder.

## How it works

<img src="assets/how-it-works.svg" alt="Try it live, copy the prompt, paste and build" width="100%"/>

1. Open the [live demo](https://qudoos35-cmd.github.io/website-effects-library/) (or `index.html`) and play with the effects.
2. Hit **Copy prompt** on the one you like.
3. Paste it into your AI builder, replace any `[BRACKETS]`, and ship.

## What's inside

| File | Contents |
| --- | --- |
| [`index.html`](index.html) | Interactive demo — 58 live effects, each with explanation + Copy prompt button |
| [`PROMPTS.md`](PROMPTS.md) | All 296 techniques: what it does, best used on, detailed prompt, pitfalls, source |
| [`prompts.csv`](prompts.csv) | The same library as CSV for spreadsheets and filtering |
| [`assets/`](assets/) | Banner and diagram artwork (SVG) |

## The 296 prompts, by category

| Category | Count | Category | Count |
| --- | ---: | --- | ---: |
| UX/UI tips | 34 | Motion principles | 16 |
| Transitions | 40 | Website effects | 30 |
| Design polish & details | 27 | E-commerce / collection pages | 10 |
| Landing-page unslop | 10 | Buttons | 14 |
| Components | 13 | Glass menus | 3 |
| Animation principles | 20 | Motion (app) | 7 |
| Launch checklist | 10 | Dark mode | 7 |
| Typography | 11 | Footer design | 15 |
| Unslop (AI-look fixes) | 10 | App UI decisions | 10 |
| Visual design & layout | 4 | Home-screen fixes | 10 |
| Homepage selling elements | 4 | | |

## Starter recipes

Don't use everything. Pick a combination:

- **Agency / service site** — before/after hero, tab-pill services switcher, staggered lists, tactile buttons, checkmark-draw confirmation.
- **Online shop** — sticky filter chips, quick-add from grid, fly-to-cart, ratings + badges + swatches on cards.
- **Landing page** — unslop first, masked text-reveal hero, number odometer (real numbers only), sticky mobile CTA.

**Golden rules:** one hero effect per page · micro-interactions 150–400ms, never linear · exits shorter than entrances · respect `prefers-reduced-motion` · tap targets ≥ 44px · nothing scrolls sideways on mobile.

## Credits

Techniques were researched from Instagram Reels by three creators who share their craft publicly. Summaries and prompts in this library were written from scratch; every prompt links back to its source Reel. **Go follow them.**

| Creator | Prompts | Focus |
| --- | --- | --- |
| [@theecommguy](https://www.instagram.com/theecommguy/) — David Feldman | #1–100, #219–246 | Transitions, website effects, UX/UI & e-commerce design |
| [@charles.unemployed](https://www.instagram.com/charles.unemployed/) — Charles Liu | #101–177, #247–269 | Design polish, high-craft transitions, animation principles |
| [@arshan.adili](https://www.instagram.com/arshan.adili/) | #178–218, #270–296 | Glass menus, app motion, components & buttons |

## Use it as an AI skill (Claude / ChatGPT)

- **Claude:** install [`skills/website-effects/`](skills/website-effects/SKILL.md) as a Skill — Claude then applies these techniques automatically when you build sites.
- **ChatGPT / Codex:** point your agent at this repo ([`AGENTS.md`](AGENTS.md)), or upload `PROMPTS.md` as knowledge to a Custom GPT with the SKILL.md text as instructions.
- **Any AI:** give it this link and ask it to follow the skill: `https://raw.githubusercontent.com/qudoos35-cmd/website-effects-library/main/skills/website-effects/SKILL.md`

## Contributing

Found a creator whose reels belong here, or spotted an effect that could be better? Open an issue with the source link. New batches are added as the library grows, and this repo is updated with each one.

## License

[MIT](LICENSE) — use the prompts and demo code freely, including commercially. Credit to the original creators above is appreciated.

---

<div align="center">

Maintained by **[Milltide](https://www.instagram.com/milltide/)** — digital marketing, design, ATS CVs & documentation services, UAE.

*Ship small. Learn fast. Make it feel expensive.*

</div>
