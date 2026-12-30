---
name: website-effects
description: Apply premium website effects, transitions and UX/UI polish from a library of 1005 researched techniques. Use when building or improving a website, landing page, online shop or app UI and the user wants it to look expensive, add animations/transitions, fix generic AI-looking design, or asks for design polish, micro-interactions, hero effects, footers, buttons, tabs, cards or motion.
---

# Website Effects Library

A library of 1005 website-effect and UX/UI techniques (168 with live demos), researched from Instagram Reels by @theecommguy, @charles.unemployed and @arshan.adili. Full prompts: `references/prompts.md` in this skill, or https://github.com/qudoos35-cmd/website-effects-library (live demo: https://qudoos35-cmd.github.io/website-effects-library/).

## How to use

1. Identify the page type: agency/service site, online shop, landing page, or app UI.
2. Pick ONE hero effect only. More than one reads as a demo, not a business.
3. Add 3-5 micro-interactions (buttons, tabs, toasts, checkmarks, hover states).
4. Apply all the boring polish: spacing/leading, hierarchy, tabular numbers, alpha borders, layered shadows, concentric radius, focus rings.
5. Search `references/prompts.md` by keyword (e.g. "tab pill", "footer", "dark mode", "before / after") and apply the matching prompt exactly; replace [BRACKETS] with the project's values.
6. Do not add extra effects beyond the chosen set.

## Motion rules (always)

- 150-400ms, ease-out, never linear; exits shorter than entrances.
- Stagger list items ~50ms apart.
- Respect prefers-reduced-motion; tap targets at least 44px.
- Nothing scrolls sideways on mobile; hero sections in svh; no thin small text.
- Test on a real phone width before calling it done.

## Starter recipes

Agency/service site: fix hierarchy + enlarge CTA; open leading/spacing; before/after hero; tab-pill glide services switcher; stagger list rows 50ms; tactile buttons + learn-more arrow; checkmark draw on form success; final QA sweep.

Online shop: sticky filter chips; quick-add from grid; fly-to-cart; ratings/badges/swatches on cards; second image on hover (desktop); clear discount + total price upfront; empty states that teach.

Landing page: delete redundant eyebrows/hairlines; stagger load stalling on headline; masked text-reveal hero; number odometer (real numbers only, never invented); sticky mobile CTA; explain disabled buttons and form errors; confetti only on genuine success.

## Guardrails

- Never invent stats, reviews, prices or offers to fill a design.
- Credit the original creators when sharing the library publicly.
- One primary CTA per screen.
