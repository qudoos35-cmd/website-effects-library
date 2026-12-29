# Website Effects Prompt Library — 908 techniques

Copy any prompt into your AI builder (Claude, Cursor, v0...). Techniques researched from Instagram Reels by @theecommguy, @charles.unemployed and @arshan.adili; summaries and prompts written for this library.

## 1 · Dark-mode wipe

**Category:** Transitions

**What it does (plain English):** Switching theme spreads from the toggle like ink, instead of the whole page flashing.

**Best used on:** Header theme toggle, any site with light/dark mode

**Copy-paste prompt (replace [BRACKETS]):** When I click the theme toggle in [header], animate the new theme as a circular wipe that starts exactly at the toggle button and expands to cover the screen in about 500-700ms with a soft ease-out. Use the View Transitions API if available, with a clean instant-switch fallback. The toggle icon should morph sun/moon during the wipe. Text must stay readable at every moment and the page must not scroll, jump, or reload. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Flash of wrong theme on load; wipe starting from screen centre instead of the button.

**Source reel:** @theecommguy — 10 more high-craft transitions
(16 Dec 2026)

## 2 · Number odometer

**Category:** Transitions

**What it does (plain English):** Stats count by rolling each digit into place like a mechanical counter, not swapping numbers.

**Best used on:** Stats band, pricing, dashboard counters, cart totals

**Copy-paste prompt (replace [BRACKETS]):** Animate the numbers in [stats section] like an odometer: each digit rolls vertically into its final value, digits finish left-to-right with a tiny stagger, total duration 800-1200ms, ease-out so it settles gently. Trigger once when the section scrolls into view. Keep commas/decimals fixed in place, use tabular numbers so width never changes, and show the final value immediately if the user prefers reduced motion. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Layout shift from changing digit widths; counting again on every scroll.

**Source reel:** @theecommguy — 10 more high-craft transitions
(16 Dec 2026)

## 3 · Text decode

**Category:** Transitions

**What it does (plain English):** Headline letters scramble through random characters, then resolve into the real words.

**Best used on:** Hero headline, section titles, launch/coming-soon pages

**Copy-paste prompt (replace [BRACKETS]):** Add a text-decode effect to [hero headline]: on load, letters scramble through random characters and resolve left-to-right into the real headline over 900-1200ms. Keep spaces and punctuation fixed, keep the headline's final size from the first frame so nothing shifts, and run it once only. Screen readers must read the real headline once, not the scrambled text (use aria-label). Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Running on every headline; scrambling so long it delays reading the message.

**Source reel:** @theecommguy — 10 more high-craft transitions
(16 Dec 2026)

## 4 · Drag lift

**Category:** Transitions

**What it does (plain English):** A dragged card lifts off the list, its shadow grows, and other items part to show where it will land.

**Best used on:** Kanban boards, reorderable lists, playlists, task lists

**Copy-paste prompt (replace [BRACKETS]):** Make items in [list/board] draggable to reorder: on pick-up the card scales to about 1.03, lifts with a deeper soft shadow, and follows the pointer with slight lag/spring. The other items smoothly part to open a gap at the drop position. On release it settles into place with a short spring, no bounce overshoot. Support keyboard reordering (focus, arrow keys, Enter to drop) and touch drag without scrolling the page. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Drag fighting with page scroll on mobile; no keyboard alternative.

**Source reel:** @theecommguy — 10 more high-craft transitions
(16 Dec 2026)

## 5 · Avatar fan-out

**Category:** Transitions

**What it does (plain English):** A stack of overlapping profile photos spreads apart on hover to show each person.

**Best used on:** Team section, testimonial/social-proof strip, 'joined by' row

**Copy-paste prompt (replace [BRACKETS]):** In [social-proof row], show [5] overlapping circular avatars. On hover or keyboard focus, fan them apart smoothly (200-300ms, gentle spring) so every face is fully visible, with name/role tooltip on the hovered one. On touch devices, tapping toggles the fan. The row must reserve its full expanded width so surrounding text never moves. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Hover-only with no tap/focus path; row pushing other content sideways.

**Source reel:** @theecommguy — 10 more high-craft transitions
(16 Dec 2026)

## 6 · Toast stack

**Category:** Transitions

**What it does (plain English):** Multiple notifications pile into a neat stack and expand on hover instead of covering the screen.

**Best used on:** Form success messages, cart confirmations, app notifications

**Copy-paste prompt (replace [BRACKETS]):** Build a toast system for [site/app]: new toasts slide in at [bottom-right], older ones compress behind into a visible stack (slightly scaled and offset). Hovering or focusing the stack expands it so each toast is readable; each has a close button and auto-dismisses after 5s, pausing while hovered. Limit to 3 visible, queue the rest. Announce toasts politely to screen readers (aria-live) without stealing focus. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Toasts covering the buy/checkout button on mobile; auto-dismiss too fast to read.

**Source reel:** @theecommguy — 10 more high-craft transitions
(16 Dec 2026)

## 7 · Swipe actions

**Category:** Transitions

**What it does (plain English):** Swiping a row sideways reveals actions (archive, delete) that stretch in behind it.

**Best used on:** Inbox/message lists, cart items, admin lists on mobile

**Copy-paste prompt (replace [BRACKETS]):** Add swipe actions to rows in [list]: swiping left slides the row and reveals [Archive] and [Delete] buttons that stretch/grow in behind it, snapping open past a threshold and springing closed otherwise. A full swipe can trigger the primary action only with an Undo toast. Buttons must also be reachable by tap/keyboard without swiping, and vertical scrolling must never trigger the swipe. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Hidden actions nobody discovers; accidental deletes with no undo.

**Source reel:** @theecommguy — 10 more high-craft transitions
(16 Dec 2026)

## 8 · Checkmark draw

**Category:** Transitions

**What it does (plain English):** On success, a circle closes and the tick draws itself, confirming completion.

**Best used on:** Form submit success, order confirmation, onboarding steps

**Copy-paste prompt (replace [BRACKETS]):** On successful [form/order], show a success state where a circle stroke draws closed, then the checkmark draws itself inside it, total 600-800ms with ease-out, followed by the success message fading in. Replace the button content in place so the layout does not jump. Keep the message as real text for screen readers, not only the animation. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Animation replaying on every render; success shown before the server confirms.

**Source reel:** @theecommguy — 10 more high-craft transitions
(16 Dec 2026)

## 9 · Carousel depth

**Category:** Transitions

**What it does (plain English):** Side cards in a carousel shrink and blur slightly; the centre card stays sharp and largest.

**Best used on:** Testimonials, product gallery, portfolio slider

**Copy-paste prompt (replace [BRACKETS]):** Build a carousel for [testimonials/products] where the centre card is full size and sharp, side cards scale to about 0.88 and blur 2-3px with reduced opacity. Moving between cards animates 350-450ms with ease-out; support swipe, arrows, dots, and keyboard arrows. Only the centre card's links/buttons are focusable. Pause any auto-play on hover/focus and never auto-play with reduced motion. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Blur making side-card text look broken; auto-play moving while user reads.

**Source reel:** @theecommguy — 10 more high-craft transitions
(16 Dec 2026)

## 10 · Delete collapse

**Category:** Transitions

**What it does (plain English):** Deleting a row folds it away smoothly and the list closes the gap, with Undo.

**Best used on:** Cart items, saved items, admin tables, to-do lists

**Copy-paste prompt (replace [BRACKETS]):** When an item in [list/cart] is deleted, fade and collapse its height to zero over 250-350ms while items below slide up to close the gap — no sudden jump. Show an Undo toast for at least 5 seconds that restores the item in its original position. Update totals/counts at the same time. If the list becomes empty, show a helpful empty state with a next action. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Deleting instantly with no undo; totals updating late or not at all.

**Source reel:** @theecommguy — 10 more high-craft transitions
(16 Dec 2026)

## 11 · Toggle squash

**Category:** Transitions

**What it does (plain English):** A switch knob stretches as it slides, then lands round — small physical detail that feels premium.

**Best used on:** Settings toggles, pricing monthly/yearly switch, filters

**Copy-paste prompt (replace [BRACKETS]):** Style the toggle in [settings/pricing] so the knob stretches horizontally as it slides (squash-and-stretch) and settles back to a perfect circle at the end, 250-350ms with a soft spring, slight overshoot only. Colour of the track cross-fades at the same time. It must work as a real switch: keyboard Space/Enter, visible focus ring, aria-checked state, and a text label that does not rely on colour alone. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Overshoot so big it looks cartoonish; toggle too small to tap (min 44px target).

**Source reel:** @theecommguy — 10 high-craft transitions
(15 Dec 2026)

## 12 · Hold to confirm

**Category:** Transitions

**What it does (plain English):** Dangerous actions need a press-and-hold; releasing early drains the progress back. Safer than a popup.

**Best used on:** Delete account, cancel order, destructive admin actions

**Copy-paste prompt (replace [BRACKETS]):** For [delete/cancel action], replace the confirm popup with hold-to-confirm: pressing and holding the button fills it with colour/progress over about 1.2 seconds; completing the hold triggers the action, releasing early drains the fill back smoothly and cancels. Show helper text 'Press and hold to confirm'. Provide an accessible alternative for keyboard/switch users (e.g. type-to-confirm or a standard confirm dialog). Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Using it for normal actions (annoying); no alternative for users who cannot hold.

**Source reel:** @theecommguy — 10 high-craft transitions
(15 Dec 2026)

## 13 · Magnetic button

**Category:** Transitions

**What it does (plain English):** The main button leans toward the cursor as it approaches; the label leans a little further.

**Best used on:** Hero CTA, premium landing pages (desktop only)

**Copy-paste prompt (replace [BRACKETS]):** Add a magnetic effect to the main CTA in [hero]: when the cursor comes within about 80px, the button translates toward it by up to 6-8px with spring smoothing, and the label moves slightly more for depth. On mouse-leave it springs back to centre. Desktop pointer only — disable on touch and with reduced motion. The button must stay fully clickable and never move away from the cursor. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Button dodging clicks; applying it to every button on the page.

**Source reel:** @theecommguy — 10 high-craft transitions
(15 Dec 2026)

## 14 · Tab pill glide

**Category:** Transitions

**What it does (plain English):** The highlight pill behind tabs stretches — front edge moves first, back edge catches up.

**Best used on:** Pricing tabs, category filters, dashboard tabs

**Copy-paste prompt (replace [BRACKETS]):** Build tabs for [section] with a sliding pill behind the active label: when switching, the pill's leading edge moves first and the trailing edge catches up, giving a stretchy glide of 300-400ms. Content below cross-fades or slides a few px in the direction of travel. Full keyboard support: arrow keys move between tabs, focus ring visible, aria-selected correct. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Pill covering label text contrast; content height jumping between tabs.

**Source reel:** @theecommguy — 10 high-craft transitions
(15 Dec 2026)

## 15 · Skeleton handoff

**Category:** Transitions

**What it does (plain English):** Loading placeholder shimmer itself reveals the real content — no hard swap or flash.

**Best used on:** Product grids, dashboards, any data that loads after the page

**Copy-paste prompt (replace [BRACKETS]):** While [products/data] load, show skeleton placeholders that match the final layout's exact sizes. When data arrives, cross-fade each skeleton into its real content (200-300ms, slight stagger) instead of a hard swap. Reserve image aspect-ratio boxes so nothing shifts. If loading takes over 3 seconds show a short status message; if it fails show a retry, not an endless shimmer. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Skeletons a different size from real content causing layout shift.

**Source reel:** @theecommguy — 10 high-craft transitions
(15 Dec 2026)

## 16 · Button to progress

**Category:** Transitions

**What it does (plain English):** The submit button itself becomes the progress bar, then turns back with a result.

**Best used on:** Checkout/pay buttons, upload, form submit

**Copy-paste prompt (replace [BRACKETS]):** On submit of [form/checkout], morph the button into a progress bar: it keeps its position, label changes to [Processing...], and a fill sweeps across showing real progress if available (otherwise an indeterminate sweep). On success it shows a checkmark + [Done]; on failure it shakes lightly, returns to normal, and shows the error next to the form. Disable double-submit while processing but keep the button's size fixed so layout never moves. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Fake progress that finishes before the real action; user stuck with no error path.

**Source reel:** @theecommguy — 10 high-craft transitions
(15 Dec 2026)

## 17 · Origin-aware menu

**Category:** Transitions

**What it does (plain English):** Menus grow out of the button you clicked, so users see where they came from.

**Best used on:** Dropdowns, profile menus, mobile nav, popovers

**Copy-paste prompt (replace [BRACKETS]):** Make the menu in [header/profile] origin-aware: it scales/fades in from the exact corner of the button that opened it (transform-origin at the trigger), 180-250ms ease-out, and closes back into the same point. Clicking outside or pressing Esc closes it and returns focus to the button. On mobile it becomes a full-width sheet sliding from the bottom instead. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Menu scaling from screen centre; focus lost after closing.

**Source reel:** @theecommguy — 10 high-craft transitions
(15 Dec 2026)

## 18 · Search expand

**Category:** Transitions

**What it does (plain English):** The search icon unrolls into a full input field and slides aside, keeping context.

**Best used on:** Header search, shop/catalogue search

**Copy-paste prompt (replace [BRACKETS]):** In [header], show search as an icon button; clicking it expands it into a full input field (width animates 250-350ms ease-out) with the icon sliding to the left inside the field and a close (x) appearing. Auto-focus the input, Esc closes and returns focus to the icon. On mobile, expand to a full-width bar under the header. Keep the header height fixed so the page does not jump. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Expansion pushing nav items off-screen; input not focused after opening.

**Source reel:** @theecommguy — 10 high-craft transitions
(15 Dec 2026)

## 19 · Velocity tilt

**Category:** Transitions

**What it does (plain English):** A dragged element tilts/swings based on how fast you drag it, like it has weight.

**Best used on:** Draggable cards, chat bubbles, playful product cards

**Copy-paste prompt (replace [BRACKETS]):** When dragging [card/bubble], tilt it based on horizontal drag velocity: fast movement tilts up to about 8-10 degrees, slowing down eases it back to level with spring physics, like a hanging sign. Rotation origin at the top centre. Cap the tilt, smooth it so it never jitters, and disable with reduced motion. Dragging must still work precisely — tilt is visual only. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Tilt making drop position hard to judge; jitter from unsmoothed velocity.

**Source reel:** @theecommguy — 10 high-craft transitions
(15 Dec 2026)

## 20 · Liquid heart

**Category:** Transitions

**What it does (plain English):** Like/favourite heart fills like a glass of liquid, sloshes, then settles.

**Best used on:** Wishlist/favourite buttons, like buttons, reactions

**Copy-paste prompt (replace [BRACKETS]):** Animate the favourite heart on [product cards]: on tap, liquid rises inside the heart outline like filling a glass, surface sloshes slightly, then settles full in brand colour over 500-700ms, with a tiny scale pop at the end. Tapping again drains it. State must be clear without animation too (filled vs outline + aria-pressed + label 'Saved'/'Save'). Keep the tap target at least 44px. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Cute animation but unclear saved state; heart too small to tap accurately.

**Source reel:** @theecommguy — 10 high-craft transitions
(15 Dec 2026)

## 21 · Sticky action bar

**Category:** UX/UI Tips

**What it does (plain English):** The main action (Add to cart / Book / Enquire) stays visible while scrolling long pages.

**Best used on:** Product pages, service pages, long landing pages

**Copy-paste prompt (replace [BRACKETS]):** Add a sticky action bar to [product/service page]: when the main [Add to cart / Enquire] button scrolls out of view, a slim bar slides in at [bottom on mobile / top under header on desktop] showing thumbnail, name, price, and the same action button. It hides again when the original button or footer is visible. It must not cover content (add page padding), must respect phone safe-area, and the button does exactly the same action. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Bar covering footer links or chat widget; two different prices/actions shown.

**Source reel:** @theecommguy — 10 design tips for better UX/UI
(13 Dec 2026)

## 22 · One primary button

**Category:** UX/UI Tips

**What it does (plain English):** Each screen has one obvious main action; everything else looks secondary.

**Best used on:** Every page, especially hero, pricing, checkout

**Copy-paste prompt (replace [BRACKETS]):** Audit [page] so there is exactly one primary button per screen/section: solid brand colour, strongest contrast, verb-led label like [Get my quote]. All other actions become outline or text buttons. If two actions compete (e.g. Call vs WhatsApp), make the one most users should take primary and demote the other. Keep button sizes and corner radius consistent across the site. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Five equally loud buttons; primary colour also used for decoration.

**Source reel:** @theecommguy — 10 design tips for better UX/UI
(13 Dec 2026)

## 23 · Total price upfront

**Category:** UX/UI Tips

**What it does (plain English):** Show the full price including fees/delivery early — no surprises at checkout.

**Best used on:** Pricing, checkout, booking, service quotes

**Copy-paste prompt (replace [BRACKETS]):** On [pricing/checkout], show the total price upfront wherever a price appears: item + delivery + fees + taxes, with a small breakdown line underneath. If the total depends on options, update it live as options change and label it 'Total'. Never reveal a new mandatory charge for the first time on the final step. In the UAE context, state clearly whether VAT is included. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** 'From' prices that double at checkout; VAT status unclear.

**Source reel:** @theecommguy — 10 design tips for better UX/UI
(13 Dec 2026)

## 24 · Live preview

**Category:** UX/UI Tips

**What it does (plain English):** Users see their choices applied instantly — colour, text, design — before buying.

**Best used on:** Wedding cards, logo/design services, product customisers, CV builder

**Copy-paste prompt (replace [BRACKETS]):** Add a live preview to [customiser/form]: every change (text, colour, style, photo) updates the preview instantly without a reload or 'Apply' button. Keep the preview visible while editing (sticky on desktop, collapsible on mobile). Show a realistic mockup (e.g. card on a phone) and let users zoom. Debounce heavy updates so typing stays smooth. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Preview lagging or resetting; preview hidden below the form on mobile.

**Source reel:** @theecommguy — 10 design tips for better UX/UI
(13 Dec 2026)

## 25 · Forgiving search

**Category:** UX/UI Tips

**What it does (plain English):** Search understands typos and synonyms, and never dead-ends on 'no results'.

**Best used on:** Shop search, blog, help centre, directory

**Copy-paste prompt (replace [BRACKETS]):** Make search on [site] forgiving: tolerate typos (fuzzy matching), understand synonyms (e.g. 'CV' = 'resume', 'logo' = 'branding'), suggest completions as the user types, and rank by relevance. On zero results, show 'Did you mean...?', closest matches, and popular categories — never a blank dead end. Show result count and keep the query editable. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Exact-match-only search; no-results page with no next step.

**Source reel:** @theecommguy — 10 design tips for better UX/UI
(13 Dec 2026)

## 26 · Icons need labels

**Category:** UX/UI Tips

**What it does (plain English):** Icons alone are guesswork — pair every icon with a short text label.

**Best used on:** Navigation, toolbars, feature lists, dashboard menus

**Copy-paste prompt (replace [BRACKETS]):** Review [navigation/toolbar]: every icon gets a short visible text label underneath or beside it (e.g. cart icon + 'Cart'). Keep labels to 1-2 words, same style throughout. Tooltips alone are not enough because touch users never see them. Decorative icons next to headings can stay label-free if the heading already says it. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Icon-only nav users must guess; inconsistent icon styles.

**Source reel:** @theecommguy — 10 design tips for better UX/UI
(13 Dec 2026)

## 27 · Inline validation

**Category:** UX/UI Tips

**What it does (plain English):** Form errors appear next to the field as you finish it, not after submitting everything.

**Best used on:** Contact forms, checkout, signup, quote forms

**Copy-paste prompt (replace [BRACKETS]):** Add inline validation to [form]: when a user leaves a field, check it immediately and show a specific message under that field ('Enter a valid UAE mobile number, e.g. 05x xxx xxxx') with a red border and icon; correct fields get a subtle green tick. Validate on blur, re-validate as they fix it, and on submit move focus to the first error with a summary at top. Never clear what the user typed. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Error only after submit; vague 'invalid input' messages; clearing the form.

**Source reel:** @theecommguy — 10 design tips for better UX/UI
(13 Dec 2026)

## 28 · Address autocomplete

**Category:** UX/UI Tips

**What it does (plain English):** Typing an address suggests full addresses; picking one fills city/area fields.

**Best used on:** Checkout, delivery, booking forms (UAE areas/buildings)

**Copy-paste prompt (replace [BRACKETS]):** Add address autocomplete to [checkout/delivery form]: as the user types, suggest matching addresses/areas; selecting one fills street, area, city, and emirate fields, which stay editable. Support UAE formats (building, area, landmark) since postcodes are not standard here. Always allow fully manual entry if suggestions fail, and do not block checkout on autocomplete errors. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Forcing a suggestion that does not match; postcode required in UAE.

**Source reel:** @theecommguy — 10 design tips for better UX/UI
(13 Dec 2026)

## 29 · Smart defaults

**Category:** UX/UI Tips

**What it does (plain English):** Pre-fill the most common choice so most users just confirm instead of deciding.

**Best used on:** Forms, filters, booking, settings

**Copy-paste prompt (replace [BRACKETS]):** Set smart defaults on [form/filters]: pre-select the most common option (e.g. country = UAE, delivery = standard, quantity = 1, date = next available), pre-fill known user details, and remember last choices. Defaults must be clearly visible and easy to change, and never pre-tick marketing consent or paid extras. Measure: most users should be able to submit changing nothing except their own details. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Pre-ticked paid extras/consent; defaults that are wrong for most users.

**Source reel:** @theecommguy — 10 design tips for better UX/UI
(13 Dec 2026)

## 30 · Recently viewed

**Category:** UX/UI Tips

**What it does (plain English):** Show items the user looked at earlier so they can jump back without searching again.

**Best used on:** Shops, listings, portfolio/service pages

**Copy-paste prompt (replace [BRACKETS]):** Add a 'Recently viewed' strip to [shop/site]: remember the last [8] products/pages viewed (local storage for guests, account for logged-in), show them on the homepage and product pages with image, name, and price, most recent first, excluding the current item. Provide a clear/remove option. It must load instantly and not slow the page. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Showing the current item in its own strip; strip pushing main content down late (layout shift).

**Source reel:** @theecommguy — 10 design tips for better UX/UI
(13 Dec 2026)

## 31 · Exploded view

**Category:** Website Effects

**What it does (plain English):** Scrolling pulls a product apart into labelled layers, then it snaps back together.

**Best used on:** Product hero for gadgets, packaging, layered services

**Copy-paste prompt (replace [BRACKETS]):** Build a scroll-driven exploded view for [product] in [hero section]: as the user scrolls, the product image/model separates into [4-6] labelled layers that drift apart with leader lines and short labels, then reassemble at the end of the section. Pin the section during the animation, keep total scroll length under about 2 screens, and provide a static labelled diagram fallback for mobile and reduced motion. Labels must stay readable and never overlap the product. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Huge 3D files slowing load; labels unreadable on mobile; scroll hijacking.

**Source reel:** @theecommguy — 10 website effects
(7 Dec 2026)

## 32 · Before / after hero

**Category:** Website Effects

**What it does (plain English):** Dragging a divider wipes between two versions — perfect for transformations.

**Best used on:** Design/CV/photo services, renovation, makeovers, redesigns

**Copy-paste prompt (replace [BRACKETS]):** Build a before/after hero for [service]: two aligned images (before = dull/old, after = polished/new) with a draggable vertical divider; dragging wipes between them in real time. Add small 'Before'/'After' labels, start at 50%, support touch drag and keyboard arrows on the handle, and hint with a one-time gentle nudge animation. Images must be same size/crop so the wipe lines up exactly. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Misaligned images making the wipe look broken; handle too small on mobile.

**Source reel:** @theecommguy — 10 website effects
(7 Dec 2026)

## 33 · Liquid distortion

**Category:** Website Effects

**What it does (plain English):** Sections ripple and melt into each other on scroll, then snap back sharp.

**Best used on:** Creative/agency landing pages, campaign microsites

**Copy-paste prompt (replace [BRACKETS]):** Add a liquid distortion transition between [hero] and [next section]: on scroll, the boundary ripples like liquid and the outgoing section melts/distorts briefly, then everything snaps back to sharp, readable content. Keep the effect under about 600ms, never distort body text while it is being read, and disable entirely with reduced motion or on low-end devices (detect and fall back to a clean fade). Test performance — target smooth 60fps. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Distorted text hurting readability; heavy WebGL draining mobile battery.

**Source reel:** @theecommguy — 10 website effects
(7 Dec 2026)

## 34 · Particle portrait

**Category:** Website Effects

**What it does (plain English):** A photo becomes thousands of tiny 3D points that react to the cursor.

**Best used on:** About/team hero, creative portfolios, event pages

**Copy-paste prompt (replace [BRACKETS]):** Turn [portrait/hero image] into a particle portrait: sample the image into thousands of small points that form the picture, gently dispersing near the cursor and springing back when it moves away. Keep the face/subject recognisable at rest, cap particle count for performance (fewer on mobile), pause when off-screen, and show the normal photo as fallback for reduced motion / no WebGL. The real photo must still be available for accessibility (alt text). Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Unrecognisable face; fan-spinning GPU use; no fallback image.

**Source reel:** @theecommguy — 10 website effects
(7 Dec 2026)

## 35 · Dither explosion

**Category:** Website Effects

**What it does (plain English):** An image made of tiny dots bursts into streaks of light as you scroll.

**Best used on:** Campaign heroes, product launches, editorial features

**Copy-paste prompt (replace [BRACKETS]):** Create a dither explosion for [hero image]: render it as tiny dots (halftone/dither style); on scroll the dots burst outward into light streaks and the section transitions to [next content], then reverses cleanly scrolling back up. Keep headline text outside the effect so it stays sharp. Provide a static image fallback for reduced motion and ensure the page is fully usable if the effect fails to load. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Effect hiding the product/message; scroll direction confusion.

**Source reel:** @theecommguy — 10 website effects
(7 Dec 2026)

## 36 · Magnetic type

**Category:** Website Effects

**What it does (plain English):** Headline letters push away from the cursor, then spring back into place.

**Best used on:** Playful hero headlines, creative/agency sites

**Copy-paste prompt (replace [BRACKETS]):** Make [hero headline] magnetic type: individual letters push away from the cursor within a radius of about 100px, with spring physics so they wobble slightly and settle back into perfect alignment when the cursor leaves. The headline must be fully readable at rest and selectable/accessible as normal text (real text, aria-label for the whole line). Desktop only; static on touch and reduced motion. Keep displacement small (max ~12px) so words never break apart. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Letters scattering so far the headline is unreadable; broken text selection/SEO.

**Source reel:** @theecommguy — 10 website effects
(7 Dec 2026)

## 37 · Spotlight reveal

**Category:** Website Effects

**What it does (plain English):** The cursor is a flashlight revealing a hidden version of the page underneath.

**Best used on:** Dark hero sections, 'hidden quality' storytelling, portfolios

**Copy-paste prompt (replace [BRACKETS]):** Build a spotlight reveal in [hero]: a top layer (e.g. plain/dark version) covers a hidden layer (colourful/detailed version); moving the cursor reveals the hidden layer inside a soft-edged circular spotlight that follows smoothly with slight lag. On touch, reveal follows the finger or auto-animates a slow sweep. All key text/CTA must be visible without the spotlight — it is a delight layer, not where information hides. Reduced motion: show the revealed version statically. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Hiding essential content behind the effect; spotlight lagging/jittery.

**Source reel:** @theecommguy — 10 website effects
(7 Dec 2026)

## 38 · Gravity headline

**Category:** Website Effects

**What it does (plain English):** Headline letters fall, bounce, and can be flicked around like physical objects.

**Best used on:** Fun campaign pages, 404 pages, kids/creative brands

**Copy-paste prompt (replace [BRACKETS]):** Add a gravity headline to [campaign/404 page]: headline letters drop in with physics, bounce once or twice on an invisible floor, and settle into a readable line; users can grab and flick letters, which then spring back into place after a moment. Keep it to one short headline, ensure the final resting state is perfectly aligned and readable, and provide static text for reduced motion, SEO, and screen readers. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Letters never settling into readable text; physics engine bloating the page.

**Source reel:** @theecommguy — 10 website effects
(7 Dec 2026)

## 39 · Infinite zoom

**Category:** Website Effects

**What it does (plain English):** Scrolling zooms into the page; each section is hidden inside the previous one.

**Best used on:** Storytelling landing pages, product journeys, portfolios

**Copy-paste prompt (replace [BRACKETS]):** Build an infinite-zoom scroll experience for [landing page]: scrolling zooms into [hero visual], and the next section appears inside a detail of it, continuing through [3-4] sections, each nested in the last. Keep zoom smooth and tied 1:1 to scroll (no hijack), show a progress indicator, allow skipping via nav, and provide a normal stacked-sections version for mobile, reduced motion, and SEO content. Total experience under about 4 screens of scroll. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Users feeling trapped/lost; content invisible to search engines; motion sickness.

**Source reel:** @theecommguy — 10 website effects
(7 Dec 2026)

## 40 · Split-flap headline

**Category:** Website Effects

**What it does (plain English):** The key word flips through options like an airport departure board.

**Best used on:** Hero headlines with rotating audience/benefit words

**Copy-paste prompt (replace [BRACKETS]):** Add a split-flap effect to [hero headline]: the key word flips like an airport departure board, cycling [word1 / word2 / word3] every 2.5-3 seconds, each letter flipping top-to-bottom with a slight stagger. Reserve the width of the longest word so the line never reflows. Pause when the tab is hidden or user prefers reduced motion (show first word statically). Screen readers get one stable sentence, not every flip. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Line reflowing as word lengths change; flipping so fast it cannot be read.

**Source reel:** @theecommguy — 10 website effects
(7 Dec 2026)

## 41 · Text before assets

**Category:** UX/UI Tips

**What it does (plain English):** Names, prices and text render first; images load into reserved spaces after.

**Best used on:** Product grids, listings, slow connections, mobile-first sites

**Copy-paste prompt (replace [BRACKETS]):** Optimise [listing/grid page] so text renders before assets: product names, prices, and buttons appear immediately; images load lazily into fixed aspect-ratio boxes with a soft placeholder colour, fading in when ready. Prioritise the hero image, lazy-load everything below the fold, and compress/resize images for mobile. Success test: on a slow 4G connection the page is readable and tappable within 2 seconds with zero layout shift. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Images pushing text down as they load (CLS); everything waiting on one big hero file.

**Source reel:** @theecommguy — 10 more UX/UI tips
(6 Dec 2026)

## 42 · Undo, don't confirm

**Category:** UX/UI Tips

**What it does (plain English):** Let users act instantly and undo, instead of 'Are you sure?' popups for everything.

**Best used on:** Delete/remove actions, cart, settings, admin

**Copy-paste prompt (replace [BRACKETS]):** Replace confirmation popups in [app/site] with undo: the action happens instantly, a toast appears ('Item removed — Undo') for at least 5-8 seconds, and Undo restores the exact previous state. Keep confirm dialogs only for truly irreversible or high-cost actions (payment, permanent account deletion). Keyboard users must be able to reach Undo before it expires. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Undo window too short; using undo for irreversible actions.

**Source reel:** @theecommguy — 10 more UX/UI tips
(6 Dec 2026)

## 43 · Highlight differences only

**Category:** UX/UI Tips

**What it does (plain English):** Comparison tables highlight only where options differ, so eyes go straight there.

**Best used on:** Pricing comparison, product compare, plan tables

**Copy-paste prompt (replace [BRACKETS]):** In the comparison table on [pricing/compare page], highlight only the cells where options actually differ (subtle background + bold), and grey or de-emphasise rows that are identical across all options. Add a toggle 'Show differences only' that hides identical rows. Keep the recommended column clearly marked, and make the table work on mobile (see Readable mobile tables). Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Highlighting everything so nothing stands out; hiding rows users need.

**Source reel:** @theecommguy — 10 more UX/UI tips
(6 Dec 2026)

## 44 · Show password rules upfront

**Category:** UX/UI Tips

**What it does (plain English):** List password requirements before typing, ticking off live as they are met.

**Best used on:** Signup, account creation, password reset

**Copy-paste prompt (replace [BRACKETS]):** On [signup/reset form], show password rules upfront under the field (e.g. 8+ characters, one number, one capital) as a checklist that ticks green live as each rule is met. Add a show/hide eye toggle, allow paste, and support password managers (correct autocomplete attributes). Errors must say which rule failed, not just 'weak password'. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Rules revealed one error at a time; blocking paste/password managers.

**Source reel:** @theecommguy — 10 more UX/UI tips
(6 Dec 2026)

## 45 · Mark optional fields

**Category:** UX/UI Tips

**What it does (plain English):** Label optional fields as '(optional)' so users know what they can skip.

**Best used on:** All forms, especially checkout and long quote forms

**Copy-paste prompt (replace [BRACKETS]):** Review [form]: mark every optional field with '(optional)' in its label, and keep required fields unmarked (or mark required with * plus a legend — pick one system and be consistent). Better still, question every optional field: remove it or move it after submit. Fewer fields = more completions, especially on mobile. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Asking for optional info that could be collected later; mixed marking systems.

**Source reel:** @theecommguy — 10 more UX/UI tips
(6 Dec 2026)

## 46 · Descriptive button text

**Category:** UX/UI Tips

**What it does (plain English):** Buttons say what happens next ('Send my quote'), never vague 'Submit'/'Click here'.

**Best used on:** Every CTA, form, checkout step

**Copy-paste prompt (replace [BRACKETS]):** Rewrite button labels on [site/form] to describe the outcome: 'Send my quote request', 'Pay AED [amount]', 'Download my CV', 'Book this date' instead of Submit/OK/Click here. Keep labels under about 4 words where possible, start with a verb, and make the final checkout button include the total. Screen-reader users tabbing through buttons should understand each one out of context. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Clever labels that hide what happens; label changing between steps.

**Source reel:** @theecommguy — 10 more UX/UI tips
(6 Dec 2026)

## 47 · Format hints upfront

**Category:** UX/UI Tips

**What it does (plain English):** Show the expected format (date, phone) before typing, with a real example.

**Best used on:** Forms with phone, date, card, or ID fields

**Copy-paste prompt (replace [BRACKETS]):** Add format hints to [form] fields before the user types: placeholder or helper text with a real example ('05x xxx xxxx' for UAE mobile, 'DD/MM/YYYY' for dates), the correct mobile keyboard (tel/number/date input types), and auto-formatting spaces as they type where safe. Accept common variations (with/without country code, spaces, dashes) instead of rejecting them. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Rejecting valid formats; hints that disappear and leave users guessing.

**Source reel:** @theecommguy — 10 more UX/UI tips
(6 Dec 2026)

## 48 · Visible keyboard focus

**Category:** UX/UI Tips

**What it does (plain English):** Tabbing through the site always shows a clear focus outline on the current element.

**Best used on:** Whole site — accessibility and power users

**Copy-paste prompt (replace [BRACKETS]):** Ensure visible keyboard focus across [site]: tabbing shows a clear, high-contrast focus ring (at least 2px, offset from the element) on every link, button, input, and interactive card, in a logical order that matches the visual layout. Never remove outlines without replacing them. Test the full journey (nav, form, checkout) using only Tab/Shift+Tab/Enter/Esc and fix any traps or invisible stops. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** outline:none with no replacement; focus order jumping around the page.

**Source reel:** @theecommguy — 10 more UX/UI tips
(6 Dec 2026)

## 49 · Contrast in every state

**Category:** UX/UI Tips

**What it does (plain English):** Text stays readable in hover, disabled, placeholder and error states — not just default.

**Best used on:** Whole site, especially buttons, forms, footers

**Copy-paste prompt (replace [BRACKETS]):** Check contrast in every state on [site]: default, hover, active, disabled, placeholder, error, and text over images/gradients. Body text at least 4.5:1, large text 3:1 (WCAG AA). Disabled buttons must still be readable enough to understand; placeholders are not labels. Fix footer grey-on-grey and light text on photos with overlays. Report each failing pair with before/after colours. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Passing default state but failing hover/disabled; placeholder used as label.

**Source reel:** @theecommguy — 10 more UX/UI tips
(6 Dec 2026)

## 50 · Readable mobile tables

**Category:** UX/UI Tips

**What it does (plain English):** Tables become sticky-column scrollers or stacked cards on phones — no pinching.

**Best used on:** Pricing tables, specs, order history, dashboards

**Copy-paste prompt (replace [BRACKETS]):** Make tables on [page] readable on mobile: either (a) horizontal scroll with the first column sticky and a visible scroll hint/shadow, or (b) transform each row into a stacked card with label:value pairs. Keep font at least 14px, tap targets 44px, and the most important column visible without scrolling. Test at 360px wide — no pinch-zoom, no cut-off prices. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Shrinking desktop table until text is tiny; prices cut off off-screen.

**Source reel:** @theecommguy — 10 more UX/UI tips
(6 Dec 2026)

## 51 · Main button in the same spot

**Category:** UX/UI Tips

**What it does (plain English):** The primary action always sits in the same place on every screen, so thumbs learn where to tap without looking.

**Best used on:** Checkout, multi-step forms, product and booking pages

**Copy-paste prompt (replace [BRACKETS]):** Audit [flow/pages] and fix the primary button to one consistent position on every screen: [full-width at the bottom on mobile / bottom-right on desktop], same size, colour and label style throughout. Secondary actions (Back, Cancel) go in the opposite corner, visually quieter. The button must not move when content length, validation messages or keyboard state changes — use a sticky bar with safe-area padding if the page scrolls. Keep the label honest per step (e.g. 'Continue', then 'Pay AED [amount]' on the final step). Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Sticky bar covering content or the chat widget; button meaning changing silently between steps.

**Source reel:** @theecommguy — 10 UX/UI tips
(29 Nov 2026)

## 52 · Labels above inputs

**Category:** UX/UI Tips

**What it does (plain English):** Field labels sit above the box and stay visible while typing, instead of disappearing placeholders.

**Best used on:** All forms: checkout, contact, signup, quote requests

**Copy-paste prompt (replace [BRACKETS]):** Redesign [form] so every field has a permanent text label above its input, left-aligned, close to its field with clear spacing between field groups. Placeholders may only show an example format (e.g. '05x xxx xxxx'), never the label itself. Labels stay visible while typing, after autofill, and when an error shows. Connect each label to its input in code (for/id) so screen readers and tap-to-focus work, and mark optional fields '(optional)'. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Floating labels that shrink into unreadable text; label spacing making it unclear which field it belongs to.

**Source reel:** @theecommguy — 10 UX/UI tips
(29 Nov 2026)

## 53 · Errors that explain the fix

**Category:** UX/UI Tips

**What it does (plain English):** Error messages tell the user exactly how to fix the problem, not just that something is wrong.

**Best used on:** Forms, checkout, login, payment fields

**Copy-paste prompt (replace [BRACKETS]):** Rewrite every error message in [form] to explain the fix: 'Enter a valid email like name@example.com' instead of 'Invalid input'; 'Password needs at least 8 characters' instead of 'Weak password'; 'This date is in the past — pick a future date'. Show each message under its field with an icon, keep everything the user typed, move focus to the first error on submit, and clear the message as soon as the field is corrected. Never blame the user ('you entered wrong...') and never show raw system codes. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Vague messages forcing guesswork; errors only in a banner at the top, far from the field.

**Source reel:** @theecommguy — 10 UX/UI tips
(29 Nov 2026)

## 54 · Preserve scroll position on back

**Category:** UX/UI Tips

**What it does (plain English):** Going back returns users to exactly where they were in a list, not dumped at the top.

**Best used on:** Product grids, search results, listings, galleries

**Copy-paste prompt (replace [BRACKETS]):** Fix back-navigation in [shop/listing]: when a user opens an item and presses Back, restore the exact scroll position, applied filters, sort order and loaded items they left — do not reset to the top or reload page 1. Use browser history state / session storage, restore before paint so there is no visible jump, and return keyboard focus to the item they opened. Test the full loop: scroll deep, open item, back, repeat with filters on. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Restoring scroll but losing filters; page jumping after images load (reserve image boxes).

**Source reel:** @theecommguy — 10 UX/UI tips
(29 Nov 2026)

## 55 · Show progress in multi-step flows

**Category:** UX/UI Tips

**What it does (plain English):** Users always see where they are ('Step 2 of 3') and what remains, so they don't abandon halfway.

**Best used on:** Checkout, booking, onboarding, quote/brief forms

**Copy-paste prompt (replace [BRACKETS]):** Add clear progress to [multi-step flow]: show 'Step [x] of [total]' plus named steps (e.g. Details → Payment → Done) with completed steps ticked and tappable to go back without losing entered data. Keep the indicator in the same spot on every step, update it instantly, and never add surprise extra steps. On mobile, compress to 'Step 2 of 3 — Payment' with a slim progress bar. Announce step changes to screen readers. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Progress bar that goes backwards; steps that cannot be revisited; hidden extra steps at the end.

**Source reel:** @theecommguy — 10 UX/UI tips
(29 Nov 2026)

## 56 · Obvious selected states

**Category:** UX/UI Tips

**What it does (plain English):** The chosen option is unmistakable — checkmark, border and label together, never colour alone.

**Best used on:** Size/colour pickers, plan selectors, filters, quiz options

**Copy-paste prompt (replace [BRACKETS]):** Make selected states in [picker/options] obvious without relying on colour: selected item gets a 2px brand border, a visible checkmark badge, slightly bolder label, and aria-pressed/aria-checked in code. Unselected items stay clearly tappable, disabled ones explain why (e.g. 'Sold out'). Test in greyscale: the selection must still be obvious. Keep tap targets at least 44px and show the current selection in words near the action button (e.g. 'Size: Large'). Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Colour-only selection invisible to colour-blind users; checkmark covering the product image.

**Source reel:** @theecommguy — 10 UX/UI tips
(29 Nov 2026)

## 57 · Separate destructive actions

**Category:** UX/UI Tips

**What it does (plain English):** Delete/cancel sits far from Save/Confirm, so a slip of the thumb can't destroy work.

**Best used on:** Settings, admin, cart, account pages

**Copy-paste prompt (replace [BRACKETS]):** In [settings/admin page], physically separate destructive actions from safe ones: [Delete/Cancel] goes in its own zone (bottom of page or opposite corner), styled as a quiet red text/outline button, never beside the primary [Save] button and never the same size/colour. Add spacing so a mis-tap cannot hit it. Pair it with Undo where possible, or hold-to-confirm / type-to-confirm for irreversible actions. Check mobile layout too — stacked buttons must not put Delete directly under Save's thumb path. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Delete as a big red primary button; confirm popup users tap through on autopilot.

**Source reel:** @theecommguy — 10 UX/UI tips
(29 Nov 2026)

## 58 · Empty states that teach

**Category:** UX/UI Tips

**What it does (plain English):** An empty screen explains what goes here and gives one clear next step, instead of a blank dead end.

**Best used on:** Empty cart, no results, new accounts, dashboards, saved items

**Copy-paste prompt (replace [BRACKETS]):** Design empty states for [cart/search/dashboard]: a simple illustration or icon, one line explaining what belongs here, and ONE primary next action (e.g. 'Your cart is empty — Browse bestsellers', 'No saved items yet — tap the heart on any product'). For no search results, add 'Did you mean...?' plus popular categories. Keep the normal navigation visible so users are never trapped, and make the empty state load instantly with the page. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Blank page or sad-face only with no action; five competing buttons in an empty state.

**Source reel:** @theecommguy — 10 UX/UI tips
(29 Nov 2026)

## 59 · Explain disabled buttons

**Category:** UX/UI Tips

**What it does (plain English):** If a button can't be tapped, the page says why and what to do to enable it.

**Best used on:** Forms, checkout, booking date pickers, configurators

**Copy-paste prompt (replace [BRACKETS]):** Fix disabled buttons in [form/flow]: instead of a greyed-out mystery button, either keep the button tappable and show what's missing on tap (scroll to and highlight the first incomplete field), or show a short reason directly under it ('Select a date to continue', 'Add your mobile number to continue') that updates live as fields are completed. The reason must be real text screen readers can reach. Never disable without explanation, and never rely on low-contrast grey text alone. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Users tapping a dead button with no feedback; reason text that never updates.

**Source reel:** @theecommguy — 10 UX/UI tips
(29 Nov 2026)

## 60 · Readable line length

**Category:** UX/UI Tips

**What it does (plain English):** Body text lines stay around 45–75 characters, so eyes don't lose their place reading across the page.

**Best used on:** Blog, service pages, about pages, terms, long descriptions

**Copy-paste prompt (replace [BRACKETS]):** Set readable line length on [page/article]: limit body-text containers to about 45–75 characters per line (roughly 600–720px at 16–18px font), left-aligned, line-height 1.5–1.7, with clear paragraph spacing. Headlines can be wider; captions and tables can differ. On mobile keep at least 16px body text with comfortable side padding. Check long pages (terms, guides) too — narrow column, sticky contents list if the page is long. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Full-width text walls on desktop; tiny font to fit more words per line.

**Source reel:** @theecommguy — 10 UX/UI tips
(29 Nov 2026)

## 61 · Quick add to cart from the grid

**Category:** E-commerce / Collection Pages

**What it does (plain English):** Shoppers add to cart straight from the collection grid, without opening every product page.

**Best used on:** Shop collection/category pages, bestseller grids

**Copy-paste prompt (replace [BRACKETS]):** Add quick-add to every product card on [collection page]: a clear 'Add to cart' button on the card (always visible on mobile, reveal on hover/focus on desktop) that adds the item and confirms in place (button briefly becomes 'Added ✓', cart count updates, mini-cart or toast with 'View cart'). If the product has required options (size/colour), quick-add opens a small option picker on the card instead of guessing. Never navigate away from the grid, and keep the shopper's scroll position and filters untouched. Keep the grid fast (lazy-load images, no layout shift), prices/ratings/badges must use real data only, test at 360px mobile width with 44px tap targets, and preserve scroll position and filters when shoppers go back. Apply it to [collection page] only and keep the rest of the site unchanged.

**Watch out for:** Quick-add guessing a size; confirmation that yanks users to the cart page.

**Source reel:** @theecommguy — 10 collection page upgrades
(27 Nov 2026)

## 62 · Star ratings on every card

**Category:** E-commerce / Collection Pages

**What it does (plain English):** Each product card shows its star rating and review count, building trust before the click.

**Best used on:** Product grids, search results, recommendation strips

**Copy-paste prompt (replace [BRACKETS]):** Show ratings on every product card in [grid]: stars plus review count in brackets, e.g. '★★★★★ (128)', placed consistently under the product name and above the price. Use real review data only — products with no reviews show nothing or 'New', never invented stars. Stars must have a text equivalent for screen readers ('Rated 4.8 out of 5, 128 reviews') and stay legible at small sizes without crowding the price. Keep the grid fast (lazy-load images, no layout shift), prices/ratings/badges must use real data only, test at 360px mobile width with 44px tap targets, and preserve scroll position and filters when shoppers go back. Apply it to [collection page] only and keep the rest of the site unchanged.

**Watch out for:** Fake or rounded-up ratings; stars so small they look like decoration.

**Source reel:** @theecommguy — 10 collection page upgrades
(27 Nov 2026)

## 63 · Sale and bestseller badges

**Category:** E-commerce / Collection Pages

**What it does (plain English):** Small badges flag Sale, Bestseller, New or Low stock, guiding eyes to what matters.

**Best used on:** Product cards, collection grids, homepage featured rows

**Copy-paste prompt (replace [BRACKETS]):** Add badges to product cards on [collection page]: at most ONE badge per card, top-left over the image, short text ('SALE', 'BESTSELLER', 'NEW', 'ONLY 3 LEFT') in high-contrast colours that stay readable over any photo. Base badges on real data (actual discount, actual sales rank, real stock) and remove them automatically when they stop being true. Keep badge position and size identical on every card so the grid still looks tidy. Keep the grid fast (lazy-load images, no layout shift), prices/ratings/badges must use real data only, test at 360px mobile width with 44px tap targets, and preserve scroll position and filters when shoppers go back. Apply it to [collection page] only and keep the rest of the site unchanged.

**Watch out for:** Every card badged so none stand out; 'sale' badges on items that were never full price.

**Source reel:** @theecommguy — 10 collection page upgrades
(27 Nov 2026)

## 64 · Colour swatches on the card

**Category:** E-commerce / Collection Pages

**What it does (plain English):** Shoppers see available colours as swatches on the card and can preview each colour in place.

**Best used on:** Fashion, homeware, any product with colour variants

**Copy-paste prompt (replace [BRACKETS]):** Add colour swatches to product cards on [collection page]: small circular swatches under the image, one per real variant, with the selected swatch ringed. Tapping/hovering a swatch swaps the card image to that colour and updates the product link so the product page opens on that colour. If there are more than [5] colours, show '+3 more'. Swatches need colour names for screen readers ('Sand', 'Charcoal') and at least 32px tap areas on mobile. Keep the grid fast (lazy-load images, no layout shift), prices/ratings/badges must use real data only, test at 360px mobile width with 44px tap targets, and preserve scroll position and filters when shoppers go back. Apply it to [collection page] only and keep the rest of the site unchanged.

**Watch out for:** Swatches that don't change the image; colours shown that are out of stock with no indication.

**Source reel:** @theecommguy — 10 collection page upgrades
(27 Nov 2026)

## 65 · Second image on hover

**Category:** E-commerce / Collection Pages

**What it does (plain English):** Hovering a card shows a second angle or lifestyle shot; on mobile, shoppers swipe the card image.

**Best used on:** Product grids, fashion/homeware collections

**Copy-paste prompt (replace [BRACKETS]):** Add second-image preview to cards on [collection page]: on desktop hover (and keyboard focus), cross-fade 200–300ms to the product's second image (different angle or in-use shot); on mobile, let shoppers swipe horizontally on the card image with small dot indicators, without triggering page scroll or opening the product. Preload second images lazily so the grid stays fast, keep both images the same crop/aspect ratio, and fall back gracefully when a product has only one photo. Keep the grid fast (lazy-load images, no layout shift), prices/ratings/badges must use real data only, test at 360px mobile width with 44px tap targets, and preserve scroll position and filters when shoppers go back. Apply it to [collection page] only and keep the rest of the site unchanged.

**Watch out for:** Hover image in a different crop making cards jump; swipe fighting vertical scroll.

**Source reel:** @theecommguy — 10 collection page upgrades
(27 Nov 2026)

## 66 · Sticky filters on mobile

**Category:** E-commerce / Collection Pages

**What it does (plain English):** The filter/sort bar sticks while scrolling a long grid, so refining never means scrolling back up.

**Best used on:** Mobile collection pages, long product lists, directories

**Copy-paste prompt (replace [BRACKETS]):** Make the filter/sort bar sticky on [collection page] mobile view: it pins under the header once scrolled to, showing 'Filter' (with active-filter count badge), 'Sort', and product count, in a slim bar that never covers product cards (add scroll padding). Tapping Filter opens a bottom sheet with Apply/Clear and a live result count on the Apply button ('Show 24 products'). The bar hides on scroll down and reappears on scroll up if space is tight — but never while the filter sheet is open. Keep the grid fast (lazy-load images, no layout shift), prices/ratings/badges must use real data only, test at 360px mobile width with 44px tap targets, and preserve scroll position and filters when shoppers go back. Apply it to [collection page] only and keep the rest of the site unchanged.

**Watch out for:** Sticky bar eating a third of the screen; Apply button not showing how many results remain.

**Source reel:** @theecommguy — 10 collection page upgrades
(27 Nov 2026)

## 67 · Bestseller as default sort

**Category:** E-commerce / Collection Pages

**What it does (plain English):** Collections open sorted by what actually sells, not newest or alphabetical.

**Best used on:** Collection pages, category pages, search results

**Copy-paste prompt (replace [BRACKETS]):** Change the default sort on [collection/search pages] to Bestseller (real sales or proven popularity) instead of alphabetical/newest, and label it honestly in the sort menu ('Bestselling'). Keep other sorts available (Price low–high, high–low, Newest, Rating) and remember the shopper's chosen sort when they return or go back. New products with no sales history should still surface via a 'New' badge or a small boost so they are not buried forever. Measure conversion before/after if analytics exist. Keep the grid fast (lazy-load images, no layout shift), prices/ratings/badges must use real data only, test at 360px mobile width with 44px tap targets, and preserve scroll position and filters when shoppers go back. Apply it to [collection page] only and keep the rest of the site unchanged.

**Watch out for:** Calling it 'Featured' while sorting by margin; new products never seen.

**Source reel:** @theecommguy — 10 collection page upgrades
(27 Nov 2026)

## 68 · Product count and one-tap clear filters

**Category:** E-commerce / Collection Pages

**What it does (plain English):** Shoppers always see how many products match and can clear all filters in one tap.

**Best used on:** Filtered grids, search results, directories

**Copy-paste prompt (replace [BRACKETS]):** On [collection page], always show the live product count ('24 products', updating as filters change) near the filters, and a one-tap 'Clear all' that removes every filter and sort change, restoring the full grid without a page reload. Individual active filters appear as removable chips. If filters produce zero products, say so plainly with the Clear-all action front and centre plus closest alternatives — never an empty grid with no explanation. Keep the grid fast (lazy-load images, no layout shift), prices/ratings/badges must use real data only, test at 360px mobile width with 44px tap targets, and preserve scroll position and filters when shoppers go back. Apply it to [collection page] only and keep the rest of the site unchanged.

**Watch out for:** Count that doesn't update; clearing filters also wiping the search term unexpectedly.

**Source reel:** @theecommguy — 10 collection page upgrades
(27 Nov 2026)

## 69 · Clear discount pricing

**Category:** E-commerce / Collection Pages

**What it does (plain English):** Sale cards show old price crossed out, new price bold, and the saving stated plainly.

**Best used on:** Sale collections, product cards, product pages, cart

**Copy-paste prompt (replace [BRACKETS]):** Make discount pricing crystal clear on [cards/product page]: new price largest and bold, old price crossed out beside it, and the saving stated ('Save AED 40' or '−25%'). Prices must be real — the old price is the genuine previous price, VAT status is stated, and the same numbers appear in cart and checkout with no surprises. Keep the price block the same height on sale and non-sale cards so the grid rows stay aligned. Use tabular numbers so prices line up. Keep the grid fast (lazy-load images, no layout shift), prices/ratings/badges must use real data only, test at 360px mobile width with 44px tap targets, and preserve scroll position and filters when shoppers go back. Apply it to [collection page] only and keep the rest of the site unchanged.

**Watch out for:** Inflated 'was' prices; saving % that doesn't match the maths; VAT added later.

**Source reel:** @theecommguy — 10 collection page upgrades
(27 Nov 2026)

## 70 · Filter chips stay visible

**Category:** E-commerce / Collection Pages

**What it does (plain English):** Active filter chips stay pinned in view while scrolling, so shoppers remember what they're looking at.

**Best used on:** Collection pages with filters, search results, listing sites

**Copy-paste prompt (replace [BRACKETS]):** Keep active filter chips visible on [collection page]: when filters are applied, show them as chips (e.g. 'Size: L ×', 'Under AED 200 ×') in a bar that sticks under the header while scrolling the grid. Each chip removes only that filter in one tap; 'Clear all' sits at the end. Chips must reflect reality — if a filter is removed elsewhere, its chip disappears. On mobile, chips scroll horizontally in one row instead of stacking and pushing products down. Keep the grid fast (lazy-load images, no layout shift), prices/ratings/badges must use real data only, test at 360px mobile width with 44px tap targets, and preserve scroll position and filters when shoppers go back. Apply it to [collection page] only and keep the rest of the site unchanged.

**Watch out for:** Chips showing filters that are no longer applied; chip bar covering product images.

**Source reel:** @theecommguy — 10 collection page upgrades
(27 Nov 2026)

## 71 · Pulse to confirm success

**Category:** Motion Principles

**What it does (plain English):** A gentle pulse makes success feel saved/confirmed, not just stated in text.

**Best used on:** Save buttons, form success, add-to-cart, favourite toggles

**Copy-paste prompt (replace [BRACKETS]):** Add a success pulse to [save/add button]: when the action truly completes, the button or icon gives one gentle scale pulse (1 → 1.06 → 1, about 300ms ease-out) together with a checkmark or 'Saved' label, then settles. Pulse once only, never loop, and only after real confirmation from the server — not on click. Pair it with text/aria-live announcement so the confirmation works without animation or sound. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Pulsing before the save actually succeeds; repeated pulsing that feels like an alarm.

**Source reel:** @theecommguy — 10 design tips UX/UI
(26 Nov 2026)

## 72 · Expand the same element

**Category:** Motion Principles

**What it does (plain English):** A card grows into its detail view as one continuous element, so the eye never loses track of it.

**Best used on:** Product cards, portfolio items, galleries, FAQ/details

**Copy-paste prompt (replace [BRACKETS]):** Use shared-element expansion for [cards/items]: clicking a card expands that same element smoothly into the detail view (image and title travel and grow into place, 300–450ms ease-out), and closing shrinks it back into its exact grid position. Content fades in after the container lands. Keep the grid position and scroll untouched behind it, support Esc/back to close, and fall back to a simple fade where the View Transitions API is unavailable or reduced motion is preferred. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Element morphing from the wrong card; detail view losing the back path.

**Source reel:** @theecommguy — 10 design tips UX/UI
(26 Nov 2026)

## 73 · Crossfade icons with blur and scale

**Category:** Motion Principles

**What it does (plain English):** Swapping icons (play/pause, menu/close) crossfades with a touch of blur and scale instead of a hard cut.

**Best used on:** Icon buttons, theme toggles, play/pause, menu buttons

**Copy-paste prompt (replace [BRACKETS]):** Animate icon swaps on [button] as a crossfade with slight blur and scale: outgoing icon fades, blurs 2–4px and scales to 0.9 while the incoming icon does the reverse, total 180–250ms ease-out, both centred in the same box so nothing shifts. The button's label/aria-label updates to the new action ('Pause', 'Close menu'). Rapid repeated taps must not queue up animations — always settle on the latest state. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Icons swapping size/position mid-animation; label not matching the shown icon.

**Source reel:** @theecommguy — 10 design tips UX/UI
(26 Nov 2026)

## 74 · Rubber-band past the edge

**Category:** Motion Principles

**What it does (plain English):** Dragging past a limit stretches with resistance, then springs back — the edge feels physical, not broken.

**Best used on:** Carousels, drawers, pull-to-refresh, swipe lists

**Copy-paste prompt (replace [BRACKETS]):** Add rubber-band resistance to [carousel/drawer/list]: dragging past the start/end edge moves the content at reduced rate (about 1/3 of finger movement) with increasing resistance, and on release it springs back smoothly to the edge in 300–400ms. It must never reveal blank gaps or trigger navigation, and normal scrolling inside the range stays 1:1 with the finger. Respect reduced motion with a simple hard stop plus a subtle edge fade. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Stretching so far content detaches from its container; spring overshooting into the next item.

**Source reel:** @theecommguy — 10 design tips UX/UI
(26 Nov 2026)

## 75 · Reveal with masks, not plain fades

**Category:** Motion Principles

**What it does (plain English):** Content is unveiled by a moving mask/clip edge, which feels crafted compared with a flat fade.

**Best used on:** Hero images, section reveals, image galleries, headlines

**Copy-paste prompt (replace [BRACKETS]):** Replace plain fade-ins on [hero/section images] with masked reveals: the image is unveiled by a clip-path/mask edge sweeping across (or expanding from the focal point) over 600–900ms ease-out while the image itself scales very slightly from 1.06 to 1, so it feels like a curtain opening. Trigger once when scrolled into view, keep text outside the mask fully readable from the start, and show content statically with reduced motion or if scripting fails. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Mask hiding headline text; reveal replaying on every scroll up/down.

**Source reel:** @theecommguy — 10 design tips UX/UI
(26 Nov 2026)

## 76 · Stage the focus

**Category:** Motion Principles

**What it does (plain English):** When something important appears, everything else dims slightly so attention lands in one place.

**Best used on:** Modals, spotlight tours, checkout steps, featured offers

**Copy-paste prompt (replace [BRACKETS]):** Stage the focus for [modal/offer/step]: when it appears, dim and very slightly blur the page behind it (dark overlay 40–60%) while the focal element scales/fades in crisply on top, 250–350ms ease-out. Only one thing is staged at a time; Esc or tapping the dimmed area closes it and restores the page exactly. Keyboard focus moves into the staged element and is trapped there until closed, then returns to the trigger. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Dimming so dark the context is lost; focus escaping behind the modal.

**Source reel:** @theecommguy — 10 design tips UX/UI
(26 Nov 2026)

## 77 · Frequency of use sets animation

**Category:** UX/UI Tips

**What it does (plain English):** The more often an action is used, the less animation it should have — daily actions must feel instant.

**Best used on:** Dashboards, admin tools, checkout, anything used repeatedly

**Copy-paste prompt (replace [BRACKETS]):** Audit animation by frequency on [app/site]: actions used many times a day (opening menus, switching tabs, saving) get minimal or zero animation (under 150ms, or instant), weekly actions get subtle polish, and rare moments (first success, onboarding, order confirmation) may have the delightful animation. List every animation with its frequency and cut or shorten the frequent ones. The goal: power users never wait for decoration, first-time users still feel the craft. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Fancy 600ms animation on a button clicked 50 times a day.

**Source reel:** @theecommguy — 10 design tips UX/UI
(26 Nov 2026)

## 78 · Fitts's law — big, close targets

**Category:** UX/UI Tips

**What it does (plain English):** Important buttons are large and close to where the thumb/cursor already is, so they're fast to hit.

**Best used on:** Mobile CTAs, checkout, toolbars, dialogs

**Copy-paste prompt (replace [BRACKETS]):** Apply Fitts's law to [page/flow]: make the primary action large (at least 48px tall on mobile, generous padding) and place it where the thumb/cursor already rests — bottom of the screen on mobile, near the triggering content on desktop. Keep destructive actions small and far from primary ones. Edge/corner placement is effectively infinite size on desktop, so pin key actions to screen edges where sensible. Test one-handed on a large phone: the main action must be reachable without regripping. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Tiny primary button far from the content it acts on; important actions squeezed between others.

**Source reel:** @theecommguy — 10 design tips UX/UI
(26 Nov 2026)

## 79 · Hick's law — fewer choices

**Category:** UX/UI Tips

**What it does (plain English):** Fewer visible choices means faster decisions; group or stage the rest.

**Best used on:** Pricing plans, menus, filters, service lists, onboarding

**Copy-paste prompt (replace [BRACKETS]):** Apply Hick's law to [pricing/menu/options]: reduce visible choices to the [3] that matter most, highlight the recommended one, and move the rest behind 'See all options' or a second step. Group related choices under clear headings, remove duplicates, and order by what most users pick. If many choices are unavoidable (filters), add search and sensible defaults. Measure: a first-time visitor should decide in seconds without reading everything. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Twelve equal plans/packages; removing choices users genuinely need instead of grouping them.

**Source reel:** @theecommguy — 10 design tips UX/UI
(26 Nov 2026)

## 80 · Doherty threshold — respond under 400ms

**Category:** UX/UI Tips

**What it does (plain English):** Every tap gets a visible response within about 400ms, using optimistic UI while the server catches up.

**Best used on:** Buttons, likes, add-to-cart, form submits, search

**Copy-paste prompt (replace [BRACKETS]):** Make [site/app] feel instant: every interaction shows a visible response within 400ms — button press state immediately, then optimistic UI where safe (heart fills, item appears in cart, message shows as sent) while the server confirms in the background. If the server fails, roll back gracefully with a clear message and retry. For genuinely slow work, show progress/skeleton within 400ms instead of a frozen screen. Never leave a tap unacknowledged. Keep the design consistent with the rest of the site, test at 360px mobile width, keep tap targets at least 44px, and do not add extra steps for the user. Show me before/after and apply it to [page/form] only.

**Watch out for:** Optimistic success that silently fails; double-taps creating duplicate orders.

**Source reel:** @theecommguy — 10 design tips UX/UI
(26 Nov 2026)

## 81 · Stagger list rows 50ms apart

**Category:** Motion Principles

**What it does (plain English):** List items arrive one after another, 50ms apart, guiding the eye down the list.

**Best used on:** Menus, search results, product lists, dashboard widgets

**Copy-paste prompt (replace [BRACKETS]):** Stagger the entrance of rows in [list/menu]: each item fades/slides in (8–12px rise) starting 50ms after the previous one, each animation 250–350ms ease-out, so a wave runs down the list. Cap the total: for long lists stagger only the first [8–10] items and show the rest instantly. Run it once on first appearance, not on every filter/sort change (those should be near-instant), and show everything immediately with reduced motion. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Staggering 100 rows so the last appears seconds late; replaying on every interaction.

**Source reel:** @theecommguy — 10 design tips UX/UI (motion)
(24 Nov 2026)

## 82 · Dropdowns in 150–250ms

**Category:** Motion Principles

**What it does (plain English):** Menus open fast — 150 to 250ms — quick enough to feel responsive, smooth enough to follow.

**Best used on:** Dropdowns, select menus, profile menus, accordions

**Copy-paste prompt (replace [BRACKETS]):** Time the dropdown in [header/form] to open in 150–250ms with ease-out (fade plus 4–8px slide/scale from the trigger) and close slightly faster. It must be fully usable the moment it appears — no waiting for animation to click an item — and rapid open/close must not glitch or queue. Keyboard: opens with Enter/Space/arrows, Esc closes and returns focus. On mobile, large menus become bottom sheets instead of tiny dropdowns. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** 500ms+ menus that feel laggy; items unclickable until animation ends.

**Source reel:** @theecommguy — 10 design tips UX/UI (motion)
(24 Nov 2026)

## 83 · Exits shorter than entrances

**Category:** Motion Principles

**What it does (plain English):** Things leave faster than they arrive, so the interface feels snappy when dismissing.

**Best used on:** Modals, toasts, menus, drawers, page transitions

**Copy-paste prompt (replace [BRACKETS]):** Set exit animations shorter than entrances across [site/app]: if an element enters in 300ms, it exits in about 180–220ms with ease-in, moving in the direction it came from. Apply consistently to modals, toasts, menus and drawers, and remove the element from the layout/accessibility tree as soon as the exit finishes. Users dismissing something have already decided — never make them watch it leave slowly. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Slow exits blocking the next action; element still focusable while fading out.

**Source reel:** @theecommguy — 10 design tips UX/UI (motion)
(24 Nov 2026)

## 84 · Popovers start at scale 0.95, not 0

**Category:** Motion Principles

**What it does (plain English):** Popovers grow from 95% size, not from nothing — starting at zero looks like a cartoon pop.

**Best used on:** Popovers, tooltips, dropdowns, context menus

**Copy-paste prompt (replace [BRACKETS]):** Animate [popover/tooltip/menu] from scale 0.95 and opacity 0 to scale 1 and full opacity over 180–250ms ease-out, with transform-origin at the trigger point so it grows out of the button clicked. Never start from scale 0 — it looks cheap and makes text unreadable mid-animation. Closing reverses to 0.95 faster (about 150ms). Keep the popover inside the viewport on mobile, flipping side if needed. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Scale-from-zero pop; popover growing from screen centre instead of its trigger.

**Source reel:** @theecommguy — 10 design tips UX/UI (motion)
(24 Nov 2026)

## 85 · Squash and stretch

**Category:** Motion Principles

**What it does (plain English):** Elements deform slightly as they move — stretching with speed, squashing on landing — like real soft objects.

**Best used on:** Buttons, toggles, icons, playful cards, loading states

**Copy-paste prompt (replace [BRACKETS]):** Add subtle squash-and-stretch to [button/toggle/icon]: as it moves or is pressed it stretches slightly along its direction of travel (scale about 1.04 / 0.96) and squashes on landing, settling to perfect shape in 250–350ms with a soft spring. Keep deformation small and tasteful for a professional site — felt more than seen. The element's hit area and layout size must not change, and reduced motion gets a plain state change. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Over-deforming into cartoon territory; neighbouring content shifting.

**Source reel:** @theecommguy — 10 design tips UX/UI (motion)
(24 Nov 2026)

## 86 · Anticipation — a tiny wind-up

**Category:** Motion Principles

**What it does (plain English):** A small move in the opposite direction before the main move makes motion feel intentional.

**Best used on:** Buttons, cards opening, icons, hero elements

**Copy-paste prompt (replace [BRACKETS]):** Add anticipation to [element/action]: before the main movement, a tiny wind-up in the opposite direction (e.g. button dips 2px/scale 0.98 for 80–120ms, then springs into its action; card pulls back slightly before expanding). Keep the wind-up small and fast so total response still feels instant (under 400ms to visible progress). Use it on deliberate, occasional actions — not on high-frequency controls — and remove it with reduced motion. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Wind-up so big/slow the action feels delayed; using it on every click.

**Source reel:** @theecommguy — 10 design tips UX/UI (motion)
(24 Nov 2026)

## 87 · Follow-through — contents settle last

**Category:** Motion Principles

**What it does (plain English):** The container lands first, then its contents settle a beat later, like objects in a moving box.

**Best used on:** Cards, modals, drawers, expanding panels

**Copy-paste prompt (replace [BRACKETS]):** Add follow-through to [card/modal/panel]: the container arrives first (250–350ms ease-out), then its contents (title, image, buttons) settle in with a 40–80ms offset and a few px of travel, as if inertia carried them. Closing reverses the order subtly. Keep offsets tiny so text is readable almost immediately, never delay the primary button's clickability, and disable the offset with reduced motion (simple fade). Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Contents lagging so far the panel looks broken; buttons unclickable while settling.

**Source reel:** @theecommguy — 10 design tips UX/UI (motion)
(24 Nov 2026)

## 88 · Move in arcs, not straight lines

**Category:** Motion Principles

**What it does (plain English):** Elements travel along slight curves, which looks natural compared with robotic straight lines.

**Best used on:** Floating buttons, items flying to cart, icon transitions, drag ghosts

**Copy-paste prompt (replace [BRACKETS]):** Animate [element, e.g. product thumbnail flying to cart] along a gentle arc instead of a straight line: use a curved path (quadratic bezier / offset keyframes) with ease-out, 500–700ms for fly-to-cart, shrinking slightly as it travels and landing with a small cart-badge pulse. Keep the arc subtle for professional UI. The real state change (item added) must not depend on the animation finishing, and reduced motion replaces the flight with a simple badge update. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Huge looping arcs that look playful in a serious checkout; animation blocking the next action.

**Source reel:** @theecommguy — 10 design tips UX/UI (motion)
(24 Nov 2026)

## 89 · Ease in-out for on-screen moves

**Category:** Motion Principles

**What it does (plain English):** Elements moving within the screen ease in-out; entrances ease out, exits ease in.

**Best used on:** Reordering lists, expanding panels, sliding indicators, layout shifts

**Copy-paste prompt (replace [BRACKETS]):** Apply easing rules across [site/app]: elements moving from one on-screen position to another (reordering, tab indicator, expanding panel) use ease-in-out over 300–450ms so they start and land gently; elements entering the screen use ease-out (fast start); elements leaving use ease-in (fast finish). Never use linear easing for UI movement except continuous spinners/progress. Define these as shared tokens so every component moves with the same feel. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Linear movement that feels robotic; mismatched easings making the UI feel incoherent.

**Source reel:** @theecommguy — 10 design tips UX/UI (motion)
(24 Nov 2026)

## 90 · No bounce on everyday UI

**Category:** Motion Principles

**What it does (plain English):** Serious, everyday dialogs don't jiggle — bounce is saved for rare, playful moments.

**Best used on:** Delete dialogs, checkout, settings, forms, admin

**Copy-paste prompt (replace [BRACKETS]):** Remove bounce/overshoot from everyday UI in [site/app]: delete confirmations, checkout steps, settings panels and form errors arrive with calm ease-out (250–350ms, no overshoot, no jiggle). Reserve springy bounce only for rare delightful moments (first success, celebration, playful brand moments) and never for destructive or payment actions. Audit existing animations and list any that bounce in serious contexts, then retime them. Reduced motion: plain fades everywhere. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Bouncy delete dialog undermining trust; error shake so strong it feels like blame.

**Source reel:** @theecommguy — 10 design tips UX/UI (motion)
(24 Nov 2026)

## 91 · Tabular numbers

**Category:** Design Details

**What it does (plain English):** Digits all share the same width, so prices, timers and counters line up and never jitter.

**Best used on:** Prices, stats, tables, countdowns, cart totals

**Copy-paste prompt (replace [BRACKETS]):** Apply tabular numbers wherever digits change or align on [site]: CSS font-variant-numeric: tabular-nums on prices, stats, table figures, timers and counters, so every digit is the same width and values don't wobble as they update or stack in columns. Check the font actually supports it; if not, choose a font/feature setting that does for numeric elements. Verify price columns and the cart total align perfectly at mobile and desktop sizes. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Proportional digits making totals jitter; tabular setting applied to body text unnecessarily.

**Source reel:** @theecommguy — 10 niche design tactics
(17 Nov 2026)

## 92 · Optical centering

**Category:** Design Details

**What it does (plain English):** Some icons look off-centre when mathematically centred — nudge them by eye (play triangle sits right).

**Best used on:** Play buttons, icon buttons, badges, logo lockups

**Copy-paste prompt (replace [BRACKETS]):** Optically centre icons in [buttons/badges]: a play triangle, arrow or similar asymmetric icon gets nudged 1–3px toward its visual weight (play icon slightly right) inside its circle/button so it looks centred to the eye, not just by maths. Check at actual display sizes and at 200% zoom, keep the nudge consistent via a shared component/class, and confirm tap target and focus ring stay centred on the button itself. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Over-nudging until it looks wrong the other way; inconsistent nudges per instance.

**Source reel:** @theecommguy — 10 niche design tactics
(17 Nov 2026)

## 93 · Concentric corner radius

**Category:** Design Details

**What it does (plain English):** Nested rounded corners look right when inner radius = outer radius minus the padding between them.

**Best used on:** Cards with images, buttons in panels, nested containers

**Copy-paste prompt (replace [BRACKETS]):** Fix nested corner radii on [cards/panels]: inner element radius = outer radius − padding (e.g. card radius 20px with 8px padding → image radius 12px), so curves stay concentric instead of pinching. Define radius tokens (sm/md/lg) plus this rule in the design system and apply it to cards, image wells, buttons inside bars, and modals. Check corners at 200% zoom — gaps between curves should be even all the way around. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Same radius inside and out, making corners look thick at the diagonal.

**Source reel:** @theecommguy — 10 niche design tactics
(17 Nov 2026)

## 94 · Alpha borders

**Category:** Design Details

**What it does (plain English):** Borders in transparent black/white blend over any background, unlike solid greys that clash.

**Best used on:** Cards, inputs, dividers, dark/light themes

**Copy-paste prompt (replace [BRACKETS]):** Replace solid grey borders on [site] with alpha borders: rgba(0,0,0,0.08–0.12) on light surfaces and rgba(255,255,255,0.10–0.16) on dark, so borders blend naturally over photos, tints and both themes. Define border tokens for default/strong/focus and apply to cards, inputs, dividers and table lines. Verify contrast of essential boundaries (inputs) still passes accessibility needs in light and dark mode. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Borders so faint inputs disappear; alpha border over busy photos looking dirty.

**Source reel:** @theecommguy — 10 niche design tactics
(17 Nov 2026)

## 95 · Layered shadows

**Category:** Design Details

**What it does (plain English):** Real depth comes from 3–4 faint stacked shadows, not one heavy blur.

**Best used on:** Cards, modals, dropdowns, sticky bars, hover states

**Copy-paste prompt (replace [BRACKETS]):** Rebuild shadows on [site] as layered shadows: 3–4 stacked layers, each very faint (e.g. tight contact shadow + medium + large soft ambient), slightly tinted toward the brand/background colour instead of pure black. Define elevation tokens (card, raised, modal) and use them consistently; hover raises elevation by one step smoothly. Check on white, tinted and dark backgrounds — shadows should feel like light, not dirt, and never cause layout shift. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** One heavy black blur looking cheap; shadows clipped by overflow containers.

**Source reel:** @theecommguy — 10 niche design tactics
(17 Nov 2026)

## 96 · Balanced headlines

**Category:** Design Details

**What it does (plain English):** Headlines wrap into even lines instead of one full line plus a lonely word underneath.

**Best used on:** Hero headlines, section titles, card titles, banners

**Copy-paste prompt (replace [BRACKETS]):** Apply text-wrap: balance to headlines and short titles on [site] (hero, section headings, card titles) so lines wrap evenly with no orphan word dangling on the last line. Keep it to headings/short text — body paragraphs use normal wrapping (or text-wrap: pretty where supported). Check the longest and shortest headlines at desktop, tablet and 360px mobile, and in both languages if the site is bilingual. Fallback must still look fine where balance is unsupported. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Balancing long paragraphs (slow/odd); headline still orphaning due to manual line breaks.

**Source reel:** @theecommguy — 10 niche design tactics
(17 Nov 2026)

## 97 · Origin-aware popovers

**Category:** Design Details

**What it does (plain English):** Popovers grow out of the exact point clicked, so users instantly see what they belong to.

**Best used on:** Menus, tooltips, date pickers, profile/settings popovers

**Copy-paste prompt (replace [BRACKETS]):** Make popovers on [site] origin-aware: transform-origin sits at the trigger element (the corner/edge nearest the button), scaling from 0.95 with a fade over 180–250ms ease-out, closing back into the same point. If the popover flips side to fit the viewport, the origin flips with it. Add a small arrow/caret pointing at the trigger where helpful, return focus to the trigger on close, and use bottom sheets on mobile instead of cramped popovers. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Origin fixed at centre; popover detaching visually from its trigger after flipping.

**Source reel:** @theecommguy — 10 niche design tactics
(17 Nov 2026)

## 98 · Strong ease-out curve

**Category:** Design Details

**What it does (plain English):** A strong ease-out (fast start, soft landing) makes UI feel responsive and premium.

**Best used on:** Buttons, menus, panels, page transitions — site-wide motion token

**Copy-paste prompt (replace [BRACKETS]):** Set a strong ease-out as the default motion curve on [site]: cubic-bezier(0.22, 1, 0.36, 1) — starts fast so the UI feels instantly responsive, lands soft so it feels premium. Define it as a token (e.g. --ease-out-strong) and apply to entrances, hovers and panel moves with 150–400ms durations; keep ease-in for exits and ease-in-out for on-screen moves. Audit and replace default/linear easings, then compare side by side: same durations, noticeably snappier feel. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Using the strong curve for exits too, making dismissals feel sticky.

**Source reel:** @theecommguy — 10 niche design tactics
(17 Nov 2026)

## 99 · Masked scroll edges

**Category:** Design Details

**What it does (plain English):** Horizontal scrollers fade at the edges, hinting there's more to scroll without arrows or scrollbars.

**Best used on:** Chip rows, logo strips, card rails, tab bars, galleries

**Copy-paste prompt (replace [BRACKETS]):** Add masked scroll edges to horizontal scrollers on [site] (filter chips, card rails, tab bars): fade the leading/trailing edges with a mask gradient so content dissolves at the boundary, signalling more to scroll. The fade should strengthen only on the side that actually has more content (hide it at the start/end), update as the user scrolls, and never fade the first/last item when fully scrolled. Keep items fully tappable and ensure the mask doesn't clip focus rings. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Permanent fades hiding content at rest; mask clipping shadows/focus outlines.

**Source reel:** @theecommguy — 10 niche design tactics
(17 Nov 2026)

## 100 · Tactile buttons

**Category:** Design Details

**What it does (plain English):** Buttons press in (scale 0.96) with a top highlight, so they feel like real physical keys.

**Best used on:** Primary/secondary buttons, CTAs, keypad-style controls

**Copy-paste prompt (replace [BRACKETS]):** Make buttons on [site] tactile: on press, scale to about 0.96 with a fast 100–150ms ease-out and release back with a soft settle; add a subtle top highlight (inset light line / gradient) and a soft shadow that compresses while pressed, like a real key. Apply consistently to primary and secondary buttons via shared styles, keep the pressed state visible for keyboard activation too, ensure text stays sharp (avoid blurry scaling), and respect reduced motion with a simple colour change instead. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Scaling so much text blurs; press effect delaying the actual action.

**Source reel:** @theecommguy — 10 niche design tactics
(17 Nov 2026)

## 101 · Fewer alignment lines

**Category:** @charles.unemployed — Polish

**What it does (plain English):** Everything lines up on a few shared edges; one stray edge makes a clean page look 'off' even if users can't say why.

**Best used on:** Every page — headers, cards, forms, footers

**Copy-paste prompt (replace [BRACKETS]):** Audit [page] for alignment: list every left/right edge used by text, cards, images and buttons, then snap them onto one shared grid (e.g. container edge + column edges only). Headlines, body text, card titles and buttons in the same column must share the exact same left edge. Remove one-off indents and stray padding. Show me before/after screenshots with alignment guides overlaid so I can see the stray edges disappear. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Centring everything to 'fix' it — left-aligned text still needs one strong edge.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 102 · Meta tags + preview image

**Category:** @charles.unemployed — Polish

**What it does (plain English):** When the page link is shared on WhatsApp/social, it shows a proper title, description and image instead of a blank box.

**Best used on:** Every public page, especially service/landing pages shared on WhatsApp

**Copy-paste prompt (replace [BRACKETS]):** Add complete social preview tags to [page]: a clear title (under 60 characters), a one-sentence description with the main benefit and location, and a 1200x630 preview image with the business name and offer readable at small size. Add the same for Twitter/X cards, a favicon, and a canonical URL. Test by pasting the link into a WhatsApp chat draft and a preview checker — the card must look like an advert, not an error. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Preview image text too small to read in a chat bubble; same generic title on every page.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 103 · Animations at 24fps or smoother

**Category:** @charles.unemployed — Polish

**What it does (plain English):** Motion must update at least 24 times a second; choppy animation looks broken and cheap.

**Best used on:** All animation — menus, hovers, scroll effects, loaders

**Copy-paste prompt (replace [BRACKETS]):** Check every animation on [site] runs smoothly at 24fps minimum, ideally 60fps: animate only transform and opacity (never width/height/top/left in a loop), use requestAnimationFrame or CSS transitions, and avoid animating large blurred/shadowed areas. Test on a mid-range Android phone with CPU throttling in dev tools. Any animation that stutters gets simplified or removed — smooth and simple beats fancy and choppy. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Animating box-shadow/filter on big elements; testing only on a fast desktop.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 104 · All shades from one hue family

**Category:** @charles.unemployed — Polish

**What it does (plain English):** Greys, tints and shadows share the brand hue, so the palette feels designed instead of muddy.

**Best used on:** Whole site colour system, dark mode, dashboards

**Copy-paste prompt (replace [BRACKETS]):** Rebuild the colour palette of [site] from one hue family: pick the brand hue (e.g. teal [hex]) and derive backgrounds, borders, greys, text shades and shadows by varying lightness/saturation of that same hue instead of using neutral grey. Define them as tokens (--surface, --border, --text-muted) and replace hard-coded greys everywhere. Check contrast stays AA, then show before/after — the page should feel like one material, not grey boxes on a coloured brand. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Tinting so strongly text looks coloured; breaking contrast while 'warming' greys.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 105 · Buttons never wrap to two lines

**Category:** @charles.unemployed — Polish

**What it does (plain English):** Button text stays on one line; a wrapped button looks broken and changes the layout height.

**Best used on:** All buttons, especially mobile CTAs and nav

**Copy-paste prompt (replace [BRACKETS]):** Fix buttons on [site] so labels never wrap: set white-space:nowrap, give buttons enough horizontal padding, allow the button to grow or the label to shorten on small screens ('Book a free consultation' → 'Book free call' on mobile), and set a minimum tap height of 44px. Audit at 320px and 360px widths, in Arabic/RTL if used, and with the longest real labels. No button may grow taller than its neighbours in a row. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Shrinking font to unreadable size to force one line; truncating with … on the main CTA.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 106 · Eased gradients, no hard bands

**Category:** @charles.unemployed — Polish

**What it does (plain English):** Gradients ease in/out instead of stopping abruptly, so there is no visible stripe where colours meet.

**Best used on:** Hero backgrounds, overlays on photos, fade-outs, buttons

**Copy-paste prompt (replace [BRACKETS]):** Replace hard-stop gradients on [page] with eased multi-stop gradients: add intermediate colour stops following an ease curve (more stops near the ends) so blends have no visible band or hard edge, especially where a photo fades into the page background. Match the end colour exactly to the section background. Check on a phone at full brightness and in dark mode — the join should be invisible. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Banding from too few stops; end colour slightly different from background showing a seam.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 107 · Slashed zeros in codes and IDs

**Category:** @charles.unemployed — Polish

**What it does (plain English):** Codes use a slashed zero (0̸) or distinct font so 0 never gets confused with the letter O.

**Best used on:** Booking codes, order IDs, OTPs, invoice numbers, dashboards

**Copy-paste prompt (replace [BRACKETS]):** Display codes and IDs on [site] (booking refs, order numbers, OTPs) in a font with a slashed/dotted zero and clearly distinct 1/l/I characters, with letter-spacing slightly increased and tabular numbers. Add a one-tap copy button beside every code so users rarely type it. Where users must type a code, accept both 0 and O and normalise silently. Test by reading a code aloud to someone — no 'zero or O?' questions. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Decorative font hurting normal body text; copy button copying extra spaces.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 108 · Fade overlapping elements as a group

**Category:** @charles.unemployed — Polish

**What it does (plain English):** When elements overlap, fade the whole group together so you don't see shapes showing through each other.

**Best used on:** Logo stacks, overlapping cards/photos, badges on images, hero collages

**Copy-paste prompt (replace [BRACKETS]):** Fix group fading on [component]: where elements overlap (stacked photos, avatar groups, badge over image, layered cards), apply opacity/fade to the whole group as one unit instead of each element separately, so hidden parts never show through during the transition. Use a wrapper with isolation/group opacity. Test mid-animation screenshots — at 50% fade it must look like one ghost image, not an X-ray of the layers. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Also see avatar fan-out #5 and avatar stack in this batch — group fade is the overlap fix, not the hover.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 109 · Highlights stick out, meaning stays

**Category:** @charles.unemployed — Polish

**What it does (plain English):** A highlighted word keeps its meaning but changes shade/weight so it stands out from surrounding text.

**Best used on:** Headlines, pricing, key stats, search results, terms

**Copy-paste prompt (replace [BRACKETS]):** Style highlighted words/numbers in [page] so they clearly stick out while keeping the same meaning: use a stronger shade of the brand colour plus semibold weight (not just a background marker), consistent everywhere highlights appear. Limit highlights to the 1-3 things per screen that truly matter (price, deadline, key benefit). Check contrast in light/dark mode and that a screen reader doesn't read highlighted text differently unless it is genuinely emphasised. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Highlighting half the page so nothing stands out; yellow marker clashing with brand.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 110 · Keep the focus ring visible

**Category:** @charles.unemployed — Polish

**What it does (plain English):** Keyboard users always see where they are; the focus outline is designed, not deleted.

**Best used on:** Whole site — forms, nav, checkout, modals

**Copy-paste prompt (replace [BRACKETS]):** Design visible focus states for [site]: every interactive element gets a clear 2px focus ring in brand colour with offset, shown for keyboard focus (:focus-visible) without annoying mouse users. Never use outline:none without a replacement. Test the full journey with Tab only — nav, form, modal, checkout — focus must always be visible, in logical order, and never trapped or hidden behind sticky bars. (Variant of visible keyboard focus #48, with the ring styled as part of the brand.) Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Also in #48 — this row is the styled-ring angle; ring clipped by overflow:hidden parents.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 111 · Nothing scrolls sideways

**Category:** @charles.unemployed — Polish

**What it does (plain English):** The page never scrolls left-right on mobile; sideways drift feels broken instantly.

**Best used on:** Every page, especially with wide tables, sliders, decorative shapes

**Copy-paste prompt (replace [BRACKETS]):** Eliminate horizontal scrolling on [site]: test every page at 320px, 360px and 390px, find elements wider than the viewport (absolute decorations, wide tables, long words, 100vw with scrollbar), and fix them with max-width:100%, overflow handling on the component only, and word-breaking for long strings. Intentional horizontal scrollers (chip rows, galleries) must be contained in their own area with masked edges (see #99). The page body itself must never move sideways. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** overflow-x:hidden on body hiding the real bug and clipping shadows/menus.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 112 · No thin, small text

**Category:** @charles.unemployed — Polish

**What it does (plain English):** Light-weight tiny text is unreadable on phones in sunlight; body text stays solid and big enough.

**Best used on:** Body copy, captions, footers, prices, form hints

**Copy-paste prompt (replace [BRACKETS]):** Fix thin/small text on [site]: body text minimum 16px and regular (400) weight or heavier, captions/hints minimum 13-14px, no font-weight 300 for anything users must read. Prices, dates and phone numbers get semibold. Check the footer, form hints and grey secondary text outdoors on a phone at 50% brightness — if you squint, it fails. Keep the hierarchy with size/colour instead of thinness. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Making everything bold so hierarchy disappears; grey-on-grey 'elegant' text.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 113 · Urgency in words, not just colour

**Category:** @charles.unemployed — Polish

**What it does (plain English):** Deadlines and warnings are written in words, not only shown as red/amber colour.

**Best used on:** Offers, stock, deadlines, errors, booking cut-offs

**Copy-paste prompt (replace [BRACKETS]):** Rewrite urgency/warning signals on [page] in words, not colour alone: 'Only 3 left', 'Offer ends Thursday 9pm', 'Payment failed — try another card' as real text beside any red/amber styling. Colour-blind users and greyscale screenshots must still understand the urgency. Keep it honest — only real stock/deadlines, updated automatically, removed when expired. Pair with an icon where helpful, but the words carry the meaning. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Fake countdowns/urgency; red text with no explanation of what to do.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 114 · Full screens sized in svh

**Category:** @charles.unemployed — Polish

**What it does (plain English):** Full-height sections use svh units so mobile browser bars don't crop or jump the hero.

**Best used on:** Hero sections, landing pages, app-like screens, modals

**Copy-paste prompt (replace [BRACKETS]):** Size full-screen sections on [site] with svh/dvh units instead of vh/100%: hero min-height:100svh so mobile Safari/Chrome address bars don't crop the CTA or cause jumpiness when they hide on scroll. Keep critical content (headline, CTA) inside the safe area with padding, and test scrolling on a real iPhone and Android — the hero must not resize-jump while scrolling. Provide a vh fallback line before the svh line for old browsers. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** 100vh hero with CTA hidden under the browser bar; layout jumping as bars show/hide.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 115 · Tint shadows with the surface colour

**Category:** @charles.unemployed — Polish

**What it does (plain English):** Shadows carry a hint of the background/brand colour instead of flat black, looking softer and richer.

**Best used on:** Cards, buttons, menus, modals on coloured backgrounds

**Copy-paste prompt (replace [BRACKETS]):** Tint shadows on [site] with the surface/brand colour: replace pure-black shadows with a deep shade of the brand hue at low opacity, layered (small tight shadow + larger soft one, see layered shadows #95). Cards on teal-tinted backgrounds get teal-tinted shadows; dark mode shadows get darker, not lighter. Define shadow tokens per surface so it stays consistent. Compare before/after — elements should sit in the scene, not float over grey fog. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Coloured shadows so strong they look like glows; black shadows on coloured cards looking dirty.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 116 · Hang quote marks outside the text block

**Category:** @charles.unemployed — Polish

**What it does (plain English):** Opening quote marks hang in the margin so the quote text itself aligns cleanly with other text.

**Best used on:** Testimonials, pull quotes, reviews, hero quotes

**Copy-paste prompt (replace [BRACKETS]):** Apply hanging punctuation to quotes/testimonials on [page]: the opening quote mark hangs outside the left edge of the text block so the first letter aligns with the text below/around it. Use text-indent or hanging-punctuation where supported with a manual offset fallback, keep it working at mobile width without clipping, and apply the same to large decorative quote glyphs. The quote block's text edge must line up with neighbouring headings. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Quote mark clipped by container padding; hanging so far it collides with the avatar.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 117 · Final QA sweep — no-mistakes pass (summary row)

**Category:** @charles.unemployed — Polish

**What it does (plain English):** A last deliberate pass hunting small mistakes before launch; labelled summary row for the reel's closing point.

**Best used on:** Pre-launch checklist for every site/page

**Copy-paste prompt (replace [BRACKETS]):** Run a final no-mistakes QA sweep on [site] before launch: check every link and button works, no placeholder/lorem text, no 'Miltide'-style spelling errors in brand names, phone/WhatsApp/email links correct, prices and dates current, images not stretched, forms submit and confirm, 404 page helpful, favicon and preview image set, and test on one real Android and one iPhone. Fix list first, then re-test only the fixes. Do not launch with known small mistakes — users read them as 'this business is careless'. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Summary row (17th point not separately clear in source) — treat as checklist, not a visual effect.

**Source reel:** @charles.unemployed — 17 design polish tips
(12 Dec 2026)

## 118 · 3D tilt with glare under cursor

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Card tilts in 3D toward the cursor and a light glare follows the pointer, like a glossy physical card.

**Best used on:** Product cards, pricing cards, portfolio, membership cards

**Copy-paste prompt (replace [BRACKETS]):** Add 3D tilt + glare to [card]: as the cursor moves over it, the card rotates in perspective (max 8-10 degrees) toward the pointer with smooth lerp following, and a soft radial glare highlight tracks the cursor position across the surface. On leave, it eases back flat in ~400ms. Touch devices get no tilt (or a gentle press scale). Keep text readable at max tilt, disable for reduced motion, and use it on featured cards only, not a whole grid. (Related: velocity tilt #19 — this adds the glare.) Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Tilt so strong text distorts; glare washing out the price/CTA.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 119 · Number pop-in, staggered digits

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Digits pop in one after another with a tiny scale bounce, instead of the number appearing at once.

**Best used on:** Stats, prices, counters, scores, OTP/code display

**Copy-paste prompt (replace [BRACKETS]):** Animate [number/stat] with staggered digit pop-in: each digit scales from 0.6 with opacity 0 to full size with a soft overshoot, staggered 40-60ms left to right, total under 700ms, triggered once when visible. Keep commas/decimals/currency fixed from the start, tabular numbers so width never shifts, and screen readers announce the final value once. (Variant of number odometer #2 — pop-in suits short numbers, odometer suits big stats.) Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #2 as odometer; popping every price on a grid becomes noise.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 120 · Text state swap with side blur

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Changing text slides/blur-swaps sideways, so state changes (e.g. 'Add' → 'Added') feel connected.

**Best used on:** Buttons changing label, status text, tab content, price updates

**Copy-paste prompt (replace [BRACKETS]):** Animate text state swaps on [button/status]: outgoing text slides a few px sideways while blurring and fading, incoming text enters from the opposite side sharpening into place, 200-280ms ease-out, container width animates smoothly if lengths differ. Use for 'Add to cart' → 'Added ✓', 'Follow' → 'Following', live price/status updates. Rapid changes must settle on the latest text, and aria-live announces the new state once. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Width jumping pushing neighbouring buttons; blur so heavy text looks broken mid-swap.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 121 · Confetti burst landing on the button

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** A small confetti burst celebrates success and settles onto/around the button that caused it.

**Best used on:** Order placed, signup complete, payment success, milestones

**Copy-paste prompt (replace [BRACKETS]):** Add a confetti burst to [success action]: on real confirmation (order/payment/signup success), 30-50 small brand-coloured pieces burst from the button, arc with gravity, and fade/settle around it within 900ms — once only. Canvas or lightweight DOM, paused off-screen, never blocking the success message or next button. Reduced-motion users get a simple checkmark + text. Do not fire on click, only on confirmed success, and never on errors or routine saves. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Confetti on every click feeling childish; pieces covering the order number.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 122 · Gooey plus reveal

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** A plus button stretches like goo as it opens into actions, merging/splitting like liquid blobs.

**Best used on:** Floating action button, add menus, quick-action dials

**Copy-paste prompt (replace [BRACKETS]):** Build a gooey plus reveal for [floating add button]: tapping + stretches it with a liquid/goo filter as 3-4 action buttons blob out and separate into place (staggered 40ms), the + rotating to ×; closing reverses the merge. Keep it 350-450ms, actions labelled with text not icons only, tap targets 44px, Esc/outside tap closes. Provide a simple scale/fade fallback where SVG goo filters are heavy on low-end phones. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Goo filter tanking frame rate; unlabelled mystery actions.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 123 · Icon swap (morph in place)

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** One icon morphs into another in the same spot (play→pause, menu→close) instead of cutting.

**Best used on:** Media controls, menu buttons, theme toggle, favourite

**Copy-paste prompt (replace [BRACKETS]):** Morph icon swaps on [button] in place: the two icons share one box, crossfading with slight scale/blur (see #73) or better, morphing shared strokes (play triangle splits into pause bars; hamburger lines rotate into ×) over 200-250ms. Update aria-label to the new action, keep the button size fixed, and handle rapid taps by settling on the latest state. (Also in #73 crossfade — this row is the true morph version.) Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #73; morph paths looking melted halfway.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 124 · Success check draw-in

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** A circle and tick draw themselves to confirm success, calmer than confetti.

**Best used on:** Form submitted, payment done, saved, verified states

**Copy-paste prompt (replace [BRACKETS]):** Add a success check to [confirmation]: a circle stroke draws around, then the tick draws inside it (stroke-dashoffset), total 500-700ms ease-out, followed by the success text fading in. Fire only on real success, once, with aria-live text ('Saved', 'Payment received') so it works without animation. Reduced motion shows the completed check instantly. (Variant of checkmark draw #8 — circle+tick suits full confirmations.) Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #8; playing the check before the server confirms.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 125 · Avatar group hover spread

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Stacked avatars spread apart on hover so each face/name can be seen.

**Best used on:** Team rows, social proof, collaborators, attendees

**Copy-paste prompt (replace [BRACKETS]):** Make the avatar group on [section] spread on hover/focus: overlapping avatars (see fan-out #5) separate with a small stagger so each face is fully visible, showing name tooltip/label for the hovered person, then re-stack on leave. On touch, tapping the group opens a simple list of names. Keep the group width reserved so surrounding text doesn't jump, and give screen readers the full name list as text. (Also in #5 — this adds name labels.) Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #5; spread pushing layout sideways.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 126 · Card stack hover fan

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** A stack of cards fans out on hover, hinting there are more cards/photos inside.

**Best used on:** Galleries, case studies, testimonial stacks, product photos

**Copy-paste prompt (replace [BRACKETS]):** Add card-stack hover to [stack]: at rest 3 cards sit slightly rotated/offset; on hover/focus they fan out (rotate/translate apart, 300ms ease-out) revealing each card's edge/title, and clicking opens the gallery/detail. On mobile, show a '1/5' count badge and swipe instead of hover. Keep shadows soft, ensure the top card's text stays readable, and don't fan so wide it overlaps neighbouring content. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Fan covering the CTA; hover-only discovery with no mobile hint.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 127 · Error shake, smaller last shake

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Invalid input shakes side to side, each shake smaller than the last, like a head saying no.

**Best used on:** Login, OTP, payment, form validation

**Copy-paste prompt (replace [BRACKETS]):** Add error shake to [field/form]: on invalid submit, the field shakes horizontally with decreasing amplitude (e.g. 8px → 5px → 2px) over ~350ms, paired with a red border and a written message explaining the fix (see #53). Shake once per submit, keep the typed value, move focus to the field, and never shake the whole page. Reduced motion: no shake, message + border only. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Shaking without explaining the fix; shaking on every keystroke.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 128 · Input clear dissolve

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Clearing a search/input dissolves the text away instead of vanishing instantly.

**Best used on:** Search bars, filters, form fields with clear (×) button

**Copy-paste prompt (replace [BRACKETS]):** Animate input clearing on [search/field]: tapping the × clear button fades/blurs the text out over 150-200ms while the field stays focused and ready to type, results reset smoothly without a page jump, and the × disappears. Keep the clear button 44px, labelled 'Clear search' for screen readers, and ensure clearing also resets filters/scroll sensibly. Instant-clear fallback for reduced motion. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Dissolve delaying typing; clearing search but leaving filters applied.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 129 · Skeleton loader + reveal handoff

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Grey skeleton blocks hold the layout, then real content fades in exactly in their place.

**Best used on:** Feeds, product grids, dashboards, search results

**Copy-paste prompt (replace [BRACKETS]):** Use skeleton + reveal on [list/grid]: while loading, show skeleton blocks matching the real layout's sizes (image box, title lines, price line) with a subtle shimmer, then crossfade real content in place with no layout shift. Skeletons appear only if loading takes over ~300ms (no flash for fast loads), and errors replace skeletons with a retry message. (Variant of skeleton handoff #15 — match skeleton shapes to real content.) Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #15; skeleton shapes not matching real content causing jumps.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 130 · Text reveal (masked lines rise)

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Headline lines rise up from behind a mask, one after another, like theatre curtains.

**Best used on:** Hero headlines, section titles, landing pages

**Copy-paste prompt (replace [BRACKETS]):** Add masked text reveal to [headline]: split into lines, each line rises from below its own overflow mask with slight stagger (60-80ms), 500-700ms strong ease-out, once on load/scroll into view. Final text must be real selectable text, screen readers read it once normally, and layout height is reserved from the start. (Related: mask reveal #75, text decode #3 — line-rise is the elegant option.) Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Lines re-wrapping on mobile breaking the mask; reveal delaying the message.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 131 · Shimmer text

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** A light sheen sweeps across headline text, drawing the eye once.

**Best used on:** Hero keywords, premium/AI features, loading states

**Copy-paste prompt (replace [BRACKETS]):** Add shimmer text to [headline/keyword]: a soft light gradient sweeps across the letters once (or very slowly) using background-clip:text, 1.2-1.8s, then rests as normal readable text. Use on one keyword, not whole paragraphs. Ensure the resting state passes contrast, the text remains selectable/real, and reduced-motion users see plain text. Never loop fast — constant shimmer reads as a loading skeleton. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Looping shimmer making text look unfinished; low contrast mid-sweep.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 132 · Organic shimmer (irregular light)

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Shimmer with uneven, natural timing/edges instead of a mechanical straight sweep.

**Best used on:** Premium hero text, glass/metal surfaces, AI features

**Copy-paste prompt (replace [BRACKETS]):** Make the shimmer on [element] organic: vary the sweep speed and gradient softness so light moves like a real reflection (slow-fast-slow, feathered edges, slight angle), one pass on view/hover, then rest. Apply to [headline keyword / card surface] only, keep resting contrast AA, and pause off-screen. Compare with the straight shimmer (#131 in this batch) — organic suits premium, straight suits loading. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** So subtle nobody notices, or so wavy it looks like a glitch.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 133 · Dropdown menu morph

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** The button morphs/expands into its dropdown menu as one shape, instead of a box popping in.

**Best used on:** Nav menus, account menus, filter dropdowns, action menus

**Copy-paste prompt (replace [BRACKETS]):** Morph [button] into its dropdown: the button surface expands into the menu panel (shared background/radius), items fade/stagger in after the shape lands, total 250-350ms ease-out; closing shrinks back into the button. Menu opens from the button's position (origin-aware, see #17/#97), Esc/outside click closes, keyboard arrows navigate, focus returns to the button. Mobile: bottom sheet instead if the menu is long. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Morph distorting text mid-animation; menu wider than screen on mobile.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 134 · Toast opens slow, leaves fast

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Notifications arrive gently but dismiss quicker than they came, so they never linger.

**Best used on:** Toasts, snackbars, confirmation messages

**Copy-paste prompt (replace [BRACKETS]):** Tune toast timing on [site]: enter 300-350ms ease-out (slide/fade from edge), stay readable 4-6s (longer if it has an Undo action), exit 180-220ms ease-in — leaving faster than arriving. Stack multiple toasts neatly (see toast stack #6), pause the timer on hover/focus, and announce via aria-live. (Variant of exits shorter #83 applied to toasts.) Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #6/#83; toast leaving before users read the Undo option.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 135 · Like button burst

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Tapping like gives a small particle/ring burst and the heart fills with a pop.

**Best used on:** Favourites, wishlist, social proof, saved items

**Copy-paste prompt (replace [BRACKETS]):** Animate the like/favourite button on [card/post]: on tap, the heart scales with a pop (1 → 1.25 → 1), fills with colour, and emits a tiny ring/particle burst (6-8 dots, 400ms); unliking simply unfills without the burst. Update the count with a digit roll, persist the state, keep 44px target and aria-pressed. (Related: liquid heart #20 — burst is the playful version.) Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Burst on unlike too; count and heart disagreeing after refresh.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 136 · Learn-more arrow opens on hover

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** The arrow beside 'Learn more' slides out/grows on hover, inviting the click.

**Best used on:** Card links, service lists, blog cards, CTAs

**Copy-paste prompt (replace [BRACKETS]):** Animate learn-more links on [cards/list]: at rest show 'Learn more' with a small arrow; on hover/focus the arrow slides right 4-6px and the underline/gap grows smoothly (200ms), signalling movement. Whole card should be tappable on mobile with the link text descriptive ('Learn more about CV writing', see #46). Keep the motion subtle and identical across all cards. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Arrow moving but card not clickable; vague 'Learn more' links for screen readers.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 137 · Checkbox tick draw

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** The tick draws itself inside the box when checked, instead of appearing instantly.

**Best used on:** Forms, filters, task lists, consent, settings

**Copy-paste prompt (replace [BRACKETS]):** Animate checkboxes on [form/filters]: checking draws the tick stroke inside the box (150-200ms) while the box fills with brand colour; unchecking fades the tick out quickly. Keep the native checkbox semantics (real input, label click works, focus ring visible), 44px tap row, and instant state for reduced motion. Indeterminate state (select-all) shows a dash. (Small-scale variant of checkmark draw #8.) Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Custom checkbox breaking keyboard/screen-reader behaviour.

**Source reel:** @charles.unemployed — 20 high-craft transitions
(11 Dec 2026)

## 138 · Liquid cursor reveal

**Category:** @charles.unemployed — Website Effects

**What it does (plain English):** Moving the cursor stirs a fluid layer that reveals a second image underneath, like wiping fog.

**Best used on:** Hero images, before/after, portfolio, product reveal

**Copy-paste prompt (replace [BRACKETS]):** Build a liquid cursor reveal hero on [page]: two stacked images (e.g. plain product / lifestyle, before/after); moving the cursor stirs a fluid distortion mask that reveals the second image where the cursor passes, with the reveal slowly healing behind it. WebGL/canvas, lazy-loaded, paused off-screen, headline/CTA usable without it. Mobile fallback: tap-drag reveal or auto-playing wipe. (Related: liquid distortion #33, before/after hero #32 — this is cursor-stirred.) Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Effect hiding the main message; GPU drain on low-end phones.

**Source reel:** @charles.unemployed — 10 website effects designed not generated
(12 Dec 2026)

## 139 · 3D page flythrough on scroll

**Category:** @charles.unemployed — Website Effects

**What it does (plain English):** Scrolling flies the camera through a 3D scene/page, sections passing like rooms.

**Best used on:** Product launches, portfolios, storytelling landing pages

**Copy-paste prompt (replace [BRACKETS]):** Create a scroll-driven 3D flythrough for [landing page]: scrolling moves a camera forward through [scene/sections], each section's headline/CTA pinning readable at its stop before flying to the next. Scroll must stay user-controlled (no hijack), progress indicator visible, total stops 4-6. Provide a normal stacked-sections fallback for mobile/reduced motion/SEO with identical content. Keep text as real HTML over the canvas. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Scroll-jacking trapping users; content invisible to search/screen readers.

**Source reel:** @charles.unemployed — 10 website effects designed not generated
(12 Dec 2026)

## 140 · Object click momentum + colour change

**Category:** @charles.unemployed — Website Effects

**What it does (plain English):** Clicked 3D object spins/flies with real momentum physics and changes colour on impact.

**Best used on:** Interactive product viewers, playful brand heroes, configurators

**Copy-paste prompt (replace [BRACKETS]):** Add physics interaction to [3D object/product]: clicking/dragging throws it with momentum — it spins, decelerates naturally, bounces softly off bounds, and changes colour/finish on click or impact (cycling real product colours). Use a lightweight physics approach, cap velocity so it never leaves view, and show the selected colour name/price in HTML. Mobile: drag to spin, tap to change colour. Reduced motion: static viewer with colour swatches. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Object flying off-screen; colours that don't match real product options.

**Source reel:** @charles.unemployed — 10 website effects designed not generated
(12 Dec 2026)

## 141 · Particle disintegration model

**Category:** @charles.unemployed — Website Effects

**What it does (plain English):** A 3D model/product dissolves into thousands of particles and reforms as the next shape.

**Best used on:** Hero transitions, product morphs, logo reveals

**Copy-paste prompt (replace [BRACKETS]):** Build particle disintegration for [hero/product]: the model/image breaks into particles that drift and reassemble into [next product/logo/headline shape], triggered by scroll or button, 1.5-2.5s, with the final state crisp and readable. Cap particle count for mid-range phones, lazy-load, pause off-screen, and provide static image crossfade fallback. Use once as the hero moment — never on every section. (Related: particle portrait #34, dither explosion #35.) Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Particles never reforming cleanly; melting the product users need to recognise.

**Source reel:** @charles.unemployed — 10 website effects designed not generated
(12 Dec 2026)

## 142 · Genie scroll cards pinch and snap

**Category:** @charles.unemployed — Website Effects

**What it does (plain English):** Cards pinch/squeeze like a genie lamp as they scroll, then snap flat into place.

**Best used on:** Card rails, feature lists, galleries, pricing tiers

**Copy-paste prompt (replace [BRACKETS]):** Add genie scroll cards to [rail/list]: as each card enters/leaves the viewport edge it pinches (scaleX/skew toward the edge) like being sucked into a lamp, then snaps flat with a soft settle when centred. Scroll-linked, 60fps transform-only, cards fully readable when settled, snap points so one card rests centred. Mobile swipe works identically; reduced motion shows plain snap scrolling. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Text unreadable while pinched at rest; snap fighting the user's scroll.

**Source reel:** @charles.unemployed — 10 website effects designed not generated
(12 Dec 2026)

## 143 · 3D product flip, label swaps mid-turn

**Category:** @charles.unemployed — Website Effects

**What it does (plain English):** Product flips in 3D and its label/price swaps at the exact mid-turn moment.

**Best used on:** Product cards, pricing plans, before/after, feature flips

**Copy-paste prompt (replace [BRACKETS]):** Build 3D flip cards for [products/plans]: hover/tap flips the card 180 degrees in perspective (450-600ms); at the 90-degree mid-turn, the label/price/content swaps so the back face shows [details/price/CTA] cleanly, never mirrored text. Keyboard focus flips or reveals the back content, mobile uses tap with a visible 'Details' hint, and both faces' content exists in HTML for SEO/screen readers. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Mirrored text on the back; flip hiding the price from mobile users.

**Source reel:** @charles.unemployed — 10 website effects designed not generated
(12 Dec 2026)

## 144 · Hyperspace tunnel scroll

**Category:** @charles.unemployed — Website Effects

**What it does (plain English):** Scrolling zooms through a starfield/tunnel, sections appearing as you pass through.

**Best used on:** Launch pages, tech/AI products, event pages

**Copy-paste prompt (replace [BRACKETS]):** Create a hyperspace tunnel hero for [page]: scrolling accelerates stars/lines past the camera toward a vanishing point, with [headline sections] scaling in at intervals and settling readable. User-controlled scroll only, speed capped, 3-5 stops maximum, exit to normal page content after. Fallback: static starfield hero with same copy. Respect reduced motion strictly — this effect can cause motion sickness. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Motion sickness; users unable to reach pricing/contact.

**Source reel:** @charles.unemployed — 10 website effects designed not generated
(12 Dec 2026)

## 145 · Clip-path reveal, line to fullscreen

**Category:** @charles.unemployed — Website Effects

**What it does (plain English):** A thin line/slit grows via clip-path until the image/video fills the whole screen.

**Best used on:** Hero reveals, video sections, case-study openers

**Copy-paste prompt (replace [BRACKETS]):** Add clip-path reveal to [hero/video section]: it starts as a thin horizontal line/slit in the page, then as it scrolls into view (or on play click) the clip-path expands smoothly to fullscreen over 800-1200ms ease-out, headline fading in after. Content inside must not scale/distort — only the mask grows. Mobile: expand to full width/70svh. Reduced motion: simple fade. Keep a close/skip if it covers navigation. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Mask growing but content squashing; fullscreen trapping scroll.

**Source reel:** @charles.unemployed — 10 website effects designed not generated
(12 Dec 2026)

## 146 · Cylinder carousel

**Category:** @charles.unemployed — Website Effects

**What it does (plain English):** Cards bend around an invisible 3D cylinder and rotate like a carousel drum.

**Best used on:** Galleries, testimonials, product ranges, team members

**Copy-paste prompt (replace [BRACKETS]):** Build a cylinder carousel for [gallery/items]: cards are arranged around a 3D cylinder (rotateY + translateZ), dragging/scrolling rotates the drum with momentum and snap to the front card, side cards curving away with slight dimming. Front card fully readable/clickable, arrows + dots for non-drag users, keyboard navigable, mobile swipe with snap. Fallback: flat horizontal snap rail. (Related: carousel depth #9 — cylinder is the full 3D version.) Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Side cards' text distorted; drag fighting page scroll.

**Source reel:** @charles.unemployed — 10 website effects designed not generated
(12 Dec 2026)

## 147 · Agentic build — cursors build the site

**Category:** @charles.unemployed — Website Effects

**What it does (plain English):** A swarm of labelled cursors flies around building the page live on scroll, showing AI at work.

**Best used on:** AI/agency landing pages, product demos, 'how it works' sections

**Copy-paste prompt (replace [BRACKETS]):** Create an agentic-build demo section on [page]: as the user scrolls, several labelled cursors (e.g. 'Design', 'Copy', 'Code') fly in, drag blocks into place, type headline text, and assemble a mini website mockup step by step, ending on the finished design with a CTA. Scripted timeline tied to scroll progress, skippable, final state visible without animation for SEO/reduced motion. Keep labels honest — it's a demo illustration, not a live claim. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Implying real-time AI work that isn't happening; animation blocking the CTA.

**Source reel:** @charles.unemployed — 10 website effects designed not generated
(12 Dec 2026)

## 148 · Squash and stretch (principle)

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Objects squash on impact and stretch in motion, giving weight and life — used sparingly in UI.

**Best used on:** Buttons, toggles, icons, loaders, playful brands

**Copy-paste prompt (replace [BRACKETS]):** Apply squash-and-stretch to [component]: on press/land it squashes slightly (scaleY 0.92, scaleX 1.04) then recovers with a soft spring, preserving volume feel, 200-300ms. Use on buttons, toggles (see toggle squash #11) and icons; keep professional/finance UI subtle or none. (Also in #85 — this is the underlying principle; #85/#11 are implementations.) Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #11/#85; cartoon bounce on serious checkout/payment UI.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 149 · Anticipation — wind-up before action

**Category:** @charles.unemployed — Principles

**What it does (plain English):** A tiny opposite move first (pull back before jump) makes the main action read clearly.

**Best used on:** Menus, drawers, page transitions, hero entrances

**Copy-paste prompt (replace [BRACKETS]):** Add anticipation to [menu/drawer/hero element]: before the main move, a brief 80-120ms wind-up in the opposite direction (drawer nudges in 4px before sliding out; headline dips before rising), then the action with ease-out. Keep total under 450ms, never delay urgent feedback (button press, error). (Also in #86 — apply where users might miss the movement.) Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #86; wind-up making controls feel laggy.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 150 · Staging — one clear focus

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Each screen stages one main subject; everything else supports it, nothing competes.

**Best used on:** Heroes, product pages, pricing, dashboards

**Copy-paste prompt (replace [BRACKETS]):** Restage [page/screen] around one focus: decide the single thing users should notice/do first ([headline+CTA / product / price]), make it biggest/highest-contrast with clear space around it, and demote everything else (smaller, quieter, lower). Remove or move competing banners/badges. Test with a 3-second squint test: a new visitor must say what the page offers and what to tap next. (Related: stage the focus #76, one primary button #22.) Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #76; two 'primary' CTAs fighting.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 151 · Pose-to-pose keyframes

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Design the key poses (start, middle, end) first, then let easing fill between — motion stays intentional.

**Best used on:** Complex transitions, onboarding, product animations

**Copy-paste prompt (replace [BRACKETS]):** Design [animation] pose-to-pose: define the start pose, the key middle pose (where meaning changes), and the end pose as static frames first; approve those three, then animate between them with ease-out/spring and 250-450ms total. No random in-between wobble. Provide the three frames as screenshots for approval before building. Useful for onboarding, success moments and product morphs. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Animating first and hoping; middle pose looking broken/melted.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 152 · Follow-through — parts settle last

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Main element stops first, attached parts (badge, shadow, contents) settle a beat later.

**Best used on:** Cards, drawers, toasts, expanding panels

**Copy-paste prompt (replace [BRACKETS]):** Add follow-through to [card/panel]: the container arrives first, then inner contents (title, badge, shadow) settle 40-80ms later with a smaller ease, like loose parts catching up. Keep offsets tiny (4-8px), total under 500ms, nothing blocks reading/clicking. (Also in #87 — contents-settle-last implementation.) Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #87; contents lagging so long the panel feels empty.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 153 · Slow in and slow out (easing)

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Movement accelerates gently and decelerates into place; constant speed feels robotic.

**Best used on:** All UI motion — panels, menus, scroll reveals

**Copy-paste prompt (replace [BRACKETS]):** Audit easing on [site]: entrances ease-out (fast start, gentle land), exits ease-in and shorter, on-screen moves ease-in-out, nothing linear except loaders/progress. Define tokens (--ease-out-strong, durations 150/250/400ms) and replace default/linear curves everywhere. (Also in #89/#98 — this is the principle behind them.) Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #89/#98; ease-in entrances feeling sluggish.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 154 · Arcs — move in curves

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Natural movement follows arcs, not straight lines; curved paths feel alive and premium.

**Best used on:** Floating buttons, flying-to-cart, cursor trails, hero elements

**Copy-paste prompt (replace [BRACKETS]):** Move [element] along an arc instead of a straight line: e.g. add-to-cart thumbnail curves up and into the cart icon, floating actions arc out from the plus button, hero badges drift on gentle curved paths. Use offset-path or cubic-bezier translation, 400-700ms ease-out, landing exactly on target with a small settle. Reduced motion: fade in place. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Arc so wide it looks like a mistake; landing missing the target.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 155 · Secondary action supports the main

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Small supporting motion (shadow, badge, background) reinforces the main action without stealing focus.

**Best used on:** Buttons, cards, success states, hero sections

**Copy-paste prompt (replace [BRACKETS]):** Add secondary action to [main interaction]: while the primary element moves/confirms, supporting details react subtly — shadow deepens, badge pops, background dims slightly, count rolls. Secondary motion stays smaller/slower than the main event and never triggers alone. Example: add-to-cart button confirms (main) while cart badge pulses (secondary, see #71). Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Secondary motion louder than the main action.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 156 · Snappy timing under 300ms

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Everyday UI responds in under 300ms; slower feels broken, faster feels abrupt.

**Best used on:** Menus, toggles, tabs, hovers, button feedback

**Copy-paste prompt (replace [BRACKETS]):** Retiming pass on [site]: everyday interactions (menu, toggle, tab, hover, press) complete in 150-300ms, entrances up to 400ms, only hero/showpiece moments longer. Button press feedback starts instantly (under 100ms). Measure with slow-motion recording; anything over 300ms in daily UI gets shortened or justified. (Related: Doherty threshold #80, dropdowns #82.) Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #80/#82; cutting so short motion becomes a jump cut.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 157 · Exaggerated feedback for key moments

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Important confirmations get bigger-than-life feedback so users never wonder 'did it work?'

**Best used on:** Payment success, order placed, milestones, streaks

**Copy-paste prompt (replace [BRACKETS]):** Exaggerate feedback only at [key moment]: payment/order success gets a clear check draw + headline + summary (plus optional confetti #121), save gets a visible 'Saved ✓' state, errors get shake + words. Routine actions stay subtle. Feedback must confirm the real result with specifics (order number, amount, next step), not just animation. Never exaggerate errors into alarms. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Celebrating routine clicks; animation without useful confirmation details.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 158 · Solid drawing — real 3D depth

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Elements have consistent light, shadow and depth so the interface feels like solid objects.

**Best used on:** Cards, buttons, layered UI, product visuals

**Copy-paste prompt (replace [BRACKETS]):** Give [UI/cards] solid depth: one consistent light source (top), shadows falling the same direction, layered elevation (rest < hover < modal), and tactile button highlights (see #100). Check overlapping elements read in the right order at a glance. Flat design is fine — inconsistent fake depth is not. Define elevation tokens and apply everywhere. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Shadows pointing different directions; depth so heavy it looks dated.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 159 · Overall appeal — polish as a whole

**Category:** @charles.unemployed — Principles

**What it does (plain English):** The whole page feels crafted: spacing, type, colour and motion agree with each other.

**Best used on:** Full-site reviews, landing pages, rebrands

**Copy-paste prompt (replace [BRACKETS]):** Do an overall-appeal pass on [page]: check spacing rhythm (one spacing scale), type hierarchy (3-4 sizes), colour discipline (one hue family #104), alignment lines (#101), shadow consistency and motion timing all agree. Fix the five most 'off' details first, screenshot before/after, and stop when removing anything else would hurt clarity. Appeal is consistency, not decoration. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Adding decoration instead of fixing inconsistency.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 160 · Fitts's law — big, close targets

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Frequent/important targets are big and close to where the thumb/cursor already is.

**Best used on:** CTAs, checkout, mobile nav, toolbars

**Copy-paste prompt (replace [BRACKETS]):** Apply Fitts's law to [flow]: primary actions large (min 48px tall on mobile), placed near the natural thumb/cursor path and near related content (buy button beside price), edge/corner placement for frequent actions. Destructive actions small and far (see #57). (Also in #78 — this row is the principle; #78 is the audit.) Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #78; giant buttons crowding out content.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 161 · Bigger hit areas than the visual

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Tap area extends beyond the visible icon, so small icons are still easy to hit.

**Best used on:** Icon buttons, checkboxes, close ×, pagination, chips

**Copy-paste prompt (replace [BRACKETS]):** Expand hit areas on [site]: every icon button, checkbox, close × and chip gets at least a 44x44px tap area (padding or pseudo-element) even if the visual icon is 20px, without changing layout. Check adjacent targets don't overlap ambiguously, focus ring shows the full hit area, and test with thumbs on a real phone. (Companion to Fitts #160/#78.) Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Overlapping hit areas causing wrong taps.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 162 · Hick's law — fewer choices, faster decisions

**Category:** @charles.unemployed — Principles

**What it does (plain English):** More options = slower decisions; group, prioritise or step choices to speed users up.

**Best used on:** Pricing plans, menus, filters, onboarding, service lists

**Copy-paste prompt (replace [BRACKETS]):** Apply Hick's law to [options/menu/plans]: cut or group choices — highlight one recommended option, group long lists under headings, use progressive steps for complex choices (see #55), and hide advanced options behind 'More'. Keep total visible choices per decision ideally under 7. (Also in #79 — principle version.) Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #79; hiding options users genuinely need.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 163 · Miller's law — chunk into 7±2

**Category:** @charles.unemployed — Principles

**What it does (plain English):** People hold about 7 items in mind; chunk long content into small labelled groups.

**Best used on:** Forms, feature lists, phone numbers, dashboards, menus

**Copy-paste prompt (replace [BRACKETS]):** Chunk [content/form/list] into groups of 5-7 max with clear headings: split long forms into labelled sections/steps, group features under 3-4 headings, format phone/card numbers in chunks (05x xxx xxxx), and summarise dashboards into a few key numbers first. Each chunk must make sense alone. Test by asking someone to recall the groups after 10 seconds. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Chunking into so many groups the page feels fragmented.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 164 · Doherty threshold — under 400ms response

**Category:** @charles.unemployed — Principles

**What it does (plain English):** If the system responds within ~400ms, users stay in flow; slower needs instant feedback.

**Best used on:** Search, filters, add-to-cart, page transitions, chat

**Copy-paste prompt (replace [BRACKETS]):** Audit response times on [site] against the 400ms Doherty threshold: taps show instant feedback (press state, skeleton, optimistic update), search/filter results or skeletons appear under 400ms, and anything slower shows progress with honest status. Optimistic UI must roll back cleanly on failure. (Also in #80 — principle version.) Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #80; optimistic success that later silently fails.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 165 · Postel's law — accept varied input

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Be liberal in what you accept: phone/date/code formats users type should just work.

**Best used on:** Phone, date, code, search, address fields

**Copy-paste prompt (replace [BRACKETS]):** Apply Postel's law to [form fields]: accept phone numbers with spaces/dashes/+971/0 prefixes and normalise them; accept dates in common formats with a picker fallback; accept codes in any case with/without dashes; trim spaces; forgive typos in search (see forgiving search #25). Show the cleaned value back ('We'll WhatsApp +971 5x xxx xxxx') so users can verify. Only reject what truly cannot be understood, with a fix-it message (#53). Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Silently 'fixing' input into a wrong number; accepting invalid payment data.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 166 · Jakob's law — match known conventions

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Users expect your site to work like sites they already know; don't reinvent basics.

**Best used on:** Navigation, cart, checkout, icons, gestures

**Copy-paste prompt (replace [BRACKETS]):** Audit [site] against Jakob's law: logo top-left goes home, cart top-right, hamburger/search where expected, standard icons with labels (#26), checkout steps in the usual order, swipe/back behaviours matching platform norms. Save originality for brand/hero moments, never for navigation, forms or payment. List every unconventional element and justify or normalise it. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Creative navigation nobody can find; novel checkout losing sales.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 167 · Frequency of use sets animation budget

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Daily actions get near-zero animation; rare moments can afford delight.

**Best used on:** Dashboards, admin, checkout vs onboarding/success

**Copy-paste prompt (replace [BRACKETS]):** Set animation budget by frequency on [site]: actions done many times a day (tab switch, save, filter) get 0-150ms or none; weekly actions up to 300ms; rare moments (onboarding, order success) may use 600ms+ delight. Audit the top 10 most-used actions and strip their animation first. (Also in #77 — principle version.) Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #77; delightful animation users must watch 50 times a day.

**Source reel:** @charles.unemployed — 20 principles UX/animation
(12 Dec 2026)

## 168 · Delete redundant eyebrow text

**Category:** @charles.unemployed — Landing / Unslop

**What it does (plain English):** Remove the small label above headlines when it just repeats the headline — it adds noise, not meaning.

**Best used on:** Hero/section headers on landing pages

**Copy-paste prompt (replace [BRACKETS]):** Remove redundant eyebrow/kicker text above headlines on [landing page]: delete labels like 'OUR SERVICES' above 'Our Services' or 'WELCOME' above the hero headline. Keep an eyebrow only when it adds real information (category, date, location). Use the freed space for breathing room or a stronger headline. Check every section header the same way. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Deleting eyebrows that carried real context (dates/categories).

**Source reel:** @charles.unemployed — 10 unslop your website/landing
(13 Dec 2026)

## 169 · Remove unnecessary hairline borders

**Category:** @charles.unemployed — Landing / Unslop

**What it does (plain English):** Too many thin borders box everything in; spacing and background shifts separate sections cleaner.

**Best used on:** Cards, sections, pricing tables, dashboards

**Copy-paste prompt (replace [BRACKETS]):** Remove unnecessary hairline borders on [page]: replace 1px borders around every card/section with spacing, subtle background tint shifts, or soft shadows (tinted, #115). Keep borders only where they do real work (inputs, table rows, dividers between unlike items). Check contrast of section boundaries in light/dark mode and at mobile width — structure must stay clear without the lines. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Removing borders until cards merge into mush; inputs losing their affordance.

**Source reel:** @charles.unemployed — 10 unslop your website/landing
(13 Dec 2026)

## 170 · Remove pulsing green dots

**Category:** @charles.unemployed — Landing / Unslop

**What it does (plain English):** Fake 'online/available' pulsing dots are AI-template cliché unless they show real live status.

**Best used on:** Headers, chat widgets, availability badges, dashboards

**Copy-paste prompt (replace [BRACKETS]):** Remove pulsing green dots from [site] unless they reflect real live status: no fake 'online now' / 'available' indicators. If availability is real (support actually online, stock actually live), keep a calm static dot with words ('Replies within an hour', 'In stock') and update it truthfully. Replace decorative pulses with real trust signals: response time, reviews, location. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Pulsing dots implying live support that doesn't exist.

**Source reel:** @charles.unemployed — 10 unslop your website/landing
(13 Dec 2026)

## 171 · Fix hierarchy, enlarge the CTA

**Category:** @charles.unemployed — Landing / Unslop

**What it does (plain English):** Headline biggest, supporting text quieter, CTA unmissable — hierarchy guides the eye to action.

**Best used on:** Hero sections, pricing, landing pages

**Copy-paste prompt (replace [BRACKETS]):** Fix visual hierarchy on [hero/landing]: headline clearly largest, subtext smaller/quieter, ONE primary CTA enlarged (min 52px tall on mobile, generous padding, highest contrast on the page) with descriptive text (#46), secondary action visibly quieter. Remove competing same-size buttons/badges. Squint test: headline → benefit → CTA in that order within 3 seconds. (Related: one primary button #22, staging #150.) Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Enlarging CTA until it looks like a banner ad; shouting headline, whispering price.

**Source reel:** @charles.unemployed — 10 unslop your website/landing
(13 Dec 2026)

## 172 · Open leading and spacing — let it breathe

**Category:** @charles.unemployed — Landing / Unslop

**What it does (plain English):** Generous line-height and section spacing make content feel premium and readable.

**Best used on:** Body copy, hero text, section layout

**Copy-paste prompt (replace [BRACKETS]):** Open up spacing on [page]: body line-height 1.6-1.75, headline leading tight but not cramped (1.05-1.2), paragraph gaps clear, section padding generous (80-120px desktop, 48-64px mobile) on one spacing scale. Shorten line length to 45-75 chars (#60). Compare before/after — same content should feel calmer and more premium, not emptier. Watch mobile scroll length; tighten there first. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** So much space the CTA falls below the fold with no hint.

**Source reel:** @charles.unemployed — 10 unslop your website/landing
(13 Dec 2026)

## 173 · Swap generic glow for elegant gradients

**Category:** @charles.unemployed — Landing / Unslop

**What it does (plain English):** Neon glow blobs look templated; refined gradients in brand hues look designed.

**Best used on:** Hero backgrounds, buttons, cards, dark sections

**Copy-paste prompt (replace [BRACKETS]):** Replace generic glow effects on [page] with elegant gradients: soft multi-stop brand-hue gradients (eased, #106), subtle direction, no neon bloom behind every card/button. Buttons get flat colour or a gentle vertical gradient with tactile highlight (#100). Check text contrast over every gradient stop and dark-mode behaviour. One refined gradient moment per page beats glow everywhere. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Gradient so subtle it looks like a dirty screen; contrast failing mid-gradient.

**Source reel:** @charles.unemployed — 10 unslop your website/landing
(13 Dec 2026)

## 174 · Add subtle grain texture

**Category:** @charles.unemployed — Landing / Unslop

**What it does (plain English):** Fine film grain over flat backgrounds adds richness and hides gradient banding.

**Best used on:** Hero backgrounds, dark sections, image overlays

**Copy-paste prompt (replace [BRACKETS]):** Add subtle grain texture to [hero/section backgrounds]: a fine noise overlay at 3-6% opacity over gradients/photos, fixed (not animated, or very slowly), pointer-events none, sized so it doesn't moiré on retina. Grain should be felt, not seen — zoom to 200% to verify, and check text contrast unchanged. It also masks gradient banding (#106). Skip grain on text-heavy dashboard areas. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Grain so strong it looks like dirt/dust; animated grain causing distraction.

**Source reel:** @charles.unemployed — 10 unslop your website/landing
(13 Dec 2026)

## 175 · Animate dashboard data alive

**Category:** @charles.unemployed — Landing / Unslop

**What it does (plain English):** Product/dashboard previews show data moving (charts drawing, numbers ticking) instead of static screenshots.

**Best used on:** SaaS/agency heroes, feature sections, case studies

**Copy-paste prompt (replace [BRACKETS]):** Make the dashboard preview on [landing page] feel alive: charts draw in on view, key numbers count up (odometer #2), a row highlights or a toast appears in sequence, then it rests — looping gently only if subtle. Use realistic sample data labelled as example if needed, keep text readable, pause off-screen, static final frame for reduced motion. Never fake customer results/metrics as real claims. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Invented metrics presented as real results; motion distracting from CTA.

**Source reel:** @charles.unemployed — 10 unslop your website/landing
(13 Dec 2026)

## 176 · Stagger load, stall on headline

**Category:** @charles.unemployed — Landing / Unslop

**What it does (plain English):** Elements load in sequence but pause on the headline, letting the message land before the rest.

**Best used on:** Hero load animations, landing pages

**Copy-paste prompt (replace [BRACKETS]):** Choreograph hero load on [page]: background settles, headline reveals (masked lines #130) and STALLS — a deliberate beat where only the headline is present — then subtext, CTA and visual stagger in (60-90ms apart). Total under 1.2s, content readable/usable even if animation fails, no layout shift, once only. Reduced motion: everything present immediately. (Related: stagger rows #81.) Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Stall so long users think the page broke; CTA delayed past patience.

**Source reel:** @charles.unemployed — 10 unslop your website/landing
(13 Dec 2026)

## 177 · Hero 3D parallax with cursor

**Category:** @charles.unemployed — Landing / Unslop

**What it does (plain English):** Hero layers shift at different depths with cursor movement, giving gentle 3D depth.

**Best used on:** Hero sections, product showcases, portfolio covers

**Copy-paste prompt (replace [BRACKETS]):** Add cursor parallax to [hero]: foreground product/headline, mid layer and background shift at different rates (max 6-14px) opposite the cursor with smooth lerp, settling when the cursor stops. Keep headline text stable enough to read (smallest movement), disable on touch/reduced motion, and ensure layers never reveal edges/gaps (oversize backgrounds). One hero only — not every section. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Parallax making text hard to read; edges/gaps appearing at extremes.

**Source reel:** @charles.unemployed — 10 unslop your website/landing
(13 Dec 2026)

## 178 · Frosted glass menu over content

**Category:** @arshan.adili — Glass Menus

**What it does (plain English):** Menu slides over the page as frosted glass — content blurs behind it, context stays visible.

**Best used on:** Mobile nav, action menus, filter panels, app-like sites

**Copy-paste prompt (replace [BRACKETS]):** Build a frosted glass menu for [site]: tapping menu slides a translucent panel over the content with backdrop blur (12-20px) and saturation boost, brand-tinted, content faintly visible behind. Panel 280-320ms ease-out from its trigger edge, close reverses, Esc/outside tap closes, focus trapped while open. Fallback solid background where backdrop-filter unsupported; check text contrast over busy photos. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Blur so weak text clashes with content behind; performance jank on low-end phones.

**Source reel:** @arshan.adili — 3 glass menus
(11 Dec 2026)

## 179 · Tab bar bends where thumb taps

**Category:** @arshan.adili — Glass Menus

**What it does (plain English):** Glass tab bar locally bends/dents under the tapping thumb, like pressing soft glass.

**Best used on:** Mobile bottom tab bars, app-style navigation

**Copy-paste prompt (replace [BRACKETS]):** Add bend-on-tap to [mobile tab bar]: pressing a tab locally deforms the glass bar (scale/skew dent centred on the thumb, 150ms) and the selected pill stretches toward the new tab before snapping in. Release springs back softly. Keep labels readable, 44px+ targets, selected state obvious without motion, reduced-motion fallback simple pill glide (#14). Test with real thumbs — effect must feel responsive, not laggy. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Bend delaying navigation; deformation distorting labels.

**Source reel:** @arshan.adili — 3 glass menus
(11 Dec 2026)

## 180 · Highlight stretches, then snaps

**Category:** @arshan.adili — Glass Menus

**What it does (plain English):** Selection highlight stretches toward the next tab, then snaps into place like elastic.

**Best used on:** Tab bars, segmented controls, filter pills

**Copy-paste prompt (replace [BRACKETS]):** Animate tab highlight on [tab bar/segmented control]: the highlight pill stretches (leading edge moves first, trailing edge follows) toward the tapped tab, then snaps/settles with a soft spring, 280-380ms. Labels crossfade colour as the pill passes. Keyboard arrows move selection identically. (Variant of tab pill glide #14 with elastic stretch.) Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #14; stretch so elastic it feels like jelly, not glass.

**Source reel:** @arshan.adili — 3 glass menus
(11 Dec 2026)

## 181 · Never linear — fast start, short stop

**Category:** @arshan.adili — Motion

**What it does (plain English):** Motion starts fast and stops short with easing; linear movement is what makes apps feel cheap.

**Best used on:** All UI animation — menus, panels, buttons, page transitions

**Copy-paste prompt (replace [BRACKETS]):** Remove linear easing from [site] UI motion: use fast-start/short-stop curves (strong ease-out, #98) for entrances and interactions, ease-in only for exits, linear reserved for progress bars/spinners. Audit every transition/animation declaration and list before/after. Same durations, noticeably more expensive feel. (Also in #98/#153 — principle version.) Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #98; easing so strong elements appear to teleport.

**Source reel:** @arshan.adili — why one app looks cheaper = motion
(15 Dec 2026)

## 182 · Keep motion 200-300ms

**Category:** @arshan.adili — Motion

**What it does (plain English):** Most UI motion lives in the 200-300ms sweet spot — faster feels abrupt, slower feels cheap/laggy.

**Best used on:** Menus, modals, tabs, toggles, page transitions

**Copy-paste prompt (replace [BRACKETS]):** Retiming pass on [site] to 200-300ms for standard motion: menus/modals/tabs 220-280ms, micro-feedback 120-180ms, only hero moments longer. Test side by side with current timings on a phone. Nothing everyday may exceed 300ms without justification. (Related: snappy timing #156, dropdowns #82.) Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #82/#156; uniform timing ignoring distance/size.

**Source reel:** @arshan.adili — why one app looks cheaper = motion
(15 Dec 2026)

## 183 · Menus open from the tapped button

**Category:** @arshan.adili — Motion

**What it does (plain English):** Panels grow out of the exact button tapped, so users see where they came from.

**Best used on:** Dropdowns, popovers, action sheets, context menus

**Copy-paste prompt (replace [BRACKETS]):** Make menus open from their trigger on [site]: transform-origin at the tapped button, panel scales/fades from that point (start scale 0.95, #84) toward its final position, 220-280ms ease-out. Closing shrinks back into the same button. (Also in origin-aware menu #17 / popovers #97 — apply consistently to every menu.) Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #17/#97; origin wrong when menu flips near screen edge.

**Source reel:** @arshan.adili — why one app looks cheaper = motion
(15 Dec 2026)

## 184 · Leave faster than you arrive

**Category:** @arshan.adili — Motion

**What it does (plain English):** Exits are quicker than entrances; dismissals should never make users wait.

**Best used on:** Modals, toasts, menus, drawers, page transitions

**Copy-paste prompt (replace [BRACKETS]):** Set exit timing faster than entrance across [site]: enter 250-350ms ease-out, exit 160-220ms ease-in, for modals, menus, toasts (#134) and drawers. Content must not be clickable mid-exit in a broken state, and focus returns to the trigger immediately. (Also in exits shorter #83 — principle version.) Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #83; exit so fast users miss confirmation messages.

**Source reel:** @arshan.adili — why one app looks cheaper = motion
(15 Dec 2026)

## 185 · Close the same way they came in

**Category:** @arshan.adili — Motion

**What it does (plain English):** Elements exit along the path they entered — reverse symmetry keeps spatial memory.

**Best used on:** Drawers, sheets, modals, expanding cards, menus

**Copy-paste prompt (replace [BRACKETS]):** Enforce symmetric enter/exit paths on [site]: a drawer that slid from the right exits right; a card that expanded from a grid shrinks back to its cell (#72); a sheet that rose from the bottom dismisses downward. No element may enter one way and vanish another. Test every overlay open/close pair. Reduced motion: fade both ways. Timing: micro-interactions 150-400ms, entrances ease-out, exits shorter with ease-in, on-screen moves ease-in-out. Nothing may block clicks or reading while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Entering from bottom, fading out in place — users lose track of where it went.

**Source reel:** @arshan.adili — why one app looks cheaper = motion
(15 Dec 2026)

## 186 · Action sheet component

**Category:** @arshan.adili — Components

**What it does (plain English):** Bottom sheet listing actions for one item, with cancel separated — the mobile pattern for 'what can I do with this?'

**Best used on:** Mobile item actions, share menus, photo/product options

**Copy-paste prompt (replace [BRACKETS]):** Build a polished action sheet component for [app/site]: tapping [item/… button] slides up a bottom sheet (280ms ease-out, drag-to-dismiss) listing actions with icons+labels, destructive action in red separated, Cancel as its own button below. Dimmed backdrop, focus trap, Esc/backdrop closes, returns focus to trigger. Actions must do real things; sheet respects safe-area insets. Desktop fallback: dropdown menu from the trigger. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Sheet covering the item it acts on with no context; destructive action beside safe ones.

**Source reel:** @arshan.adili — 12 app parts by name
(15 Dec 2026)

## 187 · Context menu component

**Category:** @arshan.adili — Components

**What it does (plain English):** Right-click/long-press menu appearing at the pointer with actions for that exact element.

**Best used on:** Desktop tables/cards, long-press on mobile, admin tools

**Copy-paste prompt (replace [BRACKETS]):** Build a context menu component for [items]: right-click (desktop) or long-press (mobile) opens a menu at the pointer with actions for that item (Open, Duplicate, Rename, Delete separated in red), keyboard navigable (arrows/Enter/Esc), closes on outside click/scroll. Never hijack right-click where users expect browser menu (text/links) — scope it to [cards/rows] and hint it with a visible … button too. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Trapping users who wanted the browser menu; menu opening off-screen at edges.

**Source reel:** @arshan.adili — 12 app parts by name
(15 Dec 2026)

## 188 · Picker wheel component

**Category:** @arshan.adili — Components

**What it does (plain English):** Scrolling wheel to pick a value (date, time, quantity) with the centred value selected.

**Best used on:** Date/time pickers, quantity, size, duration selectors

**Copy-paste prompt (replace [BRACKETS]):** Build a picker wheel component for [date/time/quantity]: vertical scroll-snap wheel with the centred value highlighted between guide lines, neighbours faded/scaled by distance, momentum + snap, tap a value to centre it. Provide keyboard arrows, typed input alternative, and aria listbox semantics. Default to a sensible value (today/next slot). Mobile-first; desktop may use a dropdown instead. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Wheel as the only input with no typing option; values impossible to land precisely.

**Source reel:** @arshan.adili — 12 app parts by name
(15 Dec 2026)

## 189 · Slider component

**Category:** @arshan.adili — Components

**What it does (plain English):** Draggable track to set a value in a range, with the current value always visible.

**Best used on:** Price filters, volume, before/after, settings, loan calculators

**Copy-paste prompt (replace [BRACKETS]):** Build a polished slider component for [price/setting]: draggable thumb (44px hit area) on a track with filled portion, live value label that follows the thumb, tick marks/labels for key values, keyboard arrows/Home/End support, and typed number input beside it for precision. Dual-thumb version for price ranges with min/max labels. Announce value changes to screen readers without chatter. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Tiny thumb impossible on mobile; value hidden until release.

**Source reel:** @arshan.adili — 12 app parts by name
(15 Dec 2026)

## 190 · Switch component

**Category:** @arshan.adili — Components

**What it does (plain English):** On/off toggle that slides and clearly shows its state in words/colour.

**Best used on:** Settings, filters, notifications, feature toggles

**Copy-paste prompt (replace [BRACKETS]):** Build a polished switch component for [settings]: sliding thumb (200ms, slight stretch #218), track colour + icon/label showing ON/OFF state in words beside it, whole row tappable (44px), keyboard Space toggles, aria-checked correct. State saves immediately with confirmation, or clearly waits for Save — never ambiguous. Disabled switches explain why. (Related: toggle squash #11.) Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Switch state shown by colour only; unclear if change saved.

**Source reel:** @arshan.adili — 12 app parts by name
(15 Dec 2026)

## 191 · Accordion component

**Category:** @arshan.adili — Components

**What it does (plain English):** Stacked headers expand one panel at a time, keeping long content scannable.

**Best used on:** FAQs, service details, specs, filters, terms

**Copy-paste prompt (replace [BRACKETS]):** Build a polished accordion for [FAQs/sections]: headers with title + chevron rotating on open, panel expands smoothly (height animation 250-350ms, contents fade), one open at a time (or allow multiple if comparison matters), deep-linkable open state, keyboard Enter/Space + arrows, aria-expanded correct. Content must exist in HTML for SEO. Mobile headers min 48px. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Accordion hiding pricing/contact info; jumpy height animation.

**Source reel:** @arshan.adili — 12 app parts by name
(15 Dec 2026)

## 192 · Tooltip component

**Category:** @arshan.adili — Components

**What it does (plain English):** Small label explaining an icon/control on hover, focus or tap — help without clutter.

**Best used on:** Icon buttons, chart points, form hints, disabled reasons

**Copy-paste prompt (replace [BRACKETS]):** Build a tooltip component for [icons/controls]: appears after 300ms hover or immediately on keyboard focus, small dark label with arrow pointing at the trigger, positioned to stay on-screen (flips near edges), dismisses on Esc/scroll/leave. Touch: tap toggles. Tooltips supplement labels — icon buttons still need aria-labels (#26), and critical info never lives only in a tooltip. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Tooltip-only instructions mobile users never see; tooltip covering the control.

**Source reel:** @arshan.adili — 12 app parts by name
(15 Dec 2026)

## 193 · Avatar stack component

**Category:** @arshan.adili — Components

**What it does (plain English):** Overlapping profile photos showing who is involved, with a +N count for the rest.

**Best used on:** Team, attendees, social proof, collaborators, reviews

**Copy-paste prompt (replace [BRACKETS]):** Build an avatar stack component for [team/attendees]: overlapping circular photos with ring borders (group-fade aware, #108), +N badge when more than [5], hover/tap spreads or lists names (#125), each avatar alt text with the person's name, fallback initials with brand colours when no photo. Keep total width fixed so layout doesn't shift as people join. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Fake/stock faces implying real customers; stack width jumping.

**Source reel:** @arshan.adili — 12 app parts by name
(15 Dec 2026)

## 194 · Search bar component

**Category:** @arshan.adili — Components

**What it does (plain English):** Prominent search field with icon, clear button, suggestions and forgiving results.

**Best used on:** Site search, product search, directory, help centre

**Copy-paste prompt (replace [BRACKETS]):** Build a polished search bar for [site]: large field with search icon + label/placeholder example, clear × with dissolve (#128), live suggestions dropdown (recent + popular + matching results), forgiving typo tolerance (#25), keyboard navigation, Enter opens results with count and filters. Mobile: expands full-width, keyboard type=search, cancel button. Empty state teaches (#58). Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Search that only works with exact spelling; suggestions covering the keyboard.

**Source reel:** @arshan.adili — 12 app parts by name
(15 Dec 2026)

## 195 · Modal component

**Category:** @arshan.adili — Components

**What it does (plain English):** Centred dialog over a dimmed page for one focused task, with clear escape routes.

**Best used on:** Confirmations, forms, image view, offers, login

**Copy-paste prompt (replace [BRACKETS]):** Build a polished modal component for [task]: opens from its trigger (scale 0.95→1 + fade, 250ms), dimmed/blurred backdrop, title + one primary action + quiet cancel, × close, Esc/backdrop closes (unless unsaved work — then confirm), focus trapped and returned on close, scroll locked behind. Mobile: bottom sheet variant. Never stack modals; never auto-open on load for offers. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Modal trapping keyboard users; auto-popup destroying trust.

**Source reel:** @arshan.adili — 12 app parts by name
(15 Dec 2026)

## 196 · Breadcrumbs component

**Category:** @arshan.adili — Components

**What it does (plain English):** Trail showing where you are in the site hierarchy, each step tappable back up.

**Best used on:** Deep pages — shop categories, docs, service subpages

**Copy-paste prompt (replace [BRACKETS]):** Build breadcrumbs for [deep pages]: Home / Category / Subcategory / Current (current not a link, aria-current), chevron separators, truncates gracefully on mobile (back link + current), structured data (BreadcrumbList) for SEO. Breadcrumbs reflect real hierarchy and match the URL. Place consistently under the header on every deep page. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Breadcrumbs that disagree with navigation/URL; full trail crushing mobile layout.

**Source reel:** @arshan.adili — 12 app parts by name
(15 Dec 2026)

## 197 · Rating stars component

**Category:** @arshan.adili — Components

**What it does (plain English):** Star display/input for reviews — showing average and letting users rate.

**Best used on:** Product cards, reviews, feedback forms, testimonials

**Copy-paste prompt (replace [BRACKETS]):** Build rating stars for [products/reviews]: display mode shows filled/partial stars + count with text equivalent ('4.8 out of 5, 128 reviews', see #62); input mode lets users tap/hover stars with labels (Poor→Excellent), keyboard arrows, required-state message if unrated. Real data only — no invented ratings. Stars min 32px tap area in input mode. Implement it as a shared design token/component so it is consistent everywhere, check it in light and dark mode and at 360px mobile width, and do not change layout or content. Show me before/after at 200% zoom and apply it to [site/component] only.

**Watch out for:** Fake ratings; input stars too small to tap accurately.

**Source reel:** @arshan.adili — 12 app parts by name
(15 Dec 2026)

## 198 · Glass shatter reveal

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** Image/panel shatters like glass into shards to reveal what's behind.

**Best used on:** Hero reveals, product launches, dramatic transitions

**Copy-paste prompt (replace [BRACKETS]):** Build a glass shatter reveal for [hero/panel]: on scroll/click the surface cracks then breaks into shards that fall/fade revealing [next image/section] beneath, 900-1300ms, once only with a replay option. Canvas/WebGL, lazy-loaded, headline/CTA outside the shattering area. Mobile/reduced-motion fallback: crossfade. Use for one dramatic moment, never on checkout/forms. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Shards obscuring the revealed offer; effect replaying every scroll.

**Source reel:** @arshan.adili — 10 website effects AI won't add
(14 Dec 2026)

## 199 · Silk page flow

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** Page/sections flow like silk fabric as you scroll, soft waves through the layout.

**Best used on:** Fashion, beauty, wedding, premium brand pages

**Copy-paste prompt (replace [BRACKETS]):** Add silk flow to [page/hero]: background/sections undulate with soft fabric-like waves tied to scroll velocity, settling flat when scrolling stops; text stays on a stable layer and fully readable. Subtle amplitude (few px), GPU-friendly transforms, paused off-screen. Fallback static elegant gradient (#173). Suits wedding/fashion/premium — not dashboards. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Waves distorting text/prices; seasickness from constant motion.

**Source reel:** @arshan.adili — 10 website effects AI won't add
(14 Dec 2026)

## 200 · Pour scroll

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** Content pours in like liquid filling the section as you scroll, level rising with progress.

**Best used on:** Story sections, product benefits, progress storytelling

**Copy-paste prompt (replace [BRACKETS]):** Build pour scroll for [section]: a liquid fill level rises inside [container/product outline] as the user scrolls through the section, revealing benefit lines at fill milestones, surface wobbling slightly. Scroll-linked and reversible, final state complete/readable, progress obvious. Mobile identical; reduced motion shows filled final state with all lines. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Fill hiding text mid-pour; scroll length so long users give up.

**Source reel:** @arshan.adili — 10 website effects AI won't add
(14 Dec 2026)

## 201 · Flashlight mode

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** Dark page where a torch beam following the cursor reveals content in its circle.

**Best used on:** Heroes, portfolios, product reveals, playful 404s

**Copy-paste prompt (replace [BRACKETS]):** Build flashlight mode for [hero/section]: dark surface, a soft-edged light circle follows the cursor revealing [image/text] inside the beam, headline/CTA always visible outside the effect. Touch: beam follows finger drag, plus an auto-sweep hint so mobile users discover it. Provide 'lights on' toggle for accessibility. Never hide essential info (price/contact) in the dark. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Essential content undiscoverable; mobile users seeing a black box.

**Source reel:** @arshan.adili — 10 website effects AI won't add
(14 Dec 2026)

## 202 · Pond ripple

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** Clicks/taps send ripples across the surface like a stone in a pond.

**Best used on:** Hero backgrounds, image galleries, calm brand moments

**Copy-paste prompt (replace [BRACKETS]):** Add pond ripple to [hero/image]: click/tap (and gentle cursor move) creates expanding concentric ripples distorting the image/background like water, fading over 1-1.5s, multiple ripples interfering naturally. WebGL/canvas, capped ripple count, paused off-screen, text layer unaffected. Reduced motion: no ripple. Calm brands (spa, wedding, water products) suit it best. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Ripples distorting faces/products; constant rain of ripples from mouse move.

**Source reel:** @arshan.adili — 10 website effects AI won't add
(14 Dec 2026)

## 203 · Photo trail

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** Moving the cursor leaves a trail of photos that pop in and fade behind it.

**Best used on:** Portfolios, galleries, agency heroes, event pages

**Copy-paste prompt (replace [BRACKETS]):** Build a photo trail hero for [page]: moving the cursor spawns small photos (portfolio/work samples) at intervals along the path, each popping in with slight rotation then fading/scaling out, max ~8 alive. Headline/CTA above the trail and clickable. Touch: trail follows drag, or auto-plays a gentle path. Preload images, cap size for performance, static collage fallback. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Trail covering the headline/CTA; huge images tanking load speed.

**Source reel:** @arshan.adili — 10 website effects AI won't add
(14 Dec 2026)

## 204 · Sunset scroll

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** Scrolling shifts the scene through sunset colours — sky, light and shadows change with progress.

**Best used on:** Story pages, travel, wedding, day-to-night product stories

**Copy-paste prompt (replace [BRACKETS]):** Create sunset scroll for [page/section]: scroll progress drives a colour journey (day → golden hour → dusk) across background gradients, image tint and shadow warmth, with copy stops at each phase. Text contrast must pass at every phase (test the darkest), progress reversible, final CTA section fully readable. Reduced motion: pick the golden-hour frame statically. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Text unreadable at dusk phase; colour journey with no content payoff.

**Source reel:** @arshan.adili — 10 website effects AI won't add
(14 Dec 2026)

## 205 · Book flip

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** Pages flip like a real book/magazine to browse content.

**Best used on:** Catalogues, portfolios, wedding albums, menus, lookbooks

**Copy-paste prompt (replace [BRACKETS]):** Build a book flip viewer for [catalogue/album]: pages turn with 3D curl/flip (drag corner, tap edges, arrows, keyboard), page numbers, contents jump, and zoom for detail. Mobile swipe to flip, pinch/button zoom, images lazy-loaded per spread. Provide a plain grid/list view alternative for accessibility/SEO. Real page content as HTML/images with alt text. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Flip hiding text from search/screen readers; unreadable small page text.

**Source reel:** @arshan.adili — 10 website effects AI won't add
(14 Dec 2026)

## 206 · Follow text (cursor/path)

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** Text follows the cursor or travels along a path, letters trailing like a ribbon.

**Best used on:** Hero headlines, playful brands, loading/empty states

**Copy-paste prompt (replace [BRACKETS]):** Add follow text to [hero/element]: a short phrase's letters trail behind the cursor with spring lag (each letter follows the previous), or text travels along an SVG path on scroll. Keep it to a short playful phrase, main headline/CTA static and readable, disable on touch/reduced motion (show phrase statically). Never make essential instructions chase the cursor. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Unreadable wobbling paragraph; text lagging so far it feels broken.

**Source reel:** @arshan.adili — 10 website effects AI won't add
(14 Dec 2026)

## 207 · Liquid glass surface

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** Glass panels with liquid refraction — edges bend light like thick curved glass.

**Best used on:** Nav bars, cards, modals, premium product UI

**Copy-paste prompt (replace [BRACKETS]):** Apply liquid glass to [nav/cards/panel]: translucent surface with backdrop blur plus edge refraction/highlight so content bends slightly at panel edges, specular rim light, soft shadow. Keep text contrast AA over any background, fallback to frosted glass (#178) then solid where unsupported, and limit to key surfaces for performance. Test over photos and in dark mode. Keep it as the ONE hero effect on this page. Performance budget: page must stay fast on a mid-range phone (lazy-load the effect, pause it off-screen). Respect prefers-reduced-motion with a static fallback, test at 360px mobile width, and make sure all text/CTA content works even if the effect never loads. Apply it to [page/section] only and keep the rest of the site unchanged.

**Watch out for:** Refraction making text wavy; GPU jank with many glass panels.

**Source reel:** @arshan.adili — 10 website effects AI won't add
(14 Dec 2026)

## 208 · Play to pause morph button

**Category:** @arshan.adili — Buttons

**What it does (plain English):** Play triangle morphs into pause bars in place, state always obvious.

**Best used on:** Video/audio players, reels, testimonials, demos

**Copy-paste prompt (replace [BRACKETS]):** Build a play/pause morph button for [player]: triangle morphs to pause bars (shared strokes, 200ms, see icon morph #123), button 48px+, aria-label switches Play/Pause, pressed state visible, works with keyboard Space. Show progress ring/bar around it if media is short. Rapid taps settle on latest state. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #123; icon morphing but label not updating.

**Source reel:** @arshan.adili — 11 buttons not AI slop
(14 Dec 2026)

## 209 · Bookmark fills bottom-up

**Category:** @arshan.adili — Buttons

**What it does (plain English):** Bookmark icon fills with colour from bottom to top when saved, like liquid filling.

**Best used on:** Save for later, favourites, reading lists, wishlists

**Copy-paste prompt (replace [BRACKETS]):** Animate bookmark save on [card/article]: tapping fills the bookmark shape bottom-up with brand colour (clip/mask rise, 300ms) plus a tiny pop, label switches Save→Saved, toast/undo offered (#6). Unsaving drains quickly. Persist state, aria-pressed correct, 44px target. (Related: like burst #134 — fill suits bookmarks.) Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Fill animation but state not persisted after refresh.

**Source reel:** @arshan.adili — 11 buttons not AI slop
(14 Dec 2026)

## 210 · Add-to-cart item flies to cart

**Category:** @arshan.adili — Buttons

**What it does (plain English):** Product thumbnail arcs from the button into the cart icon, cart badge pulses on landing.

**Best used on:** Shop grids, product pages, quick-add

**Copy-paste prompt (replace [BRACKETS]):** Animate add-to-cart on [product]: on tap, a small thumbnail of the product flies in an arc (see arcs #154) from the button/card into the cart icon over 600-800ms, shrinking as it lands; cart badge pulses and count rolls up on landing; button shows 'Added ✓' briefly. If cart icon is off-screen (mobile), fly to the sticky cart bar instead. Reduced motion: badge pulse + text only. Never delay the actual cart update. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Thumbnail flying to a cart icon users can't see; animation blocking next tap.

**Source reel:** @arshan.adili — 11 buttons not AI slop
(14 Dec 2026)

## 211 · Download becomes progress

**Category:** @arshan.adili — Buttons

**What it does (plain English):** Download button turns into its own progress bar, then a done/open state.

**Best used on:** Downloads, exports, brochures, CV/report generators

**Copy-paste prompt (replace [BRACKETS]):** Make [download button] become progress: on click it morphs into a progress bar/percentage (real progress where possible, honest indeterminate otherwise), then settles into 'Downloaded — Open' with a check (#124). Button width stays fixed, cancel option for large files, errors show retry in place. (Variant of button-to-progress #16 for downloads.) Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #16; fake progress finishing before the file is ready.

**Source reel:** @arshan.adili — 11 buttons not AI slop
(14 Dec 2026)

## 212 · Send paper-plane flies

**Category:** @arshan.adili — Buttons

**What it does (plain English):** Send icon turns into a paper plane that flies off, confirming the message left.

**Best used on:** Contact forms, chat, newsletter, quote requests

**Copy-paste prompt (replace [BRACKETS]):** Animate send on [form/chat]: on submit the send icon becomes a paper plane that flies off diagonally (arc, 500ms) while the button shows 'Sending…', then success state ('Sent ✓ — we reply within [time]') only after real confirmation. Errors return the plane with a fix-it message (#53). Keep form data until confirmed sent. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Plane flying before the message actually sends; losing typed message on error.

**Source reel:** @arshan.adili — 11 buttons not AI slop
(14 Dec 2026)

## 213 · Mic pulses with voice level

**Category:** @arshan.adili — Buttons

**What it does (plain English):** Microphone button pulses/rings in time with actual voice volume while recording.

**Best used on:** Voice search, voice notes, dictation, AI chat

**Copy-paste prompt (replace [BRACKETS]):** Build a voice-level mic button for [search/chat]: while recording, rings/pulse scale with real microphone amplitude (Web Audio analyser), timer counts up, tap to stop, transcript appears live, cancel discards. Ask permission with a clear explanation first, handle denial gracefully with typing fallback, aria-live status ('Listening…'). Never record without a visible indicator. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Fake pulsing unrelated to voice; recording with no clear stop/indicator.

**Source reel:** @arshan.adili — 11 buttons not AI slop
(14 Dec 2026)

## 214 · Resend code countdown

**Category:** @arshan.adili — Buttons

**What it does (plain English):** Resend button counts down honestly, then enables — no guessing when to retry.

**Best used on:** OTP/login, email verification, password reset

**Copy-paste prompt (replace [BRACKETS]):** Build resend-code countdown on [verification screen]: after sending, 'Resend code' disables with a visible countdown ('Resend in 0:30'), then enables; tapping resends and restarts a slightly longer cooldown. Show where the code went (masked number/email), allow changing it, accept pasted codes with autofill (one-time-code autocomplete), slashed-zero font for the code (#107). Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Countdown resetting on refresh to trap users; no way to fix a wrong number.

**Source reel:** @arshan.adili — 11 buttons not AI slop
(14 Dec 2026)

## 215 · Follow flips to Following

**Category:** @arshan.adili — Buttons

**What it does (plain English):** Follow button flips/rolls over into Following state, unfollow is deliberate.

**Best used on:** Social profiles, creators, shops, community features

**Copy-paste prompt (replace [BRACKETS]):** Animate follow button on [profile]: tapping flips/rolls the button (3D flip or text roll #120) from 'Follow' (filled) to 'Following' (quiet outline + check), follower count rolls up. Unfollowing requires a deliberate tap with confirm if it loses benefits. Persist state, aria-pressed, instant feedback with rollback on failure. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Accidental unfollow from a stray tap; count and button disagreeing.

**Source reel:** @arshan.adili — 11 buttons not AI slop
(14 Dec 2026)

## 216 · Delete asks twice inline

**Category:** @arshan.adili — Buttons

**What it does (plain English):** Delete button itself turns into 'Sure? Delete' inline — no modal, no accidental loss.

**Best used on:** Lists, settings, admin, cart, saved items

**Copy-paste prompt (replace [BRACKETS]):** Build inline double-confirm delete for [item]: first tap turns the button into 'Delete?' with Confirm/Cancel options in place (auto-reverts after 4s), second tap deletes with collapse animation (#10) and Undo toast where possible. Keep delete separated from safe actions (#57), red only on the confirm step, keyboard accessible. For irreversible account deletion, use type-to-confirm instead. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #10/#57; confirm state so similar users double-tap through it.

**Source reel:** @arshan.adili — 11 buttons not AI slop
(14 Dec 2026)

## 217 · Pay locks after one tap

**Category:** @arshan.adili — Buttons

**What it does (plain English):** Pay button locks immediately after one tap, preventing double charges, showing processing.

**Best used on:** Checkout, payment, booking confirmation

**Copy-paste prompt (replace [BRACKETS]):** Lock the pay button on [checkout] after one tap: instantly disable + show spinner/'Processing — do not refresh', prevent double-submit in code too (idempotency), then success check (#124) or a clear error with safe retry ('You were not charged'). Button shows the exact amount before tap ('Pay AED [amount]'). Never leave users unsure whether they paid twice. Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Button re-enabling during processing; error message not saying if charged.

**Source reel:** @arshan.adili — 11 buttons not AI slop
(14 Dec 2026)

## 218 · Toggle stretches while sliding

**Category:** @arshan.adili — Buttons

**What it does (plain English):** Switch thumb stretches as it slides, then snaps into place — liquid, tactile feel.

**Best used on:** Settings switches, filters, theme toggle

**Copy-paste prompt (replace [BRACKETS]):** Animate toggle stretch on [switch]: thumb stretches horizontally as it slides (scaleX up mid-travel) then snaps round at the end with a soft spring, track colour crossfading, 220-280ms. State readable without motion (label/position), keyboard Space works, aria-checked correct. (Variant of toggle squash #11 / switch component #190.) Timing: micro-interactions 150-400ms, smooth ease-out/spring, never bouncy or slow. No layout shift, no blocking clicks while animating. Respect prefers-reduced-motion (instant/simple fade), test on mobile touch as well as desktop, and keep keyboard focus visible. Apply it to [component] only and keep the rest of the site unchanged.

**Watch out for:** Also in #11/#190; stretch so much the thumb looks broken.

**Source reel:** @arshan.adili — 11 buttons not AI slop
(14 Dec 2026)

## 219 · Search Console setup

**Category:** Launch / SEO

**What it does (plain English):** Verifying the site in Google Search Console so it can appear in organic search and you can see how it shows up.

**Best used on:** Any new website/store at launch

**Copy-paste prompt (replace [BRACKETS]):** Add a launch-checklist step for [SITE URL]: verify ownership in Google Search Console, submit [SITEMAP URL], and confirm the homepage is indexable (no noindex, robots.txt allows crawling). Show a status card that fades in over 200ms when verification passes; respect prefers-reduced-motion by showing it instantly, keep the card fully readable on a 360px mobile screen, and make any 're-check' button keyboard-focusable with a visible focus ring.

**Watch out for:** Verifying the wrong property (www vs non-www) and leaving staging noindex tags live.

**Source reel:** @theecommguy — Ten launch-day essentials before a new site goes live
(14 Nov 2026)

## 220 · Site-speed test before launch

**Category:** Launch / Performance

**What it does (plain English):** Measuring load speed because slow pages quietly reduce sales/conversions.

**Best used on:** Homepage and product/landing pages pre-launch

**Copy-paste prompt (replace [BRACKETS]):** Run a speed audit on [PAGE URL] and fix the top issues until [TARGET, e.g. LCP under 2.5s on mobile]. Lazy-load below-fold images, defer non-critical scripts, and reserve space for images so layout doesn't shift. Any loading skeleton should pulse gently over 300ms, stop entirely under prefers-reduced-motion, work on small mobile viewports without horizontal scroll, and never trap keyboard focus while content loads.

**Watch out for:** Testing only on fast desktop Wi-Fi — test throttled mobile too.

**Source reel:** @theecommguy — Ten launch-day essentials before a new site goes live
(14 Nov 2026)

## 221 · Conversion tracking

**Category:** Launch / Analytics

**What it does (plain English):** Setting up analytics to measure purchases and key actions.

**Best used on:** Stores and lead-gen sites

**Copy-paste prompt (replace [BRACKETS]):** Install conversion tracking for [PLATFORM] on [SITE]: fire events for [KEY ACTIONS, e.g. add-to-cart, checkout started, purchase] with value and currency, then verify each event in the platform's test/debug view before launch. If you add a consent banner, slide it in over 250ms, show it instantly under prefers-reduced-motion, keep accept/decline buttons at least 44px tall on mobile, and return focus on dismiss.

**Watch out for:** Double-counting purchases and tracking without consent where required.

**Source reel:** @theecommguy — Ten launch-day essentials before a new site goes live
(14 Nov 2026)

## 222 · Compress images to modern formats

**Category:** Launch / Performance

**What it does (plain English):** Shrinking image files and serving WebP/AVIF instead of heavy originals.

**Best used on:** Product photos, hero images, galleries

**Copy-paste prompt (replace [BRACKETS]):** Convert all images on [PAGE/SECTION] to WebP with a JPG/PNG fallback, resize to displayed dimensions (max [WIDTH]px), compress under [TARGET KB] each without visible quality loss. Add width/height attributes to prevent layout shift, fade images in over 200ms, disable fade under prefers-reduced-motion, serve smaller mobile variants via srcset, and keep meaningful alt text.

**Watch out for:** Over-compressing product detail shots; forgetting fallback for older browsers.

**Source reel:** @theecommguy — Ten launch-day essentials before a new site goes live
(14 Nov 2026)

## 223 · Email capture with an incentive

**Category:** Launch / Conversion

**What it does (plain English):** Offering a newsletter signup with a discount so visitors return and buy later.

**Best used on:** Homepage footer, popup, checkout

**Copy-paste prompt (replace [BRACKETS]):** Add an email capture block to [LOCATION] offering [INCENTIVE, e.g. X% off first order], one field and one button labelled [BUTTON TEXT]. If using a popup, animate in over 250ms with slight scale-up, show instantly under prefers-reduced-motion, make it dismissible with a large mobile tap target, trap focus while open, close on Escape, return focus to trigger.

**Watch out for:** Showing popup immediately on arrival; not honouring the promised discount.

**Source reel:** @theecommguy — Ten launch-day essentials before a new site goes live
(14 Nov 2026)

## 224 · Collect and show reviews

**Category:** Launch / Trust

**What it does (plain English):** Gathering genuine customer reviews because they help close the sale.

**Best used on:** Product pages, homepage, checkout

**Copy-paste prompt (replace [BRACKETS]):** Add a reviews section to [PAGE] showing [NUMBER] real reviews with star rating, reviewer name and date, plus overall average near [PRODUCT TITLE/PRICE]. Animate cards in with 200ms fade on scroll, disable under prefers-reduced-motion, stack one column on mobile, and make review controls reachable and clearly labelled for keyboard users.

**Watch out for:** Inventing or cherry-picking reviews — only genuine ones; disclose incentives.

**Source reel:** @theecommguy — Ten launch-day essentials before a new site goes live
(14 Nov 2026)

## 225 · Heatmap tool

**Category:** Launch / Analytics

**What it does (plain English):** Installing a heatmap tool to see where people click and drop off.

**Best used on:** Homepage, landing and product pages after launch

**Copy-paste prompt (replace [BRACKETS]):** Install [HEATMAP TOOL] on [SITE] limited to [KEY PAGES], masking all form inputs and personal data by default. If an admin link appears as floating button, fade in over 200ms, keep static under prefers-reduced-motion, never overlap the mobile buy button, and keep it out of regular visitors' tab order.

**Watch out for:** Recording sensitive fields; slowing the page — check speed after installing.

**Source reel:** @theecommguy — Ten launch-day essentials before a new site goes live
(14 Nov 2026)

## 226 · A/B testing

**Category:** Launch / Conversion

**What it does (plain English):** Showing different page versions to different visitors and keeping the winner.

**Best used on:** Headlines, heroes, CTAs, pricing blocks

**Copy-paste prompt (replace [BRACKETS]):** Set up an A/B test on [ELEMENT] on [PAGE]: variant A [CURRENT], variant B [NEW], split 50/50, measure [PRIMARY METRIC] for at least [DURATION/SAMPLE SIZE] before declaring a winner. Both variants render without layout shift or flicker, behave identically under prefers-reduced-motion, look correct on mobile, and keep same focus order/accessible names.

**Watch out for:** Stopping early on a fluke; testing too many changes at once.

**Source reel:** @theecommguy — Ten launch-day essentials before a new site goes live
(14 Nov 2026)

## 227 · FAQ section that answers objections

**Category:** Launch / Conversion

**What it does (plain English):** Answering common questions on the page so doubts don't stop the sale.

**Best used on:** Product pages, pricing pages, homepage

**Copy-paste prompt (replace [BRACKETS]):** Add an FAQ accordion to [PAGE] answering [REAL CUSTOMER QUESTIONS] in plain language, one open at a time. Expand/collapse with smooth 250ms height transition, instant under prefers-reduced-motion, tap targets at least 44px on mobile, real buttons with aria-expanded, focus stays on question button after toggling.

**Watch out for:** FAQs nobody asked while skipping real objections (shipping, returns, price).

**Source reel:** @theecommguy — Ten launch-day essentials before a new site goes live
(14 Nov 2026)

## 228 · Test checkout on a phone

**Category:** Launch / Mobile UX

**What it does (plain English):** Completing a real test purchase on mobile because most shoppers are on phones.

**Best used on:** Any store before launch and after checkout changes

**Copy-paste prompt (replace [BRACKETS]):** Test full checkout on [SITE] on a real phone at [VIEWPORT, e.g. 390px]: add [PRODUCT], apply [DISCOUNT CODE], pay with test method, confirm order email. Fix cut-off buttons, zooming fields, unclear errors; errors fade in 200ms, instant under prefers-reduced-motion, sit next to their field on mobile, and move focus to first error.

**Watch out for:** Only testing desktop, or autofill hiding field problems.

**Source reel:** @theecommguy — Ten launch-day essentials before a new site goes live
(14 Nov 2026)

## 229 · Exaggerate scale for emphasis

**Category:** Visual Design

**What it does (plain English):** Making key text/image much bigger so design stands out instead of looking flat.

**Best used on:** Hero headlines, posters, promo banners

**Copy-paste prompt (replace [BRACKETS]):** Redesign [SECTION/BANNER] so [MAIN WORD/IMAGE] is dramatically larger — at least 2-3x supporting text — cropping boldly at edges if needed, keeping [SUPPORTING DETAILS] small and quiet. Scale hero from 98% to 100% over 300ms on load, skip under prefers-reduced-motion, ensure oversized type wraps cleanly on mobile, keep heading/focus order logical.

**Watch out for:** Scale so extreme the offer/CTA becomes unreadable.

**Source reel:** @theecommguy — Four small design tweaks that change how a layout feels
(30 Oct 2026)

## 230 · Design the layout, don't just place text

**Category:** Layout

**What it does (plain English):** Giving plain content hierarchy (sizes, alignment, spacing) so it reads as designed.

**Best used on:** Event/service sections, cards, landing blocks

**Copy-paste prompt (replace [BRACKETS]):** Rebuild [PLAIN TEXT BLOCK] with hierarchy: [HEADLINE] largest, [KEY DETAIL] medium strong contrast, [SECONDARY DETAILS] small muted, consistent grid, generous spacing. Reveal lines with 150ms staggered fades, all at once under prefers-reduced-motion, stack one column on mobile, preserve semantic heading levels.

**Watch out for:** Hierarchy by size alone with poor contrast on small text.

**Source reel:** @theecommguy — Four small design tweaks that change how a layout feels
(30 Oct 2026)

## 231 · One contrasting focal point

**Category:** Visual Design

**What it does (plain English):** Changing a single repeated element's colour so eye lands where you want.

**Best used on:** Grids of icons/products, feature lists, galleries

**Copy-paste prompt (replace [BRACKETS]):** In [GRID/ROW] of [REPEATED ELEMENTS] on [SECTION], keep all in [BASE COLOUR] except [FEATURED ITEM] in [CONTRAST COLOUR], with short label explaining why it matters. Subtle 200ms pulse/lift on hover/tap, removed under prefers-reduced-motion, contrast works on mobile in bright light, featured item also identifiable by text not colour alone.

**Watch out for:** Highlighting so many items nothing stands out.

**Source reel:** @theecommguy — Four small design tweaks that change how a layout feels
(30 Oct 2026)

## 232 · Break the grid to fix boring

**Category:** Layout

**What it does (plain English):** Offsetting/overlapping elements so static composition feels dynamic.

**Best used on:** Heroes, image+text blocks, testimonials

**Copy-paste prompt (replace [BRACKETS]):** Recompose [SECTION] so [IMAGE/ELEMENT] offsets from grid — overlapping [TEXT BLOCK/CARD] edge by [AMOUNT]px, off-centre — while text stays fully readable. Slide into offset over 350ms on scroll, static under prefers-reduced-motion, clean stacked layout on mobile, focus outlines fully visible despite overlap.

**Watch out for:** Overlaps hiding buttons/text on smaller screens.

**Source reel:** @theecommguy — Four small design tweaks that change how a layout feels
(30 Oct 2026)

## 233 · Replace purple-blue gradients

**Category:** Unslop / Colour

**What it does (plain English):** Swapping default purple-to-blue gradient for brand-drawn colour treatment.

**Best used on:** Hero backgrounds, buttons, dividers

**Copy-paste prompt (replace [BRACKETS]):** Remove purple-blue gradient from [SECTION], replace with [BRAND COLOUR TREATMENT] using [BRAND COLOURS]. Transition background changes over 300ms where interactive, instant under prefers-reduced-motion, verify text contrast on mobile, keep focus outlines visible against new background.

**Watch out for:** Replacing one generic gradient with another.

**Source reel:** @theecommguy — Fifteen visual giveaways that a site was AI-built
(11 Oct 2026)

## 234 · Tone down excessive rounded corners

**Category:** Unslop / Shape

**What it does (plain English):** Reducing oversized radii so cards/buttons look intentional, not template-default.

**Best used on:** Cards, buttons, inputs, image frames

**Copy-paste prompt (replace [BRACKETS]):** Audit [PAGE], reduce radii to consistent system: [SMALL]px inputs/buttons, [MEDIUM]px cards, square where brand is sharper. Hover 150ms background change not shape morph, disable transitions under prefers-reduced-motion, tap targets at least 44px on mobile, focus rings follow new corner shape.

**Watch out for:** Mixing many radii randomly — consistency is the point.

**Source reel:** @theecommguy — Fifteen visual giveaways that a site was AI-built
(11 Oct 2026)

## 235 · Move beyond default Inter

**Category:** Unslop / Typography

**What it does (plain English):** Choosing a typeface pairing with character instead of default template font.

**Best used on:** Headings especially; body stays readable

**Copy-paste prompt (replace [BRACKETS]):** Replace default font on [SITE] with [HEADING FONT] headings and [BODY FONT] text, only weights used, font-display swap. Headline reveal max 250ms, disabled under prefers-reduced-motion, fluid scale on mobile without overflow, at least 16px body, clear focus states on links.

**Watch out for:** Decorative fonts hurting readability or load with too many weights.

**Source reel:** @theecommguy — Fifteen visual giveaways that a site was AI-built
(11 Oct 2026)

## 236 · Retire pill-shaped everything

**Category:** Unslop / Shape

**What it does (plain English):** Using pill buttons/badges sparingly instead of every element a capsule.

**Best used on:** CTAs, tags, nav items

**Copy-paste prompt (replace [BRACKETS]):** Restyle buttons on [PAGE]: primary CTA [SHAPE], secondary as underlined text links, pills only for [TAGS/FILTERS]. Hover/press feedback 150ms, instant under prefers-reduced-motion, mobile tap targets at least 44px, distinct focus outline not clipped by shape.

**Watch out for:** Primary and secondary actions looking equally important.

**Source reel:** @theecommguy — Fifteen visual giveaways that a site was AI-built
(11 Oct 2026)

## 237 · Cut glowing effects

**Category:** Unslop / Effects

**What it does (plain English):** Removing neon glows that signal a generated template.

**Best used on:** Dark heroes, feature cards, CTAs

**Copy-paste prompt (replace [BRACKETS]):** Remove glow halos from [ELEMENTS] on [PAGE]; emphasise with [CONTRAST/SPACING/SINGLE ACCENT]. Hover lift max 200ms soft neutral shadow, removed under prefers-reduced-motion, reads clearly on mobile, glow never only indicator of focus/selection.

**Watch out for:** Dark sections going flat — replace glow with hierarchy.

**Source reel:** @theecommguy — Fifteen visual giveaways that a site was AI-built
(11 Oct 2026)

## 238 · Use bento grids with intent

**Category:** Unslop / Layout

**What it does (plain English):** Avoiding default bento feature layout unless content fits varied cells.

**Best used on:** Feature sections, dashboards, portfolios

**Copy-paste prompt (replace [BRACKETS]):** Rebuild feature section on [PAGE] as [ALTERNATIVE LAYOUT] unless each bento cell holds genuinely different content. Stagger entrances 150ms on scroll, all immediate under prefers-reduced-motion, single column mobile in reading order, keyboard focus follows logical order.

**Watch out for:** Bento cells stuffed with filler to fill grid.

**Source reel:** @theecommguy — Fifteen visual giveaways that a site was AI-built
(11 Oct 2026)

## 239 · Use frosted glass sparingly

**Category:** Unslop / Effects

**What it does (plain English):** Limiting backdrop-blur panels to where they aid readability over imagery.

**Best used on:** Nav over photos, overlay cards

**Copy-paste prompt (replace [BRACKETS]):** Keep frosted glass only on [ELEMENT] over imagery, semi-opaque fallback without backdrop-filter, enough opacity for contrast. Fade in 200ms on scroll, static under prefers-reduced-motion, test performance/readability on mid-range mobile, links focusable with visible outlines.

**Watch out for:** Blur over busy images unreadable; mobile performance.

**Source reel:** @theecommguy — Fifteen visual giveaways that a site was AI-built
(11 Oct 2026)

## 240 · Right-size oversized headlines

**Category:** Unslop / Typography

**What it does (plain English):** Scaling giant headlines to fit message instead of maximum size.

**Best used on:** Heroes, section titles

**Copy-paste prompt (replace [BRACKETS]):** Set headline on [SECTION] fluid between [MIN]px and [MAX]px fitting [HEADLINE TEXT] in at most [NUMBER] lines, line-height 1.05-1.15. Animate 300ms fade/rise, instant under prefers-reduced-motion, no overflow/orphan lines on mobile, real heading element for screen readers.

**Watch out for:** Headlines so big CTA falls below fold on mobile.

**Source reel:** @theecommguy — Fifteen visual giveaways that a site was AI-built
(11 Oct 2026)

## 241 · Drop floating 3D shapes

**Category:** Unslop / Visual Design

**What it does (plain English):** Removing decorative floating 3D blobs that add no meaning.

**Best used on:** Hero backgrounds, empty corners

**Copy-paste prompt (replace [BRACKETS]):** Remove floating 3D shapes from [SECTION], replace interest with [REAL PRODUCT IMAGE/CUSTOM ILLUSTRATION/BRAND PATTERN]. Any remaining decorative idle animation slow/subtle, fully stopped under prefers-reduced-motion, hidden/shrunk on mobile never covering text, aria-hidden.

**Watch out for:** Leaving awkward empty space — rebalance layout.

**Source reel:** @theecommguy — Fifteen visual giveaways that a site was AI-built
(11 Oct 2026)

## 242 · Replace generic stock photos

**Category:** Unslop / Imagery

**What it does (plain English):** Swapping obvious stock for real product/team/customer photos.

**Best used on:** Hero, about, testimonials, features

**Copy-paste prompt (replace [BRACKETS]):** Replace stock on [PAGE] with [REAL PHOTOS], consistent crops, WebP under [TARGET KB], descriptive alt text. Fade in 200ms on load, disabled under prefers-reduced-motion, mobile srcset variants, linked images have accessible names and visible focus.

**Watch out for:** Using customer photos without permission.

**Source reel:** @theecommguy — Fifteen visual giveaways that a site was AI-built
(11 Oct 2026)

## 243 · Keyword-rich SEO footer

**Category:** Ecommerce / SEO

**What it does (plain English):** Footer block with relevant keyword-rich text/links about what store sells.

**Best used on:** Ecommerce homepages, category-heavy stores

**Copy-paste prompt (replace [BRACKETS]):** Add SEO footer above main footer on [HOMEPAGE]: short paragraph + grouped links covering [MAIN CATEGORIES/KEYWORDS], written naturally for humans first. Link groups expandable on mobile 250ms accordion, instant under prefers-reduced-motion, tap targets 44px, real buttons aria-expanded, focus stays on toggle.

**Watch out for:** Keyword stuffing / duplicate boilerplate reading as spam.

**Source reel:** @theecommguy — Homepage elements that help a store sell
(30 Aug 2026)

## 244 · Social proof on the homepage

**Category:** Ecommerce / Trust

**What it does (plain English):** Showing real customers/community/reviews prominently to build trust.

**Best used on:** Homepage hero area, below hero, product sections

**Copy-paste prompt (replace [BRACKETS]):** Add social-proof strip to [LOCATION] showing [REAL PROOF] only verifiable figures/quotes. Numbers count up 400ms on scroll, final numbers immediate under prefers-reduced-motion, wraps cleanly on mobile, plain text not images of text for screen readers.

**Watch out for:** Unverifiable claims like invented member counts.

**Source reel:** @theecommguy — Homepage elements that help a store sell
(30 Aug 2026)

## 245 · Clear CTA above the fold

**Category:** Ecommerce / Conversion

**What it does (plain English):** One obvious next action visible immediately on landing.

**Best used on:** Homepage hero, landing pages

**Copy-paste prompt (replace [BRACKETS]):** Redesign hero on [PAGE] so [PRIMARY ACTION] visible without scrolling on desktop and 390px mobile, one primary button [BUTTON TEXT], no competing equal actions. 200ms hover/press, instant under prefers-reduced-motion, button at least 48px mobile, early in focus order with strong focus ring.

**Watch out for:** Three competing CTAs diluting main action.

**Source reel:** @theecommguy — Homepage elements that help a store sell
(30 Aug 2026)

## 246 · Bestsellers up top

**Category:** Ecommerce

**What it does (plain English):** Leading homepage with proven best-sellers instead of only new arrivals.

**Best used on:** Store homepages, collection landings

**Copy-paste prompt (replace [BRACKETS]):** Add bestsellers section near top of [HOMEPAGE]: [NUMBER] proven products image/name/price/rating linking to product pages. Cards 200ms staggered fade on scroll, instant under prefers-reduced-motion, swipeable row or 2-column grid mobile large tap targets, each card single clear link accessible name visible focus.

**Watch out for:** Calling products bestsellers without sales data.

**Source reel:** @theecommguy — Homepage elements that help a store sell
(30 Aug 2026)

## 247 · Front layers are lighter

**Category:** @charles.unemployed — Dark Mode

**What it does (plain English):** In dark mode, surfaces in front get lighter backgrounds, creating depth without mainly shadows.

**Best used on:** App shells, dashboards, settings, cards

**Copy-paste prompt (replace [BRACKETS]):** Apply dark-mode elevation to [PAGE/APP]: surface tokens for [BACKGROUND], [CARD], [POP-UP/SHEET] each foreground layer visibly lighter than behind. Animate layer changes 200ms ease-out; mobile preserve layer order/contrast at 360px; focus rings visible on every surface; prefers-reduced-motion instant switch.

**Watch out for:** Steps too subtle, or so large cards look washed out.

**Source reel:** @charles.unemployed — Dark-mode depth through lighter foreground layers
(13 Dec 2026)

## 248 · Darkest page background

**Category:** @charles.unemployed — Dark Mode

**What it does (plain English):** Base page/app background is darkest layer in hierarchy.

**Best used on:** Page backgrounds, app canvases

**Copy-paste prompt (replace [BRACKETS]):** Set dark-mode background of [PAGE] to darkest token [BACKGROUND COLOR], reserve lighter greys for content on top. Transition 250ms; mobile check contrast in bright light; focus visible on darkest surface; disable transition under prefers-reduced-motion.

**Watch out for:** Pure black everywhere harsh edges; keep token consistent.

**Source reel:** @charles.unemployed — Dark-mode depth through lighter foreground layers
(13 Dec 2026)

## 249 · Cards one step lighter

**Category:** @charles.unemployed — Dark Mode

**What it does (plain English):** Cards/grouped content one lightness step above background read as raised.

**Best used on:** Cards, grouped lists, panels

**Copy-paste prompt (replace [BRACKETS]):** Style [CARD/GROUPED LIST] dark mode one clear step lighter than [PAGE BACKGROUND] token [CARD COLOR]. 180ms ease-out transition theme/hover; mobile padding/tap targets 44px; focus-within visible; remove transitions under prefers-reduced-motion.

**Watch out for:** Nested cards need another step lighter.

**Source reel:** @charles.unemployed — Dark-mode depth through lighter foreground layers
(13 Dec 2026)

## 250 · Pop-ups and sheets are lightest

**Category:** @charles.unemployed — Dark Mode

**What it does (plain English):** Dialogs/pop-ups/bottom sheets closest to user get lightest background.

**Best used on:** Modals, popovers, bottom sheets, menus

**Copy-paste prompt (replace [BRACKETS]):** Give [MODAL/SHEET/MENU] lightest dark token [OVERLAY COLOR] brighter than cards beneath. Entry 220ms fade-rise exit 160ms; mobile bottom sheet safe-area padding; trap focus, visible ring, return focus on close; reduced-motion instant no movement.

**Watch out for:** Too light looks like light mode; keep text contrast.

**Source reel:** @charles.unemployed — Dark-mode depth through lighter foreground layers
(13 Dec 2026)

## 251 · Do not simply invert light mode

**Category:** @charles.unemployed — Dark Mode

**What it does (plain English):** Dark mode rebuilt by re-mapping lightness by depth, not flipping colors.

**Best used on:** Theme systems, token audits, AI UIs

**Copy-paste prompt (replace [BRACKETS]):** Audit dark theme of [SITE/APP], rebuild by elevation: list surfaces [COMPONENT LIST], rank by forwardness, assign progressively lighter backgrounds page to card to pop-up. Cross-fade 300ms; verify 360px hierarchy; focus distinct both themes; instant under prefers-reduced-motion.

**Watch out for:** Brand/accent colors need separate dark values.

**Source reel:** @charles.unemployed — Dark-mode depth through lighter foreground layers
(13 Dec 2026)

## 252 · Metaphorical light-source consistency

**Category:** @charles.unemployed — Dark Mode

**What it does (plain English):** Higher elements closer to imaginary light source, brightness increases with elevation.

**Best used on:** Design systems, multi-layer interfaces

**Copy-paste prompt (replace [BRACKETS]):** Create elevation scale for [DESIGN SYSTEM]: each step [LEVEL 0] to [LEVEL 3 DIALOG] brighter than last, document tokens, animate level changes 200ms. Mobile collapse decorative layers before brightness order; focus rings above surface; reduced-motion no elevation animation.

**Watch out for:** Heavy drop shadows in dark mode look muddy.

**Source reel:** @charles.unemployed — Dark-mode depth through lighter foreground layers
(13 Dec 2026)

## 253 · Grouped settings-list hierarchy

**Category:** @charles.unemployed — Dark Mode

**What it does (plain English):** Settings screen: dark page, lighter grouped rows, lightest pop-up.

**Best used on:** Settings, account, preference panels

**Copy-paste prompt (replace [BRACKETS]):** Build dark [SETTINGS/ACCOUNT] screen for [APP]: page darkest, groups lighter rounded cards, confirmation pop-up lightest. Group expansion 200ms ease-out; mobile full-width groups 44px rows; focus visible on card; disable expansion under prefers-reduced-motion.

**Watch out for:** Strong row dividers fight layered-surface effect.

**Source reel:** @charles.unemployed — Dark-mode depth through lighter foreground layers
(13 Dec 2026)

## 254 · Pick one base font size

**Category:** @charles.unemployed — Typography

**What it does (plain English):** Every text size derived from single base instead of guessed individually.

**Best used on:** Websites, apps, design systems, landings

**Copy-paste prompt (replace [BRACKETS]):** Set type system for [SITE/APP] from base [BASE SIZE e.g. 16px] body, derive every heading/label/caption — no arbitrary sizes. Breakpoint transitions 200ms; mobile body at base or larger; focus ring visible every size; disable transitions under prefers-reduced-motion.

**Watch out for:** One-off sizes creeping via components; enforce tokens.

**Source reel:** @charles.unemployed — A type scale derived from one base size
(16 Dec 2026)

## 255 · Scale up by multiplying by 1.5

**Category:** @charles.unemployed — Typography

**What it does (plain English):** Each larger step previous x1.5, clearly separated headings.

**Best used on:** Headings, hero text, section titles

**Copy-paste prompt (replace [BRACKETS]):** Generate heading sizes for [PAGE] from [BASE SIZE] x1.5 each step (16 body, 24 subheading, 36 headline) applied to [HEADING ELEMENTS]. Responsive change 250ms; mobile cap largest step wrap cleanly 360px; heading links visible focus; remove transitions reduced-motion.

**Watch out for:** 1.5 grows fast; display sizes may need exception.

**Source reel:** @charles.unemployed — A type scale derived from one base size
(16 Dec 2026)

## 256 · Scale down by dividing by 1.2

**Category:** @charles.unemployed — Typography

**What it does (plain English):** Smaller text steps down gently /1.2, captions/metadata readable.

**Best used on:** Captions, metadata, labels, footnotes

**Copy-paste prompt (replace [BRACKETS]):** Derive small sizes for [PAGE] dividing [BASE SIZE] by 1.2 per step (16 to ~13 to ~11) for [CAPTIONS/METADATA/LABELS]. Transitions 180ms; mobile essential info never below smallest step; small interactive text focus ring + 44px tap; honor reduced-motion.

**Watch out for:** Smallest step metadata only, not body/labels.

**Source reel:** @charles.unemployed — A type scale derived from one base size
(16 Dec 2026)

## 257 · Five-step scale: 11 / 13 / 16 / 24 / 36

**Category:** @charles.unemployed — Typography

**What it does (plain English):** Five balanced sizes easy to tell apart at a glance.

**Best used on:** Cards, articles, product pages, content layouts

**Copy-paste prompt (replace [BRACKETS]):** Apply five-step scale to [LAYOUT]: 11px [FINE PRINT], 13px [METADATA], 16px [BODY], 24px [SUBHEADING], 36px [HEADLINE], only these five. Layout change 220ms; mobile same steps headlines wrap not shrink below 24px; visible focus; disable animation reduced-motion.

**Watch out for:** Adjacent steps interchangeable = hierarchy needs weight/spacing fix.

**Source reel:** @charles.unemployed — A type scale derived from one base size
(16 Dec 2026)

## 258 · Headline line-height at 110%

**Category:** @charles.unemployed — Typography

**What it does (plain English):** Large headlines tight 110% leading read as one block.

**Best used on:** Hero headlines, article/section titles

**Copy-paste prompt (replace [BRACKETS]):** Set [HEADLINE] [HEADLINE SIZE] line-height 110%, check 2-3 line wraps. Reveal 300ms fade-rise; mobile descenders/ascenders never collide 360px; headline link focus ring offset; no movement reduced-motion.

**Watch out for:** Tall-ascender fonts/scripts may need more than 110%.

**Source reel:** @charles.unemployed — A type scale derived from one base size
(16 Dec 2026)

## 259 · Subheading line-height at 130%

**Category:** @charles.unemployed — Typography

**What it does (plain English):** Subheadings between headline tightness and body looseness at 130%.

**Best used on:** Subheadings, standfirsts, card titles

**Copy-paste prompt (replace [BRACKETS]):** Style [SUBHEADING] [SUBHEADING SIZE] line-height 130% between 110% headline and 160% body on [PAGE]. Reveal 250ms ease-out; mobile readable measure avoid orphan words; subheading links focusable; remove reveal reduced-motion.

**Watch out for:** Body leading on subheadings disconnects from headings.

**Source reel:** @charles.unemployed — A type scale derived from one base size
(16 Dec 2026)

## 260 · Body line-height at 160%

**Category:** @charles.unemployed — Typography

**What it does (plain English):** Body text generous 160% leading for comfortable reading.

**Best used on:** Paragraphs, articles, descriptions, help

**Copy-paste prompt (replace [BRACKETS]):** Set body on [PAGE] [BASE SIZE] line-height 160%, max line length [65-75 CHARACTERS]. Reveal 200ms if needed; mobile keep 160% margins at least 16px; inline links distinguishable beyond color strong focus ring; honor reduced-motion.

**Watch out for:** 160% wastes space in dense tables/menus.

**Source reel:** @charles.unemployed — A type scale derived from one base size
(16 Dec 2026)

## 261 · Hierarchy you can tell apart instantly

**Category:** @charles.unemployed — Typography

**What it does (plain English):** Scale applied to card makes title/metadata/body instantly distinguishable — the test.

**Best used on:** Content cards, listings, articles, dashboards

**Copy-paste prompt (replace [BRACKETS]):** Rebuild [CONTENT CARD] only type scale: [TITLE] 24/36px, [METADATA] 13/11px, [BODY] 16px 160% leading, check each level at a glance. Hover lift 180ms; mobile stack without shrinking body; logical focus order visible ring; disable hover reduced-motion.

**Watch out for:** Size alone insufficient; weight/color/spacing reinforce.

**Source reel:** @charles.unemployed — A type scale derived from one base size
(16 Dec 2026)

## 262 · Line-and-wash seascape footer

**Category:** @charles.unemployed — Footer Design

**What it does (plain English):** Blue line-and-wash beach illustration calm airy closing scene.

**Best used on:** Travel, wellness, hospitality, coastal brands

**Copy-paste prompt (replace [BRACKETS]):** Footer for [SITE] wide line-and-wash [COASTAL SCENE] layered [BLUE PALETTE] behind links. Fade in 350ms viewport entry; mobile simpler band crop links readable 360px; focus rings visible over artwork; static under prefers-reduced-motion.

**Watch out for:** Pale wash behind small links fails contrast; scrim link area.

**Source reel:** @charles.unemployed — Eight illustrated footer styles worth scrolling for
(14 Dec 2026)

## 263 · Long-exposure light-trail footer

**Category:** @charles.unemployed — Footer Design

**What it does (plain English):** Circular light trails around central subject one clear focal point.

**Best used on:** Portfolios, photography, night/event brands

**Copy-paste prompt (replace [BRACKETS]):** Footer for [SITE] long-exposure [CENTRAL SUBJECT] circled by light trails framing [LOGO/CTA]. Reveal 400ms fade scroll; mobile portrait crop subject/trails intact; links darkened band visible focus; disable reveal reduced-motion.

**Watch out for:** Busy trails behind text destroy legibility.

**Source reel:** @charles.unemployed — Eight illustrated footer styles worth scrolling for
(14 Dec 2026)

## 264 · Mega footer with load-bearing illustration

**Category:** @charles.unemployed — Footer Design

**What it does (plain English):** Large illustrated scene playfully mirrors weight of many footer links.

**Best used on:** Marketplaces, travel, logistics, link-heavy sites

**Copy-paste prompt (replace [BRACKETS]):** Mega footer for [SITE] [LINK COLUMNS] above wide illustration [CARRIERS/JOURNEY SCENE] visually carrying link load. Columns 250ms staggered fade; mobile accordions above shortened band; every link focusable visible focus; remove stagger reduced-motion.

**Watch out for:** Links still need grouping/headings.

**Source reel:** @charles.unemployed — Eight illustrated footer styles worth scrolling for
(14 Dec 2026)

## 265 · Single accent-color glow footer

**Category:** @charles.unemployed — Footer Design

**What it does (plain English):** One accent glow on dark scene only color, eye goes straight there.

**Best used on:** Dark brands, launches, cinematic pages

**Copy-paste prompt (replace [BRACKETS]):** Dark footer for [SITE] single [ACCENT COLOR] glow on [FOCAL OBJECT] only saturated color, [PRIMARY CTA] beside it. Glow fade in 350ms then hold still; mobile glow+CTA first footer viewport; CTA focus contrasts dark+glow; static reduced-motion.

**Watch out for:** Second accent breaks single focal point.

**Source reel:** @charles.unemployed — Eight illustrated footer styles worth scrolling for
(14 Dec 2026)

## 266 · Symmetrical pen-and-ink footer

**Category:** @charles.unemployed — Footer Design

**What it does (plain English):** Symmetrical pen-and-ink illustration balanced composed ending.

**Best used on:** Editorial, heritage, outdoor, craft brands

**Copy-paste prompt (replace [BRACKETS]):** Footer for [SITE] symmetrical pen-and-ink [MOUNTAIN/TOWN SCENE] centered behind/below links fine line [INK COLOR]. Fade 300ms scroll; mobile scale without cropping symmetry; links plain band clear focus; static reduced-motion.

**Watch out for:** Fine detail mush at small sizes; simplify mobile.

**Source reel:** @charles.unemployed — Eight illustrated footer styles worth scrolling for
(14 Dec 2026)

## 267 · Blue-hour cinematic footer

**Category:** @charles.unemployed — Footer Design

**What it does (plain English):** Figure by water at blue hour quiet story-like cinematic mood.

**Best used on:** Storytelling, games, film, premium portfolios

**Copy-paste prompt (replace [BRACKETS]):** Footer for [SITE] blue-hour [SOLITARY FIGURE] beside [WATER/LANDSCAPE] deep blues, links calm lower band. Cross-fade 400ms entry; mobile vertical crop figure/horizon; link contrast/focus over dark; disable fade reduced-motion.

**Watch out for:** Mood image must not slow page; compress lazy-load.

**Source reel:** @charles.unemployed — Eight illustrated footer styles worth scrolling for
(14 Dec 2026)

## 268 · Engraving-style footer

**Category:** @charles.unemployed — Footer Design

**What it does (plain English):** Engraved scene vintage print texture cross-hatched shading.

**Best used on:** Heritage, transport, publishing, seasonal

**Copy-paste prompt (replace [BRACKETS]):** Footer for [SITE] engraving-style [TRAIN/VEHICLE] in [LANDSCAPE] cross-hatching limited [INK/PAPER] palette beneath link columns. Reveal 300ms scroll; mobile simplified bolder lines no moire; links off artwork/paper band visible focus; honor reduced-motion.

**Watch out for:** Dense hatching behind text vibrates; separate bands.

**Source reel:** @charles.unemployed — Eight illustrated footer styles worth scrolling for
(14 Dec 2026)

## 269 · Film-grain monochrome footer

**Category:** @charles.unemployed — Footer Design

**What it does (plain English):** Black-white grainy subject in mist raw photographic energy.

**Best used on:** Fashion, sport, wildlife, bold editorial

**Copy-paste prompt (replace [BRACKETS]):** Footer for [SITE] full-bleed B/W film-grain [SUBJECT IN MOTION] in mist, links darkest calmest area. Fade 350ms entry; mobile crop motion direction links not covering subject; white text/focus contrast over grain; static reduced-motion.

**Watch out for:** Grain plus small text legibility trap; test actual size.

**Source reel:** @charles.unemployed — Eight illustrated footer styles worth scrolling for
(14 Dec 2026)

## 270 · Oversized wordmark footer

**Category:** @arshan.adili — Footers

**What it does (plain English):** Brand name huge across footer width memorable brand stamp.

**Best used on:** Landings, portfolios/agencies, app marketing

**Copy-paste prompt (replace [BRACKETS]):** Footer for [BRAND] wordmark spans nearly full container clamp() scaling cropped slightly baseline [BRAND COLOR] on [BACKGROUND]. Reveal translateY(12px) to 0 opacity 300ms ease-out viewport, disabled reduced-motion. Mobile one line no horizontal scroll, legal links above normal size, logo link visible focus ring.

**Watch out for:** Giant type pushing legal/contact links or overflow.

**Source reel:** @arshan.adili — Footers that build trust at the end of a page
(15 Dec 2026)

## 271 · Final big download / CTA button in footer

**Category:** @arshan.adili — Footers

**What it does (plain English):** One last large unmissable conversion action at page bottom.

**Best used on:** App landings, SaaS, product pages

**Copy-paste prompt (replace [BRACKETS]):** Footer CTA block for [PRODUCT] headline [HEADLINE] one large pill [CTA LABEL] to [URL] min 56px tall. Hover/active scale 1.02/0.98 180ms, remove scale reduced-motion. Mobile full-width padding tap at least 48px, clear focus outline offset.

**Watch out for:** One CTA only — competing buttons dilute decision.

**Source reel:** @arshan.adili — Footers that build trust at the end of a page
(15 Dec 2026)

## 272 · City + live local time in footer

**Category:** @arshan.adili — Footers

**What it does (plain English):** Where team based + current local time feels real reachable.

**Best used on:** Agencies, studios, freelancers, remote teams

**Copy-paste prompt (replace [BRACKETS]):** Footer [BRAND] show '[CITY, COUNTRY] — [HH:MM] local time' Intl.DateTimeFormat timeZone [IANA TIMEZONE] update 30s no layout shift tabular numbers. Fade 200ms first render, none reduced-motion. Mobile stack under columns text at least 14px, contact link visible focus.

**Watch out for:** Wrong timezone destroys trust.

**Source reel:** @arshan.adili — Footers that build trust at the end of a page
(15 Dec 2026)

## 273 · One-line who-made-it credit

**Category:** @arshan.adili — Footers

**What it does (plain English):** Short human maker line replaces generic corporate filler.

**Best used on:** Indie apps, small brands, cafes, creator products

**Copy-paste prompt (replace [BRACKETS]):** One-line maker credit [BRAND] footer '[HUMAN LINE]' warm tone near copyright. Opacity 0-1 250ms scroll view, instant reduced-motion. Mobile wrap max two lines contrast AA, profile links focus underlines/rings.

**Watch out for:** Vague lines read template filler; be specific.

**Source reel:** @arshan.adili — Footers that build trust at the end of a page
(15 Dec 2026)

## 274 · Clear link columns

**Category:** @arshan.adili — Footers

**What it does (plain English):** Labelled link columns scan Product/Company/Legal instantly.

**Best used on:** Multi-page marketing, SaaS, ecommerce

**Copy-paste prompt (replace [BRACKETS]):** Footer link columns [BRAND] headings [PRODUCT/COMPANY/RESOURCES/LEGAL] 4-6 links each left-aligned generous leading. Hover color/underline 150ms, instant reduced-motion. Mobile 2-column then single, tap targets 44px, distinct focus style every link.

**Watch out for:** Overfull columns look SEO spam; curate.

**Source reel:** @arshan.adili — Footers that build trust at the end of a page
(15 Dec 2026)

## 275 · One-box email signup

**Category:** @arshan.adili — Footers

**What it does (plain English):** Single email field + button captures subscribers near-zero friction.

**Best used on:** Newsletters, waitlists, content brands

**Copy-paste prompt (replace [BRACKETS]):** Footer newsletter [BRAND]: headline [PROMISE], one email input visible label not placeholder-only, submit [LABEL]. Inline success/error 200ms fade/slide, disabled reduced-motion; validate blur/submit. Mobile stack input full-width button type=email autocomplete, strong focus rings.

**Watch out for:** State frequency/privacy; placeholder not only label.

**Source reel:** @arshan.adili — Footers that build trust at the end of a page
(15 Dec 2026)

## 276 · Footer that rises from under the page

**Category:** @arshan.adili — Footers

**What it does (plain English):** Footer revealed uncovered beneath main content premium curtain effect.

**Best used on:** Award landings, portfolios, launches

**Copy-paste prompt (replace [BRACKETS]):** Reveal footer [BRAND]: content solid background higher z-index bottom shadow; footer sticky bottom-0 height [FOOTER HEIGHT] revealed scrolling away. Fade within 300ms remove parallax reduced-motion. Mobile if footer taller than viewport static fallback; links keyboard logical visible focus never trapped.

**Watch out for:** Tall footers break mobile; static fallback required.

**Source reel:** @arshan.adili — Footers that build trust at the end of a page
(15 Dec 2026)

## 277 · Main button in thumb reach at the bottom

**Category:** @arshan.adili — App UI / Buttons

**What it does (plain English):** Primary action bottom bar where thumbs naturally rest.

**Best used on:** Mobile flows, checkout, onboarding, booking

**Copy-paste prompt (replace [BRACKETS]):** For [SCREEN] in [APP] primary button [LABEL] sticky bottom bar safe-area padding full-width margins at least 52px. Press scale 0.98 150ms remove reduced-motion. Mobile content scrolls clear bar bottom padding, clear focus ring keyboard/switch.

**Watch out for:** Covering content/system gestures; safe-area insets.

**Source reel:** @arshan.adili — Ten small app-UI decisions that feel premium
(14 Dec 2026)

## 278 · Button labels that say what happens

**Category:** @arshan.adili — App UI / Buttons

**What it does (plain English):** Verb labels confirm exact outcome instead of vague OK.

**Best used on:** Dialogs, forms, settings, destructive confirms

**Copy-paste prompt (replace [BRACKETS]):** Audit buttons [APP/FLOW] rename vague: '[VERB + OBJECT]' instead OK/Yes, '[Cancel]' secondary. Dialog animation 200ms ease-out instant reduced-motion. Mobile labels wrap/stack not truncate, focus rings logical tab order safe action first destructive.

**Watch out for:** Localization length; don't truncate meaning.

**Source reel:** @arshan.adili — Ten small app-UI decisions that feel premium
(14 Dec 2026)

## 279 · One main button per screen

**Category:** @arshan.adili — App UI / Buttons

**What it does (plain English):** Single dominant primary action next step obvious.

**Best used on:** Onboarding, paywalls, forms, empty states

**Copy-paste prompt (replace [BRACKETS]):** Redesign [SCREEN] [APP] only [PRIMARY ACTION] filled primary; demote [SECONDARY] text/ghost lower weight. Transitions 150-200ms none reduced-motion beyond color. Mobile primary first/full-width secondary tap 44px, focus order visual priority visible focus.

**Watch out for:** Equal choices exception — don't fake hierarchy.

**Source reel:** @arshan.adili — Ten small app-UI decisions that feel premium
(14 Dec 2026)

## 280 · Visible step indicator (Step 1 of 3)

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Progress through multi-step flow how much left.

**Best used on:** Signup, checkout, wizards, surveys

**Copy-paste prompt (replace [BRACKETS]):** Progress header [FLOW] [APP]: 'Step [N] of [TOTAL]' thin bar fill [N/TOTAL]%. Animate width 300ms ease-out step change instant reduced-motion. Mobile pinned under app bar tap targets intact, aria-valuenow/label, Back/Continue focusable visible rings.

**Watch out for:** Honest step counts; surprise steps break trust.

**Source reel:** @arshan.adili — Ten small app-UI decisions that feel premium
(14 Dec 2026)

## 281 · Price anchored at bottom near CTA

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Total price beside bottom action cost+commitment together.

**Best used on:** Booking, checkout, paywalls, product detail

**Copy-paste prompt (replace [BRACKETS]):** On [SCREEN] [APP] sticky bottom bar '[TOTAL PRICE] [PERIOD/TAX NOTE]' left [CTA LABEL] right. Options change cross-fade price 200ms tabular numbers instant reduced-motion. Mobile stack price above full-width button, announce changes screen readers, focus on CTA.

**Watch out for:** Show real total fees/taxes; teaser price backfires.

**Source reel:** @arshan.adili — Ten small app-UI decisions that feel premium
(14 Dec 2026)

## 282 · Use standard/native date picker

**Category:** @arshan.adili — App UI / Forms

**What it does (plain English):** Platform picker people know instead custom calendar.

**Best used on:** Booking, scheduling, DOB, delivery forms

**Copy-paste prompt (replace [BRACKETS]):** Replace custom date [FORM] native date input/platform picker [DATE PURPOSE] visible label format hint [FORMAT]. Custom sheet max 250ms removed reduced-motion. Mobile picker not obscured keyboard, input font at least 16px prevent iOS zoom, focus ring error aria-describedby.

**Watch out for:** Validate range; show chosen date plain language.

**Source reel:** @arshan.adili — Ten small app-UI decisions that feel premium
(14 Dec 2026)

## 283 · Grey out locked items instead of hiding

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Locked/premium muted visible what exists/what unlocks.

**Best used on:** Freemium, feature lists, settings, libraries

**Copy-paste prompt (replace [BRACKETS]):** In [APP] [LIST/SCREEN] locked [ITEMS] visible muted reduced opacity lock icon '[UNLOCK LABEL]' tapping explains unlock. Unlock opacity/color 300ms instant reduced-motion. Mobile locked rows at least 48px tappable explanation, icon+text not color alone, unlock keyboard focusable aria-disabled truly disabled.

**Watch out for:** Too grey fails contrast/looks broken.

**Source reel:** @arshan.adili — Ten small app-UI decisions that feel premium
(14 Dec 2026)

## 284 · Preview before posting/publishing

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** See exactly how post/listing appears before commit.

**Best used on:** Social posting, listings, profiles, email campaigns

**Copy-paste prompt (replace [BRACKETS]):** Preview step [CREATE FLOW] [APP] [POST/LISTING] exactly as others see, [EDIT] and [PUBLISH]. Transition 250ms fade/slide instant reduced-motion. Mobile true device width, Publish bottom thumb zone, focus preview heading entry return Edit, focus rings throughout.

**Watch out for:** Preview must match real rendering.

**Source reel:** @arshan.adili — Ten small app-UI decisions that feel premium
(14 Dec 2026)

## 285 · Live results as user types

**Category:** @arshan.adili — App UI / Search

**What it does (plain English):** Search/filter updates instantly instead waiting submit.

**Best used on:** Search, filters, username check, calculators

**Copy-paste prompt (replace [BRACKETS]):** Make [SEARCH/FILTER] [APP] live typing debounced ~200ms subtle 150ms fade changed results clear empty '[NO RESULTS]'. Disable animation reduced-motion reserve space/skeletons no jumping. Mobile input visible above keyboard inputmode/search, aria-live result counts, focus rows without stealing input focus.

**Watch out for:** Debounce/cancel stale; never move focus/scroll typing.

**Source reel:** @arshan.adili — Ten small app-UI decisions that feel premium
(14 Dec 2026)

## 286 · Make whole row tappable

**Category:** @arshan.adili — App UI / Components

**What it does (plain English):** Tap target entire list row not small chevron.

**Best used on:** Settings, menus, message/product lists, nav rows

**Copy-paste prompt (replace [BRACKETS]):** In [APP] [LIST] each entire row one link/button min height 52px title [TITLE] subtitle [SUBTITLE] trailing chevron. Pressed background 150ms no scale reduced-motion. Mobile nested actions separate targets spacing, full-row focus outline keyboard.

**Watch out for:** Nested interactive inside row invalid/confusing.

**Source reel:** @arshan.adili — Ten small app-UI decisions that feel premium
(14 Dec 2026)

## 287 · Drop label above title

**Category:** @arshan.adili — Home Screen / Typography

**What it does (plain English):** Remove eyebrow/kicker above hero title when adds no information.

**Best used on:** App homes, landing heroes, onboarding

**Copy-paste prompt (replace [BRACKETS]):** On [APP] home hero remove eyebrow above [TITLE] title leads tighten top spacing hierarchy size/weight. Fold info into [SUBTITLE] if carried. Entrance fade 250ms removed reduced-motion. Mobile title clears status/app bar, single h1 semantic, hero CTA focus unaffected.

**Watch out for:** Keep eyebrows carrying real context.

**Source reel:** @arshan.adili — Fixing a generic-looking app home screen
(12 Dec 2026)

## 288 · Cut fluff text that doesn't explain app

**Category:** @arshan.adili — Home Screen / Copy

**What it does (plain English):** Delete vague marketing keeping what product does.

**Best used on:** Home heroes, store screenshots, landings

**Copy-paste prompt (replace [BRACKETS]):** Rewrite [APP] hero: title [TITLE], one sentence [WHAT IT DOES + FOR WHOM], delete filler. Title+sentence+CTA only. Entrance 300ms fade/stagger instant reduced-motion. Mobile value prop above fold body at least 16px, CTA focus rings.

**Watch out for:** Don't cut proof/specifics, only empty adjectives.

**Source reel:** @arshan.adili — Fixing a generic-looking app home screen
(12 Dec 2026)

## 289 · Swap default font

**Category:** @arshan.adili — Home Screen / Typography

**What it does (plain English):** Replace framework-default typeface deliberate brand font.

**Best used on:** Template/AI-built apps/sites

**Copy-paste prompt (replace [BRACKETS]):** Replace default font [APP] [BRAND FONT] headings [BODY FONT] UI, font-display swap subset weights. Avoid layout shift fallback metrics; swap fade max 200ms none reduced-motion. Mobile legibility 14-16px tabular numbers prices/stats, focus outlines clear.

**Watch out for:** Licensing/performance; two weights beat six.

**Source reel:** @arshan.adili — Fixing a generic-looking app home screen
(12 Dec 2026)

## 290 · Maximum three text sizes per screen

**Category:** @arshan.adili — Home Screen / Typography

**What it does (plain English):** Three type sizes hierarchy weight/color not size chaos.

**Best used on:** Homes, dashboards, cards, onboarding

**Copy-paste prompt (replace [BRACKETS]):** Audit [SCREEN] [APP] consolidate three sizes [TITLE]/[BODY]/[CAPTION] weight/color sub-hierarchy. Production respects reduced-motion. Mobile smallest at least 12px preferably 13-14, body leading at least 1.4, interactive focus not size-dependent.

**Watch out for:** Data-dense may need fourth deliberate exception.

**Source reel:** @arshan.adili — Fixing a generic-looking app home screen
(12 Dec 2026)

## 291 · Let best photo fill screen

**Category:** @arshan.adili — Home Screen / Imagery

**What it does (plain English):** Full-bleed hero photo instead small boxed image instant quality.

**Best used on:** Travel, food, property, fitness, lifestyle apps

**Copy-paste prompt (replace [BRACKETS]):** Make [APP] home hero full-bleed [PHOTO SUBJECT] object-fit cover gradient scrim text contrast title/CTA lower third. Optional scale 1.05 to 1 400ms load static reduced-motion. Mobile responsive srcset crop, text AA over scrim, button focus rings visible photo.

**Watch out for:** Image weight/focal point; compress test crops.

**Source reel:** @arshan.adili — Fixing a generic-looking app home screen
(12 Dec 2026)

## 292 · Spread title, text, and button out

**Category:** @arshan.adili — Home Screen / Layout

**What it does (plain English):** Deliberate vertical spacing hero elements not clustered.

**Best used on:** Home heroes, onboarding, paywalls, empty states

**Copy-paste prompt (replace [BRACKETS]):** Re-space [APP] hero title [TITLE] top, text [SUBTITLE] generous gap, CTA [LABEL] anchored lower breathing room spacing scale 24/32/48. Stagger 250-350ms instant reduced-motion. Mobile CTA thumb reach content on-screen short viewports, focus order visual order.

**Watch out for:** Flexible gaps survive small phones.

**Source reel:** @arshan.adili — Fixing a generic-looking app home screen
(12 Dec 2026)

## 293 · Keep tab bar simple

**Category:** @arshan.adili — Home Screen / Navigation

**What it does (plain English):** Few clearly labelled tabs familiar icons.

**Best used on:** Mobile apps 3-5 sections

**Copy-paste prompt (replace [BRACKETS]):** Simplify [APP] tab bar [3-5 TABS] icon+label active color+weight not color alone. Indicator 200ms instant reduced-motion. Mobile safe-area each tab at least 48px, screen-reader labels aria-current active, focus rings keyboard.

**Watch out for:** Don't hide core sections in More for minimalism.

**Source reel:** @arshan.adili — Fixing a generic-looking app home screen
(12 Dec 2026)

## 294 · Short launch animation

**Category:** @arshan.adili — Home Screen / Motion

**What it does (plain English):** Splash brief app feels fast not theatrical.

**Best used on:** Mobile apps, PWAs, intro sites

**Copy-paste prompt (replace [BRACKETS]):** Shorten [APP] launch max ~400ms logo fade/scale seamless home background never blocking ready content. Reduced-motion static splash no scale. Mobile splash background matches first screen no flash, focus main heading/CTA after launch focus visible.

**Watch out for:** Never delay usable content for branding.

**Source reel:** @arshan.adili — Fixing a generic-looking app home screen
(12 Dec 2026)

## 295 · Ease text in when screen opens

**Category:** @arshan.adili — Home Screen / Motion

**What it does (plain English):** Fade/slide hero text gently instead popping abruptly.

**Best used on:** Homes, onboarding, landing heroes

**Copy-paste prompt (replace [BRACKETS]):** Animate [APP] hero title/subtitle/CTA fade translateY(8px to 0) stagger 60ms total max 400ms ease-out. Reduced-motion final position instantly. Mobile no layout shift/delayed CTA tappability, readable first frame, focus works during/after.

**Watch out for:** Subtle beats showy.

**Source reel:** @arshan.adili — Fixing a generic-looking app home screen
(12 Dec 2026)

## 296 · Let users pick backdrop/background

**Category:** @arshan.adili — Home Screen / Personalization

**What it does (plain English):** Selectable backgrounds home feels personal.

**Best used on:** Lifestyle, travel, wellness, creator apps, dashboards

**Copy-paste prompt (replace [BRACKETS]):** Backdrop picker [APP] home curated [OPTIONS] from [SETTINGS/EDIT] applied hero 300ms cross-fade persisted user. Removed reduced-motion. Mobile thumbnails at least 56px selected ring+label not color alone, contrast every option, keyboard operable focus aria-pressed/selected.

**Watch out for:** Every backdrop text/CTA contrast AA; curate.

**Source reel:** @arshan.adili — Fixing a generic-looking app home screen
(12 Dec 2026)

## 297 · Filter reflow

**Category:** @theecommguy — Transitions

**What it does (plain English):** Filtering a grid glides surviving cards to their new places instead of snapping.

**Best used on:** Shop grids, galleries, dashboards

**Copy-paste prompt (replace [BRACKETS]):** When [filter] changes in [grid], animate surviving cards from their old positions to their new ones (FLIP technique, 300-400ms), fade/scale out removed cards and fade in new ones. Keep scroll position and focus on the filter control, announce the result count politely, and show a helpful empty state. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Cards flying across the whole page; focus lost after filtering.

**Source reel:** @theecommguy — 10 transitions that make it feel expensive
(18 Dec 2026) https://www.instagram.com/reel/DhG1sPCC21S/

## 298 · Spotlight border

**Category:** @theecommguy — Transitions

**What it does (plain English):** A soft light traces the card edge nearest the cursor.

**Best used on:** Pricing cards, feature cards, premium plans

**Copy-paste prompt (replace [BRACKETS]):** Add a spotlight border to [card]: a radial highlight follows the pointer along the card edge (border/glow brightest near the cursor), fading out on leave. Desktop pointer only; on touch/keyboard show a static accent border on focus. Text contrast must not change. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Glow so strong it looks like an error state; applying to every card at once.

**Source reel:** @theecommguy — 10 transitions that make it feel expensive
(18 Dec 2026) https://www.instagram.com/reel/DhG1sPCC21S/

## 299 · Bottom sheet spring

**Category:** @theecommguy — Transitions

**What it does (plain English):** A sheet rises, overshoots a touch, then settles like a physical object.

**Best used on:** Mobile filters, share sheets, product options

**Copy-paste prompt (replace [BRACKETS]):** Make [sheet] slide up from the bottom with a spring that overshoots by a few px then settles (350-450ms). Support drag-to-dismiss with velocity, a visible handle, Esc/backdrop close, focus trapped inside while open and returned to the trigger on close. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Overshoot bouncing like a toy; sheet covering the CTA it came from.

**Source reel:** @theecommguy — 10 transitions that make it feel expensive
(18 Dec 2026) https://www.instagram.com/reel/DhG1sPCC21S/

## 300 · Floating label

**Category:** @theecommguy — Transitions

**What it does (plain English):** The field label shrinks and floats above the input as typing starts.

**Best used on:** Signup, checkout and contact forms

**Copy-paste prompt (replace [BRACKETS]):** In [form], labels start inside the empty field and float up, shrinking, when the field is focused or filled (180-240ms). The label must stay visible at all times (never placeholder-only), errors appear below without shifting other fields, and autofill triggers the floated state too. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Label disappearing once typing starts; floated label too small to read.

**Source reel:** @theecommguy — 10 transitions that make it feel expensive
(18 Dec 2026) https://www.instagram.com/reel/DhG1sPCC21S/

## 301 · Sticky header shrink

**Category:** @theecommguy — Transitions

**What it does (plain English):** The header compacts smoothly as the page scrolls, giving content room.

**Best used on:** Long landing pages, shops, blogs

**Copy-paste prompt (replace [BRACKETS]):** Make [header] shrink on scroll: height and logo scale down smoothly after ~80px of scrolling and expand again at the top, 250-350ms ease-out, without the page content jumping (reserve space or overlay). Keep nav links and CTA tappable at 44px in both states. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Header jittering near the threshold; content jumping under it.

**Source reel:** @theecommguy — 10 transitions that make it feel expensive
(18 Dec 2026) https://www.instagram.com/reel/DhG1sPCC21S/

## 302 · Accordion glide

**Category:** @theecommguy — Transitions

**What it does (plain English):** Sections expand while everything below slides — no jump.

**Best used on:** FAQs, product details, settings

**Copy-paste prompt (replace [BRACKETS]):** Build [accordion] so opening a section animates its height and pushes content below smoothly (300-400ms ease-out), chevron rotates, only one section open at a time if that suits the content. Real buttons with aria-expanded, keyboard operable, deep-linkable if it is an FAQ. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Height animation stuttering on long content; nested accordions.

**Source reel:** @theecommguy — 10 transitions that make it feel expensive
(18 Dec 2026) https://www.instagram.com/reel/DhG1sPCC21S/

## 303 · Badge pop

**Category:** @theecommguy — Transitions

**What it does (plain English):** A count badge springs in with a small overshoot when it changes.

**Best used on:** Cart count, notifications, inbox

**Copy-paste prompt (replace [BRACKETS]):** When [count] changes, pop the badge: scale 0.6 to 1.15 to 1 over ~300ms with a spring, only on change (not on page load). Cap display at 99+, keep the number readable, and announce changes politely without stealing focus. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Popping on every render; badge hiding the icon it sits on.

**Source reel:** @theecommguy — 10 transitions that make it feel expensive
(18 Dec 2026) https://www.instagram.com/reel/DhG1sPCC21S/

## 304 · Scroll reveal stagger

**Category:** @theecommguy — Transitions

**What it does (plain English):** Items fade up one after another as they enter the viewport.

**Best used on:** Feature lists, galleries, testimonials

**Copy-paste prompt (replace [BRACKETS]):** Reveal [list] items on scroll: each fades and rises 12-16px, staggered ~60ms apart, once only, starting when ~20% visible. Content must be readable if JavaScript or the observer fails, and nothing important may wait below the fold to exist. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Replaying on every scroll up/down; slow stagger delaying reading.

**Source reel:** @theecommguy — 10 transitions that make it feel expensive
(18 Dec 2026) https://www.instagram.com/reel/DhG1sPCC21S/

## 305 · OTP auto-advance

**Category:** @theecommguy — Transitions

**What it does (plain English):** Each code digit fills and focus hops to the next box automatically.

**Best used on:** Login codes, checkout verification

**Copy-paste prompt (replace [BRACKETS]):** Build [code input] as separate digit boxes: typing advances focus, backspace on an empty box moves back, pasting a full code fills all boxes, and completion submits or enables Verify. Support SMS autofill (autocomplete one-time-code), numeric keyboard on mobile, and a clear error state that does not clear the code. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Paste not working; auto-submit before the user can check the code.

**Source reel:** @theecommguy — 10 transitions that make it feel expensive
(18 Dec 2026) https://www.instagram.com/reel/DhG1sPCC21S/

## 306 · Underline sweep

**Category:** @theecommguy — Transitions

**What it does (plain English):** The nav underline slides between tabs instead of blinking on/off.

**Best used on:** Tab bars, section nav, pricing toggles

**Copy-paste prompt (replace [BRACKETS]):** Give [tabs] a sliding underline: it moves and stretches between the old and new tab (280-360ms ease-out) while labels cross-fade weight/colour. Arrow-key navigation, aria-selected, and the underline must track correctly after resize or font load. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Underline width wrong after resize; colour-only active state.

**Source reel:** @theecommguy — 10 transitions that make it feel expensive
(18 Dec 2026) https://www.instagram.com/reel/DhG1sPCC21S/

## 307 · Split-pane unfolded layout

**Category:** @theecommguy — Foldable / responsive

**What it does (plain English):** On a wide/folded-open screen, content and conversation sit side by side instead of one stretched column.

**Best used on:** Feeds, inboxes, product + reviews, dashboards

**Copy-paste prompt (replace [BRACKETS]):** At wide widths, split [screen] into two panes: main content larger on the left, secondary content (comments/details) on the right, each scrolling independently. Below the breakpoint it collapses to the single-column phone layout in the same reading order. No horizontal scroll at any width. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Stretching the phone layout wider instead of using the space; panes trapping scroll.

**Source reel:** @theecommguy — Foldable-phone feed fix
(17 Dec 2026) https://www.instagram.com/reel/DhENMV9Co0r/

## 308 · Primary actions above the fold

**Category:** @theecommguy — Foldable / responsive

**What it does (plain English):** Like/comment/share/save stay visible without scrolling on large screens.

**Best used on:** Feed cards, product pages, media viewers

**Copy-paste prompt (replace [BRACKETS]):** Keep [primary actions] visible with the content they act on at every screen size: place them beside/under the media within the first viewport, never pushed below a tall image. On small screens use a compact action row; keep 44px targets and text labels or tooltips. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Actions separated from their content; icon-only actions with no label.

**Source reel:** @theecommguy — Foldable-phone feed fix
(17 Dec 2026) https://www.instagram.com/reel/DhENMV9Co0r/

## 309 · Side comments, content uncovered

**Category:** @theecommguy — Foldable / responsive

**What it does (plain English):** Reading and replying to comments does not cover the post itself.

**Best used on:** Social feeds, video pages, review sections

**Copy-paste prompt (replace [BRACKETS]):** Open [comments] in a side panel next to [content] on wide screens so the content stays fully visible while reading/replying; on phones use a bottom sheet. Reply box stays pinned, new comments announce politely, and closing returns focus to the comment button. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Modal covering the thing being discussed; reply box scrolling away.

**Source reel:** @theecommguy — Foldable-phone feed fix
(17 Dec 2026) https://www.instagram.com/reel/DhENMV9Co0r/

## 310 · Design for the unfolded state

**Category:** @theecommguy — Foldable / responsive

**What it does (plain English):** Treat foldable/wide screens as their own layout, not a zoomed phone.

**Best used on:** Responsive sites and apps generally

**Copy-paste prompt (replace [BRACKETS]):** Audit [site/app] at phone, unfolded-foldable (~700-900px) and desktop widths: fix wasted half-width columns, cut-off media and actions below the fold at the middle size specifically. Use container queries or breakpoints so components adapt to their pane, not just the viewport. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Only testing phone + desktop and missing the in-between size.

**Source reel:** @theecommguy — Foldable-phone feed fix
(17 Dec 2026) https://www.instagram.com/reel/DhENMV9Co0r/

## 311 · Cost-per-use framing

**Category:** @theecommguy — E-commerce pricing

**What it does (plain English):** A high price reframed per night/use feels justifiable.

**Best used on:** Premium products, subscriptions, services

**Copy-paste prompt (replace [BRACKETS]):** On [product page], show the honest cost-per-use next to the full price: '[full price] — about [x] per [night/use] over [realistic period]'. Compute it from real expected use, keep the full price equally prominent, and never hide fees or the total. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Invented usage period; per-use price replacing the real total.

**Source reel:** @theecommguy — Cost-per-night price framing
(3 Nov 2026) https://www.instagram.com/reel/DfS-WXRCIIV/

## 312 · Total beside the small number

**Category:** @theecommguy — E-commerce pricing

**What it does (plain English):** Both numbers together build trust: small per-use, clear total.

**Best used on:** Pricing tables, checkout, product cards

**Copy-paste prompt (replace [BRACKETS]):** Wherever [per-use/monthly figure] appears, place [total price] immediately beside it in the same visual group, same currency, no fine-print hiding. If plans differ, compare totals for the same period. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Small number big, total tiny or on the next screen.

**Source reel:** @theecommguy — Cost-per-night price framing
(3 Nov 2026) https://www.instagram.com/reel/DfS-WXRCIIV/

## 313 · Justify, do not discount

**Category:** @theecommguy — E-commerce pricing

**What it does (plain English):** Help buyers justify a premium price with value math instead of cutting it.

**Best used on:** Premium brands, agency services

**Copy-paste prompt (replace [BRACKETS]):** For [offer], add a value-justification block: cost per use/day, what it replaces, and how long it lasts, using only true figures. Keep one clear CTA and the full price visible; no fake strikethrough or invented savings. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Made-up comparisons or savings; sounding like a trick.

**Source reel:** @theecommguy — Cost-per-night price framing
(3 Nov 2026) https://www.instagram.com/reel/DfS-WXRCIIV/

## 314 · Unrelated-pair concept

**Category:** @theecommguy — Creative direction

**What it does (plain English):** Combining two unrelated objects creates an original visual idea.

**Best used on:** Hero imagery, posters, social creatives

**Copy-paste prompt (replace [BRACKETS]):** Generate hero/poster concepts for [brand] by pairing [product/subject] with one unrelated object from [theme], merging them into a single clear visual metaphor. Produce 3 pairings, pick the one a stranger understands in 2 seconds, and keep headline/CTA readable over it. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Pairing so random nobody gets it; cluttered collage.

**Source reel:** @theecommguy — Combine unrelated things
(2 Nov 2026) https://www.instagram.com/reel/DfQltDkteD4/

## 315 · One visual metaphor per creative

**Category:** @theecommguy — Creative direction

**What it does (plain English):** Each poster/hero carries a single merged idea, not a pile of elements.

**Best used on:** Ads, landing heroes, wedding/event cards

**Copy-paste prompt (replace [BRACKETS]):** Design [creative] around ONE visual metaphor: [object A] merged with [object B], generous empty space, one headline, one CTA. Remove every element that does not serve the metaphor; test it as a small thumbnail for instant readability. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Multiple competing ideas; text fighting the image.

**Source reel:** @theecommguy — Combine unrelated things
(2 Nov 2026) https://www.instagram.com/reel/DfQltDkteD4/

## 316 · Concept series from one pairing rule

**Category:** @theecommguy — Creative direction

**What it does (plain English):** A repeatable pairing rule generates a whole campaign series.

**Best used on:** Social content, product launches, portfolios

**Copy-paste prompt (replace [BRACKETS]):** Create a series for [campaign] using one rule — [subject] + [unrelated object category] — with consistent layout, type and colour across [6] pieces so each is surprising alone and recognisable together. Keep a template so new pieces take minutes. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Series drifting in style; novelty wearing off by piece three.

**Source reel:** @theecommguy — Combine unrelated things
(2 Nov 2026) https://www.instagram.com/reel/DfQltDkteD4/

## 317 · Count your alignment lines

**Category:** @charles.unemployed — Alignment

**What it does (plain English):** Fewer invisible vertical lines = calmer, more organised layout.

**Best used on:** Sidebars, navs, dashboards, forms

**Copy-paste prompt (replace [BRACKETS]):** Audit [sidebar/layout]: draw vertical lines through every left edge (logo, icons, headers, labels) and count them. Reduce to at most 3 by moving elements onto lines that already exist, without adding decoration. Show before/after with the lines visible. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Adding lines for every element; aligning to a grid nobody can see.

**Source reel:** @charles.unemployed — Fewer alignment lines in a sidebar
(18 Dec 2026) https://www.instagram.com/reel/DhGbfABxDmw/

## 318 · Move onto existing lines

**Category:** @charles.unemployed — Alignment

**What it does (plain English):** Fix chaos by reusing the logo's/content's line, not inventing new offsets.

**Best used on:** App sidebars, headers, card lists

**Copy-paste prompt (replace [BRACKETS]):** In [component], align arrows/icons to the same left line as [logo/first element] and section headers to the line of the words below them. Use one spacing scale for the remaining gaps; check at mobile width that nothing re-introduces extra lines. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** One-off pixel nudges that break at other widths.

**Source reel:** @charles.unemployed — Fewer alignment lines in a sidebar
(18 Dec 2026) https://www.instagram.com/reel/DhGbfABxDmw/

## 319 · Headers line up with their content

**Category:** @charles.unemployed — Alignment

**What it does (plain English):** Section headers sharing the content's edge read as one group.

**Best used on:** Settings, docs, dashboards, menus

**Copy-paste prompt (replace [BRACKETS]):** Align each [section header] exactly with the left edge of its items, and keep icon columns on one shared line. Group spacing (proximity) does the separating — no extra rules or boxes needed. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Header indented differently from its own list.

**Source reel:** @charles.unemployed — Fewer alignment lines in a sidebar
(18 Dec 2026) https://www.instagram.com/reel/DhGbfABxDmw/

## 320 · Never space everything evenly

**Category:** @charles.unemployed — Spacing

**What it does (plain English):** Equal gaps make everything look like one long list.

**Best used on:** Posters, cards, forms, pricing, footers

**Copy-paste prompt (replace [BRACKETS]):** Re-space [layout] by meaning: pull related lines into tight groups (small internal gaps) and push groups apart. Remove any gap that is equal to its neighbours without a reason; the structure should be visible with the text blurred. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Even spacing everywhere; groups only separated by lines/boxes.

**Source reel:** @charles.unemployed — Never space everything evenly
(14 Dec 2026) https://www.instagram.com/reel/Dg8AXCTSR1u/

## 321 · Double-gap group rule

**Category:** @charles.unemployed — Spacing

**What it does (plain English):** Space between groups at least double the space inside a group.

**Best used on:** Event details, contact blocks, checkout summaries

**Copy-paste prompt (replace [BRACKETS]):** Apply the double-gap rule to [layout]: gap between groups >= 2x the gap inside each group (e.g. 8px inside, 24px+ between). Keep it consistent down the page and on mobile when groups stack. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Ratio collapsing on mobile; huge gaps wasting the fold.

**Source reel:** @charles.unemployed — Never space everything evenly
(14 Dec 2026) https://www.instagram.com/reel/Dg8AXCTSR1u/

## 322 · Glance test for grouping

**Category:** @charles.unemployed — Spacing

**What it does (plain English):** If structure is not clear at a glance, spacing is not doing its job.

**Best used on:** Landing sections, dashboards, posters

**Copy-paste prompt (replace [BRACKETS]):** Test [page] at a glance: squint/blur screenshot — a stranger should still see [number] clear groups. If not, tighten inside groups and widen between them before changing colours, fonts or adding dividers. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fixing grouping with colour instead of space.

**Source reel:** @charles.unemployed — Never space everything evenly
(14 Dec 2026) https://www.instagram.com/reel/Dg8AXCTSR1u/

## 323 · Align by eye, not only pixels

**Category:** @charles.unemployed — Optical alignment

**What it does (plain English):** Mathematically centred can still look off; nudge until it looks centred.

**Best used on:** Buttons, icon rows, badges, logos

**Copy-paste prompt (replace [BRACKETS]):** Optically centre [icon/button content]: if it looks bottom-heavy or off-centre despite equal padding, nudge by 1-3px (e.g. less top padding) until it looks balanced. Document the nudge as a token so it is consistent, and re-check at 2x zoom. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Pixel-perfect but visually wrong; random nudges per component.

**Source reel:** @charles.unemployed — Optical alignment by eye
(13 Dec 2026) https://www.instagram.com/reel/Dg5TzkfSU9-/

## 324 · Trim built-in icon padding

**Category:** @charles.unemployed — Optical alignment

**What it does (plain English):** Icons carry blank space inside their box; compensate in the button padding.

**Best used on:** Buttons with arrows, play buttons, dropdowns

**Copy-paste prompt (replace [BRACKETS]):** For [button with icon], account for the icon's built-in blank space: reduce padding on the icon side (e.g. 12px text side, 9px icon side) so the visible content looks centred. Check hover/focus states keep the same geometry. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Equal padding around unequal visible shapes.

**Source reel:** @charles.unemployed — Optical alignment by eye
(13 Dec 2026) https://www.instagram.com/reel/Dg5TzkfSU9-/

## 325 · Play and arrow optical check

**Category:** @charles.unemployed — Optical alignment

**What it does (plain English):** Triangles and arrows need a small shift to look centred in circles/buttons.

**Best used on:** Video play buttons, carousels, CTAs

**Copy-paste prompt (replace [BRACKETS]):** Centre [play/arrow icon] optically: shift triangles slightly right of mathematical centre inside [circle/button], and verify dropdown arrows sit level with their label baseline. Keep tap target unchanged (at least 44px). Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Play button looking left-heavy; arrow floating above text.

**Source reel:** @charles.unemployed — Optical alignment by eye
(13 Dec 2026) https://www.instagram.com/reel/Dg5TzkfSU9-/

## 326 · Drop the table grid

**Category:** @arshan.adili — Tables

**What it does (plain English):** Removing row gridlines makes orders/payments calmer to read.

**Best used on:** Order lists, invoices, admin tables

**Copy-paste prompt (replace [BRACKETS]):** Restyle [table]: remove vertical lines and heavy row borders, keep generous row padding and one subtle header divider. Rows must still scan across easily — use alignment and spacing, not boxes. Test with real long names/amounts. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Rows so loose the eye loses the line; zebra stripes as a crutch.

**Source reel:** @arshan.adili — 5 rules for readable order tables
(15 Dec 2026) https://www.instagram.com/reel/Dg_zRaqSfvQ/

## 327 · Right-align numbers

**Category:** @arshan.adili — Tables

**What it does (plain English):** Numbers right-aligned (tabular) compare instantly down a column.

**Best used on:** Amounts, quantities, stats tables

**Copy-paste prompt (replace [BRACKETS]):** Right-align [amount/number columns] with tabular figures and consistent decimals ([2] places) so digits line up. Headers for numeric columns right-align too; currency symbol placement stays consistent. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Centred numbers; mixed decimals breaking the column.

**Source reel:** @arshan.adili — 5 rules for readable order tables
(15 Dec 2026) https://www.instagram.com/reel/Dg_zRaqSfvQ/

## 328 · Status pill, one format

**Category:** @arshan.adili — Tables

**What it does (plain English):** Status as a consistent pill (Paid/Pending/Failed) scans faster than shouting text.

**Best used on:** Orders, payments, bookings, tickets

**Copy-paste prompt (replace [BRACKETS]):** Show [status] as a pill with one consistent format and casing for every state, colour plus text label (never colour alone), same size for all rows. Map every backend status to a human label; unknown statuses get a neutral pill, not raw codes. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** ALL-CAPS mixed with lowercase; colour-only meaning.

**Source reel:** @arshan.adili — 5 rules for readable order tables
(15 Dec 2026) https://www.instagram.com/reel/Dg_zRaqSfvQ/

## 329 · One row menu, not three buttons

**Category:** @arshan.adili — Tables

**What it does (plain English):** Row actions collapse into a single menu, keeping rows clean.

**Best used on:** Admin lists, carts, file managers

**Copy-paste prompt (replace [BRACKETS]):** Replace per-row [Edit/Delete/...] buttons in [table] with one menu button per row (44px target) opening the actions, destructive action last and clearly labelled, with confirm/undo for delete. Keyboard: menu opens with Enter, Esc closes and returns focus. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hiding the one action everyone uses; menu clipped by table overflow.

**Source reel:** @arshan.adili — 5 rules for readable order tables
(15 Dec 2026) https://www.instagram.com/reel/Dg_zRaqSfvQ/

## 330 · Quiet table header

**Category:** @arshan.adili — Tables

**What it does (plain English):** A muted, small header lets the data be the loud part.

**Best used on:** Dashboards, reports, order tables

**Copy-paste prompt (replace [BRACKETS]):** Make [table header] quiet: small caps or muted 12-13px labels, no heavy background, aligned with their columns (numbers right). Sortable headers still show a clear sort indicator and are real buttons. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Header competing with data; sort state invisible.

**Source reel:** @arshan.adili — 5 rules for readable order tables
(15 Dec 2026) https://www.instagram.com/reel/Dg_zRaqSfvQ/

## 331 · Consistent formats in every cell

**Category:** @arshan.adili — Tables

**What it does (plain English):** One date format, one money format, one casing — everywhere.

**Best used on:** Tables, receipts, dashboards

**Copy-paste prompt (replace [BRACKETS]):** Normalise [table] data display: one date format ([12 Dec 2026]), one money format ([AED 1,120.00]), one status casing, IDs in muted mono. Format at display time only; sorting/filtering still uses real values. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Mixed formats from different data sources showing through.

**Source reel:** @arshan.adili — 5 rules for readable order tables
(15 Dec 2026) https://www.instagram.com/reel/Dg_zRaqSfvQ/

## 332 · Survive Reduce Motion

**Category:** @arshan.adili — Accessibility QA

**What it does (plain English):** With Reduce Motion on, the app stays fully usable with no essential animation.

**Best used on:** All apps and animated sites

**Copy-paste prompt (replace [BRACKETS]):** Test [app/site] with Reduce Motion on: replace slides/springs/parallax with instant or simple fades, keep every state change understandable without movement, and never gate content behind an animation finishing. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Content invisible because an animation was disabled.

**Source reel:** @arshan.adili — 8 phone settings your app must survive
(15 Dec 2026) https://www.instagram.com/reel/Dg_nvE5y80S/

## 333 · Survive Reduce Transparency

**Category:** @arshan.adili — Accessibility QA

**What it does (plain English):** Frosted glass must become solid enough to read when transparency is reduced.

**Best used on:** Glass menus, overlays, sticky bars

**Copy-paste prompt (replace [BRACKETS]):** Test [glass/blur surfaces] with Reduce Transparency: fall back to solid/scrim backgrounds keeping text at 4.5:1 contrast, borders still visible, and no information carried by blur alone. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** White text on near-clear glass over busy photos.

**Source reel:** @arshan.adili — 8 phone settings your app must survive
(15 Dec 2026) https://www.instagram.com/reel/Dg_nvE5y80S/

## 334 · Survive Increase Contrast

**Category:** @arshan.adili — Accessibility QA

**What it does (plain English):** Borders, text and controls stay clear when contrast is increased.

**Best used on:** All UI, especially muted/grey text

**Copy-paste prompt (replace [BRACKETS]):** Test [app/site] with Increase Contrast: muted text, hairline borders, placeholders and disabled states must remain distinguishable; strengthen alpha borders and secondary text rather than relying on subtle greys. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hairlines and grey text vanishing entirely.

**Source reel:** @arshan.adili — 8 phone settings your app must survive
(15 Dec 2026) https://www.instagram.com/reel/Dg_nvE5y80S/

## 335 · Survive Button Shapes

**Category:** @arshan.adili — Accessibility QA

**What it does (plain English):** Tappable things still look tappable when button shapes are emphasised.

**Best used on:** Nav, toolbars, text-button UIs

**Copy-paste prompt (replace [BRACKETS]):** Test [app/site] with Button Shapes on: links/actions that act as buttons get a visible shape/underline affordance, tap targets stay at least 44px, and layout does not break when shapes appear. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Text-only actions nobody recognises as tappable.

**Source reel:** @arshan.adili — 8 phone settings your app must survive
(15 Dec 2026) https://www.instagram.com/reel/Dg_nvE5y80S/

## 336 · Survive Smart Invert

**Category:** @arshan.adili — Accessibility QA

**What it does (plain English):** Images and media must not invert into nonsense; UI stays readable.

**Best used on:** Dark-mode apps, media-heavy pages

**Copy-paste prompt (replace [BRACKETS]):** Test [app/site] with Smart Invert: photos/video/maps keep correct colours (mark media to not invert where the platform allows), icons and charts remain legible, and no meaning flips with inverted colours. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Inverted photos and unreadable charts.

**Source reel:** @arshan.adili — 8 phone settings your app must survive
(15 Dec 2026) https://www.instagram.com/reel/Dg_nvE5y80S/

## 337 · Differentiate without colour

**Category:** @arshan.adili — Accessibility QA

**What it does (plain English):** States must read by label/icon/shape, not colour alone.

**Best used on:** Status, charts, form errors, toggles

**Copy-paste prompt (replace [BRACKETS]):** Audit [app/site] in greyscale: every colour-coded state (status, error, selected, chart series) also carries a label, icon or pattern. Fix any place where removing colour removes the meaning. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Red/green as the only difference between states.

**Source reel:** @arshan.adili — 8 phone settings your app must survive
(15 Dec 2026) https://www.instagram.com/reel/Dg_nvE5y80S/

## 338 · On/off labels on switches

**Category:** @arshan.adili — Accessibility QA

**What it does (plain English):** Switches show I/O or On/Off text, not just position and colour.

**Best used on:** Settings, filters, feature toggles

**Copy-paste prompt (replace [BRACKETS]):** Add visible On/Off (or I/O) labels to [switches] that stay correct in both states, keep aria-checked and a text label for the setting itself, and test with the labels forced on by the OS setting. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** State readable only by knob position/colour.

**Source reel:** @arshan.adili — 8 phone settings your app must survive
(15 Dec 2026) https://www.instagram.com/reel/Dg_nvE5y80S/

## 339 · Survive Low Data Mode

**Category:** @arshan.adili — Accessibility QA

**What it does (plain English):** On low data, the page still loads its essentials fast and complete.

**Best used on:** Image-heavy sites, shops, portfolios

**Copy-paste prompt (replace [BRACKETS]):** Test [site/app] with Low Data Mode / slow 3G: defer heavy media, serve smaller images, pause autoplay, and ensure text, prices and CTAs arrive first and work without the hero media. Show honest loading states, not blank boxes. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Blank page until a 5MB hero loads; broken layout without images.

**Source reel:** @arshan.adili — 8 phone settings your app must survive
(15 Dec 2026) https://www.instagram.com/reel/Dg_nvE5y80S/

## 340 · Step-by-step carousel

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Teach the outcome in numbered steps, one per slide.

**Best used on:** App/service social posts, onboarding

**Copy-paste prompt (replace [BRACKETS]):** Design a carousel for [offer]: cover promises the outcome, then one numbered step per slide ([5] steps, big numerals, one screenshot/example each), final slide recaps + one CTA. Keep type large enough to read on a phone feed. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Two steps crammed per slide; no payoff slide.

**Source reel:** @arshan.adili — 9 carousel formats that sell an app
(14 Dec 2026) https://www.instagram.com/reel/Dg9CeAmSagD/

## 341 · Before/after carousel

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Show the transformation across slides, same framing both sides.

**Best used on:** Design, fitness, home, CV/services

**Copy-paste prompt (replace [BRACKETS]):** Design a before/after carousel for [service]: slide 1 the honest before, slide 2 the after in identical framing/crop, then 2-3 slides on what changed and why, final CTA. Only use real, consented examples — never fabricate results. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Different crops exaggerating the change; fake before/after.

**Source reel:** @arshan.adili — 9 carousel formats that sell an app
(14 Dec 2026) https://www.instagram.com/reel/Dg9CeAmSagD/

## 342 · Mistakes-list carousel

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Name the mistakes your audience is making, one per slide.

**Best used on:** Educational marketing for any service

**Copy-paste prompt (replace [BRACKETS]):** Design a mistakes carousel for [audience]: cover '[N] mistakes that [cost them]', one mistake + one fix per slide, final slide the checklist recap + CTA. Keep each fix doable today, not a sales pitch in disguise. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Shaming tone; mistakes with no fix given.

**Source reel:** @arshan.adili — 9 carousel formats that sell an app
(14 Dec 2026) https://www.instagram.com/reel/Dg9CeAmSagD/

## 343 · Myth vs truth carousel

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Correct one expensive misconception per slide.

**Best used on:** Pricing, health, tech, career content

**Copy-paste prompt (replace [BRACKETS]):** Design a myth-vs-truth carousel for [topic]: each slide pairs the myth (crossed/muted) with the truth and one line of proof, cover names the biggest myth, final slide CTA. Only claim what you can back up. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Straw-man myths; truths that are just opinions.

**Source reel:** @arshan.adili — 9 carousel formats that sell an app
(14 Dec 2026) https://www.instagram.com/reel/Dg9CeAmSagD/

## 344 · This vs that carousel

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Compare two options honestly so the reader can choose.

**Best used on:** Product comparisons, plan choices, tools

**Copy-paste prompt (replace [BRACKETS]):** Design a this-vs-that carousel for [options]: one comparison criterion per slide, same layout both sides, honest wins for each where true, final slide a recommendation by use case + CTA. Prices/specs must be current and sourced. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Rigged comparison; outdated competitor claims.

**Source reel:** @arshan.adili — 9 carousel formats that sell an app
(14 Dec 2026) https://www.instagram.com/reel/Dg9CeAmSagD/

## 345 · Screenshot teardown carousel

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Annotate a real screen: why this design gets a yes.

**Best used on:** Design services, app marketing, portfolios

**Copy-paste prompt (replace [BRACKETS]):** Design a teardown carousel for [screen/page]: full screenshot first, then zoomed details with one annotation per slide (what works and why), final slide the 3 takeaways + CTA. Get permission for client work; blur private data. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Annotations too small to read; exposing client data.

**Source reel:** @arshan.adili — 9 carousel formats that sell an app
(14 Dec 2026) https://www.instagram.com/reel/Dg9CeAmSagD/

## 346 · Checklist carousel

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** A save-worthy checklist, one item per slide.

**Best used on:** Launch, travel, wedding, exam, moving content

**Copy-paste prompt (replace [BRACKETS]):** Design a checklist carousel for [task]: cover names the moment ('the night before...'), one checkable item per slide with a checkbox motif, final slide the full list on one screen for saving + CTA. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Items too vague to tick off; no recap slide to save.

**Source reel:** @arshan.adili — 9 carousel formats that sell an app
(14 Dec 2026) https://www.instagram.com/reel/Dg9CeAmSagD/

## 347 · Tools-I-use carousel

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Show the real stack behind the work, one tool per slide.

**Best used on:** Creator/founder content, agency credibility

**Copy-paste prompt (replace [BRACKETS]):** Design a tools carousel for [project]: cover 'tools I built [x] with', one tool per slide with what it actually does in your workflow and a real screenshot, final slide total cost/time + CTA. Disclose affiliate links if any. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Tool list with no workflow; undisclosed sponsorship.

**Source reel:** @arshan.adili — 9 carousel formats that sell an app
(14 Dec 2026) https://www.instagram.com/reel/Dg9CeAmSagD/

## 348 · How-we-built-it carousel

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Tell the build story: problem, choices, result, timeline.

**Best used on:** Case studies, product launches, portfolios

**Copy-paste prompt (replace [BRACKETS]):** Design a how-we-built-it carousel for [project]: problem, constraint, key decision, build steps with real screens, result with honest numbers, timeline ('in [3] days') and CTA. Numbers must be true and attributable. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Invented metrics; story with no obstacle or decision.

**Source reel:** @arshan.adili — 9 carousel formats that sell an app
(14 Dec 2026) https://www.instagram.com/reel/Dg9CeAmSagD/

## 349 · Hover image swap

**Category:** @theecommguy — Product cards

**What it does (plain English):** Hovering a product card cross-fades to a second photo, so shoppers see more without clicking.

**Best used on:** Shop grids, portfolios, service cards

**Copy-paste prompt (replace [BRACKETS]):** On [product cards], swap to a second photo on hover/focus with a 250ms cross-fade (slight scale from 1.03 to 1). Preload the second image, keep the same crop/aspect so nothing shifts, and on touch show the second image via the gallery dots instead of hover. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Second photo with a different crop; hover-only info touch users never see.

**Source reel:** @theecommguy — 7 product-card transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhL_ZfEiZnV/

## 350 · Quick-view expand

**Category:** @theecommguy — Product cards

**What it does (plain English):** A quick-view panel grows out of the card so details open without leaving the listing page.

**Best used on:** Shop grids, galleries, listings

**Copy-paste prompt (replace [BRACKETS]):** Add quick view to [cards]: clicking grows a panel from the card's position (shared-element feel, 350-450ms) with the key details and one CTA, background listing dimmed but visible. Esc/backdrop closes back into the card, focus is trapped inside while open and returned on close. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Quick view hiding the price/CTA; losing scroll position on close.

**Source reel:** @theecommguy — 7 product-card transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhL_ZfEiZnV/

## 351 · Swatch switch cross-fade

**Category:** @theecommguy — Product cards

**What it does (plain English):** Picking a colour swatch cross-fades the product image to that colour and names the selection.

**Best used on:** Product pages, configurators

**Copy-paste prompt (replace [BRACKETS]):** When a swatch in [product] is picked, cross-fade the main image to that colour (250ms), update the selected colour name as text (never colour alone), ring the active swatch, and keep price/options untouched. Swatches are real radio buttons with arrow-key support. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Image flashing white between colours; unnamed swatches.

**Source reel:** @theecommguy — 7 product-card transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhL_ZfEiZnV/

## 352 · Hover zoom for detail

**Category:** @theecommguy — Product cards

**What it does (plain English):** Hovering zooms into fabric/material detail following the cursor, like a magnifier.

**Best used on:** Fashion, jewellery, print, materials

**Copy-paste prompt (replace [BRACKETS]):** Add hover zoom to [product image]: on desktop hover, scale the image to about 2x with transform-origin following the cursor smoothly (lerped, not jittery), clipped inside the frame. On touch, pinch or tap-to-zoom in a lightbox instead. Never zoom so far it pixelates — serve a larger source image. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Blurry zoom from a small source; zoom blocking the buy button.

**Source reel:** @theecommguy — 7 product-card transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhL_ZfEiZnV/

## 353 · Wishlist heart pop

**Category:** @theecommguy — Product cards

**What it does (plain English):** Saving an item makes the heart fill with a little pop, so the action feels rewarding.

**Best used on:** Wishlists, likes, bookmarks, favourites

**Copy-paste prompt (replace [BRACKETS]):** When [wishlist heart] is tapped, fill it and pop it once (scale 1 to 1.35 to 1, ~350ms spring) with a few tiny particles or a ring pulse; un-saving reverses quietly. Announce 'Saved to wishlist' politely, keep the button 44px+, and persist the state. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Pop on every render; heart state shown by colour alone.

**Source reel:** @theecommguy — 7 product-card transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhL_ZfEiZnV/

## 354 · Add-to-cart fly

**Category:** @theecommguy — Product cards

**What it does (plain English):** The product thumbnail flies into the cart icon, showing exactly where the item went.

**Best used on:** Shops, menus, booking add-ons

**Copy-paste prompt (replace [BRACKETS]):** On add-to-cart in [shop], clone the product thumbnail and animate it along a gentle arc into the cart icon (600-800ms ease-in-out, shrinking), then bump the cart badge once. The real add happens instantly underneath; if the user has reduced motion, just bump the badge. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fly animation delaying the actual add; thumbnail flying to a hidden cart.

**Source reel:** @theecommguy — 7 product-card transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhL_ZfEiZnV/

## 355 · Button morph while loading

**Category:** @theecommguy — Product cards

**What it does (plain English):** The button itself morphs into its loading state, so nobody taps twice.

**Best used on:** Checkout, forms, save/send buttons

**Copy-paste prompt (replace [BRACKETS]):** On submit, morph [button] in place: label fades to a spinner + [Processing...], width stays fixed, button disables to prevent double taps, then morphs to a check + [Done] or back with an error message beside it. Announce the result with aria-live. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Button resizing and shoving layout; spinner with no success/error end state.

**Source reel:** @theecommguy — 7 product-card transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhL_ZfEiZnV/

## 356 · Guest checkout by default

**Category:** @theecommguy — E-commerce / Checkout

**What it does (plain English):** Let people pay with just email + address; forcing account creation first kills orders.

**Best used on:** Shopify/any checkout, bookings

**Copy-paste prompt (replace [BRACKETS]):** Audit [checkout]: remove any forced account creation before payment. Default path is guest checkout (email, address, pay). Offer account creation AFTER the order, pre-filled from checkout details, as a one-tap optional step. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hiding guest option behind a sign-in wall; password fields before payment.

**Source reel:** @theecommguy — Guest checkout, not forced accounts
(17 Oct 2026) https://www.instagram.com/reel/DemurWeiiRe/

## 357 · Email opt-in at checkout

**Category:** @theecommguy — E-commerce / Checkout

**What it does (plain English):** Collect marketing emails with one optional checkbox at checkout instead of an account wall.

**Best used on:** Checkout, lead capture

**Copy-paste prompt (replace [BRACKETS]):** Add a single unticked marketing opt-in checkbox at [checkout] ('Email me offers and order tips'), shown at checkout only. It must never block payment, must be genuinely optional, and the wording must say what they will receive. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Pre-ticked consent; opt-in wording that hides what they signed up for.

**Source reel:** @theecommguy — Guest checkout, not forced accounts
(17 Oct 2026) https://www.instagram.com/reel/DemurWeiiRe/

## 358 · Sign-in requirement audit

**Category:** @theecommguy — E-commerce / Checkout

**What it does (plain English):** Check the platform setting that forces sign-in — platforms themselves warn it reduces orders.

**Best used on:** Shopify settings, checkout QA

**Copy-paste prompt (replace [BRACKETS]):** In [store platform] settings, find the 'require customers to sign in before checkout' option and turn it OFF; set marketing opt-in to show at checkout. Then place a full test order as a guest on a phone and confirm no password is asked anywhere before payment. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Changing the setting without a test order; breaking member-only pricing rules.

**Source reel:** @theecommguy — Guest checkout, not forced accounts
(17 Oct 2026) https://www.instagram.com/reel/DemurWeiiRe/

## 359 · Tomato, sage & butter palette

**Category:** @theecommguy — Colour palettes

**What it does (plain English):** Warm tomato red, muted sage green and soft butter yellow — friendly market/cafe energy.

**Best used on:** Cafes, markets, food brands, wedding stationery

**Copy-paste prompt (replace [BRACKETS]):** Restyle [page/brand] with a tomato + sage + butter palette: butter as the warm background, sage for secondary surfaces, tomato reserved for the one primary CTA and small accents. Check text contrast on every pairing and show me the palette applied to [hero + button + card]. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Tomato and sage at equal strength fighting; low-contrast butter text.

**Source reel:** @theecommguy — Four colour combinations that work
(16 Oct 2026) https://www.instagram.com/reel/DekmwP9CnM8/

## 360 · Sky, ink navy & coral palette

**Category:** @theecommguy — Colour palettes

**What it does (plain English):** Fresh sky blue and deep ink navy with a coral pop — sporty, confident, high contrast.

**Best used on:** Sports, tech, agency sites

**Copy-paste prompt (replace [BRACKETS]):** Restyle [page/brand] with sky + ink navy + coral: ink navy for text/dark sections, sky for large calm areas, coral only for CTAs and highlights. Keep coral off body text and verify contrast at small sizes. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Coral everywhere until nothing stands out; sky backgrounds with white text.

**Source reel:** @theecommguy — Four colour combinations that work
(16 Oct 2026) https://www.instagram.com/reel/DekmwP9CnM8/

## 361 · Espresso, cream & cherry palette

**Category:** @theecommguy — Colour palettes

**What it does (plain English):** Rich espresso brown, warm cream and cherry red — premium coffee/club feel.

**Best used on:** Coffee, restaurants, premium services

**Copy-paste prompt (replace [BRACKETS]):** Restyle [page/brand] with espresso + cream + cherry red: cream background, espresso text and headers, cherry as the single accent for prices/CTAs/badges. Use generous cream space so the dark and red feel expensive, not heavy. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Cherry body text; espresso and cherry clashing at small sizes.

**Source reel:** @theecommguy — Four colour combinations that work
(16 Oct 2026) https://www.instagram.com/reel/DekmwP9CnM8/

## 362 · Marigold, cocoa & eucalyptus palette

**Category:** @theecommguy — Colour palettes

**What it does (plain English):** Golden marigold, deep cocoa and grey-green eucalyptus — botanical and warm.

**Best used on:** Botanical, wellness, wedding, organic brands

**Copy-paste prompt (replace [BRACKETS]):** Restyle [page/brand] with marigold + cocoa + eucalyptus: cocoa for text, eucalyptus for secondary panels, marigold for highlights and the primary CTA (with dark text on it). Test the marigold button label contrast before shipping. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** White text on marigold; eucalyptus and cocoa muddying together.

**Source reel:** @theecommguy — Four colour combinations that work
(16 Oct 2026) https://www.instagram.com/reel/DekmwP9CnM8/

## 363 · WebP for everyday photos

**Category:** @theecommguy — Performance / Images

**What it does (plain English):** WebP keeps photo quality at a fraction of PNG/JPEG size — the default for site images.

**Best used on:** Product photos, blog images, galleries

**Copy-paste prompt (replace [BRACKETS]):** Convert the photos in [site] to WebP at quality ~80, sized to their display dimensions (with 2x for retina), keeping JPEG fallbacks via <picture> only where needed. Report before/after total image weight per page and confirm nothing looks softer. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Converting at full original size; quality so low faces look waxy.

**Source reel:** @theecommguy — Three image formats for faster pages
(6 Oct 2026) https://www.instagram.com/reel/DeKt9LbinAK/

## 364 · AVIF for hero banners

**Category:** @theecommguy — Performance / Images

**What it does (plain English):** AVIF squeezes large hero photos far smaller than JPEG at the same quality.

**Best used on:** Hero banners, full-width photography

**Copy-paste prompt (replace [BRACKETS]):** Serve the [hero banner] as AVIF first with WebP/JPEG fallback in a <picture> element, correctly sized per breakpoint (mobile gets a mobile crop, not the desktop file). Preload the hero image and set width/height so layout never shifts. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** AVIF with no fallback for older browsers; one giant file for all screens.

**Source reel:** @theecommguy — Three image formats for faster pages
(6 Oct 2026) https://www.instagram.com/reel/DeKt9LbinAK/

## 365 · SVG for logos & icons

**Category:** @theecommguy — Performance / Images

**What it does (plain English):** Logos, icons and simple illustrations as SVG stay razor sharp at a few KB.

**Best used on:** Logos, icons, simple illustrations

**Copy-paste prompt (replace [BRACKETS]):** Replace logo/icon/illustration images in [site] with inline or <img> SVG, cleaned of editor metadata, with width/height set and currentColor where icons must follow text colour. Confirm each renders crisply at 360px and in dark mode. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** SVG with embedded raster inside; icons that vanish in dark mode.

**Source reel:** @theecommguy — Three image formats for faster pages
(6 Oct 2026) https://www.instagram.com/reel/DeKt9LbinAK/

## 366 · Never SVG for photographs

**Category:** @theecommguy — Performance / Images

**What it does (plain English):** Wrapping a photo in SVG makes a huge, worse file — photos belong in WebP/AVIF.

**Best used on:** Image audits, performance fixes

**Copy-paste prompt (replace [BRACKETS]):** Audit [site] images: any photograph saved as SVG or PNG gets re-exported as WebP/AVIF at display size; PNG stays only where true transparency over unknown backgrounds is needed. List every file changed with old vs new size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Blanket-converting logos to raster; losing needed transparency.

**Source reel:** @theecommguy — Three image formats for faster pages
(6 Oct 2026) https://www.instagram.com/reel/DeKt9LbinAK/

## 367 · Eased gradient scrim

**Category:** @charles.unemployed — Gradients

**What it does (plain English):** A photo scrim that fades slower and slower toward its end, so no hard line shows where it stops.

**Best used on:** Hero photos, cards with text over images

**Copy-paste prompt (replace [BRACKETS]):** Behind the text on [hero/card image], replace the straight linear scrim with an eased multi-stop gradient (e.g. rgba(0,0,0,.65) at 0%, .45 at 35%, .22 at 60%, .08 at 82%, 0 at 100%) so the fade decelerates and its edge is invisible. Text must stay readable over the brightest part of the photo. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Two-stop gradient ending in a visible line; scrim so dark the photo dies.

**Source reel:** @charles.unemployed — The eased-gradient scrim
(20 Dec 2026) https://www.instagram.com/reel/DhLle_wREPT/

## 368 · Scrim readability test

**Category:** @charles.unemployed — Gradients

**What it does (plain English):** Check white text over the brightest area of the photo, not the average — that is where it fails.

**Best used on:** Image cards, banners, social graphics

**Copy-paste prompt (replace [BRACKETS]):** For every text-over-image block in [site], test readability against the brightest region behind the text (swap in a bright test image). Strengthen the eased scrim or add a soft text shadow until body text passes 4.5:1, without darkening the whole photo. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Testing on one dark photo only; fixing contrast by shrinking the text.

**Source reel:** @charles.unemployed — The eased-gradient scrim
(20 Dec 2026) https://www.instagram.com/reel/DhLle_wREPT/

## 369 · Subject masked on black

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Cut the subject out and float it on pure black so it glows like a specimen.

**Best used on:** Posters, hero sections, product shots

**Copy-paste prompt (replace [BRACKETS]):** Build [poster/hero] with the subject masked out and placed on a pure black background, edges feathered slightly so it feels lit from within, not pasted. Keep one subject only and generous black space around it. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Halo edges from a rough mask; cluttered background competing.

**Source reel:** @charles.unemployed — Tech-spec poster look
(18 Dec 2026) https://www.instagram.com/reel/DhGbkVuxohu/

## 370 · Serial number as design

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A catalogue-style serial/code set in mono type instantly reads 'technical specimen'.

**Best used on:** Posters, case studies, product pages

**Copy-paste prompt (replace [BRACKETS]):** Add a mono-spaced serial/code label to [design] (e.g. '[NO. 042]') near the subject, small and letterspaced, treated as a design element. Use a real reference (project number, date, edition) — never a fake-looking random code on client work. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Invented serials implying false provenance; code larger than the title.

**Source reel:** @charles.unemployed — Tech-spec poster look
(18 Dec 2026) https://www.instagram.com/reel/DhGbkVuxohu/

## 371 · Fine print as display type

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Tiny spec text blocks, set deliberately, become texture and credibility at once.

**Best used on:** Posters, footers, spec sections

**Copy-paste prompt (replace [BRACKETS]):** Set the real details of [project/product] as fine-print blocks in [design]: mono or small caps, tight leading, aligned to a grid edge. It must be genuinely readable when zoomed and contain true specs only. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fake lorem fine print; text too small to ever read.

**Source reel:** @charles.unemployed — Tech-spec poster look
(18 Dec 2026) https://www.instagram.com/reel/DhGbkVuxohu/

## 372 · Giant display title, low

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** One huge title anchored at the bottom balances the floating subject above.

**Best used on:** Posters, landing heroes

**Copy-paste prompt (replace [BRACKETS]):** Set [title] as giant display type anchored to the bottom edge of [poster/hero], tight leading, subject floating above it. The title may crop slightly at the edges for tension but must stay fully legible. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Title fighting the subject; three competing type sizes.

**Source reel:** @charles.unemployed — Tech-spec poster look
(18 Dec 2026) https://www.instagram.com/reel/DhGbkVuxohu/

## 373 · Coordinates around the edges

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Small coordinate/label text running around the frame edges makes it feel instrumented.

**Best used on:** Posters, portfolios, case-study covers

**Copy-paste prompt (replace [BRACKETS]):** Run small mono labels around the edges of [design] — real coordinates, dates or section names — rotated on the sides, aligned to the frame. Keep them quiet (low contrast is fine for decoration, but never put essential info there). Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fake coordinates for a real place; edge text colliding with content.

**Source reel:** @charles.unemployed — Tech-spec poster look
(18 Dec 2026) https://www.instagram.com/reel/DhGbkVuxohu/

## 374 · Light from below + hatch marks

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** An orange-red glow rising from the bottom plus hatch texture sells the tech-spec mood.

**Best used on:** Posters, dark heroes, event graphics

**Copy-paste prompt (replace [BRACKETS]):** Light [design] from below: an orange-red gradient glow rising from the bottom edge (additive/screen blend so type near it picks up the light), plus a subtle hatch-mark texture in one corner. Keep headline contrast intact over the glow. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Glow washing out the title; hatch texture over faces/text.

**Source reel:** @charles.unemployed — Tech-spec poster look
(18 Dec 2026) https://www.instagram.com/reel/DhGbkVuxohu/

## 375 · Blurred black shape base

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Start from one black shape, heavily blurred — its greys become the gradient map's canvas.

**Best used on:** Posters, hero backgrounds, album/event art

**Copy-paste prompt (replace [BRACKETS]):** Create the background for [poster/hero] from a single large black shape with a heavy Gaussian blur over a light base, so soft grey clouds form. This grey field is what the colour map will paint — get the light/dark balance right before adding colour. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Blur so weak the shape's edge shows; greys all mid-tone, no contrast.

**Source reel:** @charles.unemployed — Grainy gradient poster
(17 Dec 2026) https://www.instagram.com/reel/DhD7Uv7x8cS/

## 376 · Giant numeral anchor

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** One oversized numeral gives the poster its structure and focal point.

**Best used on:** Event posters, stats sections, covers

**Copy-paste prompt (replace [BRACKETS]):** Anchor [design] with one giant numeral ([date/edition/stat]) filling a third to half the frame, cropped by an edge if needed. It is the first thing read; everything else supports it. Use a real number that means something. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Giant number with no meaning; numeral and title same weight.

**Source reel:** @charles.unemployed — Grainy gradient poster
(17 Dec 2026) https://www.instagram.com/reel/DhD7Uv7x8cS/

## 377 · Vertical type strip

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Type set vertically along one side adds poster energy without another headline.

**Best used on:** Posters, editorial sections, covers

**Copy-paste prompt (replace [BRACKETS]):** Set [date/venue/tagline] vertically along one edge of [design] (writing-mode: vertical-rl), letterspaced, aligned to the numeral. Keep it short — a strip, not a paragraph — and duplicate essential info horizontally elsewhere. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Essential info only readable sideways; vertical text colliding with edges.

**Source reel:** @charles.unemployed — Grainy gradient poster
(17 Dec 2026) https://www.instagram.com/reel/DhD7Uv7x8cS/

## 378 · Gradient-map the greys

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Map the grey field into a sunset palette: shadows teal, highlights red-orange.

**Best used on:** Posters, hero backgrounds, social graphics

**Copy-paste prompt (replace [BRACKETS]):** Gradient-map the blurred grey field in [design]: shadows to deep teal/navy, midtones to [brand colour], highlights to warm red-orange, then add fine grain over everything so bands disappear. Text placed after must still pass contrast over its local background. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Banding without grain; palette fighting the brand colours.

**Source reel:** @charles.unemployed — Grainy gradient poster
(17 Dec 2026) https://www.instagram.com/reel/DhD7Uv7x8cS/

## 379 · Type under the glow

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Place secondary type inside the brightest glow area so it reads as part of the light.

**Best used on:** Posters, event graphics, heroes

**Copy-paste prompt (replace [BRACKETS]):** Position [secondary title/venue] inside the brightest part of the gradient glow in [design], in a dark or knocked-out colour that the glow itself frames. Check it over the actual rendered gradient, not a flat swatch. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Type straddling bright and dark zones; glow moved later, stranding the type.

**Source reel:** @charles.unemployed — Grainy gradient poster
(17 Dec 2026) https://www.instagram.com/reel/DhD7Uv7x8cS/

## 380 · Sink a digit into the small print

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Let one digit drop into the fine-print block — a small rule-break that feels designed.

**Best used on:** Posters, covers, editorial design

**Copy-paste prompt (replace [BRACKETS]):** In [design], offset one digit of the giant numeral so it sinks into / overlaps the small-print block, aligned to its baseline grid. One deliberate overlap only; everything else stays on grid so the break reads as intent. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Random overlaps everywhere; digit hiding essential small print.

**Source reel:** @charles.unemployed — Grainy gradient poster
(17 Dec 2026) https://www.instagram.com/reel/DhD7Uv7x8cS/

## 381 · Tab highlight, front edge first

**Category:** @arshan.adili — App transitions

**What it does (plain English):** The tab highlight stretches as it slides — leading edge moves first, trailing edge catches up.

**Best used on:** App tab bars, segmented controls, website tabs

**Copy-paste prompt (replace [BRACKETS]):** Animate the active highlight in [tab bar] so its front edge leads and the back edge follows with a slight stretch (300-400ms spring), settling exactly under the new tab. Labels stay fixed; only the highlight moves. Arrow-key support on web. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Highlight sliding as a rigid block; labels moving with it.

**Source reel:** @arshan.adili — 10 app transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhMvcL7yjMZ/

## 382 · Skeletons that become content

**Category:** @arshan.adili — App transitions

**What it does (plain English):** Loading shapes match the real layout, then morph into the actual content.

**Best used on:** Apps, dashboards, product grids

**Copy-paste prompt (replace [BRACKETS]):** While [screen] loads, show skeleton shapes matching the final layout's sizes; when data lands, cross-fade each skeleton into its content with a small stagger. Reserve image aspect boxes so nothing jumps; error state offers retry, not endless shimmer. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Skeletons shaped nothing like the content; layout jump on load.

**Source reel:** @arshan.adili — 10 app transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhMvcL7yjMZ/

## 383 · Search icon unrolls

**Category:** @arshan.adili — App transitions

**What it does (plain English):** Tapping search unrolls the field out of the icon instead of a new screen appearing.

**Best used on:** App headers, website nav search

**Copy-paste prompt (replace [BRACKETS]):** Make [search] unroll from its icon: the field expands horizontally (350ms ease-out) as the icon slides to its leading edge and the keyboard/focus lands inside. Closing rolls it back into the icon and restores the header exactly. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Field expanding but focus staying behind; header items jumping.

**Source reel:** @arshan.adili — 10 app transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhMvcL7yjMZ/

## 384 · Heart fill like a glass

**Category:** @arshan.adili — App transitions

**What it does (plain English):** The like heart fills from the bottom like liquid being poured in.

**Best used on:** Likes, favourites, save buttons

**Copy-paste prompt (replace [BRACKETS]):** Animate [heart/like] filling from bottom to top like liquid (clip-path inset animating upward, ~400ms) with a tiny settle bounce at full. Un-liking drains downward. State also shown by label/aria-pressed, not fill alone. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fill direction random; heart state unclear at small size.

**Source reel:** @arshan.adili — 10 app transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhMvcL7yjMZ/

## 385 · Dark mode spreads from the switch

**Category:** @arshan.adili — App transitions

**What it does (plain English):** The new theme pours out of the toggle instead of the whole screen flashing.

**Best used on:** Apps, websites with theme toggles

**Copy-paste prompt (replace [BRACKETS]):** When [theme toggle] flips, spread the new theme as a circular wipe from the toggle's exact position (500-700ms ease-out, View Transitions API or clip-path), icon morphing sun/moon mid-wipe. Instant switch fallback for reduced motion. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Wipe from screen centre; flash of wrong theme on load.

**Source reel:** @arshan.adili — 10 app transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhMvcL7yjMZ/

## 386 · Card lifts when dragged

**Category:** @arshan.adili — App transitions

**What it does (plain English):** Picking up a card lifts it — scale, shadow and slight tilt — so it feels held.

**Best used on:** Drag-and-drop lists, kanban, reorderable cards

**Copy-paste prompt (replace [BRACKETS]):** When [card] is picked up to drag, lift it: scale 1.03, deeper layered shadow, tilt 1-2 degrees toward drag direction; the gap it left stays open showing where it will land. On drop it settles with a soft spring. Keyboard reorder alternative required. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Card dragging flat with no lift; drop target invisible.

**Source reel:** @arshan.adili — 10 app transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhMvcL7yjMZ/

## 387 · Stacked profiles fan out

**Category:** @arshan.adili — App transitions

**What it does (plain English):** Overlapping avatars fan apart on tap/hover so every face can be seen and named.

**Best used on:** Social proof, team rows, attendee lists

**Copy-paste prompt (replace [BRACKETS]):** Show [avatars] overlapped; on hover/focus/tap fan them apart (250-350ms spring) revealing each face with name/role. Reserve the expanded width so neighbours never move; each avatar is focusable with its name announced. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fan pushing surrounding text; faces with no names.

**Source reel:** @arshan.adili — 10 app transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhMvcL7yjMZ/

## 388 · Notifications pile up

**Category:** @arshan.adili — App transitions

**What it does (plain English):** New notifications stack into a visible pile instead of replacing each other.

**Best used on:** App notifications, toast systems

**Copy-paste prompt (replace [BRACKETS]):** Stack [notifications/toasts] as a pile: newest in front, older ones peeking behind scaled/offset; tapping expands the pile into a readable list. Cap the pile, queue extras, auto-dismiss pauses while expanded, announce politely. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Pile hiding urgent items; auto-dismiss while reading.

**Source reel:** @arshan.adili — 10 app transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhMvcL7yjMZ/

## 389 · Side cards shrink behind centre

**Category:** @arshan.adili — App transitions

**What it does (plain English):** In a carousel, side cards scale down and dim behind the centre card.

**Best used on:** Carousels, galleries, plan pickers

**Copy-paste prompt (replace [BRACKETS]):** Build [carousel] with the centre card full-size and sharp, side cards scaled ~0.88, dimmed and slightly blurred behind it; moving animates 350-450ms. Swipe, arrows, dots and keyboard supported; only centre card interactive. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Side cards' buttons still tappable; centre card not obvious.

**Source reel:** @arshan.adili — 10 app transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhMvcL7yjMZ/

## 390 · Deleted row folds away

**Category:** @arshan.adili — App transitions

**What it does (plain English):** Deleting folds the row shut like paper, then the list closes the gap.

**Best used on:** Lists, inboxes, cart items, settings

**Copy-paste prompt (replace [BRACKETS]):** When [row] is deleted, fold it away (height + rotateX fold, ~350ms) while rows below glide up to close the gap, with an Undo toast for at least 5 seconds. Focus moves to the next row, never lost to the page top. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Row vanishing instantly with no undo; focus dropped.

**Source reel:** @arshan.adili — 10 app transitions AI won't add
(20 Dec 2026) https://www.instagram.com/reel/DhMvcL7yjMZ/

## 391 · Left-align the text

**Category:** @arshan.adili — App unslop

**What it does (plain English):** Left-aligned text reads designed; centred-everything reads generated.

**Best used on:** App screens, landing pages, cards

**Copy-paste prompt (replace [BRACKETS]):** Left-align headings and body text in [app/screen]; reserve centring for single short hero lines or empty states only. Keep a consistent left edge down the whole screen. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Centred paragraphs; mixed alignments in one list.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 392 · One icon set only

**Category:** @arshan.adili — App unslop

**What it does (plain English):** Icons from a single set (same stroke, same corners) look intentional.

**Best used on:** Apps, dashboards, websites

**Copy-paste prompt (replace [BRACKETS]):** Replace all icons in [app] with one set at one stroke width and corner style, sized on a 4px grid. No mixing filled, outline and emoji icons in the same UI. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Three icon styles on one screen; emoji as UI icons.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 393 · Real names and photos

**Category:** @arshan.adili — App unslop

**What it does (plain English):** Real names and real photos beat placeholder people every time.

**Best used on:** App demos, testimonials, team sections

**Copy-paste prompt (replace [BRACKETS]):** Replace placeholder names/photos in [app] with realistic, consented real content (or clearly fictional but human-sounding sample data for demos). Never ship 'John Doe' or grey avatar circles in a client-facing build. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Invented testimonials presented as real; stock faces with fake quotes.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 394 · No placeholder text

**Category:** @arshan.adili — App unslop

**What it does (plain English):** Lorem ipsum and 'Your text here' instantly mark a build as unfinished.

**Best used on:** Every screen, every deliverable

**Copy-paste prompt (replace [BRACKETS]):** Sweep [app/site] for placeholder text (lorem ipsum, 'Title goes here', '...') and write the real copy for every label, empty state and button. If real copy is unknown, write the most likely real words and flag them for review. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Placeholder hidden in empty/error states only.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 395 · Black and white first

**Category:** @arshan.adili — App unslop

**What it does (plain English):** Design in black and white first; colour comes last, on a layout that already works.

**Best used on:** App design, landing pages, redesigns

**Copy-paste prompt (replace [BRACKETS]):** Redesign [screen] in pure black, white and greys first until hierarchy and spacing work with zero colour; only then add [brand colour] to the primary action and key accents. Show me the greyscale version before colour. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Colour used to rescue weak hierarchy; five accent colours.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 396 · One-line titles

**Category:** @arshan.adili — App unslop

**What it does (plain English):** Titles short enough for one line keep screens calm and scannable.

**Best used on:** App headers, cards, lists

**Copy-paste prompt (replace [BRACKETS]):** Shorten titles in [app] so each fits one line at the smallest supported width; move detail into a subtitle. Where truncation is unavoidable, ellipsis with the full title available on tap/detail. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Titles wrapping to three lines in list rows.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 397 · One-or-two-word labels

**Category:** @arshan.adili — App unslop

**What it does (plain English):** Labels of one or two words scan instantly; sentence-labels slow everything.

**Best used on:** Tabs, buttons, settings, menus

**Copy-paste prompt (replace [BRACKETS]):** Cut labels in [app] to one or two words ([Home, Orders, Profile]); put explanations in subtitles or help text, not in the label itself. Keep verbs on buttons ('Pay now', not 'Payment'). Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Labels like 'Click here to continue'; inconsistent naming.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 398 · Equal spacing rhythm

**Category:** @arshan.adili — App unslop

**What it does (plain English):** The same space between similar things creates instant order.

**Best used on:** Lists, cards, forms, settings

**Copy-paste prompt (replace [BRACKETS]):** Apply one spacing scale in [app] (4/8/12/16/24/32): equal gaps between equal items, larger gaps only between groups. Audit every screen for one-off margins and snap them to the scale. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Random 13px/19px gaps; grouping invisible.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 399 · Fewer divider lines

**Category:** @arshan.adili — App unslop

**What it does (plain English):** Whitespace and grouping beat a line between every row.

**Best used on:** Lists, settings, tables

**Copy-paste prompt (replace [BRACKETS]):** Remove most divider lines in [list/settings]; separate groups with spacing and small group headers instead. Keep a line only where two areas truly need a boundary, at low opacity. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hairline under every row; lines stronger than the text.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 400 · Long names wrap, never overlap

**Category:** @arshan.adili — App unslop

**What it does (plain English):** Long names wrap to a second line instead of colliding with prices/badges.

**Best used on:** Lists, orders, profiles, tables

**Copy-paste prompt (replace [BRACKETS]):** Make [list rows] survive long names: text wraps to two lines, trailing price/badge keeps its space, nothing overlaps or truncates mid-word at 360px. Test with the longest realistic name, not the average. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Absolute-positioned badges over text; names cut to 'Mohamm…'.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 401 · No gradients behind text

**Category:** @arshan.adili — App unslop

**What it does (plain English):** Flat colour behind text; gradients are where readability and taste go to die.

**Best used on:** App screens, buttons, cards

**Copy-paste prompt (replace [BRACKETS]):** Remove gradients from behind text and buttons in [app]; use flat [brand colour] surfaces. Gradients may survive only in imagery/hero art where no text sits on them. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Purple-blue gradient buttons; gradient text headlines.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 402 · One card style everywhere

**Category:** @arshan.adili — App unslop

**What it does (plain English):** One card style — same radius, padding, shadow — repeated calmly.

**Best used on:** Apps, dashboards, shop grids

**Copy-paste prompt (replace [BRACKETS]):** Define one card style for [app] (radius, padding, border/shadow, title/body sizes) and apply it to every card; variants differ by content, not by styling. Inner radius = outer minus padding. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Every screen inventing its own card; mixed shadows.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 403 · Same photo crop shape

**Category:** @arshan.adili — App unslop

**What it does (plain English):** Photos cropped to one shape/aspect make grids look curated.

**Best used on:** Galleries, product grids, profiles

**Copy-paste prompt (replace [BRACKETS]):** Crop all photos in [grid/list] to one aspect ratio and shape with object-fit: cover and sensible focal points; no mixed portrait/landscape in one grid. Reserve the aspect box so layout never shifts while loading. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Stretched faces; grid rows of uneven heights.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 404 · Status bar matches the screen

**Category:** @arshan.adili — App unslop

**What it does (plain English):** The phone status bar should match the screen's background, not clash with it.

**Best used on:** Mobile apps, PWAs, webviews

**Copy-paste prompt (replace [BRACKETS]):** Match [app]'s status bar / theme-color to each screen's top background (light icons on dark, dark icons on light) and test on the brightest and darkest screens. No white bar over a black header. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Status icons unreadable over the header colour.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 405 · Buttons stay above the keyboard

**Category:** @arshan.adili — App unslop

**What it does (plain English):** Primary actions ride above the keyboard instead of hiding behind it.

**Best used on:** Forms, checkout, chat, search

**Copy-paste prompt (replace [BRACKETS]):** Keep the primary button in [form/screen] visible above the on-screen keyboard (sticky footer that lifts with the keyboard / visualViewport), with the focused field scrolled into view. Test on a small Android and iPhone. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Submit button buried under the keyboard; field hidden while typing.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 406 · Settings grouped, not one long list

**Category:** @arshan.adili — App unslop

**What it does (plain English):** Grouped settings with headers beat one endless scroll of rows.

**Best used on:** Settings, profile, admin panels

**Copy-paste prompt (replace [BRACKETS]):** Group [settings] into named sections (Account, Notifications, Privacy...) with headers and spacing between groups; most-used items first. Search settings if there are more than about 15 rows. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Alphabetical soup; dangerous actions beside harmless ones.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 407 · Dates like people say them

**Category:** @arshan.adili — App unslop

**What it does (plain English):** Human dates ('Tue 21 Dec, 4:35pm') beat raw timestamps everywhere.

**Best used on:** Apps, dashboards, emails, receipts

**Copy-paste prompt (replace [BRACKETS]):** Format dates in [app] the way people say them: relative for recent ('2h ago'), 'Tue 21 Dec' within the year, full date beyond; times in the user's timezone with am/pm. Never show raw ISO timestamps to users. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** 2026-12-21T16:35:41 in the UI; wrong timezone silently.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 408 · Pressed state on every button

**Category:** @arshan.adili — App unslop

**What it does (plain English):** Every button visibly reacts when pressed — no dead-feeling taps.

**Best used on:** Apps, websites, kiosks

**Copy-paste prompt (replace [BRACKETS]):** Give every button in [app] a pressed state: scale ~0.97 and/or darken within 80-120ms, springing back on release, plus a visible keyboard focus ring. Disabled buttons explain why nearby instead of just greying out. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Buttons that look identical pressed or not; hover-only feedback on touch.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 409 · A real app icon

**Category:** @arshan.adili — App unslop

**What it does (plain English):** A designed app icon, not a letter floating in a gradient square.

**Best used on:** App icons, favicons, PWA installs

**Copy-paste prompt (replace [BRACKETS]):** Design a real icon for [app]: one simple recognisable mark (not a letter in a gradient square), tested at 48px and 16px, with maskable safe-zone padding for Android and a matching favicon set. It must read at home-screen size among real apps. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Initial-letter gradient tile; detail that vanishes at small size.

**Source reel:** @arshan.adili — 18 rules so your app stops looking AI-made
(20 Dec 2026) https://www.instagram.com/reel/DhLgVZEyEfT/

## 410 · Don't hide the main action in the menu

**Category:** @arshan.adili — Navigation

**What it does (plain English):** The hamburger menu is for miscellaneous leftovers — the main action stays visible.

**Best used on:** App nav, website headers, dashboards

**Copy-paste prompt (replace [BRACKETS]):** Audit [navigation]: the one main action ([Book/Order/Sign up]) must be visible without opening any menu. The hamburger drawer holds only secondary/miscellaneous items. If analytics show a drawer item out-clicking visible ones, promote it out. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Primary CTA buried in the drawer; menu as the only navigation.

**Source reel:** @arshan.adili — The menu icon is a junk drawer
(15 Dec 2026) https://www.instagram.com/reel/Dg--RVqS2Tf/

## 411 · Label the menu button

**Category:** @arshan.adili — Navigation

**What it does (plain English):** A bare three-line icon is a guess; 'Menu' text beside it removes the guesswork.

**Best used on:** Website headers, app toolbars

**Copy-paste prompt (replace [BRACKETS]):** Label [menu button] with the word 'Menu' next to the icon (aria-label at minimum, visible text preferred on marketing sites), 44px+ target, aria-expanded state, and a close icon that morphs from the same button. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Icon-only mystery button; menu state invisible to screen readers.

**Source reel:** @arshan.adili — The menu icon is a junk drawer
(15 Dec 2026) https://www.instagram.com/reel/Dg--RVqS2Tf/

## 412 · Group the drawer's leftovers

**Category:** @arshan.adili — Navigation

**What it does (plain English):** Inside the drawer, group secondary items so the junk drawer is at least organised.

**Best used on:** Mobile menus, app drawers, footers

**Copy-paste prompt (replace [BRACKETS]):** Organise [menu drawer] into labelled groups (Services, Company, Support) with the most-used items first, contact/WhatsApp pinned at the bottom, and nothing in the drawer that duplicates a visible primary action. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** One undifferentiated link dump; contact info missing from the menu.

**Source reel:** @arshan.adili — The menu icon is a junk drawer
(15 Dec 2026) https://www.instagram.com/reel/Dg--RVqS2Tf/

## 413 · Convert text PDFs to Markdown first

**Category:** @theecommguy — AI workflow

**What it does (plain English):** Text-only PDFs sent to an AI assistant also carry a picture of every page; Markdown keeps the words and drops the page images, which the creator says can cut token use heavily.

**Best used on:** AI uploads, document Q&A, research briefs

**Copy-paste prompt (replace [BRACKETS]):** Before uploading [document] to [AI assistant], convert text-led PDFs to Markdown (.md) first so the model receives the words without a rendered picture of every page. Keep the original PDF filename and page references in the Markdown header so answers can still cite pages. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Scanned PDFs with no text layer need OCR first; do not claim an exact token saving you have not measured.

**Source reel:** @theecommguy — Convert PDFs to Markdown before uploading to Claude
(21 Dec 2026) https://www.instagram.com/reel/DhOf_cnie1g/

## 414 · Keep the PDF when charts carry the meaning

**Category:** @theecommguy — AI workflow

**What it does (plain English):** The exception to Markdown-first: if charts or tables are the point, the original PDF preserves what plain text loses.

**Best used on:** Reports, financial statements, data packs

**Copy-paste prompt (replace [BRACKETS]):** For [document], decide per file: text-led documents go to [AI assistant] as Markdown, but documents whose charts, diagrams or complex tables carry the meaning stay as PDF. State which route you chose and why before analysing. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Flattening a chart into loose numbers; losing table row/column relationships.

**Source reel:** @theecommguy — Convert PDFs to Markdown before uploading to Claude
(21 Dec 2026) https://www.instagram.com/reel/DhOf_cnie1g/

## 415 · Preserve structure in the Markdown conversion

**Category:** @theecommguy — AI workflow

**What it does (plain English):** A good conversion keeps headings, lists and simple tables readable instead of dumping one wall of text.

**Best used on:** Long PDFs, manuals, contracts, briefs

**Copy-paste prompt (replace [BRACKETS]):** Convert [PDF] to Markdown preserving heading levels, ordered/unordered lists, links and simple tables as Markdown tables; strip repeated headers, footers and page numbers, and flag any page where text extraction looks empty or garbled instead of silently dropping it. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Silent missing pages; header/footer text repeated into every section.

**Source reel:** @theecommguy — Convert PDFs to Markdown before uploading to Claude
(21 Dec 2026) https://www.instagram.com/reel/DhOf_cnie1g/

## 416 · Give vertical video a full pane, not dead bars

**Category:** @theecommguy — Foldable / responsive

**What it does (plain English):** On a foldable screen, a phone-shaped video leaves dead space left and right; give the video one full pane instead.

**Best used on:** Foldable phones, tablets, video feeds

**Copy-paste prompt (replace [BRACKETS]):** On wide/foldable viewports, lay out [video feed] as panes instead of centring a phone-shaped column with dead bars: the video fills one pane at full height, and the second pane carries controls and metadata. Fall back to the single-column phone layout below [breakpoint]. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Stretching or cropping the video to fill; controls overlapping the picture.

**Source reel:** @theecommguy — Foldable-screen layout for vertical video
(12 Dec 2026) https://www.instagram.com/reel/Dg3RPH-tKsz/

## 417 · Move video actions to a side rail

**Category:** @theecommguy — Foldable / responsive

**What it does (plain English):** Like, comment and share belong in the side panel on a foldable, not floating over the video.

**Best used on:** Video apps, reels/shorts clones, media players

**Copy-paste prompt (replace [BRACKETS]):** In [video player] on wide screens, move like/comment/share/save into a labelled side rail beside the video with counts and 44px targets, keeping the video itself clean. On narrow screens return to the overlay rail. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Icon-only buttons with no labels; rail stealing width from the video on small screens.

**Source reel:** @theecommguy — Foldable-screen layout for vertical video
(12 Dec 2026) https://www.instagram.com/reel/Dg3RPH-tKsz/

## 418 · Put account info opposite the video

**Category:** @theecommguy — Foldable / responsive

**What it does (plain English):** Creator name, follow button and caption are hard to read over video; the opposite pane makes them legible.

**Best used on:** Video feeds, live streams, product video

**Copy-paste prompt (replace [BRACKETS]):** In [video feed] wide layout, put creator identity, follow button, caption and key data in the pane opposite the video at full contrast, instead of overlaying small white text on moving picture. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Caption truncating with no expand; follow button far from the creator name.

**Source reel:** @theecommguy — Foldable-screen layout for vertical video
(12 Dec 2026) https://www.instagram.com/reel/Dg3RPH-tKsz/

## 419 · Swipe prev/next from the side panel

**Category:** @theecommguy — Foldable / responsive

**What it does (plain English):** Navigation between clips can live in the side panel so the video pane never needs gesture hints.

**Best used on:** Video feeds, galleries, story viewers

**Copy-paste prompt (replace [BRACKETS]):** Add previous/next navigation for [feed] in the side panel (buttons plus swipe on the panel), showing the next item's title/thumbnail, while the video pane keeps only play/pause. Keyboard arrows do the same on desktop. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Auto-advancing with no way back; gestures that fight with scrolling.

**Source reel:** @theecommguy — Foldable-screen layout for vertical video
(12 Dec 2026) https://www.instagram.com/reel/Dg3RPH-tKsz/

## 420 · Lighting code: direct nighttime flash

**Category:** @theecommguy — Thumbnails / lighting

**What it does (plain English):** One slash-code in an image prompt relights the same thumbnail as hard flash-lit subject against a dark night background, without changing the subject or layout.

**Best used on:** YouTube thumbnails, cover art, poster variants

**Copy-paste prompt (replace [BRACKETS]):** Relight [thumbnail/cover image] by adding the code /directnighttimeflash to the image prompt: keep the subject, pose, text and composition identical and change only the lighting to hard flash-lit subject against a dark night background. Generate it beside the original so the two can be compared at small size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** The code also changing faces, text or layout; judging the result only at full size instead of thumbnail size.

**Source reel:** @theecommguy — Lighting codes for thumbnails
(1 Nov 2026) https://www.instagram.com/reel/DfNRnGzCs5h/

## 421 · Lighting code: cyberpunk neon

**Category:** @theecommguy — Thumbnails / lighting

**What it does (plain English):** One slash-code in an image prompt relights the same thumbnail as neon cyan/magenta glow over a dark scene, without changing the subject or layout.

**Best used on:** YouTube thumbnails, cover art, poster variants

**Copy-paste prompt (replace [BRACKETS]):** Relight [thumbnail/cover image] by adding the code /cyberpunkneon to the image prompt: keep the subject, pose, text and composition identical and change only the lighting to neon cyan/magenta glow over a dark scene. Generate it beside the original so the two can be compared at small size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** The code also changing faces, text or layout; judging the result only at full size instead of thumbnail size.

**Source reel:** @theecommguy — Lighting codes for thumbnails
(1 Nov 2026) https://www.instagram.com/reel/DfNRnGzCs5h/

## 422 · Lighting code: emerald green sci-fi

**Category:** @theecommguy — Thumbnails / lighting

**What it does (plain English):** One slash-code in an image prompt relights the same thumbnail as emerald-green science-fiction light wash, without changing the subject or layout.

**Best used on:** YouTube thumbnails, cover art, poster variants

**Copy-paste prompt (replace [BRACKETS]):** Relight [thumbnail/cover image] by adding the code /emeraldgreenscifi to the image prompt: keep the subject, pose, text and composition identical and change only the lighting to emerald-green science-fiction light wash. Generate it beside the original so the two can be compared at small size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** The code also changing faces, text or layout; judging the result only at full size instead of thumbnail size.

**Source reel:** @theecommguy — Lighting codes for thumbnails
(1 Nov 2026) https://www.instagram.com/reel/DfNRnGzCs5h/

## 423 · Lighting code: cinematic blue moonlight

**Category:** @theecommguy — Thumbnails / lighting

**What it does (plain English):** One slash-code in an image prompt relights the same thumbnail as cool blue moonlit cinematic grade, without changing the subject or layout.

**Best used on:** YouTube thumbnails, cover art, poster variants

**Copy-paste prompt (replace [BRACKETS]):** Relight [thumbnail/cover image] by adding the code /cinematicbluemoonlight to the image prompt: keep the subject, pose, text and composition identical and change only the lighting to cool blue moonlit cinematic grade. Generate it beside the original so the two can be compared at small size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** The code also changing faces, text or layout; judging the result only at full size instead of thumbnail size.

**Source reel:** @theecommguy — Lighting codes for thumbnails
(1 Nov 2026) https://www.instagram.com/reel/DfNRnGzCs5h/

## 424 · Lighting code: red emergency light

**Category:** @theecommguy — Thumbnails / lighting

**What it does (plain English):** One slash-code in an image prompt relights the same thumbnail as urgent red emergency-light wash, without changing the subject or layout.

**Best used on:** YouTube thumbnails, cover art, poster variants

**Copy-paste prompt (replace [BRACKETS]):** Relight [thumbnail/cover image] by adding the code /redemergencylight to the image prompt: keep the subject, pose, text and composition identical and change only the lighting to urgent red emergency-light wash. Generate it beside the original so the two can be compared at small size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** The code also changing faces, text or layout; judging the result only at full size instead of thumbnail size.

**Source reel:** @theecommguy — Lighting codes for thumbnails
(1 Nov 2026) https://www.instagram.com/reel/DfNRnGzCs5h/

## 425 · Lighting code: bright cinematic day

**Category:** @theecommguy — Thumbnails / lighting

**What it does (plain English):** One slash-code in an image prompt relights the same thumbnail as bright, clean cinematic daylight, without changing the subject or layout.

**Best used on:** YouTube thumbnails, cover art, poster variants

**Copy-paste prompt (replace [BRACKETS]):** Relight [thumbnail/cover image] by adding the code /brightcinematicday to the image prompt: keep the subject, pose, text and composition identical and change only the lighting to bright, clean cinematic daylight. Generate it beside the original so the two can be compared at small size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** The code also changing faces, text or layout; judging the result only at full size instead of thumbnail size.

**Source reel:** @theecommguy — Lighting codes for thumbnails
(1 Nov 2026) https://www.instagram.com/reel/DfNRnGzCs5h/

## 426 · Lighting code: moonlight and shadow

**Category:** @theecommguy — Thumbnails / lighting

**What it does (plain English):** One slash-code in an image prompt relights the same thumbnail as soft moonlight with deep shadows, without changing the subject or layout.

**Best used on:** YouTube thumbnails, cover art, poster variants

**Copy-paste prompt (replace [BRACKETS]):** Relight [thumbnail/cover image] by adding the code /moonlightshadow to the image prompt: keep the subject, pose, text and composition identical and change only the lighting to soft moonlight with deep shadows. Generate it beside the original so the two can be compared at small size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** The code also changing faces, text or layout; judging the result only at full size instead of thumbnail size.

**Source reel:** @theecommguy — Lighting codes for thumbnails
(1 Nov 2026) https://www.instagram.com/reel/DfNRnGzCs5h/

## 427 · Lighting code: violet-magenta fantasy

**Category:** @theecommguy — Thumbnails / lighting

**What it does (plain English):** One slash-code in an image prompt relights the same thumbnail as violet and magenta fantasy glow, without changing the subject or layout.

**Best used on:** YouTube thumbnails, cover art, poster variants

**Copy-paste prompt (replace [BRACKETS]):** Relight [thumbnail/cover image] by adding the code /violetmagentafantasy to the image prompt: keep the subject, pose, text and composition identical and change only the lighting to violet and magenta fantasy glow. Generate it beside the original so the two can be compared at small size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** The code also changing faces, text or layout; judging the result only at full size instead of thumbnail size.

**Source reel:** @theecommguy — Lighting codes for thumbnails
(1 Nov 2026) https://www.instagram.com/reel/DfNRnGzCs5h/

## 428 · Keep an /original control version

**Category:** @theecommguy — Thumbnails / lighting

**What it does (plain English):** Every relit variant needs the untouched original beside it, or you cannot tell whether the code helped.

**Best used on:** Thumbnail tests, A/B covers, poster variants

**Copy-paste prompt (replace [BRACKETS]):** When generating lighting variants of [thumbnail], always include an /original control with no lighting code, same crop and text, and compare all versions shrunk to phone-feed size before choosing. Note: the source Reel showed eight codes plus /original on screen; ten further codes were offered by comment and are not included here. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Picking the prettiest full-size version that reads worst small; no control to compare against.

**Source reel:** @theecommguy — Lighting codes for thumbnails
(1 Nov 2026) https://www.instagram.com/reel/DfNRnGzCs5h/

## 429 · Anti-thumbnail: contradict the obvious belief

**Category:** @theecommguy — Thumbnails / hooks

**What it does (plain English):** A cover that argues against what the viewer already believes creates a question only the click can answer.

**Best used on:** YouTube covers, blog headers, social posts

**Copy-paste prompt (replace [BRACKETS]):** Design an anti-thumbnail for [video/post]: state the opposite of the audience's common belief about [topic] in three words or fewer, with one clear subject and no extra text. The content must genuinely explore that contradiction in the first minute, or do not use it. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Clickbait the content never pays off; contradiction so vague nobody feels challenged.

**Source reel:** @theecommguy — The anti-thumbnail hook
(31 Oct 2026) https://www.instagram.com/reel/DfKn4bniIqB/

## 430 · Negate the healthy habit

**Category:** @theecommguy — Thumbnails / hooks

**What it does (plain English):** Telling a health audience not to do the obviously healthy thing stops the scroll because it feels wrong.

**Best used on:** Health, fitness and habit content covers

**Copy-paste prompt (replace [BRACKETS]):** For [health/fitness content], build the cover around negating the habit everyone assumes is good (big 'DON'T' over the familiar healthy subject), then make the content explain the nuance honestly. Keep the subject instantly recognisable at small size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Implying medical advice you do not give; shock wording with no substance behind it.

**Source reel:** @theecommguy — The anti-thumbnail hook
(31 Oct 2026) https://www.instagram.com/reel/DfKn4bniIqB/

## 431 · Absurd-price contrast

**Category:** @theecommguy — Thumbnails / hooks

**What it does (plain English):** A luxury subject with an impossibly low price tag is a visual contradiction people click to resolve.

**Best used on:** Challenge videos, property, product content

**Copy-paste prompt (replace [BRACKETS]):** For [content], pair the most valuable-looking subject in frame with an absurdly low price or value label, large and legible, and make the content actually test or explain that number. One subject, one number, nothing else competing. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fake prices presented as real offers; clutter that hides the number.

**Source reel:** @theecommguy — The anti-thumbnail hook
(31 Oct 2026) https://www.instagram.com/reel/DfKn4bniIqB/

## 432 · Negate the training rule

**Category:** @theecommguy — Thumbnails / hooks

**What it does (plain English):** 'Stretch does not equal growth' works because it attacks a rule the audience follows daily.

**Best used on:** Fitness, productivity and how-to covers

**Copy-paste prompt (replace [BRACKETS]):** For [how-to content], write the cover as '[familiar practice] ≠ [promised result]' with the practice shown in the image, and structure the content to prove, qualify or refute it with evidence. Keep the equation readable in under a second. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Attacking a rule your content secretly agrees with; tiny equation text.

**Source reel:** @theecommguy — The anti-thumbnail hook
(31 Oct 2026) https://www.instagram.com/reel/DfKn4bniIqB/

## 433 · Argue against your own metric

**Category:** @theecommguy — Thumbnails / hooks

**What it does (plain English):** A conversion expert saying conversion rate does not matter is credible precisely because it argues against their own job.

**Best used on:** Expert-led content, agency and SaaS covers

**Copy-paste prompt (replace [BRACKETS]):** For [expert content], build the cover around the metric your audience obsesses over, declared not to matter, with you as the subject; then explain what matters instead and when the metric still counts. The tension must come from your real expertise, not a borrowed claim. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Contrarian for its own sake; no alternative metric offered inside.

**Source reel:** @theecommguy — The anti-thumbnail hook
(31 Oct 2026) https://www.instagram.com/reel/DfKn4bniIqB/

## 434 · Block the poster layout first

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Editorial brutalism starts as empty blocks: decide where everything sits before placing a single image.

**Best used on:** Posters, gig flyers, editorial covers

**Copy-paste prompt (replace [BRACKETS]):** Design [poster] by blocking the layout first: draw the grid of empty rectangles for image, title, date and small print on a plain canvas, balance the blocks, and only then drop content in. Keep the block edges visible in the final piece as part of the brutalist look. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Decorating before the layout works; blocks that align to nothing.

**Source reel:** @charles.unemployed — Editorial brutalism poster from CC0 statues
(21 Dec 2026) https://www.instagram.com/reel/DhOBer5xlLs/

## 435 · Rotate the date to the edge

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A date rotated vertically along the edge reads as design, not information dumped in a corner.

**Best used on:** Posters, event flyers, covers

**Copy-paste prompt (replace [BRACKETS]):** On [poster], set the date rotated 90 degrees along one edge in a strong grotesque, sized to the height of its block, so it frames the composition. Keep one unrotated copy of the date in the small print for anyone who needs to read it fast. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Rotated text as the only place essential details appear.

**Source reel:** @charles.unemployed — Editorial brutalism poster from CC0 statues
(21 Dec 2026) https://www.instagram.com/reel/DhOBer5xlLs/

## 436 · Stack one word twice

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Repeating the headline word in a stack turns type into architecture.

**Best used on:** Posters, album art, editorial design

**Copy-paste prompt (replace [BRACKETS]):** On [poster], stack the single headline word [WORD] twice (or more) in tight leading so the repeats form one solid block of type, aligned to the same edge as the image blocks. No other headline competes with it. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Stacking a long phrase; loose leading that breaks the block.

**Source reel:** @charles.unemployed — Editorial brutalism poster from CC0 statues
(21 Dec 2026) https://www.instagram.com/reel/DhOBer5xlLs/

## 437 · Use CC0 museum statues as free imagery

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Classical marble statues photographed by museums and released as CC0 give a poster museum-grade imagery for free.

**Best used on:** Posters, editorial, brand campaigns

**Copy-paste prompt (replace [BRACKETS]):** Source imagery for [poster] from museum open-access collections (CC0 public-domain photos, e.g. classical sculpture), verify the licence on each image's own page before use, and credit the museum in the small print even when not required. Mix one hero statue with smaller busts as supporting blocks. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Assuming every museum photo is CC0; using a restricted image because a search result said free.

**Source reel:** @charles.unemployed — Editorial brutalism poster from CC0 statues
(21 Dec 2026) https://www.instagram.com/reel/DhOBer5xlLs/

## 438 · Repeat letters down the edge

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A single letter repeated down the margin becomes a rhythm and a frame.

**Best used on:** Posters, zines, editorial covers

**Copy-paste prompt (replace [BRACKETS]):** On [poster], repeat one letter from the headline down the side edge at even intervals as a typographic border, same weight as the headline, cropped by the trim if needed. Keep it quiet enough that the headline still wins. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Border letters louder than the title; uneven spacing that looks accidental.

**Source reel:** @charles.unemployed — Editorial brutalism poster from CC0 statues
(21 Dec 2026) https://www.instagram.com/reel/DhOBer5xlLs/

## 439 · Invert the blocks to black

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Inverting the whole composition to a black background at the end is what makes editorial brutalism feel finished.

**Best used on:** Posters, dark editorial, gig flyers

**Copy-paste prompt (replace [BRACKETS]):** Finish [poster] by inverting the blocked composition: white canvas becomes black, type flips to white, images keep their tones inside their blocks. Check every block still reads after inversion and adjust image exposure, not the layout. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Inverting images into negatives by accident; grey type vanishing on black.

**Source reel:** @charles.unemployed — Editorial brutalism poster from CC0 statues
(21 Dec 2026) https://www.instagram.com/reel/DhOBer5xlLs/

## 440 · Finish with small print

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Tiny credits and details in the margins signal a designed object, not a generated one.

**Best used on:** Posters, flyers, editorial design

**Copy-paste prompt (replace [BRACKETS]):** Add small print to [poster]: credits, venue/URL and image sources in 8-10pt type tucked into margin blocks, aligned to the same grid as the big elements. It should reward close looking without competing at distance. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fake credits or invented details; small print that is actually essential information.

**Source reel:** @charles.unemployed — Editorial brutalism poster from CC0 statues
(21 Dec 2026) https://www.instagram.com/reel/DhOBer5xlLs/

## 441 · Drop IMPORTANT boosters, set effort instead

**Category:** @charles.unemployed — AI prompting

**What it does (plain English):** Shouting IMPORTANT in caps at an AI model is a booster that modern models do not need; use the effort/reasoning setting instead. (Creator attributes this list to Anthropic.)

**Best used on:** AI prompts, CLAUDE.md, agent instructions

**Copy-paste prompt (replace [BRACKETS]):** Rewrite [prompt/instructions] removing caps-lock boosters like IMPORTANT/MUST TRY HARDER; state the requirement plainly once and, where the tool offers it, set the effort/reasoning level for the task instead. Keep genuine hard constraints, worded calmly. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Removing real safety or format constraints along with the shouting.

**Source reel:** @charles.unemployed — Seven AI prompting anti-patterns
(21 Dec 2026) https://www.instagram.com/reel/DhOBMhDxIVE/

## 442 · Specify the end result, skip verification rituals

**Category:** @charles.unemployed — AI prompting

**What it does (plain English):** Telling a model to double-check its work adds ritual; describing exactly what done looks like works better.

**Best used on:** AI prompts, agent tasks, briefs

**Copy-paste prompt (replace [BRACKETS]):** Rewrite [prompt] to specify the end result precisely (format, length, acceptance criteria, examples of good output) and delete instructions to double-check, re-read or verify its own work. Judge the output against the criteria you wrote. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Vague criteria that make 'done' unjudgeable.

**Source reel:** @charles.unemployed — Seven AI prompting anti-patterns
(21 Dec 2026) https://www.instagram.com/reel/DhOBMhDxIVE/

## 443 · Cut think-step-by-step scaffolds

**Category:** @charles.unemployed — AI prompting

**What it does (plain English):** Reasoning scaffolds made sense for older models; current models reason internally, so the scaffold is dead weight.

**Best used on:** AI prompts, system prompts, CLAUDE.md

**Copy-paste prompt (replace [BRACKETS]):** Remove 'think step by step' and similar reasoning scaffolds from [prompt/instructions] for current reasoning models; replace them with the actual decision criteria and constraints the reasoning should apply. Keep explicit steps only where the order of operations itself matters. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Removing step order where sequence genuinely matters, e.g. migrations.

**Source reel:** @charles.unemployed — Seven AI prompting anti-patterns
(21 Dec 2026) https://www.instagram.com/reel/DhOBMhDxIVE/

## 444 · Review once at the end, not every step

**Category:** @charles.unemployed — AI prompting

**What it does (plain English):** Having a second model review every tool call nearly doubled cost in the test the creator cites; review the final output instead.

**Best used on:** Agent workflows, AI pipelines, code review

**Copy-paste prompt (replace [BRACKETS]):** In [agent workflow], remove per-step reviewer checks and instead review the final output once against written acceptance criteria, with a fix loop only if it fails. Log the review result so failures are visible. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** No review at all on irreversible actions; criteria nobody wrote down.

**Source reel:** @charles.unemployed — Seven AI prompting anti-patterns
(21 Dec 2026) https://www.instagram.com/reel/DhOBMhDxIVE/

## 445 · Let the model choose sub-agents

**Category:** @charles.unemployed — AI prompting

**What it does (plain English):** Forcing research into a sub-agent cost about 55% more in the cited test; let the model decide when delegation pays.

**Best used on:** Agent workflows, research tasks, CLAUDE.md

**Copy-paste prompt (replace [BRACKETS]):** In [instructions], stop mandating sub-agents for named steps; describe the goal, budget and what a good result looks like, and let the model decide whether to delegate. Require a short summary of what was delegated and found. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Delegation with no summary back; cost claims repeated as universal facts.

**Source reel:** @charles.unemployed — Seven AI prompting anti-patterns
(21 Dec 2026) https://www.instagram.com/reel/DhOBMhDxIVE/

## 446 · Budget tokens generously upfront

**Category:** @charles.unemployed — AI prompting

**What it does (plain English):** A too-tight token budget truncates output mid-thought; a sufficient budget set upfront is cheaper than retries.

**Best used on:** AI prompts, API calls, agent tasks

**Copy-paste prompt (replace [BRACKETS]):** For [AI task], set a token/output budget with comfortable headroom for the longest acceptable answer, and instruct the model to be concise within it rather than squeezing the budget until answers truncate. Measure actual usage before tightening. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Unbounded budgets on loops; paying for rambling instead of asking for brevity.

**Source reel:** @charles.unemployed — Seven AI prompting anti-patterns
(21 Dec 2026) https://www.instagram.com/reel/DhOBMhDxIVE/

## 447 · Give reasons with fixed rules

**Category:** @charles.unemployed — AI prompting

**What it does (plain English):** A blanket rule like 'avoid comments' gets followed even when it harms; the reason lets the model judge exceptions.

**Best used on:** CLAUDE.md, style guides, agent rules

**Copy-paste prompt (replace [BRACKETS]):** Rewrite each fixed rule in [instructions] as rule plus reason ('avoid code comments because they rot; comment only non-obvious why'), so the model can apply the intent in edge cases instead of obeying blindly. Delete rules whose reason nobody can state. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Reasons so long the rule is lost; exceptions swallowing the rule.

**Source reel:** @charles.unemployed — Seven AI prompting anti-patterns
(21 Dec 2026) https://www.instagram.com/reel/DhOBMhDxIVE/

## 448 · Paper layer on top

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Starting a poster with a paper texture layer makes everything after it feel printed, not pasted.

**Best used on:** Posters, editorial, social graphics

**Copy-paste prompt (replace [BRACKETS]):** Build [poster] on a paper-texture base layer first, then place photo and type above it so grain and off-white tone unify the piece. Keep the texture subtle enough that body text stays readable. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Texture over text reducing contrast; fake ageing that fights the subject.

**Source reel:** @charles.unemployed — Halftone poem poster
(20 Dec 2026) https://www.instagram.com/reel/DhLlZLVxGcj/

## 449 · Crop in tight

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A tight crop removes context and forces the subject to carry the poster.

**Best used on:** Posters, covers, hero images

**Copy-paste prompt (replace [BRACKETS]):** Crop [photo] in tight for [poster] so the subject fills the frame edge to edge, cutting background that adds no story. Check the crop still works at thumbnail size and leaves room for the headline block. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Cropping out the detail the headline refers to; awkward partial faces.

**Source reel:** @charles.unemployed — Halftone poem poster
(20 Dec 2026) https://www.instagram.com/reel/DhLlZLVxGcj/

## 450 · Halftone fade into paper

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Fading the photo into halftone dots lets it dissolve into the paper instead of ending at a hard rectangle.

**Best used on:** Posters, editorial, album art

**Copy-paste prompt (replace [BRACKETS]):** Apply a halftone fade to [photo] in [poster]: dots grow coarser toward the edges until the image dissolves into the paper layer, keeping the subject's focal area solid. Preview in print size, where halftone can moire. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Halftone over faces at coarse settings; moire when printed small.

**Source reel:** @charles.unemployed — Halftone poem poster
(20 Dec 2026) https://www.instagram.com/reel/DhLlZLVxGcj/

## 451 · Poem behind the subject

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Small poem text set behind the subject rewards a second look and fills negative space with meaning.

**Best used on:** Posters, book covers, editorial

**Copy-paste prompt (replace [BRACKETS]):** Set a short original poem or line of text in [poster] behind the subject, small and evenly spaced, masked so the subject sits in front of the words. The poem must be yours or licensed, and readable when zoomed. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Using copyrighted lyrics/poems; text fighting the subject's silhouette.

**Source reel:** @charles.unemployed — Halftone poem poster
(20 Dec 2026) https://www.instagram.com/reel/DhLlZLVxGcj/

## 452 · One giant headline word behind

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A single huge serif word behind the subject is the poster's whole hierarchy in one move.

**Best used on:** Posters, covers, campaign graphics

**Copy-paste prompt (replace [BRACKETS]):** Set one giant word [WORD] in a serif across [poster] behind the subject, sized to bleed off both edges, with the subject overlapping it. Everything else on the poster stays small. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Giant word plus giant everything; word hidden so completely it reads as shapes.

**Source reel:** @charles.unemployed — Halftone poem poster
(20 Dec 2026) https://www.instagram.com/reel/DhLlZLVxGcj/

## 453 · Keep the original photo in the corner

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Showing the untouched original small in a corner proves the transformation and adds a documentary feel.

**Best used on:** Posters, before/after graphics, tutorials

**Copy-paste prompt (replace [BRACKETS]):** Place the original unedited [photo] small in one corner of [poster] with a thin border, while the treated version carries the composition. Label it only if the contrast is not obvious. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Corner original competing with the main image; border styling from another era.

**Source reel:** @charles.unemployed — Halftone poem poster
(20 Dec 2026) https://www.instagram.com/reel/DhLlZLVxGcj/

## 454 · Reposition subjects, golden-hour grade

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Moving the subjects within the frame and grading toward golden hour turns a snapshot into a composed poster.

**Best used on:** Posters, photo graphics, covers

**Copy-paste prompt (replace [BRACKETS]):** Reposition the subjects in [photo] for [poster] so their shapes create a deliberate negative-space form between them, then grade the whole piece toward warm golden-hour light. Keep skin/feather tones believable after the grade. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Cut-out edges showing; orange grade that destroys whites.

**Source reel:** @charles.unemployed — Halftone poem poster
(20 Dec 2026) https://www.instagram.com/reel/DhLlZLVxGcj/

## 455 · Name it right: splash screen

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** The brief branded screen shown while an app loads.

**Best used on:** app launch, PWA start, loading states

**Copy-paste prompt (replace [BRACKETS]):** Design the splash screen for [app]: logo mark centred on the brand background, shown only while real loading happens, handing off to content without a flash or layout jump. Never fake a delay to show it longer. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Splash screens that delay usable content; logo stretching on tall screens.

**Source reel:** @arshan.adili — 12 app parts by name, part 3
(21 Dec 2026) https://www.instagram.com/reel/DhPRz3py1Ea/

## 456 · Name it right: navigation bar

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** The top bar holding title and primary actions for the current screen.

**Best used on:** app screens, mobile web headers

**Copy-paste prompt (replace [BRACKETS]):** Build the navigation bar for [screen]: current title left or centred consistently, back action where needed, at most two actions on the right, all with 44px targets and visible focus. It stays fixed while content scrolls under it with a hairline separator. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Five competing icons; title truncating with no tooltip.

**Source reel:** @arshan.adili — 12 app parts by name, part 3
(21 Dec 2026) https://www.instagram.com/reel/DhPRz3py1Ea/

## 457 · Name it right: lightbox

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** A full-screen overlay that isolates one image or item for close viewing.

**Best used on:** galleries, product photos, portfolios

**Copy-paste prompt (replace [BRACKETS]):** Add a lightbox to [gallery]: tapping an image opens it full-screen over a dimmed backdrop with close, prev/next, caption and keyboard support (arrows, Esc, focus trap and return). Swipe works on touch and the page behind does not scroll. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Lightbox with no keyboard exit; images larger than the viewport with no zoom/pan.

**Source reel:** @arshan.adili — 12 app parts by name, part 3
(21 Dec 2026) https://www.instagram.com/reel/DhPRz3py1Ea/

## 458 · Name it right: toolbar

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** A compact row of actions for the current context, distinct from main navigation.

**Best used on:** editors, dashboards, document apps

**Copy-paste prompt (replace [BRACKETS]):** Add a toolbar to [editor/screen] grouping the contextual actions (format, share, more) with labels or tooltips, dividers between groups, and overflow into a menu when space runs out instead of shrinking targets below 44px. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Toolbar duplicating main navigation; icon-only actions nobody can name.

**Source reel:** @arshan.adili — 12 app parts by name, part 3
(21 Dec 2026) https://www.instagram.com/reel/DhPRz3py1Ea/

## 459 · Name it right: disclosure arrow

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** The small chevron signalling a row expands to reveal more.

**Best used on:** settings lists, accordions, menus

**Copy-paste prompt (replace [BRACKETS]):** Add disclosure arrows to expandable rows in [list]: chevron rotates when open, the whole row is the tap target, aria-expanded reflects state, and content expands smoothly without pushing focus off screen. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Chevron that looks tappable but the row is not; state shown by colour alone.

**Source reel:** @arshan.adili — 12 app parts by name, part 3
(21 Dec 2026) https://www.instagram.com/reel/DhPRz3py1Ea/

## 460 · Name it right: snackbar

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** A brief message bar at the bottom confirming an action, often with Undo.

**Best used on:** apps, dashboards, form feedback

**Copy-paste prompt (replace [BRACKETS]):** Replace confirmation dialogs in [app] with snackbars: short message bottom of screen, one optional action like Undo, auto-dismiss after a few seconds, pauses on hover/focus, and never covers the primary button. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Snackbars stacking; critical errors that vanish before being read.

**Source reel:** @arshan.adili — 12 app parts by name, part 3
(21 Dec 2026) https://www.instagram.com/reel/DhPRz3py1Ea/

## 461 · Name it right: inline banner

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** A persistent message inside the page flow, not floating over it.

**Best used on:** dashboards, checkout, account pages

**Copy-paste prompt (replace [BRACKETS]):** Use an inline banner in [page] for persistent states (trial ending, action needed): placed in flow above the relevant content, with icon, one-line explanation, one action and a dismiss that remembers. Colour supports the message, never carries it alone. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Banners for temporary toasts; five banners stacked at once.

**Source reel:** @arshan.adili — 12 app parts by name, part 3
(21 Dec 2026) https://www.instagram.com/reel/DhPRz3py1Ea/

## 462 · Name it right: coach mark

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** A one-time hint pointing at a feature to teach it in place.

**Best used on:** onboarding, new features, empty states

**Copy-paste prompt (replace [BRACKETS]):** Add a coach mark for [feature]: dim the rest, highlight the real control, one short sentence and Got it / Skip actions, shown once and never again after dismissal. It must not block the control it teaches once dismissed. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Coach-mark tours of ten steps; hints pointing at moved elements.

**Source reel:** @arshan.adili — 12 app parts by name, part 3
(21 Dec 2026) https://www.instagram.com/reel/DhPRz3py1Ea/

## 463 · Name it right: grabber

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** The small handle signalling a sheet can be dragged.

**Best used on:** bottom sheets, drawers, mobile panels

**Copy-paste prompt (replace [BRACKETS]):** Add a grabber handle to [bottom sheet]: centred pill at the top, drag to resize/dismiss with snap points, and buttons as a non-drag alternative for accessibility. The sheet announces its state to screen readers. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Drag-only dismissal; grabber that looks decorative and does nothing.

**Source reel:** @arshan.adili — 12 app parts by name, part 3
(21 Dec 2026) https://www.instagram.com/reel/DhPRz3py1Ea/

## 464 · Name it right: pull-down menu

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** A menu that drops from a button to offer a short list of choices.

**Best used on:** toolbars, filters, account menus

**Copy-paste prompt (replace [BRACKETS]):** Build the pull-down menu for [action]: opens below its button, items with icons and shortcuts where useful, arrow-key navigation, Esc closes and returns focus, and it flips above when space below runs out. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Menus clipped by overflow containers; hover-only opening on touch.

**Source reel:** @arshan.adili — 12 app parts by name, part 3
(21 Dec 2026) https://www.instagram.com/reel/DhPRz3py1Ea/

## 465 · Name it right: share sheet

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** The system-style panel offering ways to share content.

**Best used on:** apps, articles, product pages

**Copy-paste prompt (replace [BRACKETS]):** Use a share sheet for [content]: native share where available, otherwise a sheet with copy link (with copied confirmation), email and the main messaging options, showing a preview of what will be shared. Never share without the user choosing. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Custom sheets that omit copy link; sharing different content than previewed.

**Source reel:** @arshan.adili — 12 app parts by name, part 3
(21 Dec 2026) https://www.instagram.com/reel/DhPRz3py1Ea/

## 466 · Name it right: scrubber

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** The draggable handle for moving through media or a range.

**Best used on:** video/audio players, sliders, timelines

**Copy-paste prompt (replace [BRACKETS]):** Build the scrubber for [player]: drag handle with time preview while scrubbing, tap-to-seek on the track, keyboard arrows for fine steps, buffered range shown differently from played range, and a 44px touch area around the handle. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Tiny handle on mobile; scrubbing that fights page scroll.

**Source reel:** @arshan.adili — 12 app parts by name, part 3
(21 Dec 2026) https://www.instagram.com/reel/DhPRz3py1Ea/

## 467 · Glass tab bar blurs scrolling content

**Category:** @arshan.adili — Glass Menus

**What it does (plain English):** A translucent tab bar that blurs content passing underneath feels native and keeps context visible.

**Best used on:** App tab bars, mobile web nav

**Copy-paste prompt (replace [BRACKETS]):** Make the tab bar in [app] glass: translucent background with backdrop blur and a hairline top border, so content visibly blurs as it scrolls underneath. Selected tab stays unmistakable, and a solid fallback applies where backdrop-filter is unsupported or contrast would fail. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Blur so weak text underneath fights tab labels; no fallback on older browsers.

**Source reel:** @arshan.adili — Three more glass effects
(21 Dec 2026) https://www.instagram.com/reel/DhOY4YFSXXt/

## 468 · Glass sheet over the map

**Category:** @arshan.adili — Glass Menus

**What it does (plain English):** A bottom sheet with a blurred map showing through keeps place context while reading details.

**Best used on:** Maps, location apps, delivery tracking

**Copy-paste prompt (replace [BRACKETS]):** Build the detail sheet in [map app] as glass over the map: backdrop blur, rounded top corners, grabber handle, snap points for peek/half/full, and text contrast checked against the busiest map area. Dragging never loses the selected pin. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Sheet text unreadable over dense map labels; sheet covering the pin it describes.

**Source reel:** @arshan.adili — Three more glass effects
(21 Dec 2026) https://www.instagram.com/reel/DhOY4YFSXXt/

## 469 · Glass notification banner

**Category:** @arshan.adili — Glass Menus

**What it does (plain English):** A notification banner made of glass floats over content without feeling like a solid block.

**Best used on:** App notifications, in-app alerts

**Copy-paste prompt (replace [BRACKETS]):** Style the notification banner in [app] as glass: translucent blurred surface, icon, one-line message, swipe or tap to dismiss, auto-expire for non-critical notices, and solid-background fallback for reduced transparency settings. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Glass banner over bright photos with white text; notices that never expire.

**Source reel:** @arshan.adili — Three more glass effects
(21 Dec 2026) https://www.instagram.com/reel/DhOY4YFSXXt/

## 470 · One number biggest

**Category:** @arshan.adili — Dashboards

**What it does (plain English):** A dashboard unslops when the single number that matters is the largest thing on screen.

**Best used on:** Dashboards, admin panels, reports

**Copy-paste prompt (replace [BRACKETS]):** Redesign [dashboard] so the one number that matters ([metric]) is by far the largest element, with its label and period beside it. Everything else is visibly subordinate. Use real data only; never invent the number. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Four equal hero numbers; biggest number being a vanity metric.

**Source reel:** @arshan.adili — Unslopping a dashboard in five fixes
(21 Dec 2026) https://www.instagram.com/reel/DhNj0jnyR0Z/

## 471 · Shrink the secondary stats

**Category:** @arshan.adili — Dashboards

**What it does (plain English):** Supporting stats should whisper: smaller, grouped, and out of the hero number's way.

**Best used on:** Dashboards, overview pages

**Copy-paste prompt (replace [BRACKETS]):** Shrink secondary stats in [dashboard] into one quiet row or group under the hero number: smaller type, muted labels, tabular figures, no individual cards competing for attention. Keep units and periods explicit. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Secondary stats in five coloured cards; numbers without periods.

**Source reel:** @arshan.adili — Unslopping a dashboard in five fixes
(21 Dec 2026) https://www.instagram.com/reel/DhNj0jnyR0Z/

## 472 · Group activity by day

**Category:** @arshan.adili — Dashboards

**What it does (plain English):** Recent activity reads instantly when grouped under Today / Yesterday headings.

**Best used on:** Dashboards, activity feeds, inboxes

**Copy-paste prompt (replace [BRACKETS]):** Group the activity list in [dashboard] by day with sticky day headings (Today, Yesterday, date), each row showing who, what and amount/status right-aligned in tabular figures. Empty days do not appear. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** One endless undated list; amounts misaligned and unscannable.

**Source reel:** @arshan.adili — Unslopping a dashboard in five fixes
(21 Dec 2026) https://www.instagram.com/reel/DhNj0jnyR0Z/

## 473 · Drop the welcome banner

**Category:** @arshan.adili — Dashboards

**What it does (plain English):** 'Welcome back' banners waste the best screen space; real content or imagery earns it instead.

**Best used on:** Dashboards, home screens, portals

**Copy-paste prompt (replace [BRACKETS]):** Remove the welcome banner from [dashboard] and give the space to the hero metric, urgent actions or one relevant image. Greeting, if kept, becomes one small line in the header. Nothing decorative pushes real work below the fold. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Replacing one banner with a bigger decorative banner.

**Source reel:** @arshan.adili — Unslopping a dashboard in five fixes
(21 Dec 2026) https://www.instagram.com/reel/DhNj0jnyR0Z/

## 474 · Label the chart clearly

**Category:** @arshan.adili — Dashboards

**What it does (plain English):** A chart with labelled axes, units and period needs no legend-hunting.

**Best used on:** Dashboards, reports, analytics

**Copy-paste prompt (replace [BRACKETS]):** Label the chart in [dashboard] directly: title stating the metric, axis units, time period, and values on hover/tap with keyboard-accessible data table alternative. Direct-label series instead of a distant legend where possible. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Unlabelled axes; colour-only series identification.

**Source reel:** @arshan.adili — Unslopping a dashboard in five fixes
(21 Dec 2026) https://www.instagram.com/reel/DhNj0jnyR0Z/

## 475 · Prefetch on hover

**Category:** @theecommguy — Loading states

**What it does (plain English):** Start loading the next page when the cursor hovers a link, so the click feels instant.

**Best used on:** Product grids, nav links, cards

**Copy-paste prompt (replace [BRACKETS]):** Prefetch [linked page/data] on hover/focus intent (short delay, cancel if the pointer leaves), only for likely next pages and never on save-data or slow connections. The click then opens with content already there; show no spinner for prefetched pages. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Prefetching everything wastes data and server load.

**Source reel:** @theecommguy — Loading states
(22 Dec 2026) https://www.instagram.com/reel/DhROXkSNxSZ/

## 476 · Optimistic UI update

**Category:** @theecommguy — Loading states

**What it does (plain English):** Show the result immediately (cart count, like, saved) and let the server confirm behind the scenes.

**Best used on:** Add to cart, likes, toggles, saves

**Copy-paste prompt (replace [BRACKETS]):** Make [action] optimistic in [component]: update the UI instantly, send the request in the background, and quietly roll back with a clear message if it fails. Prevent double-submits and keep the final server state as truth. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** No rollback plan leaves the UI lying after a failure.

**Source reel:** @theecommguy — Loading states
(22 Dec 2026) https://www.instagram.com/reel/DhROXkSNxSZ/

## 477 · Blur-up images

**Category:** @theecommguy — Loading states

**What it does (plain English):** Photos start as a soft blurred placeholder and sharpen in, never a blank box.

**Best used on:** Product photos, hero images, galleries

**Copy-paste prompt (replace [BRACKETS]):** Load [images] blur-up: tiny blurred placeholder in the exact final aspect ratio, then cross-fade to the sharp image when decoded. Reserve dimensions so nothing shifts, lazy-load below the fold, and keep alt text present from the start. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A placeholder with the wrong aspect ratio still causes jump.

**Source reel:** @theecommguy — Loading states
(22 Dec 2026) https://www.instagram.com/reel/DhROXkSNxSZ/

## 478 · Reserved space

**Category:** @theecommguy — Loading states

**What it does (plain English):** Every element has its spot saved before it loads, so the page never jumps.

**Best used on:** Cards, banners, embeds, prices

**Copy-paste prompt (replace [BRACKETS]):** Reserve space for [late-loading element] with fixed aspect-ratio/min-height matching the final content, including buttons and price rows. Test with slow 4G throttling: nothing below may move when it arrives. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Reserving too much leaves a permanent hole if it fails.

**Source reel:** @theecommguy — Loading states
(22 Dec 2026) https://www.instagram.com/reel/DhROXkSNxSZ/

## 479 · No white flash between pages

**Category:** @theecommguy — Loading states

**What it does (plain English):** Pages cross-fade instead of flashing a blank white screen in between.

**Best used on:** Multi-page sites, page transitions

**Copy-paste prompt (replace [BRACKETS]):** Remove the white flash between [pages]: keep the current page visible until the next is ready, then a short 200-300ms cross-fade (View Transitions where supported, instant fallback). Background colour must match the theme so dark pages never flash white. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Holding the old page too long feels like a frozen click.

**Source reel:** @theecommguy — Loading states
(22 Dec 2026) https://www.instagram.com/reel/DhROXkSNxSZ/

## 480 · Streaming results

**Category:** @theecommguy — Loading states

**What it does (plain English):** Search results appear one by one as they are found, not after the slowest one.

**Best used on:** Search, filters, AI answers

**Copy-paste prompt (replace [BRACKETS]):** Stream [results] into [list] as each arrives, with a live count ('3 found so far') and stable ordering once shown. Announce completion politely for screen readers and keep already-shown items clickable while more load. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Items reshuffling as new ones arrive makes clicking impossible.

**Source reel:** @theecommguy — Loading states
(22 Dec 2026) https://www.instagram.com/reel/DhROXkSNxSZ/

## 481 · Honest progress

**Category:** @theecommguy — Loading states

**What it does (plain English):** A real percentage with named stages, so people know how much is left.

**Best used on:** Uploads, exports, imports, checkout steps

**Copy-paste prompt (replace [BRACKETS]):** Show honest progress for [long task]: real percentage from actual bytes/steps, named stages (Uploading, Processing, Done), and an estimate only if it is reliable. Never fake a bar that stalls at 90%. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A fake percentage that jumps backwards destroys trust.

**Source reel:** @theecommguy — Loading states
(22 Dec 2026) https://www.instagram.com/reel/DhROXkSNxSZ/

## 482 · Preload the next batch

**Category:** @theecommguy — Loading states

**What it does (plain English):** Fetch the next set of products before the user reaches the bottom; scroll never stops.

**Best used on:** Infinite scroll, product grids, feeds

**Copy-paste prompt (replace [BRACKETS]):** Preload the next batch for [grid/feed] when the user is about one screen from the end, append without moving scroll position, and keep a reachable footer/end state. Pause preloading on save-data and cap total loaded items on low-memory phones. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Endless preload with no footer traps users from contact links.

**Source reel:** @theecommguy — Loading states
(22 Dec 2026) https://www.instagram.com/reel/DhROXkSNxSZ/

## 483 · Auto-retry countdown

**Category:** @theecommguy — Loading states

**What it does (plain English):** When the connection drops, the site reconnects itself with a visible countdown.

**Best used on:** Live data, dashboards, checkout

**Copy-paste prompt (replace [BRACKETS]):** Handle connection loss in [component]: show a calm 'Reconnecting in 3…' countdown, retry automatically with backoff, preserve anything the user typed, and confirm 'Back online' briefly. Never lose a form to a dropped connection. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Retry storms hammering the server every second.

**Source reel:** @theecommguy — Loading states
(22 Dec 2026) https://www.instagram.com/reel/DhROXkSNxSZ/

## 484 · Leave and get notified

**Category:** @theecommguy — Loading states

**What it does (plain English):** Start a long export, keep working, get pinged when it is ready.

**Best used on:** Exports, reports, video processing

**Copy-paste prompt (replace [BRACKETS]):** Make [long task] run in the background: user can leave the page, progress lives in a small persistent indicator, and completion sends an in-app (and optional email) notification with a download link that expires safely. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A download link with no expiry or auth leaks private data.

**Source reel:** @theecommguy — Loading states
(22 Dec 2026) https://www.instagram.com/reel/DhROXkSNxSZ/

## 485 · Claim official directory listings

**Category:** @theecommguy — SEO / Trust

**What it does (plain English):** A listing in an official database is a high-trust signal search and AI answers can pull from.

**Best used on:** Business SEO, trust signals

**Copy-paste prompt (replace [BRACKETS]):** Audit [business] for official/trusted directory listings it qualifies for (for US entities, SAM.gov entity registration was the example; check eligibility first and never register a business that does not qualify). List only accurate details and keep name, address and phone identical everywhere. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Registering where you are not eligible, or expecting a ranking guarantee.

**Source reel:** @theecommguy — Free .gov backlink via SAM.gov
(15 Nov 2026) https://www.instagram.com/reel/DfxURC0iaqo/

## 486 · One consistent business identity

**Category:** @theecommguy — SEO / Trust

**What it does (plain English):** The same name, address and phone on every listing stops search engines doubting which is real.

**Best used on:** Local SEO, listings, footer

**Copy-paste prompt (replace [BRACKETS]):** Make [business] identity consistent: one exact legal/trading name, address format and phone number across site footer, contact page, maps and directories. Fix duplicates and old addresses, then re-check quarterly. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Slight variations everywhere look like different businesses.

**Source reel:** @theecommguy — Free .gov backlink via SAM.gov
(15 Nov 2026) https://www.instagram.com/reel/DfxURC0iaqo/

## 487 · Verify before you claim

**Category:** @theecommguy — SEO / Trust

**What it does (plain English):** Eligibility and identity checks come before any official registration.

**Best used on:** Registrations, verifications

**Copy-paste prompt (replace [BRACKETS]):** Before claiming [official listing/verification] for [business], verify eligibility, who is authorised to register, and what public data will show. Prepare documents first, use only the official site, and record renewal dates so the listing never lapses silently. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Paying a lookalike site for a free registration.

**Source reel:** @theecommguy — Free .gov backlink via SAM.gov
(15 Nov 2026) https://www.instagram.com/reel/DfxURC0iaqo/

## 488 · Connect real search data

**Category:** @theecommguy — SEO / Analytics

**What it does (plain English):** Diagnose traffic with actual clicks and rankings, not guesses.

**Best used on:** SEO audits, AI assistants

**Copy-paste prompt (replace [BRACKETS]):** Connect [AI assistant/report] to real Search Console data for [site] through an authorised connector, read-only. Start every diagnosis from actual clicks, impressions and positions by page and query; state the date range and never invent figures the data does not show. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Giving an unknown connector write access to your accounts.

**Source reel:** @theecommguy — Diagnose a traffic drop with Search Console data
(13 Nov 2026) https://www.instagram.com/reel/Dfsjq_div1a/

## 489 · Almost on page one

**Category:** @theecommguy — SEO / Analytics

**What it does (plain English):** Pages ranking #11-13 are the cheapest wins: small fixes push them onto page one.

**Best used on:** SEO quick wins

**Copy-paste prompt (replace [BRACKETS]):** Find [site] pages ranking positions 8-20 for queries with real impressions, then improve exactly those: sharper title, answer the query in the first screen, internal links from strong pages. Re-measure after 2-4 weeks before changing again. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Chasing new keywords while page-two pages sit unfixed.

**Source reel:** @theecommguy — Diagnose a traffic drop with Search Console data
(13 Nov 2026) https://www.instagram.com/reel/Dfsjq_div1a/

## 490 · Losing-traffic pages

**Category:** @theecommguy — SEO / Analytics

**What it does (plain English):** Pages whose clicks are sliding need refresh before they fall further.

**Best used on:** Content refresh

**Copy-paste prompt (replace [BRACKETS]):** List [site] pages with the biggest click drops versus the previous period, check intent still matches the query, refresh facts/examples/date, and merge or redirect pages that no longer earn their place. Keep URLs stable where possible. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Rewriting everything at once so nothing can be measured.

**Source reel:** @theecommguy — Diagnose a traffic drop with Search Console data
(13 Nov 2026) https://www.instagram.com/reel/Dfsjq_div1a/

## 491 · Two pages, one keyword

**Category:** @theecommguy — SEO / Analytics

**What it does (plain English):** Two of your own pages competing for one query split the ranking between them.

**Best used on:** Keyword cannibalisation

**Copy-paste prompt (replace [BRACKETS]):** Find query cannibalisation on [site]: queries where two pages both rank. Pick the stronger page as the target, merge the useful content into it, redirect or retarget the other, and point internal links at the winner. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Deleting the weaker page without a redirect loses its links.

**Source reel:** @theecommguy — Diagnose a traffic drop with Search Console data
(13 Nov 2026) https://www.instagram.com/reel/Dfsjq_div1a/

## 492 · A short fix list

**Category:** @theecommguy — SEO / Analytics

**What it does (plain English):** Turn data into a checked list: rewrite titles, merge twins, refresh old posts.

**Best used on:** SEO action plans

**Copy-paste prompt (replace [BRACKETS]):** Turn the [site] search-data findings into a short fix list ordered by expected gain: each item names the page, the change, and how success will be measured. Five checked-off fixes beat a 50-item report nobody does. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A long report with no order, owner or measurement.

**Source reel:** @theecommguy — Diagnose a traffic drop with Search Console data
(13 Nov 2026) https://www.instagram.com/reel/Dfsjq_div1a/

## 493 · Crop to fill the frame

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Crop in until the subject fills most of the poster; empty margin is wasted impact.

**Best used on:** Posters, hero images, covers

**Copy-paste prompt (replace [BRACKETS]):** Crop [subject photo] so it fills most of [poster/hero], keeping the focal point off-centre with room for the title. Check the crop at phone size: subject recognisable in one glance, nothing important clipped. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Cropping so tight the subject becomes unrecognisable.

**Source reel:** @charles.unemployed — Fluted glass poster
(22 Dec 2026) https://www.instagram.com/reel/DhQo62AxUX4/

## 494 · Grade the background deeper

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Push the background colour deeper so the subject and title separate cleanly.

**Best used on:** Posters, product shots

**Copy-paste prompt (replace [BRACKETS]):** Colour-grade [image] by deepening the background (e.g. toward deep teal) while keeping the subject natural. Keep skin/product colours believable and check title contrast on the graded result, not the original. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Grading everything, including the subject, into mud.

**Source reel:** @charles.unemployed — Fluted glass poster
(22 Dec 2026) https://www.instagram.com/reel/DhQo62AxUX4/

## 495 · Thin serif giant title

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** One huge thin-serif word at the bottom anchors the whole poster.

**Best used on:** Posters, editorial heroes

**Copy-paste prompt (replace [BRACKETS]):** Set [title] as one giant thin-serif word anchored to the bottom of [poster], tight letter-spacing, sized to bleed near both edges. Keep it above any photo effect layer so it stays perfectly sharp. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A bold heavy font fighting a delicate photo.

**Source reel:** @charles.unemployed — Fluted glass poster
(22 Dec 2026) https://www.instagram.com/reel/DhQo62AxUX4/

## 496 · Tiny corner text + number

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Small descriptive text and a number in the corners make it feel like a series.

**Best used on:** Posters, series, portfolios

**Copy-paste prompt (replace [BRACKETS]):** Add tiny corner details to [poster]: a one-line factual caption, the subject's proper/Latin name where relevant, and an edition number (01). Align them to the same margins as the title; keep them readable but quiet. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Invented facts in the small print.

**Source reel:** @charles.unemployed — Fluted glass poster
(22 Dec 2026) https://www.instagram.com/reel/DhQo62AxUX4/

## 497 · Fluted glass over photo, not text

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Ribbed glass breaks the photo into strips like tiny lenses; text on top stays sharp.

**Best used on:** Posters, hero sections, cards

**Copy-paste prompt (replace [BRACKETS]):** Apply a fluted/reeded glass effect over [photo] in [poster/hero]: vertical ribs that slice the image into offset strips while the subject stays recognisable, with the title and text layered above the glass, untouched. Provide a plain-photo fallback and never put body text under the ribs. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Putting readable text under the glass effect.

**Source reel:** @charles.unemployed — Fluted glass poster
(22 Dec 2026) https://www.instagram.com/reel/DhQo62AxUX4/

## 498 · Darken everything but the sky

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Select the sky, darken the rest into silhouette, and the scene turns cinematic.

**Best used on:** Posters, travel heroes

**Copy-paste prompt (replace [BRACKETS]):** For [photo/poster], mask the sky and darken everything else toward silhouette, keeping one readable subject shape. Feather the mask edge so no halo shows, and keep the darkest area where the title will sit. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A hard mask edge glowing around the subject.

**Source reel:** @charles.unemployed — Magic hour gradient-map poster
(20 Dec 2026) https://www.instagram.com/reel/DhLlTFZRBPK/

## 499 · Low sun + haze

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A sun sitting on the horizon with haze sells golden hour instantly.

**Best used on:** Posters, hero images

**Copy-paste prompt (replace [BRACKETS]):** Add a low sun on the horizon of [image] with soft haze/bloom around it, matched to the scene's light direction. Keep it subtle enough that foreground silhouettes stay readable. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A sun pasted where shadows say otherwise.

**Source reel:** @charles.unemployed — Magic hour gradient-map poster
(20 Dec 2026) https://www.instagram.com/reel/DhLlTFZRBPK/

## 500 · Motion blur on the foreground

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Blur only the foreground (grass, crowd, street) for depth and movement.

**Best used on:** Posters, editorial images

**Copy-paste prompt (replace [BRACKETS]):** Apply directional motion blur to the foreground layer of [image] only, keeping the subject and sky sharp. Blur direction must match the implied movement; check edges for smearing into the subject. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Blurring the whole image and calling it depth.

**Source reel:** @charles.unemployed — Magic hour gradient-map poster
(20 Dec 2026) https://www.instagram.com/reel/DhLlTFZRBPK/

## 501 · Title repeated vertically

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** The huge title again, small and vertical along the subject, adds editorial tension.

**Best used on:** Posters, covers, heroes

**Copy-paste prompt (replace [BRACKETS]):** Repeat [title] vertically in small type along [subject/edge] of [poster], in a second language only if it is accurate and appropriate. Keep it clear of faces and align it to the subject's line. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Decorative foreign text that is wrong or meaningless.

**Source reel:** @charles.unemployed — Magic hour gradient-map poster
(20 Dec 2026) https://www.instagram.com/reel/DhLlTFZRBPK/

## 502 · Black-to-gold gradient map

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Map shadows to black and highlights to gold for instant sunset light.

**Best used on:** Posters, photo grading

**Copy-paste prompt (replace [BRACKETS]):** Finish [image] with a gradient map from black through deep red to gold, so shadows stay black and highlights glow warm. Protect skin tones and check the result is not clipping to flat orange. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Mapping so hard every photo becomes the same sunset.

**Source reel:** @charles.unemployed — Magic hour gradient-map poster
(20 Dec 2026) https://www.instagram.com/reel/DhLlTFZRBPK/

## 503 · Strip colour from an etching

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Remove colour from a vintage etching and the line work becomes the design.

**Best used on:** Posters, botanical/editorial design

**Copy-paste prompt (replace [BRACKETS]):** Start [poster] from a public-domain etching (verify licence and credit the artist): strip colour from leaves first, then flowers, until only line work remains. Keep the original file untouched as the control. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Using a copyrighted illustration because it looks old.

**Source reel:** @charles.unemployed — Botanical etching foil poster
(19 Dec 2026) https://www.instagram.com/reel/DhI2o8OR0NJ/

## 504 · Deepen the cross-hatching

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Stronger hatching turns a faded etching into bold black-and-white art.

**Best used on:** Posters, print design

**Copy-paste prompt (replace [BRACKETS]):** Deepen the cross-hatching in [etching/poster] with contrast/curves until lines read at poster distance, without filling in fine detail. Proof at final size: lines must not merge into blobs. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Crushing detail into solid black patches.

**Source reel:** @charles.unemployed — Botanical etching foil poster
(19 Dec 2026) https://www.instagram.com/reel/DhI2o8OR0NJ/

## 505 · Serif type with attribution

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Elegant serif title plus artist/date attribution makes it feel museum-grade.

**Best used on:** Posters, editorial

**Copy-paste prompt (replace [BRACKETS]):** Set [poster] type in a refined serif: title, artist name and date as attribution, and two or three lines of real descriptive text. Align to a strict margin grid and credit the source image honestly. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fake attribution or invented dates.

**Source reel:** @charles.unemployed — Botanical etching foil poster
(19 Dec 2026) https://www.instagram.com/reel/DhI2o8OR0NJ/

## 506 · Holographic foil on black

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Print the line art in holographic foil over black and it shifts as light moves.

**Best used on:** Posters, premium cards, heroes

**Copy-paste prompt (replace [BRACKETS]):** Render [line art] as holographic foil over a black background in [poster/hero]: iridescent gradient clipped to the lines, brightest where light would catch. On screen, animate the sheen only on hover/tilt and keep a static version for reduced motion. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Foil over busy colour, where it turns to noise.

**Source reel:** @charles.unemployed — Botanical etching foil poster
(19 Dec 2026) https://www.instagram.com/reel/DhI2o8OR0NJ/

## 507 · Shimmer that follows light

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A moving shimmer across foil/line art rewards tilting the phone.

**Best used on:** Posters, product cards

**Copy-paste prompt (replace [BRACKETS]):** Add a light-following shimmer to [foil/metallic element]: highlight position tracks pointer or device tilt, clipped to the artwork, easing back when idle. Cap the effect so text stays readable and disable it with reduced motion. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Constant shimmer animation distracting from content.

**Source reel:** @charles.unemployed — Botanical etching foil poster
(19 Dec 2026) https://www.instagram.com/reel/DhI2o8OR0NJ/

## 508 · Foreground blur

**Category:** @charles.unemployed — Visual Design

**What it does (plain English):** Something close to the lens loses focus and frames the sharp subject.

**Best used on:** Hero photos, product shots

**Copy-paste prompt (replace [BRACKETS]):** Use foreground blur in [photo/hero]: an out-of-focus element close to camera frames the sharp subject and adds depth. Keep the blurred shape away from faces/text and ensure the subject is the first thing read. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Blurred foreground covering the product.

**Source reel:** @charles.unemployed — Eight blur effects by name
(18 Dec 2026) https://www.instagram.com/reel/DhGbWxJxRZu/

## 509 · Background blur

**Category:** @charles.unemployed — Visual Design

**What it does (plain English):** Subject sharp, everything behind soft: instant focus on what matters.

**Best used on:** Portraits, product cards

**Copy-paste prompt (replace [BRACKETS]):** Apply background blur to [image]: subject tack-sharp, background softened enough to remove distractions but keep place recognisable. Mask carefully around hair/edges and keep a sharp original for detail views. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Halo edges from a sloppy mask.

**Source reel:** @charles.unemployed — Eight blur effects by name
(18 Dec 2026) https://www.instagram.com/reel/DhGbWxJxRZu/

## 510 · Full-frame defocus

**Category:** @charles.unemployed — Visual Design

**What it does (plain English):** Nothing in focus, only shapes and colour: a pure mood background.

**Best used on:** Section backgrounds, transitions

**Copy-paste prompt (replace [BRACKETS]):** Use full-frame defocus for [background]: the whole image soft, only shapes and colour readable, with text contrast checked on top. Never use it where the image carries information users need. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Defocused background behind small body text.

**Source reel:** @charles.unemployed — Eight blur effects by name
(18 Dec 2026) https://www.instagram.com/reel/DhGbWxJxRZu/

## 511 · Bokeh discs

**Category:** @charles.unemployed — Visual Design

**What it does (plain English):** Out-of-focus lights become soft discs; name it when you ask for it.

**Best used on:** Night heroes, festive sections

**Copy-paste prompt (replace [BRACKETS]):** Add bokeh to [night/festive image]: out-of-focus point lights rendered as soft discs of varied size, brighter away from the subject. Keep discs out of text areas and avoid fake bokeh over daylight scenes. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Uniform polka dots that look pasted on.

**Source reel:** @charles.unemployed — Eight blur effects by name
(18 Dec 2026) https://www.instagram.com/reel/DhGbWxJxRZu/

## 512 · Tilt-shift miniature

**Category:** @charles.unemployed — Visual Design

**What it does (plain English):** One thin strip in focus makes a real scene look like a miniature set.

**Best used on:** City/place imagery, playful heroes

**Copy-paste prompt (replace [BRACKETS]):** Apply tilt-shift to [scene photo]: a thin horizontal focus strip through the subject, blur increasing above and below, slight saturation lift. Best on high-angle scenes; keep any text outside the blurred zones. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Tilt-shift on a portrait, where it just looks broken.

**Source reel:** @charles.unemployed — Eight blur effects by name
(18 Dec 2026) https://www.instagram.com/reel/DhGbWxJxRZu/

## 513 · Directional motion blur

**Category:** @charles.unemployed — Visual Design

**What it does (plain English):** Details stretch in one direction when the camera moves during the shot.

**Best used on:** Action heroes, transitions

**Copy-paste prompt (replace [BRACKETS]):** Add directional motion blur to [image/transition]: streaks along one consistent direction implying speed, subject core still readable. Match direction to layout movement and provide a sharp static fallback. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Blur direction fighting the scroll/reading direction.

**Source reel:** @charles.unemployed — Eight blur effects by name
(18 Dec 2026) https://www.instagram.com/reel/DhGbWxJxRZu/

## 514 · Rotational motion blur

**Category:** @charles.unemployed — Visual Design

**What it does (plain English):** A twisting camera makes curved streaks around a centre point.

**Best used on:** Posters, music/event visuals

**Copy-paste prompt (replace [BRACKETS]):** Use rotational motion blur in [visual]: curved streaks sweeping around a clear centre, centre subject comparatively stable. Keep it to posters/heroes, never behind body text, and respect reduced motion if animated. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Centring the swirl on a face.

**Source reel:** @charles.unemployed — Eight blur effects by name
(18 Dec 2026) https://www.instagram.com/reel/DhGbWxJxRZu/

## 515 · Zoom blur

**Category:** @charles.unemployed — Visual Design

**What it does (plain English):** Zooming during the shot streaks everything out from one point.

**Best used on:** Heroes, video posters, transitions

**Copy-paste prompt (replace [BRACKETS]):** Apply zoom blur to [image]: streaks radiating from one focal point, centre sharp, edges stretched. Use for energy/dizziness in a hero or transition frame, with the plain image as the reduced-motion/static version. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Zoom blur on product detail users must inspect.

**Source reel:** @charles.unemployed — Eight blur effects by name
(18 Dec 2026) https://www.instagram.com/reel/DhGbWxJxRZu/

## 516 · Huge heavy-serif headline

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** One enormous headline turns a screenshot into a poster.

**Best used on:** Ad creatives, social posts, heroes

**Copy-paste prompt (replace [BRACKETS]):** Turn [screenshot/photo] into a poster/ad: one huge heavy-serif headline (2-3 words) at the top, readable at thumbnail size. The headline must say the benefit or the moment, not the app name. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Headline so long it shrinks to unreadable.

**Source reel:** @arshan.adili — Screenshot to poster in five steps
(22 Dec 2026) https://www.instagram.com/reel/DhRsvMQuEE4/

## 517 · Phone cutout over the headline

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Cut out the phone/product and overlap the headline for depth.

**Best used on:** App ads, product posts

**Copy-paste prompt (replace [BRACKETS]):** Cut out [phone/product] cleanly and overlap it over the headline in [creative], breaking the text plane for depth. Keep the screen content real and legible, shadow soft and consistent. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fake screen content that misrepresents the app.

**Source reel:** @arshan.adili — Screenshot to poster in five steps
(22 Dec 2026) https://www.instagram.com/reel/DhRsvMQuEE4/

## 518 · One bold colour block

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** A single bold background colour makes the creative stop the scroll.

**Best used on:** Ad creatives, posters

**Copy-paste prompt (replace [BRACKETS]):** Put [creative] on one bold flat colour block chosen for contrast with the product, no gradients or patterns competing. Check the headline and product both pass contrast on that colour at phone size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Three colours fighting for attention.

**Source reel:** @arshan.adili — Screenshot to poster in five steps
(22 Dec 2026) https://www.instagram.com/reel/DhRsvMQuEE4/

## 519 · Tiny text in the corners

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Issue number, edition and one-line descriptor in the corners = printed feel.

**Best used on:** Posters, ad creatives

**Copy-paste prompt (replace [BRACKETS]):** Add tiny corner text to [poster/ad]: product name, one-line descriptor, edition/issue number and price or 'Free' only if true. Align to margins, keep it factual, and let it stay quiet next to the headline. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Tiny text making claims the product cannot back.

**Source reel:** @arshan.adili — Screenshot to poster in five steps
(22 Dec 2026) https://www.instagram.com/reel/DhRsvMQuEE4/

## 520 · Halftone print finish

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** A halftone texture makes a digital creative look printed.

**Best used on:** Posters, ad creatives

**Copy-paste prompt (replace [BRACKETS]):** Finish [creative] with a halftone print texture over photo/colour areas, dots fine enough not to dirty text. Compare at feed size: it should read as print texture, not dirt, and keep a clean version for small placements. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Halftone over small text until it is unreadable.

**Source reel:** @arshan.adili — Screenshot to poster in five steps
(22 Dec 2026) https://www.instagram.com/reel/DhRsvMQuEE4/

## 521 · Start from your own problem

**Category:** @arshan.adili — Launch / Conversion

**What it does (plain English):** Build for a problem you personally have; you are user zero.

**Best used on:** App/product launches

**Copy-paste prompt (replace [BRACKETS]):** Define [product] from one problem you personally have, written in one sentence with how often it happens. If you would not use it weekly yourself, pick a different problem before building anything. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Building for an imagined user with no real pain.

**Source reel:** @arshan.adili — Launch your first app in seven steps
(21 Dec 2026) https://www.instagram.com/reel/DhPFFq4yf5J/

## 522 · Find five more people

**Category:** @arshan.adili — Launch / Conversion

**What it does (plain English):** Five real people with the same problem beats a survey of strangers.

**Best used on:** Validation

**Copy-paste prompt (replace [BRACKETS]):** Find five real people who share [problem], talk to each, and note their exact words and current workaround. Build only what those five confirm; keep them as your first testers. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Friends being polite instead of honest.

**Source reel:** @arshan.adili — Launch your first app in seven steps
(21 Dec 2026) https://www.instagram.com/reel/DhPFFq4yf5J/

## 523 · Smallest version, one screen

**Category:** @arshan.adili — Launch / Conversion

**What it does (plain English):** The first version does one job on one screen.

**Best used on:** MVPs, prototypes

**Copy-paste prompt (replace [BRACKETS]):** Cut [product] to the smallest version that solves the core problem on one screen: one input, one useful output. Everything else goes on a later list, not in v1. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A 'small' v1 with accounts, settings and themes.

**Source reel:** @arshan.adili — Launch your first app in seven steps
(21 Dec 2026) https://www.instagram.com/reel/DhPFFq4yf5J/

## 524 · TestFlight before launch

**Category:** @arshan.adili — Launch / Conversion

**What it does (plain English):** Put the rough version in testers' hands before the store does.

**Best used on:** App launches

**Copy-paste prompt (replace [BRACKETS]):** Ship [app] to your five testers via TestFlight/closed testing first, watch them use it without instructions, and fix every place they hesitate before public release. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Explaining the app while they test, hiding the confusion.

**Source reel:** @arshan.adili — Launch your first app in seven steps
(21 Dec 2026) https://www.instagram.com/reel/DhPFFq4yf5J/

## 525 · Feedback, fix, then store

**Category:** @arshan.adili — Launch / Conversion

**What it does (plain English):** Real feedback fixes first; store submission after.

**Best used on:** App launches

**Copy-paste prompt (replace [BRACKETS]):** Take tester feedback on [app], fix the top confusions, then submit to the store with screenshots showing the one core job. Keep a changelog testers can see so they feel heard. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Submitting first and learning from 1-star reviews.

**Source reel:** @arshan.adili — Launch your first app in seven steps
(21 Dec 2026) https://www.instagram.com/reel/DhPFFq4yf5J/

## 526 · A video a day

**Category:** @arshan.adili — Launch / Conversion

**What it does (plain English):** Post one short video about it every day; consistency compounds.

**Best used on:** App marketing, social

**Copy-paste prompt (replace [BRACKETS]):** Post one short video a day about [product]: the problem, a fix, a tester quote, a mistake. Same hook structure, honest progress, reply to every comment. Judge after 30 posts, not 3. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Quitting after a week of low views.

**Source reel:** @arshan.adili — Launch your first app in seven steps
(21 Dec 2026) https://www.instagram.com/reel/DhPFFq4yf5J/

## 527 · Winners become ads

**Category:** @arshan.adili — Launch / Conversion

**What it does (plain English):** After months, the best organic videos become the ads.

**Best used on:** Paid ads, growth

**Copy-paste prompt (replace [BRACKETS]):** After a few months of daily videos for [product], take the top organic performers and run those exact videos as ads to a wider audience. Keep the losers organic-only; never boost an unproven creative. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Paying to promote a video nobody watched free.

**Source reel:** @arshan.adili — Launch your first app in seven steps
(21 Dec 2026) https://www.instagram.com/reel/DhPFFq4yf5J/

## 528 · Poll carousel

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Ask one question with two easy answers; comments become research.

**Best used on:** Social carousels

**Copy-paste prompt (replace [BRACKETS]):** Make a poll carousel for [app/brand]: cover asks one specific question, two answer options people can reply with in one word, last slide shares what you will do with answers. Reply to every answer. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A poll with no follow-up post reporting results.

**Source reel:** @arshan.adili — Nine more carousels that sell an app
(20 Dec 2026) https://www.instagram.com/reel/DhLrcltS5n3/

## 529 · Meme carousel

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** A relatable meme in your niche earns shares your features never will.

**Best used on:** Social carousels

**Copy-paste prompt (replace [BRACKETS]):** Make a meme carousel for [niche]: one painfully relatable situation your users recognise, your product only as the quiet punchline. Keep it kind, original, and on-brand enough to share. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Copying a meme format that mocks your own customers.

**Source reel:** @arshan.adili — Nine more carousels that sell an app
(20 Dec 2026) https://www.instagram.com/reel/DhLrcltS5n3/

## 530 · User's own words

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Real user quotes with names beat any copy you write.

**Best used on:** Social carousels, testimonials

**Copy-paste prompt (replace [BRACKETS]):** Build a carousel from real users' own words about [product]: one quote per slide, name and a concrete detail (loads, days, savings), permission confirmed. Never edit a quote into a claim they did not make. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Invented or polished-into-fake testimonials.

**Source reel:** @arshan.adili — Nine more carousels that sell an app
(20 Dec 2026) https://www.instagram.com/reel/DhLrcltS5n3/

## 531 · Behind the scenes

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Show what you are building next; process builds trust.

**Best used on:** Social carousels

**Copy-paste prompt (replace [BRACKETS]):** Post a behind-the-scenes carousel for [product]: what is being built, a messy middle step, what it will fix. End with one question inviting opinions before it ships. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Only posting polished launches, never process.

**Source reel:** @arshan.adili — Nine more carousels that sell an app
(20 Dec 2026) https://www.instagram.com/reel/DhLrcltS5n3/

## 532 · FAQ carousel

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Answer the one objection everyone asks, slide by slide.

**Best used on:** Social carousels

**Copy-paste prompt (replace [BRACKETS]):** Make an FAQ carousel for [product]: cover names the biggest objection as a question, each slide answers one part plainly, final slide states the guarantee/policy exactly as it is. Pin it where new visitors land. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Answering easy questions and dodging the real objection.

**Source reel:** @arshan.adili — Nine more carousels that sell an app
(20 Dec 2026) https://www.instagram.com/reel/DhLrcltS5n3/

## 533 · Roadmap carousel

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** NOW / NEXT / LATER makes progress visible and promises checkable.

**Best used on:** Social carousels, product updates

**Copy-paste prompt (replace [BRACKETS]):** Publish a roadmap carousel for [product]: NOW (shipping), NEXT (building), LATER (planned, with rough timing only if you can keep it). Update it when things slip instead of quietly deleting promises. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Dates you cannot keep, presented as commitments.

**Source reel:** @arshan.adili — Nine more carousels that sell an app
(20 Dec 2026) https://www.instagram.com/reel/DhLrcltS5n3/

## 534 · Timeline carousel

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Your story in dated steps makes a small brand feel real.

**Best used on:** Social carousels, about pages

**Copy-paste prompt (replace [BRACKETS]):** Tell [brand/product] story as a timeline carousel: dated steps from the first crude version to today, one honest detail per slide. Keep dates true and end at what is next. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A timeline with gaps where the hard parts were.

**Source reel:** @arshan.adili — Nine more carousels that sell an app
(20 Dec 2026) https://www.instagram.com/reel/DhLrcltS5n3/

## 535 · Glossary carousel

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Teach the words of your craft; education earns saves.

**Best used on:** Social carousels

**Copy-paste prompt (replace [BRACKETS]):** Make a glossary carousel for [niche]: one term per slide, plain-English meaning, one practical example. Choose terms customers actually get wrong and keep each slide save-worthy on its own. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Jargon defined with more jargon.

**Source reel:** @arshan.adili — Nine more carousels that sell an app
(20 Dec 2026) https://www.instagram.com/reel/DhLrcltS5n3/

## 536 · Hot-take carousel

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** One strong opinion, argued honestly, starts the comments.

**Best used on:** Social carousels

**Copy-paste prompt (replace [BRACKETS]):** Post a hot-take carousel for [niche]: state one strong opinion on the cover, argue it with evidence over 3-4 slides, invite disagreement in the last slide. Only defend positions you genuinely hold. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Rage-bait you do not believe, for comments.

**Source reel:** @arshan.adili — Nine more carousels that sell an app
(20 Dec 2026) https://www.instagram.com/reel/DhLrcltS5n3/

## 537 · Exaggerate the scale

**Category:** @theecommguy — Poster design

**What it does (plain English):** If nothing stands out, make the one important thing much bigger, not everything a bit bigger.

**Best used on:** Posters, hero sections, social graphics

**Copy-paste prompt (replace [BRACKETS]):** Redesign [poster/hero] so one element dominates: scale the headline or product image up until it clearly owns the layout, shrink supporting text, and remove anything competing at the same size. Check it still reads at thumbnail size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Making everything big, which is the same as nothing big.

**Source reel:** @theecommguy — Four small design tweaks that change how a layout feels
(30 Oct 2026) https://www.instagram.com/reel/DfIyI_tNwL5/

## 538 · Design the layout, don't decorate it

**Category:** @theecommguy — Poster design

**What it does (plain English):** A plain layout gets fixed by structure and hierarchy before colour or effects.

**Best used on:** Posters, landing sections, event graphics

**Copy-paste prompt (replace [BRACKETS]):** Rebuild [plain layout] with structure first: one clear reading order, aligned edges, grouped related lines, and three text sizes maximum. Only then add colour or imagery, and only where it supports the hierarchy. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Adding decoration on top of a layout with no hierarchy.

**Source reel:** @theecommguy — Four small design tweaks that change how a layout feels
(30 Oct 2026) https://www.instagram.com/reel/DfIyI_tNwL5/

## 539 · One contrast focal point

**Category:** @theecommguy — Poster design

**What it does (plain English):** Nine identical items, one different: the eye goes straight to the odd one out.

**Best used on:** Product grids, pricing, galleries

**Copy-paste prompt (replace [BRACKETS]):** In [grid/list of similar items], make exactly one item the focal point with a single contrast change (colour, size or weight) and keep every other item identical. The highlighted item must be the one you actually want chosen. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Highlighting three things, so none of them is the focal point.

**Source reel:** @theecommguy — Four small design tweaks that change how a layout feels
(30 Oct 2026) https://www.instagram.com/reel/DfIyI_tNwL5/

## 540 · Adjust placement for energy

**Category:** @theecommguy — Poster design

**What it does (plain English):** Moving elements off the safe centre makes a boring composition feel alive.

**Best used on:** Posters, hero sections, covers

**Copy-paste prompt (replace [BRACKETS]):** Recompose [centred, boring layout]: move the subject off-centre, crop it at an edge, overlap the headline with the image, and leave one area of deliberate empty space. Keep text clear of faces and busy detail. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Random placement with no alignment left to hold it together.

**Source reel:** @theecommguy — Four small design tweaks that change how a layout feels
(30 Oct 2026) https://www.instagram.com/reel/DfIyI_tNwL5/

## 541 · Bauhaus poster code

**Category:** @theecommguy — Poster design

**What it does (plain English):** Name the movement and the AI poster gets geometry, primary colour and grid discipline.

**Best used on:** Product posters, social graphics

**Copy-paste prompt (replace [BRACKETS]):** Turn [product photo] into a Bauhaus-style poster: geometric shapes, primary colours plus black, strict grid, sans-serif type, product kept recognisable and central. No extra text beyond [headline]. Note: style names are prompts, not magic codes; check the output and iterate. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Expecting a slash word alone to guarantee a good design.

**Source reel:** @theecommguy — Six poster style codes for AI image prompts
(27 Oct 2026) https://www.instagram.com/reel/DfBAKpTtrP4/

## 542 · Typography poster code

**Category:** @theecommguy — Poster design

**What it does (plain English):** When the words are the artwork, set them huge and let type carry the poster.

**Best used on:** Posters, covers, announcements

**Copy-paste prompt (replace [BRACKETS]):** Make a typography-led poster for [product/event]: the headline fills most of the frame in a heavy grotesque, tight leading, one accent colour, product small or cropped at an edge. Spell every word exactly as given: [headline]. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** AI misspelling the giant headline; proofread at full size.

**Source reel:** @theecommguy — Six poster style codes for AI image prompts
(27 Oct 2026) https://www.instagram.com/reel/DfBAKpTtrP4/

## 543 · Minimal poster code

**Category:** @theecommguy — Poster design

**What it does (plain English):** One product, one colour field, almost no text: restraint reads premium.

**Best used on:** Product ads, launch posters

**Copy-paste prompt (replace [BRACKETS]):** Create a minimal poster for [product]: single flat colour background, product centred with generous empty space, one short line of text maximum, no badges, borders or gradients. Let the empty space do the selling. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Filling the empty space back up with badges and claims.

**Source reel:** @theecommguy — Six poster style codes for AI image prompts
(27 Oct 2026) https://www.instagram.com/reel/DfBAKpTtrP4/

## 544 · 8-bit game poster code

**Category:** @theecommguy — Poster design

**What it does (plain English):** Pixel-art treatment turns a product shot into a retro game screen.

**Best used on:** Playful campaigns, gaming, youth brands

**Copy-paste prompt (replace [BRACKETS]):** Restyle [product photo] as an 8-bit game poster: visible pixel grid, limited retro palette, chunky pixel type for [headline], product still recognisable. Keep it playful, not blurry. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Low resolution that reads as a mistake instead of a style.

**Source reel:** @theecommguy — Six poster style codes for AI image prompts
(27 Oct 2026) https://www.instagram.com/reel/DfBAKpTtrP4/

## 545 · Pop-art poster code

**Category:** @theecommguy — Poster design

**What it does (plain English):** Comic halftones and flat bold colour make an ordinary product shout.

**Best used on:** Social ads, posters, packaging mockups

**Copy-paste prompt (replace [BRACKETS]):** Turn [product photo] into a pop-art poster: flat saturated colour blocks, halftone dots in the shadows, thick outlines, comic-style headline [headline]. One product, one burst of energy, nothing else competing. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** So many colours and dots that the product disappears.

**Source reel:** @theecommguy — Six poster style codes for AI image prompts
(27 Oct 2026) https://www.instagram.com/reel/DfBAKpTtrP4/

## 546 · Y2K poster code

**Category:** @theecommguy — Poster design

**What it does (plain English):** Chrome, gloss and early-2000s shine for a deliberate throwback look.

**Best used on:** Fashion, beauty, throwback campaigns

**Copy-paste prompt (replace [BRACKETS]):** Restyle [product photo] as a Y2K poster: chrome/gloss highlights, bubbly type, star sparkles, pastel-to-silver gradient, product glossy and central. Keep text to [headline] and check spelling. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Throwback styling on a brand whose buyers want trust, not nostalgia.

**Source reel:** @theecommguy — Six poster style codes for AI image prompts
(27 Oct 2026) https://www.instagram.com/reel/DfBAKpTtrP4/

## 547 · Undo-send delay

**Category:** @theecommguy — UX/UI Tips

**What it does (plain English):** Hold every send for a few seconds with a visible Undo, so mistakes are catchable.

**Best used on:** Email, messaging, forms, checkout

**Copy-paste prompt (replace [BRACKETS]):** Add an undo-send delay to [send action]: after sending, show a toast with Undo and a countdown of [10] seconds before the action truly commits. Undo restores the exact draft/state. Keyboard accessible, and the toast never blocks the next task. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A delay with no visible countdown, so users do not trust it.

**Source reel:** @theecommguy — Undo Send: a 10-second safety delay
(10 Nov 2026) https://www.instagram.com/reel/DflGce-iRD0/

## 548 · Proofread window

**Category:** @theecommguy — UX/UI Tips

**What it does (plain English):** The delay is for re-reading: show the recipient and subject while it counts down.

**Best used on:** Email, invoices, proposals

**Copy-paste prompt (replace [BRACKETS]):** During the [10]-second undo window for [message], display recipient, subject and first line in the toast so the sender can spot a wrong recipient or typo at a glance, with Undo and Send now buttons. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hiding what was sent until after it is too late to fix.

**Source reel:** @theecommguy — Undo Send: a 10-second safety delay
(10 Nov 2026) https://www.instagram.com/reel/DflGce-iRD0/

## 549 · Graceful destructive actions

**Category:** @theecommguy — UX/UI Tips

**What it does (plain English):** Prefer a short undo window over a scary confirm dialog people click through.

**Best used on:** Delete, archive, send, publish

**Copy-paste prompt (replace [BRACKETS]):** Replace the confirm dialog on [destructive action] with immediate action plus a [10]-second Undo toast that fully restores state. Reserve hard confirmations only for truly irreversible actions, and say plainly which those are. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Undo that restores the item but loses its position or edits.

**Source reel:** @theecommguy — Undo Send: a 10-second safety delay
(10 Nov 2026) https://www.instagram.com/reel/DflGce-iRD0/

## 550 · Word punch

**Category:** @theecommguy — Motion

**What it does (plain English):** One huge word slams in over the footage and becomes the hook.

**Best used on:** Reels, hero video, ads

**Copy-paste prompt (replace [BRACKETS]):** Edit [clip] with a word punch: one keyword from the script appears huge (filling the frame width) exactly on the spoken word, holds briefly, then cuts away clean. One word at a time, readable muted. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Punching every word until nothing is emphasised.

**Source reel:** @theecommguy — 15 named collage/video edit effects
(14 Nov 2026) https://www.instagram.com/reel/Dfu3YOAidCc/

## 551 · Live cursor outline

**Category:** @theecommguy — Motion

**What it does (plain English):** A cursor-style outline traces the subject, like someone selecting them live.

**Best used on:** Product demos, talking-head video

**Copy-paste prompt (replace [BRACKETS]):** Add a live-cursor effect to [clip]: an animated selection outline with a cursor arrow traces [subject/product], pausing at the features being mentioned. Keep the outline thin and the cursor movement eased, not jittery. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Outline lagging behind the subject so it looks broken.

**Source reel:** @theecommguy — 15 named collage/video edit effects
(14 Nov 2026) https://www.instagram.com/reel/Dfu3YOAidCc/

## 552 · Pulse zoom

**Category:** @theecommguy — Motion

**What it does (plain English):** Rhythmic zoom pulses on the face or product punctuate key lines.

**Best used on:** Reels, testimonials, ads

**Copy-paste prompt (replace [BRACKETS]):** Add pulse zooms to [clip]: quick scale pulses (about 100% to 112% and back) on the three most important lines only, synced to speech. Keep the subject centred and avoid pulsing during fine detail. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Pulsing on a beat grid instead of on meaning.

**Source reel:** @theecommguy — 15 named collage/video edit effects
(14 Nov 2026) https://www.instagram.com/reel/Dfu3YOAidCc/

## 553 · Ghost trail

**Category:** @theecommguy — Motion

**What it does (plain English):** Colourful motion trails echo the subject's movement across the frame.

**Best used on:** Sports, dance, product motion

**Copy-paste prompt (replace [BRACKETS]):** Add ghost trails to [moving subject in clip]: semi-transparent colour echoes follow the motion path and fade within half a second. Keep the real subject sharp and the trails behind, never over the face. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Trails so strong the actual movement is unreadable.

**Source reel:** @theecommguy — 15 named collage/video edit effects
(14 Nov 2026) https://www.instagram.com/reel/Dfu3YOAidCc/

## 554 · Predict keys

**Category:** @theecommguy — Motion

**What it does (plain English):** Animated keyboard keys type the key phrase on screen as it is spoken.

**Best used on:** Tutorials, AI/tool demos

**Copy-paste prompt (replace [BRACKETS]):** Overlay predict-keys on [clip]: chunky keyboard keys animate in to spell [key phrase] letter by letter in sync with speech, then settle as a caption. Large enough to read on a phone, clear of platform buttons. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Spelling a long sentence key by key while the speaker moves on.

**Source reel:** @theecommguy — 15 named collage/video edit effects
(14 Nov 2026) https://www.instagram.com/reel/Dfu3YOAidCc/

## 555 · Day dial

**Category:** @theecommguy — Motion

**What it does (plain English):** A clock graphic sweeps through the day while lighting changes with it.

**Best used on:** Routines, before/after, scheduling

**Copy-paste prompt (replace [BRACKETS]):** Add a day-dial sequence to [clip/page]: a clock or dial sweeps from [start time] to [end time] while the scene lighting shifts morning to evening, showing the routine or schedule passing. Label only the times that matter. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A dial that spins with no readable times or purpose.

**Source reel:** @theecommguy — 15 named collage/video edit effects
(14 Nov 2026) https://www.instagram.com/reel/Dfu3YOAidCc/

## 556 · Neon trace

**Category:** @theecommguy — Motion

**What it does (plain English):** A glowing outline draws itself around the subject in neon colours.

**Best used on:** Night scenes, tech, music

**Copy-paste prompt (replace [BRACKETS]):** Add a neon trace to [subject in clip]: a glowing two-colour outline draws around the silhouette over about a second, then holds with a soft glow. Darken the background slightly so the trace reads. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Glow blooming until the subject edge is lost.

**Source reel:** @theecommguy — 15 named collage/video edit effects
(14 Nov 2026) https://www.instagram.com/reel/Dfu3YOAidCc/

## 557 · Time slice

**Category:** @theecommguy — Motion

**What it does (plain English):** Vertical strips of the frame each show a different moment.

**Best used on:** Transformations, comparisons

**Copy-paste prompt (replace [BRACKETS]):** Create a time-slice edit of [clip]: split the frame into vertical strips, each strip offset in time so movement ripples across the image. Use it for one reveal moment, then return to normal footage. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Leaving the slice on so long viewers cannot follow the action.

**Source reel:** @theecommguy — 15 named collage/video edit effects
(14 Nov 2026) https://www.instagram.com/reel/Dfu3YOAidCc/

## 558 · Paper fold

**Category:** @theecommguy — Motion

**What it does (plain English):** The frame folds like paper panels to reveal the next scene.

**Best used on:** Transitions, reveals, print brands

**Copy-paste prompt (replace [BRACKETS]):** Transition [scene A to scene B] with a paper fold: horizontal panels fold over one after another with soft shading in the creases, revealing the next scene. Keep it under a second and respect reduced-motion with a crossfade. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fold shading so dark the content is unreadable mid-transition.

**Source reel:** @theecommguy — 15 named collage/video edit effects
(14 Nov 2026) https://www.instagram.com/reel/Dfu3YOAidCc/

## 559 · Slow reveal

**Category:** @theecommguy — Motion

**What it does (plain English):** Brightness and detail rise gradually until the subject fully appears.

**Best used on:** Product reveals, teasers

**Copy-paste prompt (replace [BRACKETS]):** Reveal [product/subject] slowly: start near-silhouette, raise exposure and detail over [2-3] seconds to full clarity, ending on the hero angle. Pair with one line of text only at the end. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A reveal so slow viewers scroll before the payoff.

**Source reel:** @theecommguy — 15 named collage/video edit effects
(14 Nov 2026) https://www.instagram.com/reel/Dfu3YOAidCc/

## 560 · Glass split

**Category:** @theecommguy — Motion

**What it does (plain English):** The image shatters into radial glass shards that clear to the next scene.

**Best used on:** High-energy transitions, sports

**Copy-paste prompt (replace [BRACKETS]):** Transition with a glass split: [frame] cracks into radial shards that slide/fall away to reveal [next scene]. Shards keep the original image texture, edges catch light, total under a second, reduced-motion fallback is a cut. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Shard effects over faces or text that must be read.

**Source reel:** @theecommguy — 15 named collage/video edit effects
(14 Nov 2026) https://www.instagram.com/reel/Dfu3YOAidCc/

## 561 · Orbit ring

**Category:** @theecommguy — Motion

**What it does (plain English):** Text or badges orbit the subject's head like a ring.

**Best used on:** Intros, profiles, product spins

**Copy-paste prompt (replace [BRACKETS]):** Add an orbit ring to [clip]: [short phrase or badges] circle the subject in 3D, passing behind and in front correctly, one slow revolution. Keep text short enough to read while moving. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Orbit text too long or fast to read.

**Source reel:** @theecommguy — 15 named collage/video edit effects
(14 Nov 2026) https://www.instagram.com/reel/Dfu3YOAidCc/

## 562 · Freeze peel

**Category:** @theecommguy — Motion

**What it does (plain English):** A frozen outline of the subject peels away from the moving background.

**Best used on:** Intros, sports, fashion

**Copy-paste prompt (replace [BRACKETS]):** Add a freeze peel to [clip]: freeze the subject as a white-outlined cutout while the background keeps moving, then peel the cutout away to resume. Use once, at the hook or the payoff. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Cutout edges that wobble or eat into hair/clothing detail.

**Source reel:** @theecommguy — 15 named collage/video edit effects
(14 Nov 2026) https://www.instagram.com/reel/Dfu3YOAidCc/

## 563 · Pixel melt

**Category:** @theecommguy — Motion

**What it does (plain English):** The image dissolves into pixels that melt downward into the next scene.

**Best used on:** Tech, gaming, transitions

**Copy-paste prompt (replace [BRACKETS]):** Transition [scene A to scene B] with a pixel melt: the frame breaks into square pixels that drip downward and resolve into the next scene. Pixel size grows then shrinks; keep faces intact until the melt starts. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Melt that looks like a buffering error instead of a choice.

**Source reel:** @theecommguy — 15 named collage/video edit effects
(14 Nov 2026) https://www.instagram.com/reel/Dfu3YOAidCc/

## 564 · Blow away

**Category:** @theecommguy — Motion

**What it does (plain English):** The subject breaks into particles that blow off screen.

**Best used on:** Endings, reveals, logos

**Copy-paste prompt (replace [BRACKETS]):** End [clip] with a blow-away: [subject/logo] breaks into fine particles that stream off in one wind direction, leaving the final text or logo clean. Particles start at one edge and accelerate; reduced-motion fallback is a fade. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Particles covering the final message they were meant to reveal.

**Source reel:** @theecommguy — 15 named collage/video edit effects
(14 Nov 2026) https://www.instagram.com/reel/Dfu3YOAidCc/

## 565 · Alignment beats decoration

**Category:** @charles.unemployed — Design Details

**What it does (plain English):** The fold moved so labels lined up: alignment decisions outlive the reasons for them.

**Best used on:** Icon systems, lists, cards

**Copy-paste prompt (replace [BRACKETS]):** Audit [icon/list system] for alignment first: labels, baselines and edges line up across every item type, even if that means moving a decorative detail. Document the alignment rule so future items follow it. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Polishing icons one by one while their labels never line up.

**Source reel:** @charles.unemployed — Why file icons have a folded corner
(22 Dec 2026) https://www.instagram.com/reel/DhQo1wkxWZc/

## 566 · Skeuomorphic cue, kept small

**Category:** @charles.unemployed — Design Details

**What it does (plain English):** A tiny paper fold still signals 'document' decades after paper left the desk.

**Best used on:** File managers, uploads, downloads

**Copy-paste prompt (replace [BRACKETS]):** Use one small real-world cue in [document/file UI] (folded corner, tab, spine) to signal type at a glance, drawn flat and consistent with the icon set. The cue must survive at 16px. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Full 3D realism that clashes with a flat interface.

**Source reel:** @charles.unemployed — Why file icons have a folded corner
(22 Dec 2026) https://www.instagram.com/reel/DhQo1wkxWZc/

## 567 · Convention is a feature

**Category:** @charles.unemployed — Design Details

**What it does (plain English):** Users read the fold instantly because every platform kept it; novelty would cost clarity.

**Best used on:** Icons, navigation, controls

**Copy-paste prompt (replace [BRACKETS]):** Before redesigning [familiar control/icon], check the platform convention and keep its recognisable shape unless you can prove users still identify it instantly. Spend novelty on your product, not on basic symbols. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Redesigning universal symbols to look original.

**Source reel:** @charles.unemployed — Why file icons have a folded corner
(22 Dec 2026) https://www.instagram.com/reel/DhQo1wkxWZc/

## 568 · Label position drives icon design

**Category:** @charles.unemployed — Design Details

**What it does (plain English):** Where the name sits decides where the detail can go; design them together.

**Best used on:** File grids, app launchers, galleries

**Copy-paste prompt (replace [BRACKETS]):** Design [icon + label] as one unit: fix label position and line count first, then place icon details so nothing collides with text at the smallest size. Test with long real names, not placeholders. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Icons designed alone, then labels squeezed in afterwards.

**Source reel:** @charles.unemployed — Why file icons have a folded corner
(22 Dec 2026) https://www.instagram.com/reel/DhQo1wkxWZc/

## 569 · Heavy-metal type trio

**Category:** @charles.unemployed — Typography

**What it does (plain English):** Mānuka, ABC Gravity or Anton (free) for loud, condensed, poster-weight headlines.

**Best used on:** Music, sports, street brands

**Copy-paste prompt (replace [BRACKETS]):** Set [headline] in a heavy condensed display face (Anton if free is required; Mānuka or ABC Gravity if licensed), uppercase, tight leading, huge scale, supporting text in a quiet grotesque. Check the licence before commercial use. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Using a trial font commercially without a licence.

**Source reel:** @charles.unemployed — Four aesthetics, three fonts each
(23 Dec 2026) https://www.instagram.com/reel/DhTIqz7xTuc/

## 570 · Streetwear type trio

**Category:** @charles.unemployed — Typography

**What it does (plain English):** Monument Grotesk, GT Pressura or Jost (free) for fashion-label neutrality.

**Best used on:** Fashion, labels, lookbooks

**Copy-paste prompt (replace [BRACKETS]):** Style [brand/site] with a neutral grotesque (Jost free; Monument Grotesk or GT Pressura if licensed): uppercase labels, wide tracking on small text, generous white space, photography doing the shouting. Check licences. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fashion type with cramped spacing, which reads cheap instantly.

**Source reel:** @charles.unemployed — Four aesthetics, three fonts each
(23 Dec 2026) https://www.instagram.com/reel/DhTIqz7xTuc/

## 571 · Gaming type trio

**Category:** @charles.unemployed — Typography

**What it does (plain English):** GT Flexa, ABC Whyte or Big Shoulders (free) for jersey-and-arcade energy.

**Best used on:** Gaming, esports, events

**Copy-paste prompt (replace [BRACKETS]):** Use a tall, athletic display face (Big Shoulders free; GT Flexa or ABC Whyte if licensed) for [headlines/numbers], tabular figures for scores, and a plain grotesque for body text. Check licences before shipping. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Display type for body copy, unreadable at small sizes.

**Source reel:** @charles.unemployed — Four aesthetics, three fonts each
(23 Dec 2026) https://www.instagram.com/reel/DhTIqz7xTuc/

## 572 · Playful type trio

**Category:** @charles.unemployed — Typography

**What it does (plain English):** GT Maru, Nunito (free) or The Future for soft, friendly, rounded warmth.

**Best used on:** Kids, pets, friendly apps

**Copy-paste prompt (replace [BRACKETS]):** Set [brand/app] in a rounded friendly face (Nunito free; GT Maru or The Future if licensed) with sentence-case headlines, soft colours and rounded corners throughout, so type and shapes agree. Check licences. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Playful type on sharp, corporate shapes; the mismatch reads as error.

**Source reel:** @charles.unemployed — Four aesthetics, three fonts each
(23 Dec 2026) https://www.instagram.com/reel/DhTIqz7xTuc/

## 573 · Select vs open

**Category:** @charles.unemployed — Principles

**What it does (plain English):** One click selects, a second action opens: keep both paths obvious.

**Best used on:** File managers, galleries, tables

**Copy-paste prompt (replace [BRACKETS]):** In [list/grid], make single click/tap select with a clear selected state, and opening a separate obvious action (button, Enter, or double-click as a bonus). Never make double-click the only way to open anything. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hiding open behind a gesture new users never discover.

**Source reel:** @charles.unemployed — The double-click was an expert shortcut
(23 Dec 2026) https://www.instagram.com/reel/DhTImbCRxjT/

## 574 · Expert shortcut, beginner path

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Shortcuts speed up experts; menus teach beginners. Ship both.

**Best used on:** Apps, dashboards, editors

**Copy-paste prompt (replace [BRACKETS]):** For [frequent action], provide a visible button/menu path for beginners and a keyboard/gesture shortcut for experts, and show the shortcut in the menu so it is learnable. Measure both paths. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Shortcut-only features that most users never find.

**Source reel:** @charles.unemployed — The double-click was an expert shortcut
(23 Dec 2026) https://www.instagram.com/reel/DhTImbCRxjT/

## 575 · Jakob's law check

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Users expect your site to work like the sites they already know.

**Best used on:** Navigation, checkout, forms

**Copy-paste prompt (replace [BRACKETS]):** Review [flow] against the conventions users bring from similar sites: logo top-left goes home, cart top-right, underlined text is a link. Change a convention only with a clear payoff and extra signposting. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Novel placement of basic controls to look different.

**Source reel:** @charles.unemployed — The double-click was an expert shortcut
(23 Dec 2026) https://www.instagram.com/reel/DhTImbCRxjT/

## 576 · Familiar is not intuitive

**Category:** @charles.unemployed — Principles

**What it does (plain English):** People call familiar things intuitive; test with true first-time users.

**Best used on:** Onboarding, usability testing

**Copy-paste prompt (replace [BRACKETS]):** Test [feature] with five people who have never seen it, no hints, and record where they hesitate. Fix the top hesitation before adding any tutorial or tooltip. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Asking existing users, who already learned the quirks.

**Source reel:** @charles.unemployed — The double-click was an expert shortcut
(23 Dec 2026) https://www.instagram.com/reel/DhTImbCRxjT/

## 577 · Half-second timing windows

**Category:** @charles.unemployed — Principles

**What it does (plain English):** Double-click works because the timing window matches human rhythm.

**Best used on:** Gestures, drag, hover intent

**Copy-paste prompt (replace [BRACKETS]):** Tune [gesture/hover] timing windows to human rhythm: about 300-500ms for double actions, hover intent delays that ignore pass-through cursors, and generous targets. Test with slower users, not just yourself. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Windows so tight that older users can never trigger them.

**Source reel:** @charles.unemployed — The double-click was an expert shortcut
(23 Dec 2026) https://www.instagram.com/reel/DhTImbCRxjT/

## 578 · Top-third hook text

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Eyes land on the top third first, so the hook text lives just above the head.

**Best used on:** Reels, TikTok, Shorts

**Copy-paste prompt (replace [BRACKETS]):** Frame [vertical video] with hook text in the top third, just above the subject's head, large and readable muted. Keep faces clear of text and check the cover frame separately. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hook text over the face or under platform UI.

**Source reel:** @arshan.adili — Frame videos for platform safe zones
(24 Dec 2026) https://www.instagram.com/reel/DhU_wHZO6XF/

## 579 · Right-edge dead zone

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Platform buttons cover the right edge; nothing important goes there.

**Best used on:** Vertical video, stories

**Copy-paste prompt (replace [BRACKETS]):** Keep all essential text and product detail out of the right edge of [vertical video] where like/comment/share buttons sit. Preview with platform UI overlay before posting. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Prices or faces hidden behind the button rail.

**Source reel:** @arshan.adili — Frame videos for platform safe zones
(24 Dec 2026) https://www.instagram.com/reel/DhU_wHZO6XF/

## 580 · Bottom-strip captions

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Captions belong at the bottom, under the chin, clear of the platform caption.

**Best used on:** Vertical video, ads

**Copy-paste prompt (replace [BRACKETS]):** Place burned-in captions in the bottom area of [vertical video], above the platform's own caption/description zone, one short line at a time, high contrast. Check against the real app UI. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Captions colliding with the platform description text.

**Source reel:** @arshan.adili — Frame videos for platform safe zones
(24 Dec 2026) https://www.instagram.com/reel/DhU_wHZO6XF/

## 581 · Overlays in the middle

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Supporting overlays go mid-frame, not stacked at the bottom with captions.

**Best used on:** Vertical video, demos

**Copy-paste prompt (replace [BRACKETS]):** Put supporting overlays (screenshots, stats, product shots) in the middle band of [vertical video], captions at the bottom, hook at the top. One overlay at a time, each held long enough to read. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Three overlays competing in the same band.

**Source reel:** @arshan.adili — Frame videos for platform safe zones
(24 Dec 2026) https://www.instagram.com/reel/DhU_wHZO6XF/

## 582 · Safe-zone preview checklist

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Check every video against the platform UI before it posts.

**Best used on:** Content workflow, ads

**Copy-paste prompt (replace [BRACKETS]):** Before posting [video], preview it with Instagram/TikTok UI overlays at phone size: hook top-third, right edge clear, captions above platform text, cover frame readable. Fix framing, not just text size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Approving video on desktop where nothing is covered.

**Source reel:** @arshan.adili — Frame videos for platform safe zones
(24 Dec 2026) https://www.instagram.com/reel/DhU_wHZO6XF/

## 583 · Dual soft shadows

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** One light shadow and one dark shadow make a surface look moulded, not flat.

**Best used on:** App controls, thermostat/smart-home UI

**Copy-paste prompt (replace [BRACKETS]):** Restyle [controls] as soft UI: one pale surface colour, two shadows per element (light from top-left, dark bottom-right), large radius, no borders. Keep text contrast at least 4.5:1 despite the pale palette. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Soft shadows so faint the controls vanish on real screens.

**Source reel:** @arshan.adili — Soft UI: buttons that look pressable
(23 Dec 2026) https://www.instagram.com/reel/DhTd_n3u7t7/

## 584 · One pale colour system

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** A single matte colour for everything, depth from shadow alone.

**Best used on:** App screens, settings, remotes

**Copy-paste prompt (replace [BRACKETS]):** Build [screen] from one pale colour family: background, cards and buttons share the hue, hierarchy comes from shadow depth and type weight, with one accent reserved for the active state only. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Accent colours everywhere, breaking the calm system.

**Source reel:** @arshan.adili — Soft UI: buttons that look pressable
(23 Dec 2026) https://www.instagram.com/reel/DhTd_n3u7t7/

## 585 · Buttons that sink

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** Pressed state inverts the shadows so the button visibly sinks into the surface.

**Best used on:** App buttons, toggles, keypads

**Copy-paste prompt (replace [BRACKETS]):** Make [buttons] sink when pressed: swap outer shadows for inner shadows on press/active, 120-180ms ease-out, with the label staying still. Active toggles stay sunk. Respect reduced-motion with an instant state change. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Sink effect with no persistent active state, so users cannot tell what is on.

**Source reel:** @arshan.adili — Soft UI: buttons that look pressable
(23 Dec 2026) https://www.instagram.com/reel/DhTd_n3u7t7/

## 586 · Build one thing in minute one

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** People value what they helped build, so let users create something immediately.

**Best used on:** App onboarding, signup flows

**Copy-paste prompt (replace [BRACKETS]):** Redesign [onboarding] so the user builds one real thing in the first minute (a list, plan, trip or profile) before any tour or paywall. Show the finished thing with their name on it at the end of the flow. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Five tutorial screens before the user touches anything.

**Source reel:** @arshan.adili — The IKEA effect in onboarding
(11 Dec 2026) https://www.instagram.com/reel/Dg1ZCZZyPwl/

## 587 · Pick-five personalisation

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Choosing five favourites personalises the product and commits the user.

**Best used on:** Music, content, shopping apps

**Copy-paste prompt (replace [BRACKETS]):** Add a pick-five step to [onboarding]: choose at least five [artists/topics/interests] from visual tiles with instant selected states and a live counter. Use the picks visibly on the very next screen. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Collecting preferences that never visibly change anything.

**Source reel:** @arshan.adili — The IKEA effect in onboarding
(11 Dec 2026) https://www.instagram.com/reel/Dg1ZCZZyPwl/

## 588 · Set-your-own goal

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** A goal the user chose themselves is one they feel ownership of.

**Best used on:** Learning, fitness, finance apps

**Copy-paste prompt (replace [BRACKETS]):** Let users set their own daily goal in [app] during onboarding (a few honest options plus custom), show progress against their number, and let them change it without shame or dark patterns. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Pre-ticked aggressive goals users never agreed to.

**Source reel:** @arshan.adili — The IKEA effect in onboarding
(11 Dec 2026) https://www.instagram.com/reel/Dg1ZCZZyPwl/

## 589 · Named creation payoff

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Showing the user's creation with its name turns setup into ownership.

**Best used on:** Onboarding, dashboards

**Copy-paste prompt (replace [BRACKETS]):** End [setup flow] by presenting what the user just built, named by them, as the home screen's first card. Their creation, not your marketing, is the first thing they see on return. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Burying the user's creation under generic content.

**Source reel:** @arshan.adili — The IKEA effect in onboarding
(11 Dec 2026) https://www.instagram.com/reel/Dg1ZCZZyPwl/

## 590 · Drop the default purple gradient

**Category:** @theecommguy — Landing / Unslop

**What it does (plain English):** The purple-blue gradient is the fastest tell of a generic AI site; pick a colour that belongs to the brand.

**Best used on:** Hero sections, landing pages

**Copy-paste prompt (replace [BRACKETS]):** De-slop [hero]: remove the purple/blue gradient and replace it with one flat brand colour [colour] used with intent. Keep text contrast at least 4.5:1 and let the product, not the background, carry the colour story. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Swapping one stock gradient for another stock gradient.

**Source reel:** @theecommguy — De-slopping a website in eight fixes
(24 Dec 2026) https://www.instagram.com/reel/DhWbHYatVHJ/

## 591 · Say what you actually sell

**Category:** @theecommguy — Landing / Unslop

**What it does (plain English):** A headline that names the product beats a vague journey/elevate slogan every time.

**Best used on:** Hero headlines, service pages

**Copy-paste prompt (replace [BRACKETS]):** Rewrite [hero headline] to say plainly what is sold and for whom, in under eight words, with one concrete detail (ingredient, outcome or price) in the subline. Delete journey/elevate/unlock language. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Clever wordplay that a first-time visitor cannot decode.

**Source reel:** @theecommguy — De-slopping a website in eight fixes
(24 Dec 2026) https://www.instagram.com/reel/DhWbHYatVHJ/

## 592 · Font with character

**Category:** @theecommguy — Landing / Unslop

**What it does (plain English):** The default AI font makes every site look related; a heavier, distinctive face sets the tone.

**Best used on:** Brand sites, shops, portfolios

**Copy-paste prompt (replace [BRACKETS]):** Replace the default font in [site] with a typeface that has character [font], heavier weights for headlines, and keep body text highly readable. Load only the weights used and check the licence. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A novelty display font used for body copy.

**Source reel:** @theecommguy — De-slopping a website in eight fixes
(24 Dec 2026) https://www.instagram.com/reel/DhWbHYatVHJ/

## 593 · Show the real product

**Category:** @theecommguy — Landing / Unslop

**What it does (plain English):** People buy the bottle, not abstract floating artwork next to it.

**Best used on:** Product heroes, service pages

**Copy-paste prompt (replace [BRACKETS]):** Replace abstract hero artwork in [section] with a large, clear photo of the real [product/work], shot or cropped so its label/detail is readable. No floating planets, blobs or generic 3D shapes. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Stock imagery that could belong to any competitor.

**Source reel:** @theecommguy — De-slopping a website in eight fixes
(24 Dec 2026) https://www.instagram.com/reel/DhWbHYatVHJ/

## 594 · Break the centred layout

**Category:** @theecommguy — Landing / Unslop

**What it does (plain English):** Text left, product big on the right: asymmetry reads designed, centred-everything reads generated.

**Best used on:** Hero sections, feature blocks

**Copy-paste prompt (replace [BRACKETS]):** Rebuild [centred hero] asymmetrically: headline and copy left-aligned on one side, product image large on the other, one clear reading order. On mobile stack product first or copy first deliberately, not by accident. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Asymmetry with no alignment grid holding it together.

**Source reel:** @theecommguy — De-slopping a website in eight fixes
(24 Dec 2026) https://www.instagram.com/reel/DhWbHYatVHJ/

## 595 · One clear button with price

**Category:** @theecommguy — Landing / Unslop

**What it does (plain English):** One button that says the action and the price outsells two vague buttons.

**Best used on:** Heroes, pricing, product pages

**Copy-paste prompt (replace [BRACKETS]):** Replace the two vague buttons in [hero] with one primary button labelled with the exact action and price, e.g. [Buy a bottle, $12]. Secondary actions become quiet text links, if they survive at all. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hiding the price until checkout to force a click.

**Source reel:** @theecommguy — De-slopping a website in eight fixes
(24 Dec 2026) https://www.instagram.com/reel/DhWbHYatVHJ/

## 596 · Cut emoji feature cards

**Category:** @theecommguy — Landing / Unslop

**What it does (plain English):** Emoji cards say generated; showing the actual purchasable range says shop.

**Best used on:** Product ranges, services, menus

**Copy-paste prompt (replace [BRACKETS]):** Remove emoji feature cards from [section] and show the real [products/services] people can buy, each with name, one-line difference and price. Let the range itself be the proof. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Replacing emoji with generic icon cards that say the same nothing.

**Source reel:** @theecommguy — De-slopping a website in eight fixes
(24 Dec 2026) https://www.instagram.com/reel/DhWbHYatVHJ/

## 597 · Delete fake stats

**Category:** @theecommguy — Landing / Unslop

**What it does (plain English):** Invented customer counts destroy trust; one true detail builds it.

**Best used on:** Trust sections, about blocks

**Copy-paste prompt (replace [BRACKETS]):** Delete every unverifiable stat in [section] (customer counts, ratings, percentages). Replace with true, checkable detail: ingredients, materials, process, location or years, stated plainly. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Rounding a real number up until it becomes a fake one.

**Source reel:** @theecommguy — De-slopping a website in eight fixes
(24 Dec 2026) https://www.instagram.com/reel/DhWbHYatVHJ/

## 598 · Pose-only variations

**Category:** @theecommguy — AI prompting

**What it does (plain English):** Ask for the same pose in multiple variations to get options without losing the composition.

**Best used on:** Product shots, portraits, ads

**Copy-paste prompt (replace [BRACKETS]):** Edit [uploaded photo] keeping the exact pose and composition, and generate [12] variations changing only [background/outfit/lighting]. Keep the subject recognisable and check hands, text and logos in every variation. Note: slash words are prompt shorthand, not guaranteed secret codes; write the instruction in full if the shorthand is ignored. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Variations that quietly change the product itself.

**Source reel:** @theecommguy — Five slash-command image-edit shorthands
(18 Oct 2026) https://www.instagram.com/reel/DepTcB_CSUt/

## 599 · Clean-background edit

**Category:** @theecommguy — AI prompting

**What it does (plain English):** Removing a busy background makes the subject the whole story.

**Best used on:** Product photos, profile shots, thumbnails

**Copy-paste prompt (replace [BRACKETS]):** Clean the background of [photo]: remove distracting elements and people, keep the subject's edges, hair and shadows natural, and place them on [plain backdrop colour]. Do not change the subject's face, clothing or product details. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Cut-out edges that glow or eat into hair.

**Source reel:** @theecommguy — Five slash-command image-edit shorthands
(18 Oct 2026) https://www.instagram.com/reel/DepTcB_CSUt/

## 600 · Upscale a blurry photo

**Category:** @theecommguy — AI prompting

**What it does (plain English):** A sharper, clearer version of a low-resolution photo, without inventing detail.

**Best used on:** Old photos, product shots, listings

**Copy-paste prompt (replace [BRACKETS]):** Upscale [low-resolution photo] to [target size]: sharpen edges, reduce noise and compression artefacts, keep colours true, and do not invent text, logos or facial detail that was not in the original. Compare side by side before publishing. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** AI sharpening that hallucinates a different face or label.

**Source reel:** @theecommguy — Five slash-command image-edit shorthands
(18 Oct 2026) https://www.instagram.com/reel/DepTcB_CSUt/

## 601 · Identity lock across scenes

**Category:** @theecommguy — AI prompting

**What it does (plain English):** Keep the same person recognisable while the scene around them changes.

**Best used on:** Campaigns, thumbnails, personal brands

**Copy-paste prompt (replace [BRACKETS]):** Place the person from [reference photo] into [new scene] keeping their face, age and features consistent and unchanged. Only use photos of yourself or people who consented. Check the result at full size for drift. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Using identity edits on people without their consent.

**Source reel:** @theecommguy — Five slash-command image-edit shorthands
(18 Oct 2026) https://www.instagram.com/reel/DepTcB_CSUt/

## 602 · Studio-quality portrait

**Category:** @theecommguy — AI prompting

**What it does (plain English):** Even lighting and a clean backdrop turn a casual selfie into a professional headshot.

**Best used on:** Headshots, team pages, profiles

**Copy-paste prompt (replace [BRACKETS]):** Turn [casual selfie] into a studio portrait: even soft lighting, clean [backdrop], natural skin texture kept, same face and expression, professional crop. No beauty-filter smoothing and no changing features. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Over-retouching until the person no longer looks like themselves.

**Source reel:** @theecommguy — Five slash-command image-edit shorthands
(18 Oct 2026) https://www.instagram.com/reel/DepTcB_CSUt/

## 603 · Keep the facts, rebuild the design

**Category:** @theecommguy — Poster design

**What it does (plain English):** Same business, same special, same prices: only the design was broken.

**Best used on:** Shop posters, flyers, menus

**Copy-paste prompt (replace [BRACKETS]):** Rebuild [AI-slop poster] from scratch keeping every fact exact: business name [name], offer [offer], prices [prices] spelled and priced exactly as supplied. Change only layout, type and imagery. Proofread every word and number at full size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A prettier poster with a wrong price on it.

**Source reel:** @theecommguy — Rebuilding an AI-slop shop poster
(20 Oct 2026) https://www.instagram.com/reel/Deu4B0YC-1H/

## 604 · Clean type hierarchy on posters

**Category:** @theecommguy — Poster design

**What it does (plain English):** One headline, one offer, one price: a passer-by reads it in two seconds.

**Best used on:** Window posters, flyers, social posts

**Copy-paste prompt (replace [BRACKETS]):** Set [poster] with a strict hierarchy: business name small at top, the special as the largest line, price second largest, details smallest. Two type sizes would be too few, five is too many; use three. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Every line the same size, so nothing is read first.

**Source reel:** @theecommguy — Rebuilding an AI-slop shop poster
(20 Oct 2026) https://www.instagram.com/reel/Deu4B0YC-1H/

## 605 · Studio-look product photo

**Category:** @theecommguy — Poster design

**What it does (plain English):** A clean, appetising product shot on a simple surface sells the special.

**Best used on:** Food posters, product flyers

**Copy-paste prompt (replace [BRACKETS]):** Photograph or generate [product] as a clean studio shot: simple surface [wood/marble/slate], soft directional light, one or two garnish props maximum, product large and sharp. No clutter, no extra products, no text inside the image. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** AI food that looks glossy, melted or inedible on close look.

**Source reel:** @theecommguy — Rebuilding an AI-slop shop poster
(20 Oct 2026) https://www.instagram.com/reel/Deu4B0YC-1H/

## 606 · Layout that fits the format

**Category:** @theecommguy — Poster design

**What it does (plain English):** A poster layout should fit its window, feed or story shape, not fight it.

**Best used on:** Posters, Reels covers, flyers

**Copy-paste prompt (replace [BRACKETS]):** Lay out [poster] for its exact format [window/feed/story]: safe margins on all edges, price readable from [distance/thumbnail size], nothing important cropped by the frame or platform UI. Preview at real size before printing or posting. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Designing at desktop size for a phone or a shop window.

**Source reel:** @theecommguy — Rebuilding an AI-slop shop poster
(20 Oct 2026) https://www.instagram.com/reel/Deu4B0YC-1H/

## 607 · Colours 120 degrees apart

**Category:** @theecommguy — Colour palettes

**What it does (plain English):** Hues a third of the colour wheel apart create strong, scroll-stopping contrast.

**Best used on:** Thumbnails, covers, hero graphics

**Copy-paste prompt (replace [BRACKETS]):** Pick two colours about 120 degrees apart on the colour wheel for [thumbnail/hero] (for example red with blue, or yellow with blue), one dominant and one accent. Test at small size in a feed of competitors before committing. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Two loud colours at equal strength fighting each other.

**Source reel:** @theecommguy — Triadic colour pairs for thumbnails
(27 Sep 2026) https://www.instagram.com/reel/DdzGf5zCOJu/

## 608 · One dominant, one accent

**Category:** @theecommguy — Colour palettes

**What it does (plain English):** The pair works because one colour leads and the other punctuates.

**Best used on:** Thumbnails, ads, banners

**Copy-paste prompt (replace [BRACKETS]):** Use [dominant colour] for most of [graphic] and [accent colour] only for the subject, price or one keyword. If everything is accent, nothing is. Keep text on the calmer colour for contrast. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Splitting the frame 50/50 between two saturated colours.

**Source reel:** @theecommguy — Triadic colour pairs for thumbnails
(27 Sep 2026) https://www.instagram.com/reel/DdzGf5zCOJu/

## 609 · Hierarchy through colour contrast

**Category:** @theecommguy — Colour palettes

**What it does (plain English):** Contrast is not decoration: it tells the eye what to read first.

**Best used on:** Thumbnails, posters, landing heroes

**Copy-paste prompt (replace [BRACKETS]):** Build [graphic] so colour contrast creates the reading order: subject first, headline second, detail last. Squint-test it; if the order is unclear at arm's length, increase size or contrast difference, not decoration. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Adding outlines and shadows to fix a hierarchy colour should have solved.

**Source reel:** @theecommguy — Triadic colour pairs for thumbnails
(27 Sep 2026) https://www.instagram.com/reel/DdzGf5zCOJu/

## 610 · Colour is not the only signal

**Category:** @theecommguy — Colour palettes

**What it does (plain English):** Colour pairs grab attention, but text and shape must still work for colour-blind viewers.

**Best used on:** Thumbnails, charts, UI states

**Copy-paste prompt (replace [BRACKETS]):** Check [graphic/UI] in greyscale and with a colour-blind simulator: headline, subject and any status must still read through size, position and labels, not hue alone. Adjust lightness difference if they merge. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Red-versus-green as the only difference between states.

**Source reel:** @theecommguy — Triadic colour pairs for thumbnails
(27 Sep 2026) https://www.instagram.com/reel/DdzGf5zCOJu/

## 611 · Crop so the subject fills the top

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A tight crop that fills the frame is the poster's energy source.

**Best used on:** Posters, covers, hero graphics

**Copy-paste prompt (replace [BRACKETS]):** Crop [photo] hard so the subject's face or key detail fills the top half of [poster], bleeding off at least one edge. No polite margins around the subject; the crop is the composition. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Cropping tight but leaving the subject small in a sea of background.

**Source reel:** @charles.unemployed — Soft Power: a five-step brutalist poster recipe
(24 Dec 2026) https://www.instagram.com/reel/DhV7YOyx_dr/

## 612 · Black-and-white, contrast cranked

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Removing colour and pushing contrast makes any photo graphic and blunt.

**Best used on:** Posters, editorial graphics

**Copy-paste prompt (replace [BRACKETS]):** Convert [photo] to black and white and raise contrast until blacks are solid and highlights are clean, keeping midtone detail in the subject. The photo becomes a graphic shape, not a photograph. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Contrast so high the subject turns into a silhouette blob.

**Source reel:** @charles.unemployed — Soft Power: a five-step brutalist poster recipe
(24 Dec 2026) https://www.instagram.com/reel/DhV7YOyx_dr/

## 613 · Huge condensed title in the corner

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Stacked, oversized condensed type in one corner balances the image.

**Best used on:** Posters, covers, announcements

**Copy-paste prompt (replace [BRACKETS]):** Stack the title [title] in a huge condensed font in one corner of [poster], tight leading, each word on its own line, sized to rival the image. Check spelling at full size; the title is half the artwork. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Title centred politely under the image like a caption.

**Source reel:** @charles.unemployed — Soft Power: a five-step brutalist poster recipe
(24 Dec 2026) https://www.instagram.com/reel/DhV7YOyx_dr/

## 614 · Second-language title and label box

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A translated title plus a box of tiny labels adds editorial texture.

**Best used on:** Posters, album art, editorial design

**Copy-paste prompt (replace [BRACKETS]):** Add [title] again in [second language] as a smaller line, plus a neat box of tiny factual labels (date, edition, category) in one corner of [poster]. Keep translations accurate and labels true; texture must not become misinformation. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Decorative foreign text that says something wrong or nonsense.

**Source reel:** @charles.unemployed — Soft Power: a five-step brutalist poster recipe
(24 Dec 2026) https://www.instagram.com/reel/DhV7YOyx_dr/

## 615 · Acid background plus grain

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** One flat acid colour and film grain finish the brutalist recipe.

**Best used on:** Posters, social graphics, covers

**Copy-paste prompt (replace [BRACKETS]):** Finish [poster] with one flat acid background colour [lime/acid yellow] behind the black-and-white subject, then add subtle film grain over the whole piece. Keep the palette to acid colour, black and white only. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Adding a fourth colour and gradients until the bluntness is gone.

**Source reel:** @charles.unemployed — Soft Power: a five-step brutalist poster recipe
(24 Dec 2026) https://www.instagram.com/reel/DhV7YOyx_dr/

## 616 · Bending photo zoom

**Category:** @charles.unemployed — Motion

**What it does (plain English):** A tapped photo opens with a slight bend on the way, like a physical card.

**Best used on:** Galleries, product photos, portfolios

**Copy-paste prompt (replace [BRACKETS]):** Animate [photo] opening from its thumbnail with a shared-element zoom plus a subtle bend/skew mid-flight that settles flat on arrival, about 350ms ease-out. Closing reverses the path. Reduced-motion fallback is a simple fade. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Bend so strong it looks like a funhouse mirror.

**Source reel:** @charles.unemployed — 10 premium UI animations
(24 Dec 2026) https://www.instagram.com/reel/DhV7StXx1Sh/

## 617 · Blurred page slide

**Category:** @charles.unemployed — Motion

**What it does (plain English):** The incoming page slides in with a touch of blur that sharpens as it lands.

**Best used on:** App navigation, page transitions

**Copy-paste prompt (replace [BRACKETS]):** Slide [new page] in over the old with a brief blur (about 8px to 0) during the move, 300ms ease-out, so the transition feels polished rather than mechanical. Keep text readable the moment it lands. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Blur lingering after arrival, making content look broken.

**Source reel:** @charles.unemployed — 10 premium UI animations
(24 Dec 2026) https://www.instagram.com/reel/DhV7StXx1Sh/

## 618 · Rim-glow button

**Category:** @charles.unemployed — Motion

**What it does (plain English):** A soft glow travels around the premium button's edge, slowly shifting colour.

**Best used on:** Upgrade CTAs, premium actions

**Copy-paste prompt (replace [BRACKETS]):** Give [premium button] a rim glow: a soft light that travels around its border and slowly shifts hue, subtle enough to notice second, not first. Pause it under reduced-motion and never let it reduce label contrast. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Glow so loud the button looks like a casino sign.

**Source reel:** @charles.unemployed — 10 premium UI animations
(24 Dec 2026) https://www.instagram.com/reel/DhV7StXx1Sh/

## 619 · Magnetic slider snap

**Category:** @charles.unemployed — Motion

**What it does (plain English):** Let go anywhere and the slider snaps to the nearest real setting.

**Best used on:** Settings, quantity and price sliders

**Copy-paste prompt (replace [BRACKETS]):** Make [slider] magnetic: on release it eases to the nearest valid step with a small settle, showing the snapped value clearly. Steps must be real settings, and keyboard arrows move step by step with the value announced. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Snapping to values the user did not choose and hiding it.

**Source reel:** @charles.unemployed — 10 premium UI animations
(24 Dec 2026) https://www.instagram.com/reel/DhV7StXx1Sh/

## 620 · Fast-exit modal

**Category:** @charles.unemployed — Motion

**What it does (plain English):** Modals open quickly and close even faster; exits shorter than entrances.

**Best used on:** Modals, sheets, dialogs

**Copy-paste prompt (replace [BRACKETS]):** Animate [modal] in over about 250ms ease-out and out in about 150ms, scaling from its trigger where possible. Closing must never wait for an animation to finish before the page is usable again. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A slow, floaty exit that makes the app feel stuck.

**Source reel:** @charles.unemployed — 10 premium UI animations
(24 Dec 2026) https://www.instagram.com/reel/DhV7StXx1Sh/

## 621 · Word-by-word staggered fade

**Category:** @charles.unemployed — Motion

**What it does (plain English):** Text arriving word by word guides the eye through a short line.

**Best used on:** Hero lines, onboarding, empty states

**Copy-paste prompt (replace [BRACKETS]):** Fade [short headline] in word by word, 30-50ms apart, slight rise, total under 600ms, once only. Screen readers get the full line immediately, and reduced-motion shows it all at once. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Staggering whole paragraphs word by word.

**Source reel:** @charles.unemployed — 10 premium UI animations
(24 Dec 2026) https://www.instagram.com/reel/DhV7StXx1Sh/

## 622 · Travelling tooltip

**Category:** @charles.unemployed — Motion

**What it does (plain English):** One tooltip slides between buttons instead of blinking out and in.

**Best used on:** Toolbars, icon rows, editors

**Copy-paste prompt (replace [BRACKETS]):** Use a single tooltip for [toolbar] that slides and resizes between hovered/focused buttons, updating its label, instead of fading out and in per button. It must work identically for keyboard focus. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Tooltip lagging behind the pointer or covering the button.

**Source reel:** @charles.unemployed — 10 premium UI animations
(24 Dec 2026) https://www.instagram.com/reel/DhV7StXx1Sh/

## 623 · Dot-matrix loaders

**Category:** @charles.unemployed — Motion

**What it does (plain English):** The same grid of dots lights in different orders to show different states.

**Best used on:** Loading states, progress, dashboards

**Copy-paste prompt (replace [BRACKETS]):** Build [loader] as a dot matrix: a fixed grid where dots light in a pattern that means something (filling, sweeping, pulsing) for each state. Keep it calm, pause under reduced-motion, and pair with a text status. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Random blinking dots that read as decoration, not progress.

**Source reel:** @charles.unemployed — 10 premium UI animations
(24 Dec 2026) https://www.instagram.com/reel/DhV7StXx1Sh/

## 624 · Gap-opening reorder

**Category:** @charles.unemployed — Motion

**What it does (plain English):** Dragging a task opens a visible gap where it will land.

**Best used on:** Task lists, playlists, boards

**Copy-paste prompt (replace [BRACKETS]):** When dragging in [list], open a gap at the drop position and glide other items out of the way so the landing spot is obvious before release. Support keyboard reorder with the same gap preview. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Items jumping without a gap, so users drop and hope.

**Source reel:** @charles.unemployed — 10 premium UI animations
(24 Dec 2026) https://www.instagram.com/reel/DhV7StXx1Sh/

## 625 · Gravity dissolve delete

**Category:** @charles.unemployed — Motion

**What it does (plain English):** A deleted photo breaks apart and falls away faster and faster.

**Best used on:** Photo apps, file managers, galleries

**Copy-paste prompt (replace [BRACKETS]):** Animate deleting [photo/item] as a gravity dissolve: it breaks into pieces that fall with accelerating speed and fade, under 500ms, with Undo available. Reduced-motion fallback is an instant removal plus Undo toast. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A delightful delete with no undo for a destructive action.

**Source reel:** @charles.unemployed — 10 premium UI animations
(24 Dec 2026) https://www.instagram.com/reel/DhV7StXx1Sh/

## 626 · Contrast, scale and ornaments

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** To make a flat photo pop: push contrast, enlarge the subject, add small ornaments.

**Best used on:** Posters, covers, social graphics

**Copy-paste prompt (replace [BRACKETS]):** Restyle [photo poster] to pop: raise contrast, scale the subject up until it dominates, set the title large in one bright colour, and add a few small ornaments (stars, rules, badges) that support, not decorate randomly. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Ornaments everywhere until the subject is lost.

**Source reel:** @charles.unemployed — One photo, five poster styles
(10 Dec 2026) https://www.instagram.com/reel/Dgxg-VrRDBA/

## 627 · Grainy gradient plus frosted card

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A grainy colour gradient and a frosted-glass card make it feel current.

**Best used on:** Posters, app promos, covers

**Copy-paste prompt (replace [BRACKETS]):** Give [poster] a grainy gradient background in [colours], place the photo or message on a frosted-glass card with a soft border, and keep one clear headline. Grain must not reduce text contrast. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Frosted card over a busy photo with unreadable text.

**Source reel:** @charles.unemployed — One photo, five poster styles
(10 Dec 2026) https://www.instagram.com/reel/Dgxg-VrRDBA/

## 628 · Cinematic moody grade

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Moody lighting plus one bright title colour reads as film poster.

**Best used on:** Posters, event graphics, covers

**Copy-paste prompt (replace [BRACKETS]):** Grade [photo] cinematically: deep shadows, controlled highlights, desaturated scene, and the title [title] in one bright colour as the only saturated element. Keep faces recognisable in the grade. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Crushing shadows until detail and faces disappear.

**Source reel:** @charles.unemployed — One photo, five poster styles
(10 Dec 2026) https://www.instagram.com/reel/Dgxg-VrRDBA/

## 629 · Y2K chrome and sparkles

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Chrome texture, sparkles and bubbly type for a deliberate throwback.

**Best used on:** Fashion, music, throwback campaigns

**Copy-paste prompt (replace [BRACKETS]):** Restyle [poster] Y2K: chrome/metallic title treatment, sparkle accents, bubbly rounded type for [title], pastel-to-silver palette. Keep the subject clear and check the throwback fits the brand's buyers. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Y2K styling on a brand that needs trust and clarity.

**Source reel:** @charles.unemployed — One photo, five poster styles
(10 Dec 2026) https://www.instagram.com/reel/Dgxg-VrRDBA/

## 630 · Brutalist B&W with one headline colour

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Black-and-white photo, repeated bold headline in one acid colour, bold shapes.

**Best used on:** Posters, gig graphics, editorial

**Copy-paste prompt (replace [BRACKETS]):** Make [poster] brutalist: photo in black and white, headline [word] repeated large in one bold colour, hard geometric shapes, small factual labels in a corner. Palette stays black, white and the one colour. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Repeating the headline until it stops being readable.

**Source reel:** @charles.unemployed — One photo, five poster styles
(10 Dec 2026) https://www.instagram.com/reel/Dgxg-VrRDBA/

## 631 · Numbers that do not jiggle

**Category:** @arshan.adili — Typography

**What it does (plain English):** Tabular numbers keep timers and prices still while they change.

**Best used on:** Timers, prices, dashboards, bids

**Copy-paste prompt (replace [BRACKETS]):** Set changing numbers in [app/site] in tabular figures so digits keep fixed width and columns never jiggle as values update. Test with a live timer or price and confirm nothing shifts sideways. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Proportional digits making a countdown dance.

**Source reel:** @arshan.adili — Premium text: five typography fixes
(24 Dec 2026) https://www.instagram.com/reel/DhV76v_uHz4/

## 632 · More line spacing

**Category:** @arshan.adili — Typography

**What it does (plain English):** A little more space between lines makes the same text feel premium.

**Best used on:** App screens, articles, cards

**Copy-paste prompt (replace [BRACKETS]):** Increase line-height in [text blocks] to about 1.5 for body text and 1.15-1.25 for headings, then re-check card heights and truncation. Breathing room is the upgrade; do not shrink the font to compensate. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Line spacing so loose paragraphs fall apart.

**Source reel:** @arshan.adili — Premium text: five typography fixes
(24 Dec 2026) https://www.instagram.com/reel/DhV76v_uHz4/

## 633 · No long sentences in all caps

**Category:** @arshan.adili — Typography

**What it does (plain English):** All caps is for short labels; sentences in caps feel like shouting and read slowly.

**Best used on:** App copy, banners, buttons

**Copy-paste prompt (replace [BRACKETS]):** Rewrite long all-caps sentences in [app] as sentence case, reserving all caps for short labels of two or three words with slight letter-spacing. Check legal and warning text still stands out through weight and placement. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Removing emphasis from warnings that genuinely need it.

**Source reel:** @arshan.adili — Premium text: five typography fixes
(24 Dec 2026) https://www.instagram.com/reel/DhV76v_uHz4/

## 634 · Sentence-case buttons

**Category:** @arshan.adili — Typography

**What it does (plain English):** Buttons in sentence case feel calmer and more premium than shouted caps.

**Best used on:** Buttons, CTAs, dialogs

**Copy-paste prompt (replace [BRACKETS]):** Set button labels in [app] in sentence case with a clear verb, e.g. [Save changes], keeping size and weight for prominence instead of capitals. Keep one primary button per screen. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Sentence case so quiet the primary action disappears.

**Source reel:** @arshan.adili — Premium text: five typography fixes
(24 Dec 2026) https://www.instagram.com/reel/DhV76v_uHz4/

## 635 · Text never touches the edge

**Category:** @arshan.adili — Typography

**What it does (plain English):** Consistent side padding is invisible when right and cheap when missing.

**Best used on:** App screens, cards, web sections

**Copy-paste prompt (replace [BRACKETS]):** Give every text block in [app/site] consistent side padding of at least [16-20px] and align it to the same grid as cards and buttons. Audit at 360px width for any text touching or nearly touching the screen edge. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Padding on some screens and flush text on others.

**Source reel:** @arshan.adili — Premium text: five typography fixes
(24 Dec 2026) https://www.instagram.com/reel/DhV76v_uHz4/

## 636 · Main button in thumb reach

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** The primary action belongs at the bottom where the thumb already is.

**Best used on:** Mobile apps, checkout, forms

**Copy-paste prompt (replace [BRACKETS]):** Move the main button in [mobile screen] to a sticky bottom bar within thumb reach, full-width or near it, at least 48px tall, clear of the home indicator. Secondary actions stay above or as text links. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Sticky bar covering the last form field or content.

**Source reel:** @arshan.adili — 10 more app UI design tips
(14 Dec 2026) https://www.instagram.com/reel/Dg9gpFSyS75/

## 637 · Clear button labels

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Say what it does: Save changes, not OK.

**Best used on:** Buttons, dialogs, settings

**Copy-paste prompt (replace [BRACKETS]):** Rename vague buttons in [app] to verb-plus-object labels that state the outcome, e.g. [Save changes], [Delete photo], [Send invoice]. A user should predict the result without reading surrounding text. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Labels so long they truncate on small screens.

**Source reel:** @arshan.adili — 10 more app UI design tips
(14 Dec 2026) https://www.instagram.com/reel/Dg9gpFSyS75/

## 638 · One main button per screen

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** One obvious primary action; everything else steps back.

**Best used on:** App screens, onboarding, checkout

**Copy-paste prompt (replace [BRACKETS]):** Audit [screen] so exactly one button is primary in style and position, with secondary actions as outline or text buttons. If two actions compete, split the screen or demote one. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Two filled buttons side by side, both shouting.

**Source reel:** @arshan.adili — 10 more app UI design tips
(14 Dec 2026) https://www.instagram.com/reel/Dg9gpFSyS75/

## 639 · Show the step: 1 of 3

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Visible progress makes multi-step flows feel shorter.

**Best used on:** Onboarding, checkout, wizards

**Copy-paste prompt (replace [BRACKETS]):** Show progress in [multi-step flow] as Step [1] of [3] plus a simple progress bar, updating on every step, with back navigation that keeps entered data. Never restart the count mid-flow. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Progress that goes backwards or resets without explanation.

**Source reel:** @arshan.adili — 10 more app UI design tips
(14 Dec 2026) https://www.instagram.com/reel/Dg9gpFSyS75/

## 640 · Price at the bottom

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Put the price where the decision is made, next to the action.

**Best used on:** Product screens, booking, checkout

**Copy-paste prompt (replace [BRACKETS]):** Place the total price in [screen] at the bottom beside the main action, updating live as options change, with taxes/fees included or clearly itemised. No surprise totals on the next screen. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A bottom price that excludes mandatory fees.

**Source reel:** @arshan.adili — 10 more app UI design tips
(14 Dec 2026) https://www.instagram.com/reel/Dg9gpFSyS75/

## 641 · Use the familiar date picker

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** The platform date picker people already know beats a custom invention.

**Best used on:** Booking, forms, scheduling

**Copy-paste prompt (replace [BRACKETS]):** Use the native/platform date picker in [form] with sensible min/max dates and the chosen date shown in plain words after selection. Custom calendars only when the task truly needs range or availability display. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A pretty custom picker that is slower and error-prone.

**Source reel:** @arshan.adili — 10 more app UI design tips
(14 Dec 2026) https://www.instagram.com/reel/Dg9gpFSyS75/

## 642 · Grey out, do not hide

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Locked items shown greyed teach what exists; hidden items teach nothing.

**Best used on:** Premium features, settings, menus

**Copy-paste prompt (replace [BRACKETS]):** Show locked or unavailable items in [app] greyed with a short reason and, where relevant, how to unlock, instead of hiding them. Keep them non-tappable but readable, and do not grey out text below readable contrast. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Greying so faint users cannot tell what is locked.

**Source reel:** @arshan.adili — 10 more app UI design tips
(14 Dec 2026) https://www.instagram.com/reel/Dg9gpFSyS75/

## 643 · Preview before posting

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Let people see exactly what will go out before it goes out.

**Best used on:** Posting, listings, emails

**Copy-paste prompt (replace [BRACKETS]):** Add a true preview step to [posting flow] showing the exact result as others will see it, with edit and post actions. The preview must use real data, not placeholder text. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A preview that differs from the published result.

**Source reel:** @arshan.adili — 10 more app UI design tips
(14 Dec 2026) https://www.instagram.com/reel/Dg9gpFSyS75/

## 644 · Live results as they type

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Results updating while typing feel instant and forgiving.

**Best used on:** Search, filters, forms

**Copy-paste prompt (replace [BRACKETS]):** Update [search/filter] results live as the user types, debounced briefly, with a clear count and an empty state that suggests fixes. Keep the input focused and never move it while typing. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Results flickering or the keyboard closing mid-type.

**Source reel:** @arshan.adili — 10 more app UI design tips
(14 Dec 2026) https://www.instagram.com/reel/Dg9gpFSyS75/

## 645 · Whole row tappable

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Make the entire row the target, not just the chevron or label.

**Best used on:** Lists, settings, menus

**Copy-paste prompt (replace [BRACKETS]):** Make each row in [list] fully tappable across its whole width and height (at least 48px), with a pressed state, instead of only the text or arrow. Keep destructive actions separate from the row tap. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Row tap and swipe actions triggering each other.

**Source reel:** @arshan.adili — 10 more app UI design tips
(14 Dec 2026) https://www.instagram.com/reel/Dg9gpFSyS75/

## 646 · Same or clearly different

**Category:** @arshan.adili — Design Details

**What it does (plain English):** Two sizes that are nearly equal look like an error; make them match or separate them.

**Best used on:** Type scales, icons, cards

**Copy-paste prompt (replace [BRACKETS]):** Audit [screen] for near-equal sizes: elements meant to match must match exactly, and elements meant to differ must differ clearly (at least about 25%). Fix the in-between values that read as mistakes. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Tweaking by 1-2px and calling it hierarchy.

**Source reel:** @arshan.adili — Almost the same size looks like a mistake
(12 Dec 2026) https://www.instagram.com/reel/Dg32NPfRzgl/

## 647 · Headings at least 1.5x body

**Category:** @arshan.adili — Design Details

**What it does (plain English):** A heading only slightly bigger than body text does not read as a heading.

**Best used on:** App screens, articles, dashboards

**Copy-paste prompt (replace [BRACKETS]):** Set headings in [screen] to at least 1.5x the body size, or compensate with clearly heavier weight and spacing, so hierarchy is obvious at a glance. Keep the scale consistent across screens. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Giant headings that push content off small screens.

**Source reel:** @arshan.adili — Almost the same size looks like a mistake
(12 Dec 2026) https://www.instagram.com/reel/Dg32NPfRzgl/

## 648 · Two greys: same or clearly apart

**Category:** @arshan.adili — Design Details

**What it does (plain English):** Near-identical greys look like a rendering bug; separate them or merge them.

**Best used on:** UI colour systems, text hierarchy

**Copy-paste prompt (replace [BRACKETS]):** Reduce [screen] to a small grey scale where each step is clearly apart (primary text, secondary text, borders/backgrounds), all meeting contrast needs. Merge greys that are almost the same. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Secondary grey so light it fails contrast on real screens.

**Source reel:** @arshan.adili — Almost the same size looks like a mistake
(12 Dec 2026) https://www.instagram.com/reel/Dg32NPfRzgl/

## 649 · Two corner sizes: same or clearly different

**Category:** @arshan.adili — Design Details

**What it does (plain English):** Almost-matching corner radii across cards and buttons look accidental.

**Best used on:** Cards, buttons, inputs, sheets

**Copy-paste prompt (replace [BRACKETS]):** Standardise corner radii in [app/site]: one radius for cards, one clearly different for buttons/inputs if needed, applied everywhere. Nested elements use a smaller radius than their container by the padding amount. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Every component inventing its own radius.

**Source reel:** @arshan.adili — Almost the same size looks like a mistake
(12 Dec 2026) https://www.instagram.com/reel/Dg32NPfRzgl/

## 650 · Icons same size or clearly bigger than text

**Category:** @arshan.adili — Design Details

**What it does (plain English):** An icon slightly larger than its label looks misaligned; match it or scale it up.

**Best used on:** Menus, lists, buttons

**Copy-paste prompt (replace [BRACKETS]):** Size icons next to text in [UI] either equal to the text's cap height or clearly larger with deliberate alignment, optically centred on the text line. Check every row at real size, not zoomed in. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Icons aligned to the text baseline instead of its optical centre.

**Source reel:** @arshan.adili — Almost the same size looks like a mistake
(12 Dec 2026) https://www.instagram.com/reel/Dg32NPfRzgl/

## 651 · Upscale prompt, clean result

**Category:** @theecommguy — AI prompting

**What it does (plain English):** Asking for a clean upscale of the original photo beats flashy AI effects that scream generated.

**Best used on:** Product photos, hero images

**Copy-paste prompt (replace [BRACKETS]):** Edit [original product photo] with one instruction: upscale it cleanly. Keep the product, label and colours exact, sharpen detail, remove noise, and use a plain [background]. No added glow, floating objects or invented text. Compare against the original at full size before publishing. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Upscaling that quietly redesigns the product or its label.

**Source reel:** @theecommguy — Brand-approved AI product visuals, not AI slop
(25 Oct 2026) https://www.instagram.com/reel/De7_Oxqtvxs/

## 652 · Studio-design product render

**Category:** @theecommguy — AI prompting

**What it does (plain English):** A tidy studio treatment makes a cluttered product collage look brand-approved.

**Best used on:** Shop product images, ads

**Copy-paste prompt (replace [BRACKETS]):** Restyle [product photo] as a studio design shot: product large and centred on a simple [surface/background], soft even light, one clear shadow, nothing else competing in frame. Keep packaging text exact and readable. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Studio look with warped labels or extra products appearing.

**Source reel:** @theecommguy — Brand-approved AI product visuals, not AI slop
(25 Oct 2026) https://www.instagram.com/reel/De7_Oxqtvxs/

## 653 · Soft and elegant scene

**Category:** @theecommguy — AI prompting

**What it does (plain English):** A calm, soft scene suits premium products better than a busy AI collage.

**Best used on:** Beauty, coffee, home and gift brands

**Copy-paste prompt (replace [BRACKETS]):** Place [product] in a soft, elegant scene: muted [palette], gentle window light, generous empty space, one or two props maximum. The product stays sharp and true to colour; the mood does the selling, not effects. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Soft focus over the product itself, so it looks blurry not premium.

**Source reel:** @theecommguy — Brand-approved AI product visuals, not AI slop
(25 Oct 2026) https://www.instagram.com/reel/De7_Oxqtvxs/

## 654 · Slop check before publishing

**Category:** @theecommguy — AI prompting

**What it does (plain English):** If the image looks generated at thumbnail size, customers feel it before they read anything.

**Best used on:** All AI product imagery

**Copy-paste prompt (replace [BRACKETS]):** Before publishing [AI image], run a slop check at thumbnail and full size: label text exact, hands/edges clean, no extra objects, colours true, one clear subject. If any check fails, regenerate simpler or use the original photo. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Publishing the flashiest version instead of the truest one.

**Source reel:** @theecommguy — Brand-approved AI product visuals, not AI slop
(25 Oct 2026) https://www.instagram.com/reel/De7_Oxqtvxs/

## 655 · Date every time-sensitive claim

**Category:** @theecommguy — SEO / AI visibility

**What it does (plain English):** AI systems favour content they can place in time; undated claims get skipped.

**Best used on:** Guides, pricing pages, service pages

**Copy-paste prompt (replace [BRACKETS]):** Add a visible date or year to every time-sensitive claim in [page] (prices, rules, statistics), and update it when the fact changes. Put the date next to the claim, not buried in a footer. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A fresh date on stale facts.

**Source reel:** @theecommguy — Make content citable by AI search
(26 Sep 2026) https://www.instagram.com/reel/DdwrlzAo5CE/

## 656 · Specific numbers, not vague claims

**Category:** @theecommguy — SEO / AI visibility

**What it does (plain English):** Exact figures are quotable; 'many customers' is not.

**Best used on:** Landing pages, case studies, FAQs

**Copy-paste prompt (replace [BRACKETS]):** Replace vague claims in [page] with specific true numbers: [count], [percentage], [timeframe]. Only use numbers you can prove, and say what they cover and over what period. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Invented precision that collapses under one question.

**Source reel:** @theecommguy — Make content citable by AI search
(26 Sep 2026) https://www.instagram.com/reel/DdwrlzAo5CE/

## 657 · Link the original source

**Category:** @theecommguy — SEO / AI visibility

**What it does (plain English):** Linking the primary source makes a fact checkable and citable.

**Best used on:** Blog posts, guides, research pages

**Copy-paste prompt (replace [BRACKETS]):** For every statistic or study mentioned in [page], link directly to the original source next to the claim, with the source name in the link text. Remove any stat you cannot source. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Linking a blog that links a blog that links the study.

**Source reel:** @theecommguy — Make content citable by AI search
(26 Sep 2026) https://www.instagram.com/reel/DdwrlzAo5CE/

## 658 · Descriptive headings that answer

**Category:** @theecommguy — SEO / AI visibility

**What it does (plain English):** A heading that states the section's answer helps both readers and AI extraction.

**Best used on:** Articles, service pages, help centres

**Copy-paste prompt (replace [BRACKETS]):** Rewrite headings in [page] so each one descriptively states what the section covers or answers, in plain words a customer would search. Keep one H1 and a logical heading order. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Keyword-stuffed headings no human would write.

**Source reel:** @theecommguy — Make content citable by AI search
(26 Sep 2026) https://www.instagram.com/reel/DdwrlzAo5CE/

## 659 · Define key terms once

**Category:** @theecommguy — SEO / AI visibility

**What it does (plain English):** Ambiguous terms get misquoted; a one-line definition fixes the meaning.

**Best used on:** Service pages, glossaries, technical guides

**Copy-paste prompt (replace [BRACKETS]):** Define each key term in [page] in one plain sentence at first use, then use it consistently. If a term has two meanings in your trade, say which one you mean. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Defining terms with more jargon.

**Source reel:** @theecommguy — Make content citable by AI search
(26 Sep 2026) https://www.instagram.com/reel/DdwrlzAo5CE/

## 660 · Name real products and platforms

**Category:** @theecommguy — SEO / AI visibility

**What it does (plain English):** Specific names match specific questions; generic descriptions match nothing.

**Best used on:** Guides, comparisons, service pages

**Copy-paste prompt (replace [BRACKETS]):** Name the actual [products/platforms/brands] in [page] instead of generic descriptions, where they are genuinely relevant. Keep comparisons fair and current, with dates. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Name-dropping tools you do not actually use.

**Source reel:** @theecommguy — Make content citable by AI search
(26 Sep 2026) https://www.instagram.com/reel/DdwrlzAo5CE/

## 661 · Statistics that support the point

**Category:** @theecommguy — SEO / AI visibility

**What it does (plain English):** One relevant, sourced statistic per section beats a wall of claims.

**Best used on:** Landing pages, articles, pitch pages

**Copy-paste prompt (replace [BRACKETS]):** Add one relevant statistic with its source to each main section of [page], placed beside the claim it supports. Cut statistics that decorate rather than prove. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Cherry-picked stats from a different market or decade.

**Source reel:** @theecommguy — Make content citable by AI search
(26 Sep 2026) https://www.instagram.com/reel/DdwrlzAo5CE/

## 662 · Concise lists AI can extract

**Category:** @theecommguy — SEO / AI visibility

**What it does (plain English):** Short, parallel lists are easy to scan, quote and cite.

**Best used on:** Guides, pricing, feature pages

**Copy-paste prompt (replace [BRACKETS]):** Turn dense paragraphs in [page] into concise lists where the content is genuinely list-shaped: parallel wording, one idea per item, no item longer than two lines. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Turning flowing explanation into bullet soup.

**Source reel:** @theecommguy — Make content citable by AI search
(26 Sep 2026) https://www.instagram.com/reel/DdwrlzAo5CE/

## 663 · Find your strongest pages first

**Category:** @theecommguy — SEO / AI visibility

**What it does (plain English):** Your homepage and best-sellers carry the authority other pages can borrow.

**Best used on:** SEO audits, shop homepages

**Copy-paste prompt (replace [BRACKETS]):** List the strongest pages on [site] by traffic and links (usually the homepage and best-selling product pages). These are the pages that can pass visibility to weaker ones through internal links. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Assuming the newest page is the strongest.

**Source reel:** @theecommguy — Page 2 to page 1 with homepage internal links
(15 Oct 2026) https://www.instagram.com/reel/DeiMi9LNvyb/

## 664 · Sort Search Console by position

**Category:** @theecommguy — SEO / AI visibility

**What it does (plain English):** Average position shows which pages are close enough to push onto page one.

**Best used on:** SEO audits, content sites

**Copy-paste prompt (replace [BRACKETS]):** In Google Search Console for [site], sort pages by average position and note the queries each page ranks for. Work from real position data, not guesses about what should rank. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Optimising for a query the page does not rank for at all.

**Source reel:** @theecommguy — Page 2 to page 1 with homepage internal links
(15 Oct 2026) https://www.instagram.com/reel/DeiMi9LNvyb/

## 665 · Target positions 8 to 20

**Category:** @theecommguy — SEO / AI visibility

**What it does (plain English):** Pages at the bottom of page one or top of page two need the smallest push.

**Best used on:** SEO, e-commerce category pages

**Copy-paste prompt (replace [BRACKETS]):** Shortlist [site] pages ranking around positions 8-20 for a query with real demand. These near-miss pages get internal links and small improvements before any brand-new content. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Spending effort on position 60 pages with no demand.

**Source reel:** @theecommguy — Page 2 to page 1 with homepage internal links
(15 Oct 2026) https://www.instagram.com/reel/DeiMi9LNvyb/

## 666 · Link near-miss pages from the homepage

**Category:** @theecommguy — SEO / AI visibility

**What it does (plain English):** A relevant homepage link lends authority and discoverability to a near-miss page.

**Best used on:** Homepages, category hubs

**Copy-paste prompt (replace [BRACKETS]):** Add natural, relevant links from [homepage/strong page] to each near-miss page [pages], with descriptive anchor text inside real sections (shop-by, guides, featured), not a hidden link dump. Re-check positions after a few weeks. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Stuffing twenty unrelated links into the footer.

**Source reel:** @theecommguy — Page 2 to page 1 with homepage internal links
(15 Oct 2026) https://www.instagram.com/reel/DeiMi9LNvyb/

## 667 · One page per person and occasion

**Category:** @theecommguy — SEO / AI visibility

**What it does (plain English):** A page for a specific buyer on a specific occasion matches how people actually search.

**Best used on:** Gift shops, service businesses, e-commerce

**Copy-paste prompt (replace [BRACKETS]):** Create a curated page on [site] for [person] + [occasion] (for example last-minute gifts, gifts for him, gifts for her) with a hand-picked selection, not the whole catalogue. One clear intent per page. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Near-duplicate pages that differ only in the title.

**Source reel:** @theecommguy — Curated occasion pages that rank and get cited
(5 Oct 2026) https://www.instagram.com/reel/DeITpVFt4u0/

## 668 · Rich text around the selection

**Category:** @theecommguy — SEO / AI visibility

**What it does (plain English):** The words around the products are what search and AI systems read and cite.

**Best used on:** Collection and gift pages

**Copy-paste prompt (replace [BRACKETS]):** Write genuinely useful text on [curated page]: who it is for, how to choose, price ranges, delivery cut-offs with dates. Keep it specific and true; update seasonal details every year. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Thin pages with twelve products and one sentence.

**Source reel:** @theecommguy — Curated occasion pages that rank and get cited
(5 Oct 2026) https://www.instagram.com/reel/DeITpVFt4u0/

## 669 · Seasonal pages kept current

**Category:** @theecommguy — SEO / AI visibility

**What it does (plain English):** A last-minute page with last year's dates loses trust and rankings.

**Best used on:** Seasonal campaigns, gift guides

**Copy-paste prompt (replace [BRACKETS]):** Keep [seasonal page] live year-round at the same URL, refreshing products, prices and cut-off dates each season. Note the current year in the page where it matters. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Deleting and recreating the page every year, losing its history.

**Source reel:** @theecommguy — Curated occasion pages that rank and get cited
(5 Oct 2026) https://www.instagram.com/reel/DeITpVFt4u0/

## 670 · Curated, not everything

**Category:** @theecommguy — SEO / AI visibility

**What it does (plain English):** A short, chosen list reads as advice; the full catalogue reads as a warehouse.

**Best used on:** Gift guides, bundles, service packages

**Copy-paste prompt (replace [BRACKETS]):** Curate [page] down to the strongest [8-12] options with a one-line reason for each pick. Link onward to the full range for people who want more. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Calling a page curated when it lists everything.

**Source reel:** @theecommguy — Curated occasion pages that rank and get cited
(5 Oct 2026) https://www.instagram.com/reel/DeITpVFt4u0/

## 671 · Warm gradient: peach, coral, rust

**Category:** @charles.unemployed — Colour palettes

**What it does (plain English):** Red-to-orange blends read warm and appetising; good for food, bakery and friendly brands.

**Best used on:** Brand heroes, posters, packaging

**Copy-paste prompt (replace [BRACKETS]):** Build the gradient in [hero/poster] from peach #FFC6A8 through coral #FF7F5B to rust #C13B1E, blending out of a pale cream base. Keep text on the pale or rust end for contrast, never mid-coral. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Warm gradient behind white body text that fails contrast.

**Source reel:** @charles.unemployed — Pick your gradient by brand feeling
(25 Dec 2026) https://www.instagram.com/reel/DhYOXHURKHe/

## 672 · Trustworthy gradient: turquoise, teal, navy

**Category:** @charles.unemployed — Colour palettes

**What it does (plain English):** Blues read reliable; a teal-to-navy blend suits finance, health and tech services.

**Best used on:** Finance, SaaS, service heroes

**Copy-paste prompt (replace [BRACKETS]):** Build the gradient in [hero] from turquoise #30D5C8 through teal #00877B to navy #002244, starting from a pale mint base. Put headlines on the navy end in white, or on the pale base in navy. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Bright turquoise everywhere until it stops feeling trustworthy.

**Source reel:** @charles.unemployed — Pick your gradient by brand feeling
(25 Dec 2026) https://www.instagram.com/reel/DhYOXHURKHe/

## 673 · Expensive gradient: oatmeal, taupe, charcoal

**Category:** @charles.unemployed — Colour palettes

**What it does (plain English):** Muted neutrals read luxury because they refuse to shout.

**Best used on:** Premium brands, hotels, fashion, portfolios

**Copy-paste prompt (replace [BRACKETS]):** Build the gradient in [hero/poster] from oatmeal #E5D8C8 through taupe #A99A8C to charcoal #3A3732, on an ivory base. Pair with generous spacing and restrained type; saturation would break the effect. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Adding a bright accent colour that cheapens the palette.

**Source reel:** @charles.unemployed — Pick your gradient by brand feeling
(25 Dec 2026) https://www.instagram.com/reel/DhYOXHURKHe/

## 674 · Futuristic gradient: sky, lilac, electric blue

**Category:** @charles.unemployed — Colour palettes

**What it does (plain English):** Saturated cool colours suit a brand selling the new.

**Best used on:** Tech launches, apps, event graphics

**Copy-paste prompt (replace [BRACKETS]):** Build the gradient in [hero] from sky blue #87CEEB through lilac #C8A2C8 to electric blue #2665FF, out of a pale ice base. Use it for the hero moment only, then calm neutrals for reading areas. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Futuristic gradient on every section until nothing stands out.

**Source reel:** @charles.unemployed — Pick your gradient by brand feeling
(25 Dec 2026) https://www.instagram.com/reel/DhYOXHURKHe/

## 675 · Hide the action where the content starts

**Category:** @charles.unemployed — App UI / UX

**What it does (plain English):** New items arrive at the top, so the refresh gesture lives at the top too.

**Best used on:** Feeds, inboxes, timelines

**Copy-paste prompt (replace [BRACKETS]):** Place the refresh affordance in [feed] where new content appears: pull down at the top to refresh, with a visible indicator while loading. Keep a button or menu alternative for people who never learn the gesture. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Gesture-only refresh with no discoverable fallback.

**Source reel:** @charles.unemployed — Pull to refresh: design lore
(25 Dec 2026) https://www.instagram.com/reel/DhYORXMxTYp/

## 676 · Remove the second step

**Category:** @charles.unemployed — App UI / UX

**What it does (plain English):** Pull, stop, lift, tap became just pull: deleting a step created the standard.

**Best used on:** App interactions, forms, checkout

**Copy-paste prompt (replace [BRACKETS]):** Audit [flow] for two-step actions that can become one: if the first gesture already shows intent, let releasing complete it. Keep confirmation only for destructive or paid actions. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Removing confirmation from delete or payment.

**Source reel:** @charles.unemployed — Pull to refresh: design lore
(25 Dec 2026) https://www.instagram.com/reel/DhYORXMxTYp/

## 677 · Design for the crowded corner

**Category:** @charles.unemployed — App UI / UX

**What it does (plain English):** When both top corners were taken, the solution went above the content instead.

**Best used on:** Mobile headers, toolbars

**Copy-paste prompt (replace [BRACKETS]):** When [mobile header] corners are full, do not squeeze in another icon. Move the action into the content flow, a bottom bar, or behind one clear menu, and test at the smallest phone width. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Five tiny icons fighting in one header row.

**Source reel:** @charles.unemployed — Pull to refresh: design lore
(25 Dec 2026) https://www.instagram.com/reel/DhYORXMxTYp/

## 678 · Let habits carry the interface

**Category:** @charles.unemployed — App UI / UX

**What it does (plain English):** A gesture people already know needs no tutorial; borrow it instead of inventing one.

**Best used on:** Apps, web apps, dashboards

**Copy-paste prompt (replace [BRACKETS]):** In [app], reuse platform habits (pull to refresh, swipe back, long-press menus) exactly as users expect, with the same feedback. Spend novelty on your product, not on re-teaching basics. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A custom gesture that fights the platform one.

**Source reel:** @charles.unemployed — Pull to refresh: design lore
(25 Dec 2026) https://www.instagram.com/reel/DhYORXMxTYp/

## 679 · Cybersigilism

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Sharp black sigil-like graphics: aggressive, tribal-tech energy for music and streetwear.

**Best used on:** Music, fashion, gaming graphics

**Copy-paste prompt (replace [BRACKETS]):** Restyle [poster/cover] as cybersigilism: sharp black sigil shapes and spiked linework on a stark ground, one subject, minimal text in a matching sharp face. Check it still reads at thumbnail size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Sigils so dense the title disappears.

**Source reel:** @charles.unemployed — 10 niche aesthetics for moodboards
(13 Dec 2026) https://www.instagram.com/reel/Dg5T73NSS5e/

## 680 · Neo-Y2K

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Blue chrome and early-2000s tech optimism, updated rather than copied.

**Best used on:** Tech, fashion, throwback campaigns

**Copy-paste prompt (replace [BRACKETS]):** Restyle [graphic] neo-Y2K: blue chrome shapes, glossy highlights, early-2000s interface hints, clean modern layout underneath. Keep one focal object and readable type. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Copying 2001 clutter instead of its optimism.

**Source reel:** @charles.unemployed — 10 niche aesthetics for moodboards
(13 Dec 2026) https://www.instagram.com/reel/Dg5T73NSS5e/

## 681 · Hard tech

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Industrial, mechanical product renders with engineered detail.

**Best used on:** Hardware, tools, industrial brands

**Copy-paste prompt (replace [BRACKETS]):** Present [product] as hard tech: precise mechanical rendering, machined materials, technical labels and measurements, dark controlled background. Detail must be accurate, not decorative noise. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fake technical labels with wrong or nonsense specs.

**Source reel:** @charles.unemployed — 10 niche aesthetics for moodboards
(13 Dec 2026) https://www.instagram.com/reel/Dg5T73NSS5e/

## 682 · Webcore

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Retro desktop windows and early-web interfaces as deliberate nostalgia.

**Best used on:** Internet culture, apps, editorial

**Copy-paste prompt (replace [BRACKETS]):** Restyle [graphic] as webcore: retro window frames, pixel icons, old-OS chrome around modern content. Keep the actual message readable outside the nostalgia frame. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Real UI that behaves like a 1998 desktop by accident.

**Source reel:** @charles.unemployed — 10 niche aesthetics for moodboards
(13 Dec 2026) https://www.instagram.com/reel/Dg5T73NSS5e/

## 683 · Space age

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Astronauts, planets and vintage stamps: optimistic retro-futurism.

**Best used on:** Events, education, editorial posters

**Copy-paste prompt (replace [BRACKETS]):** Restyle [poster] space-age: vintage astronaut/planet imagery, stamp-like framing, period type, limited retro palette. Credit or licence any archival imagery used. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Using copyrighted vintage art without checking rights.

**Source reel:** @charles.unemployed — 10 niche aesthetics for moodboards
(13 Dec 2026) https://www.instagram.com/reel/Dg5T73NSS5e/

## 684 · Tech spec aesthetic

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Minimal technical posters: diagrams, specs and whitespace as the design.

**Best used on:** Product launches, engineering brands

**Copy-paste prompt (replace [BRACKETS]):** Lay out [poster/page] as a tech-spec sheet: product large, callout lines to true specifications, mono labels, generous whitespace, one accent colour. Every spec shown must be real. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Invented specifications for visual balance.

**Source reel:** @charles.unemployed — 10 niche aesthetics for moodboards
(13 Dec 2026) https://www.instagram.com/reel/Dg5T73NSS5e/

## 685 · Cyber angel

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Glowing winged figures and soft light: ethereal meets digital.

**Best used on:** Music, beauty, fantasy brands

**Copy-paste prompt (replace [BRACKETS]):** Restyle [graphic] cyber-angel: luminous winged figure, soft glow, pale palette with one bright accent, dreamy type. Keep faces and hands clean at full size if AI-generated. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Glow so strong the subject washes out.

**Source reel:** @charles.unemployed — 10 niche aesthetics for moodboards
(13 Dec 2026) https://www.instagram.com/reel/Dg5T73NSS5e/

## 686 · Heisei retro

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Cute Japanese retro objects and rooms: warm, playful nostalgia.

**Best used on:** Lifestyle, stationery, youth brands

**Copy-paste prompt (replace [BRACKETS]):** Restyle [graphic] Heisei-retro: cute period objects, warm film colours, playful rounded type, cosy clutter kept tidy. Borrow the mood, not another brand's characters. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Using licensed characters you do not own.

**Source reel:** @charles.unemployed — 10 niche aesthetics for moodboards
(13 Dec 2026) https://www.instagram.com/reel/Dg5T73NSS5e/

## 687 · Ethereal

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Dreamy forest light and soft beams: calm, spiritual, premium.

**Best used on:** Wellness, retreats, fragrance

**Copy-paste prompt (replace [BRACKETS]):** Restyle [hero/poster] ethereal: soft natural light beams, misty greens or pale golds, slow spacious composition, light elegant type with strong contrast where text sits. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Pale text on pale light that nobody can read.

**Source reel:** @charles.unemployed — 10 niche aesthetics for moodboards
(13 Dec 2026) https://www.instagram.com/reel/Dg5T73NSS5e/

## 688 · Shibuya punk

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Vibrant Tokyo street fashion energy: colour, layers, attitude.

**Best used on:** Fashion, music, youth campaigns

**Copy-paste prompt (replace [BRACKETS]):** Restyle [graphic] Shibuya-punk: saturated street colours, layered fashion imagery, bold mixed type, controlled chaos with one clear focal point. Preview at feed size before posting. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Chaos with no focal point and unreadable title.

**Source reel:** @charles.unemployed — 10 niche aesthetics for moodboards
(13 Dec 2026) https://www.instagram.com/reel/Dg5T73NSS5e/

## 689 · API: asking another app

**Category:** @arshan.adili — AI prompting

**What it does (plain English):** An API is how your app asks another service for something, like weather or payments.

**Best used on:** Working with AI builders, integrations

**Copy-paste prompt (replace [BRACKETS]):** When asking [AI builder] for an integration, say: connect [app] to [service] via its API to fetch [data] when [event]. Show a loading state, an error message if the service is down, and never expose secret keys in front-end code. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Pasting a secret API key into public code.

**Source reel:** @arshan.adili — Vibe coder vocab, episode 1: five words
(25 Dec 2026) https://www.instagram.com/reel/DhYpes4SXTT/

## 690 · Database: where the app keeps its stuff

**Category:** @arshan.adili — AI prompting

**What it does (plain English):** Records like bookings and users live in a database, not in the page.

**Best used on:** App planning, AI builders

**Copy-paste prompt (replace [BRACKETS]):** Tell [AI builder] exactly what [app] must store in its database: [records and fields], who can see each record, and what happens on delete. Ask for a backup/export path before launch. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Storing real customer data with no access rules.

**Source reel:** @arshan.adili — Vibe coder vocab, episode 1: five words
(25 Dec 2026) https://www.instagram.com/reel/DhYpes4SXTT/

## 691 · Backend: the part nobody sees

**Category:** @arshan.adili — AI prompting

**What it does (plain English):** Payments, holding seats and sending emails happen behind the screen.

**Best used on:** App planning, quoting app work

**Copy-paste prompt (replace [BRACKETS]):** List the backend jobs for [app] separately from screens: [payments, emails, holds, permissions]. Ask [AI builder] to confirm each job runs server-side and cannot be faked from the browser. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Trusting the browser to confirm payment.

**Source reel:** @arshan.adili — Vibe coder vocab, episode 1: five words
(25 Dec 2026) https://www.instagram.com/reel/DhYpes4SXTT/

## 692 · Frontend: the part they tap

**Category:** @arshan.adili — AI prompting

**What it does (plain English):** The frontend is every screen, button and state the user touches.

**Best used on:** App planning, design briefs

**Copy-paste prompt (replace [BRACKETS]):** Brief the frontend of [app] screen by screen: [screens], the one main action per screen, empty/loading/error states, and 360px mobile layout first. Screens without states are unfinished. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Designing only the happy-path screen.

**Source reel:** @arshan.adili — Vibe coder vocab, episode 1: five words
(25 Dec 2026) https://www.instagram.com/reel/DhYpes4SXTT/

## 693 · Deploy: putting the latest version live

**Category:** @arshan.adili — AI prompting

**What it does (plain English):** Deploying publishes the built, tested version to real users.

**Best used on:** App launches, website updates

**Copy-paste prompt (replace [BRACKETS]):** Before deploying [app/site], run a checklist: test on a real phone, check forms and payments end to end, confirm backups, then deploy and re-check the live version. Keep the previous version restorable. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Deploying untested on a Friday night with no rollback.

**Source reel:** @arshan.adili — Vibe coder vocab, episode 1: five words
(25 Dec 2026) https://www.instagram.com/reel/DhYpes4SXTT/

## 694 · Handoff: the goal

**Category:** @arshan.adili — AI prompting

**What it does (plain English):** One line stating what done looks like stops the next session drifting.

**Best used on:** AI coding sessions, team handovers

**Copy-paste prompt (replace [BRACKETS]):** Start [HANDOFF.md] with the goal in one sentence: what is being built or fixed, for whom, and what success looks like. Everything else in the file serves that line. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A handoff that is only a chat transcript dump.

**Source reel:** @arshan.adili — What goes in a handoff file
(7 Dec 2026) https://www.instagram.com/reel/DgrNQErOlhK/

## 695 · Handoff: where things stand

**Category:** @arshan.adili — AI prompting

**What it does (plain English):** Current state, honestly stated, is what the next session actually needs.

**Best used on:** AI coding sessions, project handovers

**Copy-paste prompt (replace [BRACKETS]):** In [HANDOFF.md], state where things stand right now: what works, what is half-done, what is untouched, with dates. Mark guesses as guesses. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Writing 'almost done' when nothing is verified.

**Source reel:** @arshan.adili — What goes in a handoff file
(7 Dec 2026) https://www.instagram.com/reel/DgrNQErOlhK/

## 696 · Handoff: files involved

**Category:** @arshan.adili — AI prompting

**What it does (plain English):** Naming the exact files saves the next session from searching the whole project.

**Best used on:** AI coding sessions, debugging

**Copy-paste prompt (replace [BRACKETS]):** List the files involved in [task] with one line each on why they matter, including config and data files. Note any file that must not be changed. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Listing folders instead of the specific files.

**Source reel:** @arshan.adili — What goes in a handoff file
(7 Dec 2026) https://www.instagram.com/reel/DgrNQErOlhK/

## 697 · Handoff: what changed

**Category:** @arshan.adili — AI prompting

**What it does (plain English):** A short change list prevents re-doing or undoing finished work.

**Best used on:** AI coding sessions, releases

**Copy-paste prompt (replace [BRACKETS]):** Record what changed in [HANDOFF.md]: each change, where, and how it was verified. Separate verified changes from unverified ones. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Claiming a fix works because the code looks right.

**Source reel:** @arshan.adili — What goes in a handoff file
(7 Dec 2026) https://www.instagram.com/reel/DgrNQErOlhK/

## 698 · Handoff: what failed and why

**Category:** @arshan.adili — AI prompting

**What it does (plain English):** Failed attempts are gold: they stop the next session repeating them.

**Best used on:** AI coding sessions, debugging

**Copy-paste prompt (replace [BRACKETS]):** Write what failed in [task] and why, including error messages and dead ends already tried. Add 'do not repeat' notes where a path is proven wrong. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hiding failures to look competent.

**Source reel:** @arshan.adili — What goes in a handoff file
(7 Dec 2026) https://www.instagram.com/reel/DgrNQErOlhK/

## 699 · Handoff: the next step

**Category:** @arshan.adili — AI prompting

**What it does (plain English):** One clear next step lets a fresh session start immediately.

**Best used on:** AI coding sessions, team handovers

**Copy-paste prompt (replace [BRACKETS]):** End [HANDOFF.md] with the single next step, small enough to start at once, plus how to verify it. Then a fresh chat can be told: read the handoff file and continue from the next step. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Five competing next steps with no order.

**Source reel:** @arshan.adili — What goes in a handoff file
(7 Dec 2026) https://www.instagram.com/reel/DgrNQErOlhK/

## 700 · Labels above fields, never vanishing

**Category:** @arshan.adili — Forms / UX

**What it does (plain English):** Placeholder labels disappear when typing, and users forget what the field was.

**Best used on:** Signup, checkout and contact forms

**Copy-paste prompt (replace [BRACKETS]):** Rewrite [form] so every field has a permanent label above it that never disappears. Placeholders may show an example format only, never the label itself. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Grey placeholder text as the only label.

**Source reel:** @arshan.adili — One of these signup forms is AI slop
(11 Dec 2026) https://www.instagram.com/reel/Dg0gIq1SISJ/

## 701 · Validate as they type

**Category:** @arshan.adili — Forms / UX

**What it does (plain English):** Checking each field when it is filled beats a wall of errors after submit.

**Best used on:** Signup, checkout, booking forms

**Copy-paste prompt (replace [BRACKETS]):** Validate each field in [form] as the user completes it: a clear tick or message beside the field, in plain words, without moving the layout. Final submit re-checks everything server-side too. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Red errors while the user is still mid-typing.

**Source reel:** @arshan.adili — One of these signup forms is AI slop
(11 Dec 2026) https://www.instagram.com/reel/Dg0gIq1SISJ/

## 702 · Errors next to the field

**Category:** @arshan.adili — Forms / UX

**What it does (plain English):** An error at the top of the page makes users hunt for the problem.

**Best used on:** All forms

**Copy-paste prompt (replace [BRACKETS]):** Show each error in [form] directly beside its field, saying what is wrong and how to fix it, and move focus to the first problem on submit. Keep entered data intact. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Clearing the whole form after one mistake.

**Source reel:** @arshan.adili — One of these signup forms is AI slop
(11 Dec 2026) https://www.instagram.com/reel/Dg0gIq1SISJ/

## 703 · One fix prompt for the whole form

**Category:** @arshan.adili — Forms / UX

**What it does (plain English):** A single precise prompt can rewrite a slop form into a usable one.

**Best used on:** AI-built forms and landing pages

**Copy-paste prompt (replace [BRACKETS]):** Ask [AI builder]: rewrite my signup form so every field has a label above it that never disappears, each field is checked the moment it is filled, and errors show next to the field while people type, not after submit. Keep [fields] and the submit destination unchanged. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Asking for a prettier form instead of a usable one.

**Source reel:** @arshan.adili — One of these signup forms is AI slop
(11 Dec 2026) https://www.instagram.com/reel/Dg0gIq1SISJ/

## 704 · Vault pop-up: typing turns the lock

**Category:** @theecommguy — E-commerce / Pop-ups

**What it does (plain English):** Each character typed rotates a vault dial; a valid email opens it onto the real offer.

**Best used on:** Email capture, first-order discount

**Copy-paste prompt (replace [BRACKETS]):** Build an email pop-up for [shop] shaped as a vault: every character typed in the email field rotates the dial a step, and a valid address opens the door to reveal [real offer]. Show the offer terms in plain text too, keep a clear close button, and never show it more than once per visitor. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fake urgency or an offer that does not exist.

**Source reel:** @theecommguy — Ten email pop-ups that earn the signup (26 Dec 2026) https://www.instagram.com/reel/DhbPAFVi0WA/

## 705 · Melting-price pop-up

**Category:** @theecommguy — E-commerce / Pop-ups

**What it does (plain English):** The old price visibly melts away as the visitor types, landing on the lower real price.

**Best used on:** Sale capture, product pages

**Copy-paste prompt (replace [BRACKETS]):** Build a pop-up for [product] where typing an email melts the [old price] down to the [real new price], digits softening and settling. State both prices as readable text, send the code by email as promised, and keep the close control obvious. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Melting to a price checkout will not honour.

**Source reel:** @theecommguy — Ten email pop-ups that earn the signup (26 Dec 2026) https://www.instagram.com/reel/DhbPAFVi0WA/

## 706 · Light-switch offer pop-up

**Category:** @theecommguy — E-commerce / Pop-ups

**What it does (plain English):** Flipping a switch lights the offer up in neon after signup.

**Best used on:** Free-shipping capture, dark hero sections

**Copy-paste prompt (replace [BRACKETS]):** Build a pop-up for [shop] with a physical light switch: entering an email and flipping it lights [real offer] in neon. The switch must work by keyboard, the offer must read clearly with the glow off, and reduced-motion users get a simple fade. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Glow so strong the offer text is unreadable.

**Source reel:** @theecommguy — Ten email pop-ups that earn the signup (26 Dec 2026) https://www.instagram.com/reel/DhbPAFVi0WA/

## 707 · Scratch-card pop-up

**Category:** @theecommguy — E-commerce / Pop-ups

**What it does (plain English):** Scratching foil with finger or cursor reveals the discount before claiming it.

**Best used on:** Promotions, seasonal campaigns

**Copy-paste prompt (replace [BRACKETS]):** Build a scratch-card email pop-up for [campaign]: visitors scratch the foil to reveal [real discount], then claim it with their email. Provide a tap-to-reveal alternative for keyboard and reduced-motion users, and show the expiry date in plain text. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Randomised prizes with undisclosed odds or terms.

**Source reel:** @theecommguy — Ten email pop-ups that earn the signup (26 Dec 2026) https://www.instagram.com/reel/DhbPAFVi0WA/

## 708 · Wax-seal private-offer pop-up

**Category:** @theecommguy — E-commerce / Pop-ups

**What it does (plain English):** Breaking a wax seal on an envelope reveals a private offer inside.

**Best used on:** VIP lists, launches, premium brands

**Copy-paste prompt (replace [BRACKETS]):** Build an envelope pop-up for [brand]: cracking the wax seal opens a private offer card, claimed with an email address. Keep the seal break under 600ms, label the button in words as well as imagery, and make closing effortless. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Calling an offer private when everyone gets it.

**Source reel:** @theecommguy — Ten email pop-ups that earn the signup (26 Dec 2026) https://www.instagram.com/reel/DhbPAFVi0WA/

## 709 · Golden-ticket early-access pop-up

**Category:** @theecommguy — E-commerce / Pop-ups

**What it does (plain English):** Dragging a golden ticket out of its slot earns early access.

**Best used on:** Product drops, waitlists, launches

**Copy-paste prompt (replace [BRACKETS]):** Build a golden-ticket pop-up for [launch]: dragging the ticket out (or tapping it) opens early-access signup by email. State exactly what early access means and when, and give non-drag users an identical button. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Early access that is not actually earlier.

**Source reel:** @theecommguy — Ten email pop-ups that earn the signup (26 Dec 2026) https://www.instagram.com/reel/DhbPAFVi0WA/

## 710 · Mystery-gift pop-up

**Category:** @theecommguy — E-commerce / Pop-ups

**What it does (plain English):** Picking one gift box and entering an email blows the lid off the reward.

**Best used on:** Promotions, gamified capture

**Copy-paste prompt (replace [BRACKETS]):** Build a mystery-gift pop-up for [shop]: the visitor picks one of [3] boxes, enters an email, and the lid opens on [real reward]. Every box must contain a stated real reward, with terms visible before signup. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Empty boxes or rewards smaller than implied.

**Source reel:** @theecommguy — Ten email pop-ups that earn the signup (26 Dec 2026) https://www.instagram.com/reel/DhbPAFVi0WA/

## 711 · Paper-plane form flight

**Category:** @theecommguy — E-commerce / Pop-ups

**What it does (plain English):** On send, the form folds into a paper plane and flies to an inbox icon with the code.

**Best used on:** Newsletter signup, contact forms

**Copy-paste prompt (replace [BRACKETS]):** Animate the [newsletter form] success state: on send the card folds into a paper plane, flies to an inbox icon, and lands showing [code] plus a plain-text confirmation. Keep the code copyable as text and skip the flight for reduced-motion users. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hiding the code inside the animation only.

**Source reel:** @theecommguy — Ten email pop-ups that earn the signup (26 Dec 2026) https://www.instagram.com/reel/DhbPAFVi0WA/

## 712 · Instant-photo developing pop-up

**Category:** @theecommguy — E-commerce / Pop-ups

**What it does (plain English):** Each letter typed develops a Polaroid-style photo of the new drop.

**Best used on:** New-drop teasers, lookbooks

**Copy-paste prompt (replace [BRACKETS]):** Build a pop-up for [drop] where typing an email gradually develops an instant photo of the product, fully clear on a valid address. Add alt text describing the product and a text summary so nobody needs the image to decide. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Teasing a product that will not launch as shown.

**Source reel:** @theecommguy — Ten email pop-ups that earn the signup (26 Dec 2026) https://www.instagram.com/reel/DhbPAFVi0WA/

## 713 · Choose-your-reward slider pop-up

**Category:** @theecommguy — E-commerce / Pop-ups

**What it does (plain English):** A slider lets the visitor pick their reward before claiming it with email.

**Best used on:** Capture where two offers compete

**Copy-paste prompt (replace [BRACKETS]):** Build a pop-up for [shop] with a slider between [offer A] and [offer B]: the visitor chooses, then claims with email. Both offers must be real, the chosen one must be the one emailed, and the slider needs keyboard arrows and a text label. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Defaulting people into the worse offer silently.

**Source reel:** @theecommguy — Ten email pop-ups that earn the signup (26 Dec 2026) https://www.instagram.com/reel/DhbPAFVi0WA/

## 714 · One bold instruction, full creative control

**Category:** @theecommguy — AI workflow / Video

**What it does (plain English):** Giving an AI editor one clear creative brief instead of micromanaging every cut.

**Best used on:** AI video edits, creative experiments

**Copy-paste prompt (replace [BRACKETS]):** Brief [AI editor] on [raw footage] with one bold instruction, [creative goal], plus hard limits: length, captions, brand colours, and anything that must not appear. Ask for the edit and a short list of choices it made, then review before publishing. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** No limits at all on client or brand work.

**Source reel:** @theecommguy — Handing a whole video edit to Claude (23 Oct 2026) https://www.instagram.com/reel/De2sOzst03G/

## 715 · Terminal-log overlay as storytelling

**Category:** @theecommguy — AI workflow / Video

**What it does (plain English):** A live command log in the corner shows the AI thinking while it edits.

**Best used on:** Build-in-public videos, product demos

**Copy-paste prompt (replace [BRACKETS]):** Add a terminal-style overlay to [video/page] that logs each step as it happens, in short plain commands a viewer can follow. Keep it in a corner, never over faces or captions, and make the same log available as text afterwards. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fake log lines that do not match what happened.

**Source reel:** @theecommguy — Handing a whole video edit to Claude (23 Oct 2026) https://www.instagram.com/reel/De2sOzst03G/

## 716 · Glitch, zoom and grade as punctuation

**Category:** @theecommguy — AI workflow / Video

**What it does (plain English):** Short effects mark beats in a talking video instead of decorating everything.

**Best used on:** Short-form video, launch clips

**Copy-paste prompt (replace [BRACKETS]):** Edit [talking video] with effects only on beats: a quick zoom on the key line, a brief glitch on the twist, a grade change for the closing section. Captions stay readable throughout and effects stop if the viewer prefers reduced motion. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Effects on every sentence until nothing stands out.

**Source reel:** @theecommguy — Handing a whole video edit to Claude (23 Oct 2026) https://www.instagram.com/reel/De2sOzst03G/

## 717 · Slit-scan and clone-grid moments

**Category:** @theecommguy — AI workflow / Video

**What it does (plain English):** One impossible visual moment makes a simple video memorable.

**Best used on:** Hero videos, social clips

**Copy-paste prompt (replace [BRACKETS]):** Give [video] one signature moment: a slit-scan stretch or a clone grid of the subject, held under two seconds, then back to clean footage. Use it once, keep captions clear of it, and provide a calm version for reduced-motion viewers. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Repeating the trick until it reads as a filter.

**Source reel:** @theecommguy — Handing a whole video edit to Claude (23 Oct 2026) https://www.instagram.com/reel/De2sOzst03G/

## 718 · Post the experiment as-is, honestly

**Category:** @theecommguy — AI workflow / Video

**What it does (plain English):** Publishing the AI result unchanged, labelled as an experiment, builds trust.

**Best used on:** Creator content, AI experiments

**Copy-paste prompt (replace [BRACKETS]):** Run [AI experiment] in public: state the rules before the result, publish the output unchanged, and label clearly what the AI made. Report what worked and what failed in plain words; never quietly fix the result and still call it untouched. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Secretly editing the result before claiming it is raw.

**Source reel:** @theecommguy — Handing a whole video edit to Claude (23 Oct 2026) https://www.instagram.com/reel/De2sOzst03G/

## 719 · Copy visual style onto a new product

**Category:** @theecommguy — Brand visuals

**What it does (plain English):** Sampling one product's colours and graphics and applying them to a plain shape keeps a range on-brand.

**Best used on:** Product mockups, range extensions

**Copy-paste prompt (replace [BRACKETS]):** Take the visual style of [hero product photo] — palette, label layout, typography feel — and apply it to [plain product shape] for a mockup. Keep the new product's shape and name exact, then check colours and label text at full size before showing anyone. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Copying another brand's trade dress for real products.

**Source reel:** @theecommguy — Copy a brand visual style onto new products (14 Oct 2026) https://www.instagram.com/reel/DefbYxdiVod/

## 720 · One style, whole product family

**Category:** @theecommguy — Brand visuals

**What it does (plain English):** Applying the same sampled style across several shapes previews a full range fast.

**Best used on:** Range planning, pitch visuals

**Copy-paste prompt (replace [BRACKETS]):** Generate [4] product mockups for [brand] from one approved style reference: same palette, label system and lighting on each shape. Line them up at one size, check they read as one family, and label every image as a concept mockup. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Presenting concept mockups as finished products.

**Source reel:** @theecommguy — Copy a brand visual style onto new products (14 Oct 2026) https://www.instagram.com/reel/DefbYxdiVod/

## 721 · Style reference beats describing colours

**Category:** @theecommguy — Brand visuals

**What it does (plain English):** Pointing at an approved image transfers brand feel better than listing hex codes.

**Best used on:** AI image briefs, brand work

**Copy-paste prompt (replace [BRACKETS]):** Brief [AI image tool] with [approved reference image] as the style source for [new visual], and state what must stay unchanged: product shape, name spelling, label position. Reject any result that changes the product itself, however pretty. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A reference image you do not have rights to use.

**Source reel:** @theecommguy — Copy a brand visual style onto new products (14 Oct 2026) https://www.instagram.com/reel/DefbYxdiVod/

## 722 · Brand-consistency check before publishing

**Category:** @theecommguy — Brand visuals

**What it does (plain English):** A final side-by-side check catches off-brand colours and warped labels.

**Best used on:** Social posts, product launches

**Copy-paste prompt (replace [BRACKETS]):** Before publishing [AI visual], place it beside [approved brand image] and check: palette match, logo and name spelling, label readability, lighting direction. Fix or regenerate anything that fails; never publish a warped label. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Checking only at thumbnail size.

**Source reel:** @theecommguy — Copy a brand visual style onto new products (14 Oct 2026) https://www.instagram.com/reel/DefbYxdiVod/

## 723 · Verify free-tool claims before switching

**Category:** @theecommguy — AI workflow / Tools

**What it does (plain English):** Headline claims about free replacements need checking against your real files and features.

**Best used on:** Tool evaluations, cost cutting

**Copy-paste prompt (replace [BRACKETS]):** Evaluate [free alternative] against [current paid tool] using my real files: open [sample project], test the [5] features I use weekly, export and reopen the result. Report what worked, what failed, and the true cost, with sources; do not repeat marketing claims as facts. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Switching a whole workflow on a headline claim.

**Source reel:** @theecommguy — Free open-source creative-suite alternatives (10 Oct 2026) https://www.instagram.com/reel/DeVI9IViilx/

## 724 · Familiar interface lowers switching cost

**Category:** @theecommguy — AI workflow / Tools

**What it does (plain English):** A replacement that mirrors the layout people know needs almost no retraining.

**Best used on:** Tool rollouts, team software

**Copy-paste prompt (replace [BRACKETS]):** When choosing [replacement tool], prefer the one whose layout matches [current tool] where my team already works: same panels, shortcuts and file formats. Pilot it on one real project and measure retraining time before rolling out. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Familiar looks hiding missing core features.

**Source reel:** @theecommguy — Free open-source creative-suite alternatives (10 Oct 2026) https://www.instagram.com/reel/DeVI9IViilx/

## 725 · Open-source stack audit

**Category:** @theecommguy — AI workflow / Tools

**What it does (plain English):** Listing every paid creative tool and its open alternative shows where money actually goes.

**Best used on:** Agency costs, solo creators

**Copy-paste prompt (replace [BRACKETS]):** Audit my creative stack: list each paid tool, monthly cost, features I actually use, and the best open-source alternative for each. Recommend switching only where the alternative passed a test on my own files, and total the honest saving. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Counting savings from tools you still need.

**Source reel:** @theecommguy — Free open-source creative-suite alternatives (10 Oct 2026) https://www.instagram.com/reel/DeVI9IViilx/

## 726 · Free office suite for client documents

**Category:** @theecommguy — AI workflow / Tools

**What it does (plain English):** Free document, sheet and deck tools cover most client paperwork if formats survive.

**Best used on:** Proposals, invoices, reports

**Copy-paste prompt (replace [BRACKETS]):** Test [free office suite] on my real [proposal/invoice/report]: open, edit, export to PDF and DOCX, and check fonts, tables and totals survive. Use it only for document types that pass, and keep the paid tool for anything that breaks. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Sending a client a document with shifted tables.

**Source reel:** @theecommguy — Free open-source creative-suite alternatives (10 Oct 2026) https://www.instagram.com/reel/DeVI9IViilx/

## 727 · Editorial brutalist: huge headline, tiny text

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Scale contrast between a giant headline and small labels creates the editorial brutalist look.

**Best used on:** Posters, hero sections, covers

**Copy-paste prompt (replace [BRACKETS]):** Design [poster/hero] in an editorial brutalist style: a huge condensed headline, tiny label text, a modular grid of boxes, and one letter breaking out of the grid. Keep body text genuinely readable and check the layout at mobile width. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Tiny text that carries essential information.

**Source reel:** @charles.unemployed — Three poster aesthetics: brutalist, botanical, industrial sci-fi (26 Dec 2026) https://www.instagram.com/reel/Dha6F9mRCJw/

## 728 · Modular grid of boxes

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Dividing the page into visible boxes gives brutalist layouts their structure.

**Best used on:** Editorial pages, portfolios

**Copy-paste prompt (replace [BRACKETS]):** Lay out [page] on a visible modular grid of boxes with hairline rules, one element per box, and deliberate empty boxes for air. Align everything to the grid except one chosen break, and keep tap targets and reading order intact. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Boxes so rigid the content cannot breathe.

**Source reel:** @charles.unemployed — Three poster aesthetics: brutalist, botanical, industrial sci-fi (26 Dec 2026) https://www.instagram.com/reel/Dha6F9mRCJw/

## 729 · Letters breaking out of the grid

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** One oversized letter escaping its box is the memorable move in a strict grid.

**Best used on:** Posters, section headers

**Copy-paste prompt (replace [BRACKETS]):** In [grid layout], let one letter of [headline] break out of its box at large scale while everything else stays aligned. Do it once per page, keep the word readable, and make sure nothing overlaps body text on mobile. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Every letter escaping until the grid means nothing.

**Source reel:** @charles.unemployed — Three poster aesthetics: brutalist, botanical, industrial sci-fi (26 Dec 2026) https://www.instagram.com/reel/Dha6F9mRCJw/

## 730 · Botanical: tight crop, old serif, hand-painted colour

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A cropped botanical plate with a classic serif and hand-coloured tones reads instantly as botanical.

**Best used on:** Covers, invitations, editorial

**Copy-paste prompt (replace [BRACKETS]):** Design [cover/page] in a botanical style: a super tight crop of [plant image] running off the page, an old-fashioned serif for the title, and hand-painted colour tones. Use only images you have rights to, and keep title contrast strong over the artwork. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Using archive artwork without checking its licence.

**Source reel:** @charles.unemployed — Three poster aesthetics: brutalist, botanical, industrial sci-fi (26 Dec 2026) https://www.instagram.com/reel/Dha6F9mRCJw/

## 731 · Public-domain archive imagery

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Museum open-access collections supply real historical artwork for free, legally.

**Best used on:** Posters, editorial, social graphics

**Copy-paste prompt (replace [BRACKETS]):** Source [historical artwork] from a museum open-access collection, confirm its licence on the item page, and record the credit line. Build the design around the artwork's own colours instead of recolouring it into the brand palette. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Assuming old means public domain everywhere.

**Source reel:** @charles.unemployed — Three poster aesthetics: brutalist, botanical, industrial sci-fi (26 Dec 2026) https://www.instagram.com/reel/Dha6F9mRCJw/

## 732 · Industrial sci-fi: squared letters, hazard stripes

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Cut-corner squared type, 45-degree hazard stripes and one orange label make industrial sci-fi.

**Best used on:** Tech posters, event graphics

**Copy-paste prompt (replace [BRACKETS]):** Design [poster/page] in an industrial sci-fi style: squared letters with cut corners, black-and-white hazard stripes at 45 degrees as a border accent, and one orange label. Keep stripes away from body text and check contrast for every label. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hazard stripes behind paragraphs.

**Source reel:** @charles.unemployed — Three poster aesthetics: brutalist, botanical, industrial sci-fi (26 Dec 2026) https://www.instagram.com/reel/Dha6F9mRCJw/

## 733 · Micrographics: tiny labels on a big photo

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Military-gear style micro labels over a motion-blurred sports photo create the micrographics look.

**Best used on:** Sports posters, hero images

**Copy-paste prompt (replace [BRACKETS]):** Build a micrographics poster from [action photo]: crop the subject to fill the frame, add directional motion blur, a restrained colour grade and grain, then overlay tiny technical labels, a barcode motif and one large header number in a corner. Keep labels decorative, never carrying real information. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Tiny labels pretending to be real data.

**Source reel:** @charles.unemployed — Micrographics sports poster (26 Dec 2026) https://www.instagram.com/reel/Dha6Ap7RIOU/

## 734 · Motion blur implies speed

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Blurring the background along the direction of travel makes a still subject feel fast.

**Best used on:** Sports and product imagery

**Copy-paste prompt (replace [BRACKETS]):** Add motion blur to [photo] along the subject's direction of travel, keeping the subject's face and key product details sharp. Compare at full size; if the subject itself smears, reduce the blur. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Blurring the subject instead of the background.

**Source reel:** @charles.unemployed — Micrographics sports poster (26 Dec 2026) https://www.instagram.com/reel/Dha6Ap7RIOU/

## 735 · Grain and grade unify a poster

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** One colour grade plus fine grain makes photo, labels and type feel printed together.

**Best used on:** Posters, covers, social graphics

**Copy-paste prompt (replace [BRACKETS]):** Finish [poster] with one colour grade across photo and graphics, then fine film grain over everything at low opacity. Check skin tones and brand colours after grading, and export a version without grain for print if needed. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Grain so heavy it looks like damage.

**Source reel:** @charles.unemployed — Micrographics sports poster (26 Dec 2026) https://www.instagram.com/reel/Dha6Ap7RIOU/

## 736 · Double exposure: threshold then Screen

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Thresholding a portrait to black and white lets a second photo show only in the dark areas.

**Best used on:** Album covers, editorial art

**Copy-paste prompt (replace [BRACKETS]):** Create a double exposure from [portrait] and [second photo]: remove the portrait background, threshold it to pure black and white, place the second photo on top in Screen blend mode so it shows only in the dark hair/shadow areas. Keep the face readable at thumbnail size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Threshold so harsh the face disappears.

**Source reel:** @charles.unemployed — Double-exposure album cover in five steps (26 Dec 2026) https://www.instagram.com/reel/Dha55eHRoLS/

## 737 · Gradient map recolours the composite

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A gradient map turns the black-and-white composite into a two-colour artwork.

**Best used on:** Covers, posters, duotones

**Copy-paste prompt (replace [BRACKETS]):** Apply a gradient map to [black-and-white composite]: shadows to [dark colour], highlights to [light colour], midtones neutral. Check the title and subject still separate clearly, and keep an unmapped version to compare. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Gradient colours that fight the brand palette.

**Source reel:** @charles.unemployed — Double-exposure album cover in five steps (26 Dec 2026) https://www.instagram.com/reel/Dha55eHRoLS/

## 738 · Photocopy finish: blur plus grunge

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Slight blur and a grunge texture make clean digital art feel photocopied and raw.

**Best used on:** Zines, covers, posters

**Copy-paste prompt (replace [BRACKETS]):** Finish [artwork] with a slight Gaussian blur and a grunge texture at low opacity for a photocopied feel, with a typewriter-style title. Keep the title legible, and do not apply the texture over small print. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Texture over text people must read.

**Source reel:** @charles.unemployed — Double-exposure album cover in five steps (26 Dec 2026) https://www.instagram.com/reel/Dha55eHRoLS/

## 739 · Invert for the dark version

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Inverting the finished artwork gives a matching dark variant for free.

**Best used on:** Cover variants, dark mode art

**Copy-paste prompt (replace [BRACKETS]):** Create the dark variant of [artwork] by inverting the composite areas only, keeping the title treatment consistent. Compare both versions side by side and check neither loses the subject at small size. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Inverting brand colours into off-brand ones.

**Source reel:** @charles.unemployed — Double-exposure album cover in five steps (26 Dec 2026) https://www.instagram.com/reel/Dha55eHRoLS/

## 740 · Parallax layers

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** Foreground and background moving at different speeds gives a hero depth.

**Best used on:** Hero sections, storytelling pages

**Copy-paste prompt (replace [BRACKETS]):** Add parallax to [hero]: background, midground and headline move at clearly different speeds on scroll, total travel under 80px. Disable it for reduced-motion users and on low-power devices, and never let text drift over busy areas. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Parallax on every section until reading feels unstable.

**Source reel:** @arshan.adili — 10 website effects AI will not add unless you ask, part 3 (26 Dec 2026) https://www.instagram.com/reel/Dha1yV5uhTb/

## 741 · Scroll-driven video

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** A video that scrubs forward as the visitor scrolls turns scrolling into playback.

**Best used on:** Product stories, demos

**Copy-paste prompt (replace [BRACKETS]):** Make [video] scrub with scroll through [section]: progress maps to scroll position, with a poster frame and a play button fallback. Keep the file small, pause off-screen, and give reduced-motion users the static poster plus text summary. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A huge video file that stalls the page.

**Source reel:** @arshan.adili — 10 website effects AI will not add unless you ask, part 3 (26 Dec 2026) https://www.instagram.com/reel/Dha1yV5uhTb/

## 742 · Link preview on hover

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** Hovering a link shows a small preview card of where it leads.

**Best used on:** Portfolios, blogs, resource lists

**Copy-paste prompt (replace [BRACKETS]):** Add hover previews to links in [list]: a small card with the destination title, one-line summary and thumbnail appears after a short delay. Keyboard focus shows the same card, touch users just follow the link, and previews never cover the link itself. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Previews that flicker or block the next link.

**Source reel:** @arshan.adili — 10 website effects AI will not add unless you ask, part 3 (26 Dec 2026) https://www.instagram.com/reel/Dha1yV5uhTb/

## 743 · Rising lines

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** Text lines rising one by one into place gives a calm, premium entrance.

**Best used on:** Headlines, manifestos, about pages

**Copy-paste prompt (replace [BRACKETS]):** Animate [headline/paragraph] lines rising one by one with a masked reveal, 60-90ms stagger, once only. Reserve the final layout space from the first frame and show the full text immediately for reduced-motion users. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Lines rising on every scroll back up.

**Source reel:** @arshan.adili — 10 website effects AI will not add unless you ask, part 3 (26 Dec 2026) https://www.instagram.com/reel/Dha1yV5uhTb/

## 744 · Hero zoom-through

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** Scrolling zooms through the hero image into the next section.

**Best used on:** Campaign pages, product launches

**Copy-paste prompt (replace [BRACKETS]):** Build a hero zoom for [page]: scrolling scales [hero image] up and fades into the next section, with the headline staying readable until the handover. Cap the scroll distance, keep a skip path, and use a static hero for reduced-motion users. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Zoom so long visitors feel trapped.

**Source reel:** @arshan.adili — 10 website effects AI will not add unless you ask, part 3 (26 Dec 2026) https://www.instagram.com/reel/Dha1yV5uhTb/

## 745 · Circle reveal

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** An image revealed through a growing circle focuses attention on the centre.

**Best used on:** Galleries, case studies, before/after

**Copy-paste prompt (replace [BRACKETS]):** Reveal [image] through a circle that grows from its focal point to full frame on scroll into view, once only. Keep captions outside the mask and show the full image immediately for reduced-motion users. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Circle centred on empty space instead of the subject.

**Source reel:** @arshan.adili — 10 website effects AI will not add unless you ask, part 3 (26 Dec 2026) https://www.instagram.com/reel/Dha1yV5uhTb/

## 746 · Film grain overlay

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** A subtle animated grain over the whole page adds texture and hides banding.

**Best used on:** Portfolios, fashion, editorial

**Copy-paste prompt (replace [BRACKETS]):** Add a film-grain overlay to [page] at very low opacity, pointer-events none, above backgrounds but below text contrast checks. Pause it for reduced-motion users and verify text contrast with the grain on. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Grain over body text reducing readability.

**Source reel:** @arshan.adili — 10 website effects AI will not add unless you ask, part 3 (26 Dec 2026) https://www.instagram.com/reel/Dha1yV5uhTb/

## 747 · Curved text

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** Text bending along a curve makes badges and section dividers memorable.

**Best used on:** Badges, dividers, circular logos

**Copy-paste prompt (replace [BRACKETS]):** Set [short phrase] along a gentle curve in [badge/divider] using SVG text on a path, with the same phrase as accessible plain text. Keep it to a few words, check letter spacing on the curve, and test at 360px. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Long sentences bent until unreadable.

**Source reel:** @arshan.adili — 10 website effects AI will not add unless you ask, part 3 (26 Dec 2026) https://www.instagram.com/reel/Dha1yV5uhTb/

## 748 · Logo that becomes the menu

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** The logo morphing into the navigation menu is a small delight with a job to do.

**Best used on:** Headers, portfolio sites

**Copy-paste prompt (replace [BRACKETS]):** Make the [logo] in the header morph into the menu button on scroll or tap, with the full navigation one tap away and labelled in text. Keyboard and screen-reader users get a standard labelled menu button at all times. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hiding navigation behind an unlabelled logo.

**Source reel:** @arshan.adili — 10 website effects AI will not add unless you ask, part 3 (26 Dec 2026) https://www.instagram.com/reel/Dha1yV5uhTb/

## 749 · Sticky section titles

**Category:** @arshan.adili — Website Effects

**What it does (plain English):** Section titles that stick while their content scrolls keep readers oriented.

**Best used on:** Long pages, docs, case studies

**Copy-paste prompt (replace [BRACKETS]):** Make titles in [long page] sticky: each section title sticks at the top while its content scrolls beneath, then hands over to the next. Keep the sticky bar slim, never cover anchor targets, and test with the mobile browser chrome visible. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Sticky bars stacking until half the screen is headers.

**Source reel:** @arshan.adili — 10 website effects AI will not add unless you ask, part 3 (26 Dec 2026) https://www.instagram.com/reel/Dha1yV5uhTb/

## 750 · Voice wake word that knows your voice

**Category:** @arshan.adili — AI workflow

**What it does (plain English):** A wake word trained to one voice ignores the TV and other people.

**Best used on:** Voice assistants, hands-free tools

**Copy-paste prompt (replace [BRACKETS]):** Set up [voice assistant] with a wake word that responds only to my voice profile, and test it against TV audio and another speaker before relying on it. Keep a visible listening indicator and a physical mute, and state what audio leaves the device. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** An always-listening mic with no indicator or mute.

**Source reel:** @arshan.adili — OpenUltron voice assistant and pilot mode (25 Dec 2026) https://www.instagram.com/reel/DhX_3pDulgG/

## 751 · Pilot mode: AI drives the mouse

**Category:** @arshan.adili — AI workflow

**What it does (plain English):** An assistant that clicks and types for you needs strict guardrails, not just ability.

**Best used on:** Desktop automation, accessibility

**Copy-paste prompt (replace [BRACKETS]):** Use [pilot-mode assistant] only for named tasks on named apps, with a visible stop control and a log of every action taken. Never let it enter passwords, payments or send messages without my explicit confirmation each time. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Unsupervised control of banking or email.

**Source reel:** @arshan.adili — OpenUltron voice assistant and pilot mode (25 Dec 2026) https://www.instagram.com/reel/DhX_3pDulgG/

## 752 · Let the coding agent install it

**Category:** @arshan.adili — AI workflow

**What it does (plain English):** A coding agent can install and configure open-source tools from the repo instructions.

**Best used on:** Developer tools, open-source apps

**Copy-paste prompt (replace [BRACKETS]):** Ask [coding agent] to install [open-source tool] from its official repository: read the README first, list every command before running it, and verify the result with a simple test. Stop and report if the repo asks for credentials or unusual permissions. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Running install scripts from an unverified copy.

**Source reel:** @arshan.adili — OpenUltron voice assistant and pilot mode (25 Dec 2026) https://www.instagram.com/reel/DhX_3pDulgG/

## 753 · Open-source assistant, verify before trusting

**Category:** @arshan.adili — AI workflow

**What it does (plain English):** Free and open source still needs a check of who maintains it and what it accesses.

**Best used on:** AI tools, privacy-sensitive work

**Copy-paste prompt (replace [BRACKETS]):** Before using [open-source AI tool], check the repository: maintainer, recent commits, licence, what data it sends where, and whether it works offline. Summarise the risks in plain words and recommend use only for tasks matching that risk level. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Treating open source as automatically safe.

**Source reel:** @arshan.adili — OpenUltron voice assistant and pilot mode (25 Dec 2026) https://www.instagram.com/reel/DhX_3pDulgG/

## 754 · AI Fluency certificate, Anthropic

**Category:** @arshan.adili — AI workflow

**What it does (plain English):** A short structured course beats random videos for learning to work with AI.

**Best used on:** Skills, CV building

**Copy-paste prompt (replace [BRACKETS]):** Plan my week to finish Anthropic's AI Fluency course (about 3-4 hours, 14 lessons): schedule the sessions, take notes on the framework, and apply one idea to a real task the same day. Verify current course details on the official site before starting. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Collecting certificates without applying anything.

**Source reel:** @arshan.adili — Four free AI certificates to finish this week (20 Dec 2026) https://www.instagram.com/reel/DhMm8iVIEYM/

## 755 · AI Foundations, OpenAI Academy

**Category:** @arshan.adili — AI workflow

**What it does (plain English):** A one-hour foundations course gives shared vocabulary for AI work.

**Best used on:** Skills, team onboarding

**Copy-paste prompt (replace [BRACKETS]):** Complete OpenAI Academy's AI Foundations (about 1 hour) and write a one-page summary of the terms my team should use the same way. Verify the current syllabus and certificate terms on the official site first. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Assuming a badge equals job-ready skill.

**Source reel:** @arshan.adili — Four free AI certificates to finish this week (20 Dec 2026) https://www.instagram.com/reel/DhMm8iVIEYM/

## 756 · Introduction to Generative AI, Google

**Category:** @arshan.adili — AI workflow

**What it does (plain English):** A 45-minute introductory course is a low-cost way to test interest before deeper study.

**Best used on:** Skills, career exploration

**Copy-paste prompt (replace [BRACKETS]):** Complete Google's Introduction to Generative AI (about 45 minutes), note three ideas I can use in my current work, and decide from that whether deeper study is worth it. Verify current details on the official site before starting. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Spending weeks on courses with no use case.

**Source reel:** @arshan.adili — Four free AI certificates to finish this week (20 Dec 2026) https://www.instagram.com/reel/DhMm8iVIEYM/

## 757 · AI Fundamentals, IBM SkillsBuild

**Category:** @arshan.adili — AI workflow

**What it does (plain English):** A longer intermediate credential suits people who want depth, not just a badge.

**Best used on:** Skills, CV building

**Copy-paste prompt (replace [BRACKETS]):** Plan IBM SkillsBuild AI Fundamentals (around 10 hours, intermediate) across two weeks with practice tasks, not just videos. Verify current duration, level and credential terms on the official site, and finish with one small project using what I learned. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Starting the longest course first and quitting.

**Source reel:** @arshan.adili — Four free AI certificates to finish this week (20 Dec 2026) https://www.instagram.com/reel/DhMm8iVIEYM/

## 758 · One main button on the order page

**Category:** @theecommguy — E-commerce / Order tracking

**What it does (plain English):** Only tracking is primary; returns, invoice and cancel hide under one More tap.

**Best used on:** Order pages, account screens, delivery emails

**Copy-paste prompt (replace [BRACKETS]):** Redesign [order page] so only [Track package] is a primary button; move return, invoice, buy-again and cancel into one clearly labelled More menu, one tap away, with destructive actions confirmed. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hiding a legally required action so deep nobody finds it.

**Source reel:** @theecommguy — Order-tracking page redesign, seven fixes (27 Dec 2026) https://www.instagram.com/reel/Dhd2FqqCUtd/

## 759 · Plain words, not status codes

**Category:** @theecommguy — E-commerce / Order tracking

**What it does (plain English):** Replace internal codes with the day and time a customer actually cares about.

**Best used on:** Order pages, account screens, delivery emails

**Copy-paste prompt (replace [BRACKETS]):** Rewrite every status on [order page] in plain words: no internal codes, just the outcome and when, e.g. arriving [day] before [time], with the precise estimate one tap deeper if it exists. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Promising a delivery time operations cannot meet.

**Source reel:** @theecommguy — Order-tracking page redesign, seven fixes (27 Dec 2026) https://www.instagram.com/reel/Dhd2FqqCUtd/

## 760 · Delivery progress tracker

**Category:** @theecommguy — E-commerce / Order tracking

**What it does (plain English):** A four-step visual from ordered to delivered answers where is it at a glance.

**Best used on:** Order pages, account screens, delivery emails

**Copy-paste prompt (replace [BRACKETS]):** Add a progress tracker to [order page] with steps [Ordered, Packed, On its way, Delivered], current step highlighted, completed steps ticked, and the same state readable by screen readers as text. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Steps that stall or jump backwards without explanation.

**Source reel:** @theecommguy — Order-tracking page redesign, seven fixes (27 Dec 2026) https://www.instagram.com/reel/Dhd2FqqCUtd/

## 761 · Show the product, not a box icon

**Category:** @theecommguy — E-commerce / Order tracking

**What it does (plain English):** Real product photos make each order recognisable instantly.

**Best used on:** Order pages, account screens, delivery emails

**Copy-paste prompt (replace [BRACKETS]):** Replace generic parcel icons on [orders list] with the actual product image, name and variant for each order, with a tidy placeholder only when no image exists. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Wrong variant photo, which reads as a wrong shipment.

**Source reel:** @theecommguy — Order-tracking page redesign, seven fixes (27 Dec 2026) https://www.instagram.com/reel/Dhd2FqqCUtd/

## 762 · Names, not order numbers

**Category:** @theecommguy — E-commerce / Order tracking

**What it does (plain English):** Lead with what they bought; keep the reference small underneath.

**Best used on:** Order pages, account screens, delivery emails

**Copy-paste prompt (replace [BRACKETS]):** List orders on [account page] by product name, size and date first, with the order number small underneath for support calls, never as the headline. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Removing the reference entirely so support cannot identify the order.

**Source reel:** @theecommguy — Order-tracking page redesign, seven fixes (27 Dec 2026) https://www.instagram.com/reel/Dhd2FqqCUtd/

## 763 · Cut repeated View details buttons

**Category:** @theecommguy — E-commerce / Order tracking

**What it does (plain English):** The whole row is the tap target; a chevron says so.

**Best used on:** Order pages, account screens, delivery emails

**Copy-paste prompt (replace [BRACKETS]):** Remove repeated detail buttons from [orders list]: make each row tappable with a chevron, keep one accessible name per row, and keep row height at least 44px. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Rows that look tappable but only the chevron works.

**Source reel:** @theecommguy — Order-tracking page redesign, seven fixes (27 Dec 2026) https://www.instagram.com/reel/Dhd2FqqCUtd/

## 764 · Save colour for what matters

**Category:** @theecommguy — E-commerce / Order tracking

**What it does (plain English):** Status colour only where action or urgency is real.

**Best used on:** Order pages, account screens, delivery emails

**Copy-paste prompt (replace [BRACKETS]):** Strip coloured badges from [order page] down to plain text, reserving colour for the one state needing action, such as days left to return, and never encode meaning by colour alone. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Everything shouting, so the urgent state is invisible.

**Source reel:** @theecommguy — Order-tracking page redesign, seven fixes (27 Dec 2026) https://www.instagram.com/reel/Dhd2FqqCUtd/

## 765 · Quiet-luxury brand look

**Category:** @charles.unemployed — Brand visuals

**What it does (plain English):** Serif headlines, tiny wide-tracked capitals, black and burgundy restraint.

**Best used on:** Brand identity, packaging, landing pages

**Copy-paste prompt (replace [BRACKETS]):** Design [brand] quiet-luxury: elegant serif headlines (free option Cormorant Garamond), tiny capitals with wide tracking for labels, black and burgundy only, generous empty space, no badges or gradients. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Tiny tracked capitals for body text nobody can read.

**Source reel:** @charles.unemployed — Brand Design 101: three looks, fonts and colours (27 Dec 2026) https://www.instagram.com/reel/Dhdibq8RTeN/

## 766 · Skincare brand look

**Category:** @charles.unemployed — Brand visuals

**What it does (plain English):** Bold lowercase names, tight tracking, brown on beige calm.

**Best used on:** Brand identity, packaging, landing pages

**Copy-paste prompt (replace [BRACKETS]):** Design [skincare brand] with bold lowercase product names in a clean sans (free option Archivo), tight tracking, brown text on warm beige, and plain ingredient-led labels. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Beige-on-brown contrast failing on a phone in sunlight.

**Source reel:** @charles.unemployed — Brand Design 101: three looks, fonts and colours (27 Dec 2026) https://www.instagram.com/reel/Dhdibq8RTeN/

## 767 · Gadget brand look

**Category:** @charles.unemployed — Brand visuals

**What it does (plain English):** Monospace and dot-matrix product names, light grey, one hint of orange or blue.

**Best used on:** Brand identity, packaging, landing pages

**Copy-paste prompt (replace [BRACKETS]):** Design [gadget brand] with monospace type (free option IBM Plex Mono), dot-matrix style product codes, light grey surfaces and a single orange or blue accent used sparingly. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Dot-matrix rendering making the product name illegible.

**Source reel:** @charles.unemployed — Brand Design 101: three looks, fonts and colours (27 Dec 2026) https://www.instagram.com/reel/Dhdibq8RTeN/

## 768 · Physics drag and drop

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** The dragged item leans more the faster you move it.

**Best used on:** Apps, dashboards, product UI

**Copy-paste prompt (replace [BRACKETS]):** Add physics drag to [list/gallery]: the dragged item tilts in proportion to drag velocity and settles upright on release, with a keyboard reorder alternative and no tilt under reduced motion. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Tilt so strong the item feels broken, not physical.

**Source reel:** @charles.unemployed — Ten transitions to ask AI for by name (27 Dec 2026) https://www.instagram.com/reel/DhdiXmCxtHz/

## 769 · Hue-rotation accent word

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** One accent word cycles slowly through the spectrum.

**Best used on:** Apps, dashboards, product UI

**Copy-paste prompt (replace [BRACKETS]):** Cycle the hue of [one accent word/badge] slowly and continuously, pausing off-screen and under reduced motion, while body text stays a fixed readable colour. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Rainbow text anywhere users must read.

**Source reel:** @charles.unemployed — Ten transitions to ask AI for by name (27 Dec 2026) https://www.instagram.com/reel/DhdiXmCxtHz/

## 770 · Flipping chevron

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** The disclosure arrow flips as its panel opens.

**Best used on:** Apps, dashboards, product UI

**Copy-paste prompt (replace [BRACKETS]):** Make the chevron on [accordion] flip 180 degrees in sync with the panel expanding, driven by the same state as aria-expanded so they never disagree. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Chevron flipping while the panel stays shut.

**Source reel:** @charles.unemployed — Ten transitions to ask AI for by name (27 Dec 2026) https://www.instagram.com/reel/DhdiXmCxtHz/

## 771 · Morphing icons

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Menu becomes close, play becomes pause, one shape into another.

**Best used on:** Apps, dashboards, product UI

**Copy-paste prompt (replace [BRACKETS]):** Morph [menu/play] icon into its counterpart with shared strokes instead of swapping images, keeping the button label and pressed state correct throughout. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A morph so clever users cannot tell what state they are in.

**Source reel:** @charles.unemployed — Ten transitions to ask AI for by name (27 Dec 2026) https://www.instagram.com/reel/DhdiXmCxtHz/

## 772 · Reasoning scroll with faded edges

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Thinking text scrolls two lines at a time, edges fading out.

**Best used on:** Apps, dashboards, product UI

**Copy-paste prompt (replace [BRACKETS]):** Show [AI thinking/status] text scrolling two lines at a time inside a masked window with faded top and bottom edges, stopping cleanly when the answer arrives. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fake thinking text that implies work not happening.

**Source reel:** @charles.unemployed — Ten transitions to ask AI for by name (27 Dec 2026) https://www.instagram.com/reel/DhdiXmCxtHz/

## 773 · Overshoot toggle

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** The switch travels slightly too far, then settles.

**Best used on:** Apps, dashboards, product UI

**Copy-paste prompt (replace [BRACKETS]):** Give [toggle] a small overshoot: the knob passes its rest point and settles back with a spring, state readable at every frame and instant under reduced motion. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Overshoot on destructive or payment switches.

**Source reel:** @charles.unemployed — Ten transitions to ask AI for by name (27 Dec 2026) https://www.instagram.com/reel/DhdiXmCxtHz/

## 774 · Stacking banners

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** New banners land on top; older ones shrink and fade behind.

**Best used on:** Apps, dashboards, product UI

**Copy-paste prompt (replace [BRACKETS]):** Stack [notification banners] so each new one arrives on top while older ones scale down and fade behind it, expandable on tap and dismissible one by one. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Banners covering the action the user came for.

**Source reel:** @charles.unemployed — Ten transitions to ask AI for by name (27 Dec 2026) https://www.instagram.com/reel/DhdiXmCxtHz/

## 775 · Diagonal badge pop

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** The count badge slides in from the corner while the bell stays still.

**Best used on:** Apps, dashboards, product UI

**Copy-paste prompt (replace [BRACKETS]):** Animate [notification badge] in diagonally from its corner with a small pop, the icon itself unmoving, and cap the displayed count sensibly. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Badge popping on every poll, not just new items.

**Source reel:** @charles.unemployed — Ten transitions to ask AI for by name (27 Dec 2026) https://www.instagram.com/reel/DhdiXmCxtHz/

## 776 · Ease-out resize

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Cards start resizing fast and slow down before stopping.

**Best used on:** Apps, dashboards, product UI

**Copy-paste prompt (replace [BRACKETS]):** Resize [card/panel] with a strong ease-out so it starts fast and decelerates into place, content reflowing without jumps or clipped text. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Animating width and height causing layout thrash.

**Source reel:** @charles.unemployed — Ten transitions to ask AI for by name (27 Dec 2026) https://www.instagram.com/reel/DhdiXmCxtHz/

## 777 · Dot-field reveal

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Dots blink out of sync while loading, then the photo fades in.

**Best used on:** Apps, dashboards, product UI

**Copy-paste prompt (replace [BRACKETS]):** While [image] loads, show a field of dots blinking out of sync in its exact frame, then fade the image in over them with no size change. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A loading animation prettier than the wait is long.

**Source reel:** @charles.unemployed — Ten transitions to ask AI for by name (27 Dec 2026) https://www.instagram.com/reel/DhdiXmCxtHz/

## 778 · Lavender-to-orange gradient sky

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** One straight linear gradient does the whole sky.

**Best used on:** Posters, hero sections, social graphics

**Copy-paste prompt (replace [BRACKETS]):** Fill [poster/hero] with a single linear gradient from lavender to orange, direction chosen so text sits on the calmest band, and check contrast at both ends. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Gradient banding stripes across the sky.

**Source reel:** @charles.unemployed — Minimal sunset poster in five steps (27 Dec 2026) https://www.instagram.com/reel/DhdiAPlx0Hd/

## 779 · Blurred red oval sun

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A red oval with heavy blur reads instantly as a setting sun.

**Best used on:** Posters, hero sections, social graphics

**Copy-paste prompt (replace [BRACKETS]):** Draw the sun on [poster] as a red oval low in the frame with a strong Gaussian blur, no outline, letting the gradient show through its edges. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A hard-edged circle that looks like a sticker.

**Source reel:** @charles.unemployed — Minimal sunset poster in five steps (27 Dec 2026) https://www.instagram.com/reel/DhdiAPlx0Hd/

## 780 · Flipped, darkened reflection water

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Copy the sky, flip it underneath, darken it: instant water.

**Best used on:** Posters, hero sections, social graphics

**Copy-paste prompt (replace [BRACKETS]):** Create water on [poster] by flipping the sky layer vertically beneath the horizon and darkening it, aligning the sun reflection under the sun. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Reflection brighter than the sky it mirrors.

**Source reel:** @charles.unemployed — Minimal sunset poster in five steps (27 Dec 2026) https://www.instagram.com/reel/DhdiAPlx0Hd/

## 781 · Monochromatic noise finish

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** White grain makes it feel printed and hides gradient banding.

**Best used on:** Posters, hero sections, social graphics

**Copy-paste prompt (replace [BRACKETS]):** Add fine monochromatic noise over [poster/hero] at low opacity to give a printed feel and hide gradient banding, keeping text layers above the grain. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Grain over text, hurting legibility.

**Source reel:** @charles.unemployed — Minimal sunset poster in five steps (27 Dec 2026) https://www.instagram.com/reel/DhdiAPlx0Hd/

## 782 · Stretched serif title

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A huge serif stretched to twice its height becomes the artwork.

**Best used on:** Posters, hero sections, social graphics

**Copy-paste prompt (replace [BRACKETS]):** Set [title] huge in a serif and stretch it vertically to about twice its natural height as the poster's main graphic, keeping a normal readable version for accessibility text. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Stretching body copy or a logo the same way.

**Source reel:** @charles.unemployed — Minimal sunset poster in five steps (27 Dec 2026) https://www.instagram.com/reel/DhdiAPlx0Hd/

## 783 · One base size, derived scale

**Category:** @charles.unemployed — Typography

**What it does (plain English):** Pick 16px body, derive every other size from it.

**Best used on:** Websites, apps, documents

**Copy-paste prompt (replace [BRACKETS]):** Set a type scale for [site/app] from one base size [16px]: every heading, caption and label derived by ratio, documented as tokens, no one-off sizes anywhere. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A scale with so many steps nothing looks different.

**Source reel:** @charles.unemployed — Type scale from one base size (16 Dec 2026) https://www.instagram.com/reel/DhBdfGsxcNK/

## 784 · Multiply by 1.5 going up

**Category:** @charles.unemployed — Typography

**What it does (plain English):** Headings step up by a clear 1.5 ratio: 16, 24, 36.

**Best used on:** Websites, apps, documents

**Copy-paste prompt (replace [BRACKETS]):** Step heading sizes on [page] up from body by multiplying by 1.5 each level, rounding to whole pixels, so hierarchy is obvious at a glance. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Headings so large on mobile they wrap every word.

**Source reel:** @charles.unemployed — Type scale from one base size (16 Dec 2026) https://www.instagram.com/reel/DhBdfGsxcNK/

## 785 · Divide by 1.2 going down

**Category:** @charles.unemployed — Typography

**What it does (plain English):** Captions step down gently: 16, 13, 11, still readable.

**Best used on:** Websites, apps, documents

**Copy-paste prompt (replace [BRACKETS]):** Step small text on [page] down from body by dividing by 1.2 each level, never below 11px, and keep captions at regular weight or heavier. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Grey 11px text carrying essential information.

**Source reel:** @charles.unemployed — Type scale from one base size (16 Dec 2026) https://www.instagram.com/reel/DhBdfGsxcNK/

## 786 · Tighter line height for bigger text

**Category:** @charles.unemployed — Typography

**What it does (plain English):** Headlines 110 percent, subheadings 130, body 160.

**Best used on:** Websites, apps, documents

**Copy-paste prompt (replace [BRACKETS]):** Set line heights on [site] by size: headlines about 110 percent, subheadings 130 percent, body 160 percent, checked with two-line headings and long words. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Tight leading clipping descenders or accents.

**Source reel:** @charles.unemployed — Type scale from one base size (16 Dec 2026) https://www.instagram.com/reel/DhBdfGsxcNK/

## 787 · Action sheet by name

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** The bottom sheet of choices sliding up from a button.

**Best used on:** App UI, design briefs, AI prompts

**Copy-paste prompt (replace [BRACKETS]):** Add an action sheet to [app screen]: slides up from the tapped control with grouped choices, a separate cancel, and dismissal by swipe, backdrop or back. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** An action sheet for choices that need explanation.

**Source reel:** @arshan.adili — Twelve more app parts to know by name (15 Dec 2026) https://www.instagram.com/reel/Dg_ZLhWy0RE/

## 788 · Context menu by name

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** Long-press or right-click menu anchored to its item.

**Best used on:** App UI, design briefs, AI prompts

**Copy-paste prompt (replace [BRACKETS]):** Add a context menu to [item]: appears anchored to the item on long-press or right-click with a preview, closes on outside tap, and every action also exists in a visible menu. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hiding essential actions only in long-press.

**Source reel:** @arshan.adili — Twelve more app parts to know by name (15 Dec 2026) https://www.instagram.com/reel/Dg_ZLhWy0RE/

## 789 · Picker wheel by name

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** The scrolling drum for dates and values.

**Best used on:** App UI, design briefs, AI prompts

**Copy-paste prompt (replace [BRACKETS]):** Use a picker wheel for [date/value] in [app] with the selected row centred and readable, snap on release, and a typed alternative for precise entry. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A wheel for hundreds of options nobody can spin through.

**Source reel:** @arshan.adili — Twelve more app parts to know by name (15 Dec 2026) https://www.instagram.com/reel/Dg_ZLhWy0RE/

## 790 · Slider by name

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** Drag along a track to set a value, with the number shown.

**Best used on:** App UI, design briefs, AI prompts

**Copy-paste prompt (replace [BRACKETS]):** Add a slider for [value] in [app] showing the current number while dragging, sensible step size, and keyboard arrows adjusting by one step. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Sliders for exact values like prices or quantities.

**Source reel:** @arshan.adili — Twelve more app parts to know by name (15 Dec 2026) https://www.instagram.com/reel/Dg_ZLhWy0RE/

## 791 · Switch by name

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** On/off control that shows its state without colour alone.

**Best used on:** App UI, design briefs, AI prompts

**Copy-paste prompt (replace [BRACKETS]):** Use a switch for [setting] in [app] with clear on and off positions, label naming the thing it controls, and instant effect or an honest saving state. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Switches that need a separate save button to work.

**Source reel:** @arshan.adili — Twelve more app parts to know by name (15 Dec 2026) https://www.instagram.com/reel/Dg_ZLhWy0RE/

## 792 · Accordion by name

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** Stacked sections expanding one at a time.

**Best used on:** App UI, design briefs, AI prompts

**Copy-paste prompt (replace [BRACKETS]):** Build an accordion for [FAQs/sections] in [app]: one section open at a time or clearly independent, chevrons in sync, content height animated without jumps. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Accordions hiding the one answer everyone needs.

**Source reel:** @arshan.adili — Twelve more app parts to know by name (15 Dec 2026) https://www.instagram.com/reel/Dg_ZLhWy0RE/

## 793 · Tooltip by name

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** Small label explaining an icon on hover or long-press.

**Best used on:** App UI, design briefs, AI prompts

**Copy-paste prompt (replace [BRACKETS]):** Add tooltips to [icon buttons] in [app]: short plain label on hover, focus and long-press, never carrying information available nowhere else. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Tooltips as the only label on touch devices.

**Source reel:** @arshan.adili — Twelve more app parts to know by name (15 Dec 2026) https://www.instagram.com/reel/Dg_ZLhWy0RE/

## 794 · Avatar stack by name

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** Overlapping faces showing who is involved, plus a count.

**Best used on:** App UI, design briefs, AI prompts

**Copy-paste prompt (replace [BRACKETS]):** Show an avatar stack on [card] in [app]: overlapping faces with a plus-count for the rest, names available on tap, and a fallback initial when no photo exists. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Stacks implying people who are not actually involved.

**Source reel:** @arshan.adili — Twelve more app parts to know by name (15 Dec 2026) https://www.instagram.com/reel/Dg_ZLhWy0RE/

## 795 · Search bar by name

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** Prominent field with icon, hint text and clear button.

**Best used on:** App UI, design briefs, AI prompts

**Copy-paste prompt (replace [BRACKETS]):** Add a search bar to [app screen] with magnifier icon, hint naming what can be searched, clear button once typing, and recent searches before the keyboard opens. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Search that only searches a fraction of the content.

**Source reel:** @arshan.adili — Twelve more app parts to know by name (15 Dec 2026) https://www.instagram.com/reel/Dg_ZLhWy0RE/

## 796 · Modal by name

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** Centred dialog that must be dealt with before continuing.

**Best used on:** App UI, design briefs, AI prompts

**Copy-paste prompt (replace [BRACKETS]):** Use a modal for [decision] in [app] only when it must block: clear title, one primary action, obvious escape, focus trapped inside and returned on close. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Modals for marketing on first open.

**Source reel:** @arshan.adili — Twelve more app parts to know by name (15 Dec 2026) https://www.instagram.com/reel/Dg_ZLhWy0RE/

## 797 · Breadcrumbs by name

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** The path trail showing where you are in a hierarchy.

**Best used on:** App UI, design briefs, AI prompts

**Copy-paste prompt (replace [BRACKETS]):** Add breadcrumbs to [deep pages] in [app/site]: each level tappable, current page plain text, truncating gracefully on narrow screens. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Breadcrumbs on a flat site with no hierarchy.

**Source reel:** @arshan.adili — Twelve more app parts to know by name (15 Dec 2026) https://www.instagram.com/reel/Dg_ZLhWy0RE/

## 798 · Rating stars by name

**Category:** @arshan.adili — App UI / components

**What it does (plain English):** Five stars, tappable, showing the chosen score in words too.

**Best used on:** App UI, design briefs, AI prompts

**Copy-paste prompt (replace [BRACKETS]):** Add rating stars to [review flow] in [app]: large tap targets, filled state plus a word label for the score, and changeable before submitting. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Stars that submit on first accidental tap.

**Source reel:** @arshan.adili — Twelve more app parts to know by name (15 Dec 2026) https://www.instagram.com/reel/Dg_ZLhWy0RE/

## 799 · Never linear easing

**Category:** @arshan.adili — Motion Principles

**What it does (plain English):** Linear motion is the single biggest cheap signal.

**Best used on:** Apps, websites, product UI

**Copy-paste prompt (replace [BRACKETS]):** Audit [app/site] and replace every linear easing with ease-out for entrances and ease-in for exits, keeping durations unchanged so only the feel changes. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Ease curves so soft controls feel unresponsive.

**Source reel:** @arshan.adili — Same app, cheap versus premium motion (15 Dec 2026) https://www.instagram.com/reel/Dg_HJgoSMzt/

## 800 · Keep motion 200 to 300 milliseconds

**Category:** @arshan.adili — Motion Principles

**What it does (plain English):** Short enough to feel instant, long enough to be seen.

**Best used on:** Apps, websites, product UI

**Copy-paste prompt (replace [BRACKETS]):** Set micro-interaction durations on [app] to 200-300ms, larger surface moves up to 400ms, and remove anything slower that blocks the next tap. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Cutting durations until state changes are invisible.

**Source reel:** @arshan.adili — Same app, cheap versus premium motion (15 Dec 2026) https://www.instagram.com/reel/Dg_HJgoSMzt/

## 801 · Menus open from the tapped button

**Category:** @arshan.adili — Motion Principles

**What it does (plain English):** Origin-aware growth connects cause and effect.

**Best used on:** Apps, websites, product UI

**Copy-paste prompt (replace [BRACKETS]):** Open [menu/sheet] from the exact button tapped, scaling and fading from that origin point, so the eye never has to hunt for where it came from. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Origin effects from off-screen or scrolled-away buttons.

**Source reel:** @arshan.adili — Same app, cheap versus premium motion (15 Dec 2026) https://www.instagram.com/reel/Dg_HJgoSMzt/

## 802 · Leave faster than you arrive

**Category:** @arshan.adili — Motion Principles

**What it does (plain English):** Exits shorter than entrances keep the app feeling brisk.

**Best used on:** Apps, websites, product UI

**Copy-paste prompt (replace [BRACKETS]):** Make exit animations on [app] about two-thirds the duration of entrances, same easing family, so dismissing always feels quicker than opening. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Exits so fast users miss that something closed.

**Source reel:** @arshan.adili — Same app, cheap versus premium motion (15 Dec 2026) https://www.instagram.com/reel/Dg_HJgoSMzt/

## 803 · Close the way it came in

**Category:** @arshan.adili — Motion Principles

**What it does (plain English):** Reverse the entrance path so nothing teleports.

**Best used on:** Apps, websites, product UI

**Copy-paste prompt (replace [BRACKETS]):** Close [panel/modal] by reversing its entrance path and origin exactly, never fading out in place after sliding in from elsewhere. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Reversed paths that cross content the user is reading.

**Source reel:** @arshan.adili — Same app, cheap versus premium motion (15 Dec 2026) https://www.instagram.com/reel/Dg_HJgoSMzt/

## 804 · Huge logo across the footer

**Category:** @arshan.adili — Footer Design

**What it does (plain English):** The wordmark at full width is the footer's artwork.

**Best used on:** Websites, landing pages, app sites

**Copy-paste prompt (replace [BRACKETS]):** End [site] with the logo set huge across the full footer width, links and legal lines calm above or below it, scaling cleanly to 360px without cropping letters. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A giant logo pushing contact details below the fold of the footer.

**Source reel:** @arshan.adili — Seven footers that do not feel AI-made (15 Dec 2026) https://www.instagram.com/reel/Dg-vQ_gy1F5/

## 805 · One last big download button

**Category:** @arshan.adili — Footer Design

**What it does (plain English):** The footer repeats the single main action, large.

**Best used on:** Websites, landing pages, app sites

**Copy-paste prompt (replace [BRACKETS]):** Put one last large [Download/Get started] button in the footer of [site], same destination and wording as the hero, with store badges only if they are real links. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A footer CTA promising something the hero did not.

**Source reel:** @arshan.adili — Seven footers that do not feel AI-made (15 Dec 2026) https://www.instagram.com/reel/Dg-vQ_gy1F5/

## 806 · City and local time in footer

**Category:** @arshan.adili — Footer Design

**What it does (plain English):** Place plus live local time makes a small team feel real.

**Best used on:** Websites, landing pages, app sites

**Copy-paste prompt (replace [BRACKETS]):** Show [city] and its current local time in the footer of [site], updating each minute, labelled as local time so visitors are not confused. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** A clock frozen at build time.

**Source reel:** @arshan.adili — Seven footers that do not feel AI-made (15 Dec 2026) https://www.instagram.com/reel/Dg-vQ_gy1F5/

## 807 · One line: who made it

**Category:** @arshan.adili — Footer Design

**What it does (plain English):** A human sentence beats a corporate copyright line.

**Best used on:** Websites, landing pages, app sites

**Copy-paste prompt (replace [BRACKETS]):** Add one honest line to the footer of [site] saying who made it and how, in the brand voice, above the legal line which stays complete and accurate. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Cute lines replacing required legal information.

**Source reel:** @arshan.adili — Seven footers that do not feel AI-made (15 Dec 2026) https://www.instagram.com/reel/Dg-vQ_gy1F5/

## 808 · Footer links in clear columns

**Category:** @arshan.adili — Footer Design

**What it does (plain English):** Grouped, labelled columns instead of one long row.

**Best used on:** Websites, landing pages, app sites

**Copy-paste prompt (replace [BRACKETS]):** Organise footer links on [site] into labelled columns by intent, each link a real page, collapsing to accordions on mobile with 44px targets. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Columns of links to pages that do not exist.

**Source reel:** @arshan.adili — Seven footers that do not feel AI-made (15 Dec 2026) https://www.instagram.com/reel/Dg-vQ_gy1F5/

## 809 · One-box email sign-up footer

**Category:** @arshan.adili — Footer Design

**What it does (plain English):** One field, one button, one honest promise of frequency.

**Best used on:** Websites, landing pages, app sites

**Copy-paste prompt (replace [BRACKETS]):** Add a one-box email sign-up to the footer of [site]: single field, clear button, and a plain promise of what arrives and how often, with working unsubscribe. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Sign-up boxes with no actual newsletter behind them.

**Source reel:** @arshan.adili — Seven footers that do not feel AI-made (15 Dec 2026) https://www.instagram.com/reel/Dg-vQ_gy1F5/

## 810 · Footer rises from under the page

**Category:** @arshan.adili — Footer Design

**What it does (plain English):** The page lifts to reveal the footer fixed beneath.

**Best used on:** Websites, landing pages, app sites

**Copy-paste prompt (replace [BRACKETS]):** Reveal the footer of [site] from under the page as the user reaches the end, content scrolling over it, with a static stacked fallback for reduced motion and short pages. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Reveal effects trapping footer links under content.

**Source reel:** @arshan.adili — Seven footers that do not feel AI-made (15 Dec 2026) https://www.instagram.com/reel/Dg-vQ_gy1F5/

## 811 · Play button becomes pause

**Category:** @arshan.adili — App UI / Buttons

**What it does (plain English):** One button morphs between play and pause states.

**Best used on:** Apps, media players, commerce UI

**Copy-paste prompt (replace [BRACKETS]):** Morph [play button] into pause and back with shared shapes, label updating for screen readers, state always matching actual playback. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Icon state drifting from real playback state.

**Source reel:** @arshan.adili — Eleven more app buttons that do not feel AI-made (14 Dec 2026) https://www.instagram.com/reel/Dg80dWayKJY/

## 812 · Bookmark flies in from below

**Category:** @arshan.adili — App UI / Buttons

**What it does (plain English):** Saving animates the bookmark into place.

**Best used on:** Apps, media players, commerce UI

**Copy-paste prompt (replace [BRACKETS]):** Animate [bookmark] flying up into its saved position on tap, with the saved state confirmed in text or fill, and undo available. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Flight animations delaying the actual save.

**Source reel:** @arshan.adili — Eleven more app buttons that do not feel AI-made (14 Dec 2026) https://www.instagram.com/reel/Dg80dWayKJY/

## 813 · Fly to cart

**Category:** @arshan.adili — App UI / Buttons

**What it does (plain English):** The product image arcs into the cart icon.

**Best used on:** Apps, media players, commerce UI

**Copy-paste prompt (replace [BRACKETS]):** Animate [product thumbnail] arcing into the cart on add, cart count updating as it lands, with a simple count bump for reduced-motion users. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fly-to-cart hiding that the add failed.

**Source reel:** @arshan.adili — Eleven more app buttons that do not feel AI-made (14 Dec 2026) https://www.instagram.com/reel/Dg80dWayKJY/

## 814 · Download becomes progress bar

**Category:** @arshan.adili — App UI / Buttons

**What it does (plain English):** The button itself fills as the download runs.

**Best used on:** Apps, media players, commerce UI

**Copy-paste prompt (replace [BRACKETS]):** Turn [download button] into its own progress bar with percentage text, then a clear done state, cancellable while running. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Progress bars with invented percentages.

**Source reel:** @arshan.adili — Eleven more app buttons that do not feel AI-made (14 Dec 2026) https://www.instagram.com/reel/Dg80dWayKJY/

## 815 · Paper plane takes off on send

**Category:** @arshan.adili — App UI / Buttons

**What it does (plain English):** Sending launches the plane icon out of the button.

**Best used on:** Apps, media players, commerce UI

**Copy-paste prompt (replace [BRACKETS]):** Launch the paper-plane icon from [send button] on tap as the message sends, button resetting for the next message, failure state shown honestly if sending fails. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Celebration animation before the send is confirmed.

**Source reel:** @arshan.adili — Eleven more app buttons that do not feel AI-made (14 Dec 2026) https://www.instagram.com/reel/Dg80dWayKJY/

## 816 · Live mic pulses with voice

**Category:** @arshan.adili — App UI / Buttons

**What it does (plain English):** The mic ring breathes with actual input level.

**Best used on:** Apps, media players, commerce UI

**Copy-paste prompt (replace [BRACKETS]):** Pulse [mic button] ring in time with real voice level while recording, with a clear stop control and a visible recording indicator beyond colour. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fake pulsing while nothing is being captured.

**Source reel:** @arshan.adili — Eleven more app buttons that do not feel AI-made (14 Dec 2026) https://www.instagram.com/reel/Dg80dWayKJY/

## 817 · Resend code countdown

**Category:** @arshan.adili — App UI / Buttons

**What it does (plain English):** The resend button counts down before it can be tapped again.

**Best used on:** Apps, media players, commerce UI

**Copy-paste prompt (replace [BRACKETS]):** Show a countdown on [resend code] button matching the real server limit, enabling exactly when a new code can be sent, with the code field keeping focus. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Countdowns that reset on page refresh to trap users.

**Source reel:** @arshan.adili — Eleven more app buttons that do not feel AI-made (14 Dec 2026) https://www.instagram.com/reel/Dg80dWayKJY/

## 818 · Follow button flips to Following

**Category:** @arshan.adili — App UI / Buttons

**What it does (plain English):** The button flips over into its new state.

**Best used on:** Apps, media players, commerce UI

**Copy-paste prompt (replace [BRACKETS]):** Flip [follow button] over into Following state on tap, reversible in place, count updating once the server confirms. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Flip animations on buttons that toggle rapidly.

**Source reel:** @arshan.adili — Eleven more app buttons that do not feel AI-made (14 Dec 2026) https://www.instagram.com/reel/Dg80dWayKJY/

## 819 · Delete asks twice, in place

**Category:** @arshan.adili — App UI / Buttons

**What it does (plain English):** First tap arms it, second tap confirms, no modal needed.

**Best used on:** Apps, media players, commerce UI

**Copy-paste prompt (replace [BRACKETS]):** Make [delete button] ask twice in place: first tap turns it into a clear confirm state for a few seconds, second tap deletes, timeout disarms it. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Two-tap delete for irreversible account-level actions.

**Source reel:** @arshan.adili — Eleven more app buttons that do not feel AI-made (14 Dec 2026) https://www.instagram.com/reel/Dg80dWayKJY/

## 820 · Pay button locks after one tap

**Category:** @arshan.adili — App UI / Buttons

**What it does (plain English):** One tap, then it locks against double charges.

**Best used on:** Apps, media players, commerce UI

**Copy-paste prompt (replace [BRACKETS]):** Lock [pay button] immediately after the first tap with a processing state, preventing duplicate submission, and unlock only with a clear failure message. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Locked buttons with no way to retry a failed payment.

**Source reel:** @arshan.adili — Eleven more app buttons that do not feel AI-made (14 Dec 2026) https://www.instagram.com/reel/Dg80dWayKJY/

## 821 · Toggle stretches as it slides

**Category:** @arshan.adili — App UI / Buttons

**What it does (plain English):** The knob elongates mid-travel, then lands round.

**Best used on:** Apps, media players, commerce UI

**Copy-paste prompt (replace [BRACKETS]):** Stretch [toggle] knob horizontally while it slides and let it land round, state colour changing at the midpoint, instant under reduced motion. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Stretch so extreme the switch looks broken.

**Source reel:** @arshan.adili — Eleven more app buttons that do not feel AI-made (14 Dec 2026) https://www.instagram.com/reel/Dg80dWayKJY/

## 822 · Haptics on key actions

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Small vibrations confirm taps, saves and errors.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Add haptic feedback to [app] for confirmations, toggles and errors only, respecting the system setting and never vibrating on scroll or typing. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Haptics on every tap until users disable them.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 823 · Sign in with Apple

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** One-tap sign-in alongside email, not instead of it.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Add Sign in with Apple to [app] alongside existing sign-in, handling hidden-email accounts and account linking without duplicate profiles. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Apple sign-in creating second accounts for existing users.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 824 · Swipe to delete

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Swipe a row to reveal delete, with undo.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Add swipe-to-delete to [list] in [app] revealing a clear delete action, followed by an undo window, and the same action in a visible menu. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Swipe delete with no undo on important data.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 825 · Share button that shares the thing

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Native share sheet with the actual item, not the homepage.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Add a share button to [item screen] in [app] opening the native sheet with the item title and a deep link that opens that exact item. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Share links landing on a generic home screen.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 826 · Offline banner

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** A calm banner says you are offline and what still works.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Show an offline banner in [app] when connection drops, stating what still works and queuing actions to sync, disappearing quietly on reconnect. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Banners blocking the screen for a two-second drop.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 827 · Retry button on failures

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Every error state offers one clear retry.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Give every failed load in [app] a retry button that re-runs the exact request, preserving user input, with plain-language error text. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Retry loops hammering a down server.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 828 · Recent searches

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Past searches listed before typing, clearable.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Show recent searches in [app] when the search field focuses, tappable to re-run, with a clear-all control and no storing of sensitive queries. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Recent searches visible on shared devices without warning.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 829 · Deep links to every screen

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Every screen reachable and shareable by link.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Add deep links to [app] so every major screen opens directly from a URL, handling signed-out and missing-item cases gracefully. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Deep links that dump users on a login wall with no return path.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 830 · Home screen widget

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** One useful glanceable widget, not a mini app.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Add a home screen widget for [app] showing the single most-checked value, updating on a sensible schedule and tapping through to the right screen. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Widgets showing stale numbers as if live.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 831 · Icon shortcuts

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Long-press the app icon for the top actions.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Add long-press icon shortcuts to [app] for its three most common actions, each landing on the correct screen ready to act. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Shortcuts to screens that need sign-in first with no explanation.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 832 · Text size adjustment

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** In-app text scaling that respects the system setting.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Support dynamic text size in [app] following the system setting plus an in-app adjustment, layouts tested at the largest size without clipping. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Text scaling that breaks buttons and tab bars.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 833 · Delete account button

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Account deletion findable in settings, honestly explained.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Add delete-account to [app] settings with a plain explanation of what is removed and when, confirmation, and completion without contacting support. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Deletion that only deactivates while claiming removal.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 834 · Export my data

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Users can take their data out in a usable file.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Add data export to [app] delivering the user's own data in a standard format, with progress state and a secure download link that expires. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Exports missing the data users actually created.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 835 · Help chat inside the app

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Support reachable without leaving the app.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Add in-app help to [app]: searchable answers first, then a chat or message route with realistic response-time wording and conversation history kept. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Chat widgets with nobody ever answering.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 836 · Version number in settings

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Visible version helps support and bug reports.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Show the app version and build in [app] settings, tappable to copy, so users can quote it in support messages. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Version numbers hidden behind secret taps.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 837 · Language picker

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Language choice inside the app, applied immediately.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Add a language picker to [app] listing languages in their own names, applying immediately including layout direction where needed. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Machine-translated languages listed as fully supported.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 838 · Notification settings by type

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Per-type toggles instead of one master switch.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Split notification settings in [app] by type with plain descriptions, each toggle honoured immediately and reflected in what is actually sent. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Toggles that do not stop the notifications.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 839 · Next key jumps to next box

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** Keyboard next moves through forms in order.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Make the keyboard next key move through [form] fields in visual order in [app], last field showing done or submit, with focus always visible. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Next jumping in code order, not reading order.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 840 · System search integration

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** App content findable from the phone's own search.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Index [app] main content for system search so items appear in phone-wide results and open on the correct screen, excluding private items. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Indexing private content into system search.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 841 · Share to Stories

**Category:** @arshan.adili — App UI / UX

**What it does (plain English):** One tap sends a designed card to Stories.

**Best used on:** Apps, product checklists, launch readiness

**Copy-paste prompt (replace [BRACKETS]):** Add share-to-Stories in [app] generating a designed vertical card from [item] with real data, previewed before posting, nothing shared without the tap. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Cards containing data the user did not choose to share.

**Source reel:** @arshan.adili — Twenty app features to ask AI to add (14 Dec 2026) https://www.instagram.com/reel/Dg8eq1nyXki/

## 842 · No ad before the balance

**Category:** @theecommguy — App UI / UX

**What it does (plain English):** The first screen shows the user's money, not a sales banner.

**Best used on:** Banking/finance apps, dashboards, account home screens

**Copy-paste prompt (replace [BRACKETS]):** Redesign the home screen of [finance app] so the first thing shown is the user's own money; move any product promotion below the accounts or into a dismissible card that never pushes the balance off screen. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Promotions that reappear every open.

**Source reel:** @theecommguy — Banking app homepage redesign (28 Dec 2026) https://www.instagram.com/reel/DhgnnxTiMDR/

## 843 · One total, up top

**Category:** @theecommguy — App UI / UX

**What it does (plain English):** A single combined total answers 'how much do I have' without mental maths.

**Best used on:** Banking/finance apps, dashboards, account home screens

**Copy-paste prompt (replace [BRACKETS]):** Put one combined total at the top of [app] home, labelled in plain words (e.g. cash you have), calculated from [accounts] and updated live; show the per-account breakdown directly underneath. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Totals that silently include money owed.

**Source reel:** @theecommguy — Banking app homepage redesign (28 Dec 2026) https://www.instagram.com/reel/DhgnnxTiMDR/

## 844 · Send, pay, deposit in one tap

**Category:** @theecommguy — App UI / UX

**What it does (plain English):** The three money actions sit directly under the total.

**Best used on:** Banking/finance apps, dashboards, account home screens

**Copy-paste prompt (replace [BRACKETS]):** Place the primary money actions [send/pay/deposit] as large one-tap buttons directly under the total on [app] home, each opening its flow in one step with the source account pre-selected. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Actions buried in menus or behind long-press.

**Source reel:** @theecommguy — Banking app homepage redesign (28 Dec 2026) https://www.instagram.com/reel/DhgnnxTiMDR/

## 845 · Plain account names

**Category:** @theecommguy — App UI / UX

**What it does (plain English):** Accounts are named for what they are, not by long numbers.

**Best used on:** Banking/finance apps, dashboards, account home screens

**Copy-paste prompt (replace [BRACKETS]):** Label accounts in [app] with plain names (chequing, savings, investments) and only the last few digits small underneath; never make users decode full account numbers to tell accounts apart. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hiding digits users need to verify the right account.

**Source reel:** @theecommguy — Banking app homepage redesign (28 Dec 2026) https://www.instagram.com/reel/DhgnnxTiMDR/

## 846 · What you owe, and when

**Category:** @theecommguy — App UI / UX

**What it does (plain English):** Debt is separated from money owned, with amount and due day together.

**Best used on:** Banking/finance apps, dashboards, account home screens

**Copy-paste prompt (replace [BRACKETS]):** Show money owed in [app] separately from money owned, always as amount plus due day (e.g. due Friday) in one line, with a one-tap pay action beside it. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Owed amounts styled to look like positive balances.

**Source reel:** @theecommguy — Banking app homepage redesign (28 Dec 2026) https://www.instagram.com/reel/DhgnnxTiMDR/

## 847 · Spending graph over quick links

**Category:** @theecommguy — App UI / UX

**What it does (plain English):** A simple month-spending chart replaces rarely used link lists.

**Best used on:** Banking/finance apps, dashboards, account home screens

**Copy-paste prompt (replace [BRACKETS]):** Replace low-use quick links on [app] home with a simple spending summary for [period]: total spent plus a small bar/line graph, tappable through to the full breakdown with real data only. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Graphs with invented or stale numbers.

**Source reel:** @theecommguy — Banking app homepage redesign (28 Dec 2026) https://www.instagram.com/reel/DhgnnxTiMDR/

## 848 · Four clear tabs

**Category:** @theecommguy — App UI / UX

**What it does (plain English):** Navigation is cut to four tabs with statements one tap away.

**Best used on:** Banking/finance apps, dashboards, account home screens

**Copy-paste prompt (replace [BRACKETS]):** Consolidate [app] navigation to four clearly labelled tabs (home, activity, statements, more), merging duplicate pages, so statements/documents are reachable in one tap from anywhere. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Cutting tabs users actually need daily.

**Source reel:** @theecommguy — Banking app homepage redesign (28 Dec 2026) https://www.instagram.com/reel/DhgnnxTiMDR/

## 849 · Edge glow while loading

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** The screen edges glow softly while the app works, instead of a spinner.

**Best used on:** Apps, product UI, loading and success states

**Copy-paste prompt (replace [BRACKETS]):** While [app] is loading or thinking, glow the screen edges with a soft [brand colour] aura that breathes slowly, fading out the moment content is ready; keep a text status for screen readers. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Glow that never stops when loading fails.

**Source reel:** @charles.unemployed — Ten high-craft transitions to ask for by name (28 Dec 2026) https://www.instagram.com/reel/Dhga_iNRW4_/

## 850 · Arc paths into cart

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Items travel in a curved arc to the cart, not a straight line.

**Best used on:** Apps, product UI, loading and success states

**Copy-paste prompt (replace [BRACKETS]):** Animate [item] into the cart along a curved arc path with slight scale-down, landing with a small cart-badge pop, so the eye follows where it went. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Arcs so wide they leave the viewport.

**Source reel:** @charles.unemployed — Ten high-craft transitions to ask for by name (28 Dec 2026) https://www.instagram.com/reel/Dhga_iNRW4_/

## 851 · Squash and stretch toggle

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** The toggle knob deforms as it moves, then settles round.

**Best used on:** Apps, product UI, loading and success states

**Copy-paste prompt (replace [BRACKETS]):** Give the toggle in [component] squash-and-stretch: the knob elongates in the direction of travel, then settles back to round with a soft spring, state readable throughout. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Deformation that hides the on/off state.

**Source reel:** @charles.unemployed — Ten high-craft transitions to ask for by name (28 Dec 2026) https://www.instagram.com/reel/Dhga_iNRW4_/

## 852 · Text morph on state change

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Shared letters slide over; only new letters fade in.

**Best used on:** Apps, product UI, loading and success states

**Copy-paste prompt (replace [BRACKETS]):** When a label changes state in [component] (e.g. sign in to signed in), keep shared letters in place sliding to their new positions and fade only the new letters in, no full-text flash. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Morphs that make text unreadable mid-change.

**Source reel:** @charles.unemployed — Ten high-craft transitions to ask for by name (28 Dec 2026) https://www.instagram.com/reel/Dhga_iNRW4_/

## 853 · Staggered FAB fan-out

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Menu buttons appear one after another, not all at once.

**Best used on:** Apps, product UI, loading and success states

**Copy-paste prompt (replace [BRACKETS]):** Fan out the floating action menu in [app] with buttons appearing one after another about 40-60ms apart, reversing faster on close, each button labelled. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Staggers so slow the last button feels late.

**Source reel:** @charles.unemployed — Ten high-craft transitions to ask for by name (28 Dec 2026) https://www.instagram.com/reel/Dhga_iNRW4_/

## 854 · Genie shrink to icon

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** A closing window shrinks into its own button like a genie.

**Best used on:** Apps, product UI, loading and success states

**Copy-paste prompt (replace [BRACKETS]):** Animate [panel] closing by shrinking and warping toward the button that opened it, so users see where it went; reopening reverses the same path. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Warping that distorts text at rest.

**Source reel:** @charles.unemployed — Ten high-craft transitions to ask for by name (28 Dec 2026) https://www.instagram.com/reel/Dhga_iNRW4_/

## 855 · Blur icon swap

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Icons blur into each other during a state swap.

**Best used on:** Apps, product UI, loading and success states

**Copy-paste prompt (replace [BRACKETS]):** Swap icons in [component] by blurring the old icon out as the new one blurs in at the same spot and size, about 200ms, no jump in layout. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Blur left on the resting icon.

**Source reel:** @charles.unemployed — Ten high-craft transitions to ask for by name (28 Dec 2026) https://www.instagram.com/reel/Dhga_iNRW4_/

## 856 · Rolling digit odometer

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** Digits roll one at a time with motion blur as values change.

**Best used on:** Apps, product UI, loading and success states

**Copy-paste prompt (replace [BRACKETS]):** Animate number changes in [component] digit by digit like an odometer, each digit rolling with slight blur and finishing left to right, final value exact and tabular. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Rolling past the real value or inventing numbers.

**Source reel:** @charles.unemployed — Ten high-craft transitions to ask for by name (28 Dec 2026) https://www.instagram.com/reel/Dhga_iNRW4_/

## 857 · Icon expands to search

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** The magnifier unrolls into a full search field.

**Best used on:** Apps, product UI, loading and success states

**Copy-paste prompt (replace [BRACKETS]):** Make the search icon in [header] expand into a full search field in place, icon sliding to the field's edge, focus landing in the input, closing reverses it. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Expansion that pushes other header actions off screen.

**Source reel:** @charles.unemployed — Ten high-craft transitions to ask for by name (28 Dec 2026) https://www.instagram.com/reel/Dhga_iNRW4_/

## 858 · Ring closes into checkmark

**Category:** @charles.unemployed — Transitions

**What it does (plain English):** The loading ring completes, becomes a checkbox, draws its tick.

**Best used on:** Apps, product UI, loading and success states

**Copy-paste prompt (replace [BRACKETS]):** Turn the loading ring in [component] into the success state: the ring closes, settles into a checkbox outline, then draws its own checkmark, confirmed by the real result only. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Showing success before the action actually succeeds.

**Source reel:** @charles.unemployed — Ten high-craft transitions to ask for by name (28 Dec 2026) https://www.instagram.com/reel/Dhga_iNRW4_/

## 859 · Subject floating on plain sky

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Background removed so the building floats on a clean sky.

**Best used on:** Posters, hero images, architecture/property visuals

**Copy-paste prompt (replace [BRACKETS]):** Cut out [building/subject] from its photo and place it floating on a plain sky background in [poster/hero], edges clean, subject large and centred. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Cut-out halos around complex edges.

**Source reel:** @charles.unemployed — Fragmented architecture poster in five steps (28 Dec 2026) https://www.instagram.com/reel/Dhga5HXxxFT/

## 860 · Warm grade, deeper sky

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Warm subject against a deeper blue sky for contrast.

**Best used on:** Posters, hero images, architecture/property visuals

**Copy-paste prompt (replace [BRACKETS]):** Colour-grade [image] warmer on the subject while deepening the sky to a richer blue, keeping skin/product colours believable. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Over-grading until colours look fake.

**Source reel:** @charles.unemployed — Fragmented architecture poster in five steps (28 Dec 2026) https://www.instagram.com/reel/Dhga5HXxxFT/

## 861 · Thin serif title, tiny labels

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Elegant thin serif headline with small factual labels.

**Best used on:** Posters, hero images, architecture/property visuals

**Copy-paste prompt (replace [BRACKETS]):** Set the title on [poster] in a thin serif with tiny factual labels (place, category) in small capitals, generous empty space around them. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Tiny labels that become unreadable at mobile size.

**Source reel:** @charles.unemployed — Fragmented architecture poster in five steps (28 Dec 2026) https://www.instagram.com/reel/Dhga5HXxxFT/

## 862 · Cut into rectangles, nudge each

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** The image is sliced into blocks, each shifted slightly.

**Best used on:** Posters, hero images, architecture/property visuals

**Copy-paste prompt (replace [BRACKETS]):** Slice [subject image] into rectangular sections and nudge each a few pixels in different directions so the subject stays recognisable but broken, big blocks barely moving. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Nudges so large the subject falls apart.

**Source reel:** @charles.unemployed — Fragmented architecture poster in five steps (28 Dec 2026) https://www.instagram.com/reel/Dhga5HXxxFT/

## 863 · Drag pieces outward

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Small fragments fly off the edges while the core stays intact.

**Best used on:** Posters, hero images, architecture/property visuals

**Copy-paste prompt (replace [BRACKETS]):** Drag small fragments of [subject] outward from the edges to create a dispersion effect, keeping the main blocks almost still so it still reads as one subject. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fragments covering the title or CTA.

**Source reel:** @charles.unemployed — Fragmented architecture poster in five steps (28 Dec 2026) https://www.instagram.com/reel/Dhga5HXxxFT/

## 864 · Darken the sky with curves

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Curves darken the background first so the glow can show.

**Best used on:** Posters, album/cover art, night hero images

**Copy-paste prompt (replace [BRACKETS]):** Darken the sky/background of [image] with a curves adjustment before adding any glow, so highlights have something dark to bloom against. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Crushing shadow detail to pure black.

**Source reel:** @charles.unemployed — Light-bloom poster: lens flare on Screen (28 Dec 2026) https://www.instagram.com/reel/Dhgaui8xNbN/

## 865 · Extra-wide title, distorted up

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A wide typeface warped upward for energy.

**Best used on:** Posters, album/cover art, night hero images

**Copy-paste prompt (replace [BRACKETS]):** Set [title] in an extra-wide typeface and distort/warp it upward slightly in [poster], keeping every letter legible. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Warping that makes the title unreadable.

**Source reel:** @charles.unemployed — Light-bloom poster: lens flare on Screen (28 Dec 2026) https://www.instagram.com/reel/Dhgaui8xNbN/

## 866 · Stacked title with dark stroke

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Three copies of the title, each outlined, avoid a colour blob.

**Best used on:** Posters, album/cover art, night hero images

**Copy-paste prompt (replace [BRACKETS]):** Stack three copies of [title] tightly in [poster], each with a dark stroke/outline so overlapping bright letters stay separate instead of merging into a blob. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Strokes so thick they fill letter counters.

**Source reel:** @charles.unemployed — Light-bloom poster: lens flare on Screen (28 Dec 2026) https://www.instagram.com/reel/Dhgaui8xNbN/

## 867 · Huge outline-only star

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A giant shape at 0% fill leaves just its outline.

**Best used on:** Posters, album/cover art, night hero images

**Copy-paste prompt (replace [BRACKETS]):** Draw one huge [shape] behind the subject in [poster] with fill at 0% so only its outline shows, cropped by the frame edges. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Outline competing with the subject.

**Source reel:** @charles.unemployed — Light-bloom poster: lens flare on Screen (28 Dec 2026) https://www.instagram.com/reel/Dhgaui8xNbN/

## 868 · Lens flare on Screen blend

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A flare photo on Screen blend spills light; black disappears.

**Best used on:** Posters, album/cover art, night hero images

**Copy-paste prompt (replace [BRACKETS]):** Place a lens-flare/light image over [subject] set to Screen blend mode so the black drops out and only light spills around them; lower opacity until it feels photographed, not pasted. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Flare covering faces or text.

**Source reel:** @charles.unemployed — Light-bloom poster: lens flare on Screen (28 Dec 2026) https://www.instagram.com/reel/Dhgaui8xNbN/

## 869 · Inverted backdrop

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** The background is inverted to start the ethereal look.

**Best used on:** Posters, fashion/beauty visuals, cover art

**Copy-paste prompt (replace [BRACKETS]):** Invert the backdrop of [portrait/poster] while keeping the subject natural, creating a negative-space stage behind them. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Inverting skin tones by accident.

**Source reel:** @charles.unemployed — Ethereal poster: inverted hair, teal grade (16 Dec 2026) https://www.instagram.com/reel/DhBdNUJRpIV/

## 870 · Gradient map the scene

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A gradient map recolours shadows and highlights as one palette.

**Best used on:** Posters, fashion/beauty visuals, cover art

**Copy-paste prompt (replace [BRACKETS]):** Apply a gradient map to [image] mapping shadows to [dark colour] and highlights to [light colour] so the whole scene shares one palette. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Gradient maps that destroy contrast.

**Source reel:** @charles.unemployed — Ethereal poster: inverted hair, teal grade (16 Dec 2026) https://www.instagram.com/reel/DhBdNUJRpIV/

## 871 · Blend colours into the floor

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Colour spills from subject into the floor/ground.

**Best used on:** Posters, fashion/beauty visuals, cover art

**Copy-paste prompt (replace [BRACKETS]):** Blend the subject's colours down into the floor of [poster] with a soft gradient so they sit in the scene instead of floating on it. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Colour spill that looks like a stain.

**Source reel:** @charles.unemployed — Ethereal poster: inverted hair, teal grade (16 Dec 2026) https://www.instagram.com/reel/DhBdNUJRpIV/

## 872 · Classical serif type

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A Bodoni-style serif gives the poster its editorial voice.

**Best used on:** Posters, fashion/beauty visuals, cover art

**Copy-paste prompt (replace [BRACKETS]):** Set [title] in a high-contrast classical serif (Bodoni-style) in [poster], large, with small supporting text kept quiet. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Thin serifs disappearing at small sizes.

**Source reel:** @charles.unemployed — Ethereal poster: inverted hair, teal grade (16 Dec 2026) https://www.instagram.com/reel/DhBdNUJRpIV/

## 873 · Inverted glowing hair

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Hair inverted under the grade glows against the scene.

**Best used on:** Posters, fashion/beauty visuals, cover art

**Copy-paste prompt (replace [BRACKETS]):** Invert only the hair region of [portrait] under the colour grade so it glows light against the darker scene, edges feathered. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hard mask edges around hair.

**Source reel:** @charles.unemployed — Ethereal poster: inverted hair, teal grade (16 Dec 2026) https://www.instagram.com/reel/DhBdNUJRpIV/

## 874 · Light spill on the face

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** A soft light spill models the face after grading.

**Best used on:** Posters, fashion/beauty visuals, cover art

**Copy-paste prompt (replace [BRACKETS]):** Add a soft directional light spill across the face in [poster] after grading, keeping features readable and skin believable. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Spill that blows out highlights.

**Source reel:** @charles.unemployed — Ethereal poster: inverted hair, teal grade (16 Dec 2026) https://www.instagram.com/reel/DhBdNUJRpIV/

## 875 · Teal regrade, dust and scratches

**Category:** @charles.unemployed — Poster design

**What it does (plain English):** Final teal grade plus film dust/scratches for texture.

**Best used on:** Posters, fashion/beauty visuals, cover art

**Copy-paste prompt (replace [BRACKETS]):** Regrade [poster] toward teal in the shadows, then add subtle dust and scratches at low opacity for film texture, never over the title. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Texture that reads as dirt on screen.

**Source reel:** @charles.unemployed — Ethereal poster: inverted hair, teal grade (16 Dec 2026) https://www.instagram.com/reel/DhBdNUJRpIV/

## 876 · MotionSites for transitions

**Category:** @charles.unemployed — AI workflow / Tools

**What it does (plain English):** A catalog of polished animations to borrow patterns from.

**Best used on:** Websites, dashboards, app UI built with AI

**Copy-paste prompt (replace [BRACKETS]):** Before building [page], browse a transition catalog such as MotionSites for one animation pattern that fits [section], then rebuild it in our own code and brand colours; do not copy assets. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Copying library assets without checking licence.

**Source reel:** @charles.unemployed — Ten UI libraries that kill the generic look (19 Dec 2026) https://www.instagram.com/reel/DhI2acER___/

## 877 · HorizonX templates and backgrounds

**Category:** @charles.unemployed — AI workflow / Tools

**What it does (plain English):** Templates/backgrounds like interactive carousels as starting points.

**Best used on:** Websites, dashboards, app UI built with AI

**Copy-paste prompt (replace [BRACKETS]):** Use a template/background library such as HorizonX as a layout starting point for [section], then replace all content, colours and type with [brand] so nothing looks templated. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Shipping the template look unchanged.

**Source reel:** @charles.unemployed — Ten UI libraries that kill the generic look (19 Dec 2026) https://www.instagram.com/reel/DhI2acER___/

## 878 · Libraries.dev free effects

**Category:** @charles.unemployed — AI workflow / Tools

**What it does (plain English):** Free effects for AI apps, e.g. pixelated image loading.

**Best used on:** Websites, dashboards, app UI built with AI

**Copy-paste prompt (replace [BRACKETS]):** Add one free effect from a library such as Libraries.dev to [component] (e.g. pixelated image reveal while generating), checking licence and performance first. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Effects that slow the page they decorate.

**Source reel:** @charles.unemployed — Ten UI libraries that kill the generic look (19 Dec 2026) https://www.instagram.com/reel/DhI2acER___/

## 879 · Bencho interactive blocks

**Category:** @charles.unemployed — AI workflow / Tools

**What it does (plain English):** Small interactive blocks like heat-map hover.

**Best used on:** Websites, dashboards, app UI built with AI

**Copy-paste prompt (replace [BRACKETS]):** Add one small interactive block in the style of Bencho to [page] (e.g. heat-map hover on [data]) that rewards exploration without hiding information. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Interactivity with no information payoff.

**Source reel:** @charles.unemployed — Ten UI libraries that kill the generic look (19 Dec 2026) https://www.instagram.com/reel/DhI2acER___/

## 880 · BoardUI dashboard charts

**Category:** @charles.unemployed — AI workflow / Tools

**What it does (plain English):** Dashboard-first components with polished earnings charts.

**Best used on:** Websites, dashboards, app UI built with AI

**Copy-paste prompt (replace [BRACKETS]):** Build [dashboard] from dashboard-grade components in the style of BoardUI: labelled charts, tabular numbers, one hero metric, quiet supporting stats. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Pretty charts with unlabelled axes.

**Source reel:** @charles.unemployed — Ten UI libraries that kill the generic look (19 Dec 2026) https://www.instagram.com/reel/DhI2acER___/

## 881 · beUI animated components

**Category:** @charles.unemployed — AI workflow / Tools

**What it does (plain English):** Creative animated components like a pull-out 3D bookshelf.

**Best used on:** Websites, dashboards, app UI built with AI

**Copy-paste prompt (replace [BRACKETS]):** Use one creative animated component in the style of beUI for [section] (e.g. bookshelf that pulls books out on hover/tap), with a static fallback list for mobile and reduced motion. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Animation as the only way to reach content.

**Source reel:** @charles.unemployed — Ten UI libraries that kill the generic look (19 Dec 2026) https://www.instagram.com/reel/DhI2acER___/

## 882 · Transitions.dev catalog

**Category:** @charles.unemployed — AI workflow / Tools

**What it does (plain English):** A transition catalog including animated weather switchers.

**Best used on:** Websites, dashboards, app UI built with AI

**Copy-paste prompt (replace [BRACKETS]):** Pick one transition from a catalog such as Transitions.dev for [component] state changes (e.g. weather sunny/cloudy/rainy), timing 250-400ms ease-out. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Mixing many transition styles on one page.

**Source reel:** @charles.unemployed — Ten UI libraries that kill the generic look (19 Dec 2026) https://www.instagram.com/reel/DhI2acER___/

## 883 · UIArc curated components

**Category:** @charles.unemployed — AI workflow / Tools

**What it does (plain English):** A hundred-plus curated components for inspiration.

**Best used on:** Websites, dashboards, app UI built with AI

**Copy-paste prompt (replace [BRACKETS]):** Browse a curated component gallery such as UIArc for [component] inspiration, shortlist three patterns, and implement the simplest one that fits [brand]. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Collecting inspiration instead of shipping.

**Source reel:** @charles.unemployed — Ten UI libraries that kill the generic look (19 Dec 2026) https://www.instagram.com/reel/DhI2acER___/

## 884 · Kobra sound-reactive components

**Category:** @charles.unemployed — AI workflow / Tools

**What it does (plain English):** Components that answer interaction with small sound effects.

**Best used on:** Websites, dashboards, app UI built with AI

**Copy-paste prompt (replace [BRACKETS]):** Add optional sound feedback to [component] interactions in the style of Kobra: short, quiet, off by default or easily muted, never on page load. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Sound that startles or cannot be muted.

**Source reel:** @charles.unemployed — Ten UI libraries that kill the generic look (19 Dec 2026) https://www.instagram.com/reel/DhI2acER___/

## 885 · EvilCharts animate-in charts

**Category:** @charles.unemployed — AI workflow / Tools

**What it does (plain English):** Polished charts with smooth animate-in transitions.

**Best used on:** Websites, dashboards, app UI built with AI

**Copy-paste prompt (replace [BRACKETS]):** Animate [chart] in with a smooth draw/grow transition in the style of EvilCharts, values labelled, animation once on view, final state exact. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Chart animation that misstates values mid-way.

**Source reel:** @charles.unemployed — Ten UI libraries that kill the generic look (19 Dec 2026) https://www.instagram.com/reel/DhI2acER___/

## 886 · Notes-app screenshot ad

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** A plain notes screenshot reads like a real user's plan.

**Best used on:** App marketing, social ads, launch creative

**Copy-paste prompt (replace [BRACKETS]):** Make an ad for [app] styled as a plain notes-app screenshot: a real problem, a short list, the app named once at the end; label it sponsored where required and use only true claims. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Fake screenshots implying real users.

**Source reel:** @arshan.adili — App ads that are not pretty: five formats to test (14 Dec 2026) https://www.instagram.com/reel/Dg8OHj3SrA7/

## 887 · Text-message screenshot ad

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** A chat thread shows the problem and the fix in dialogue.

**Best used on:** App marketing, social ads, launch creative

**Copy-paste prompt (replace [BRACKETS]):** Write an ad for [app] as a short text-message thread: one person asks how the problem got solved, the other names [app] in one line; keep it believable and disclose it is an ad. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Invented conversations presented as real.

**Source reel:** @arshan.adili — App ads that are not pretty: five formats to test (14 Dec 2026) https://www.instagram.com/reel/Dg8OHj3SrA7/

## 888 · Shaky screen-recording ad

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** An unpolished phone recording of the real app in use.

**Best used on:** App marketing, social ads, launch creative

**Copy-paste prompt (replace [BRACKETS]):** Record [app] being used on a real phone, slightly shaky and unscripted, solving [task] in under 15 seconds, captions on, no studio polish. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Recordings too shaky to follow.

**Source reel:** @arshan.adili — App ads that are not pretty: five formats to test (14 Dec 2026) https://www.instagram.com/reel/Dg8OHj3SrA7/

## 889 · You plus a real review

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** Founder on camera beside a genuine store review.

**Best used on:** App marketing, social ads, launch creative

**Copy-paste prompt (replace [BRACKETS]):** Film yourself beside a real, unedited store review of [app] (with permission where needed), reading the one line that matters; never fabricate or edit review text. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Cherry-picked or altered reviews.

**Source reel:** @arshan.adili — App ads that are not pretty: five formats to test (14 Dec 2026) https://www.instagram.com/reel/Dg8OHj3SrA7/

## 890 · One big line ad

**Category:** @arshan.adili — Social carousels

**What it does (plain English):** A plain screen with a single large honest line.

**Best used on:** App marketing, social ads, launch creative

**Copy-paste prompt (replace [BRACKETS]):** Make a plain ad for [app] with one large line naming the painful truth your users recognise, app name small below, nothing else competing. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Lines that promise results you cannot prove.

**Source reel:** @arshan.adili — App ads that are not pretty: five formats to test (14 Dec 2026) https://www.instagram.com/reel/Dg8OHj3SrA7/

## 891 · Write the plan before code

**Category:** @arshan.adili — AI workflow

**What it does (plain English):** A written plan first, no code yet.

**Best used on:** AI-assisted app/site builds, vibe coding

**Copy-paste prompt (replace [BRACKETS]):** Before writing code for [app/feature], write a plan file covering scope, screens, data and edge cases, and stop for review; no code in this step. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Plans so long nobody reads them.

**Source reel:** @arshan.adili — Five rules for building apps with AI (12 Dec 2026) https://www.instagram.com/reel/Dg3sta3xHn_/

## 892 · Fresh chat tears the plan apart

**Category:** @arshan.adili — AI workflow

**What it does (plain English):** A new chat reviews the plan adversarially.

**Best used on:** AI-assisted app/site builds, vibe coding

**Copy-paste prompt (replace [BRACKETS]):** Open a fresh chat with no history, give it the plan for [app], and ask it to tear the plan apart: missing cases, wrong assumptions, simpler alternatives. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Reviewers who only praise the plan.

**Source reel:** @arshan.adili — Five rules for building apps with AI (12 Dec 2026) https://www.instagram.com/reel/Dg3sta3xHn_/

## 893 · Review again after code

**Category:** @arshan.adili — AI workflow

**What it does (plain English):** The same teardown runs on the finished code.

**Best used on:** AI-assisted app/site builds, vibe coding

**Copy-paste prompt (replace [BRACKETS]):** After [feature] is built, run a fresh review of the code against the original plan and list every deviation before calling it done. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Skipping the post-build review under time pressure.

**Source reel:** @arshan.adili — Five rules for building apps with AI (12 Dec 2026) https://www.instagram.com/reel/Dg3sta3xHn_/

## 894 · Second model reviews

**Category:** @arshan.adili — AI workflow

**What it does (plain English):** A different model checks what the first missed.

**Best used on:** AI-assisted app/site builds, vibe coding

**Copy-paste prompt (replace [BRACKETS]):** Have a second, different AI model review the diff for [feature] and report bugs, security issues and simplifications the first model missed. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Treating either model's word as proof.

**Source reel:** @arshan.adili — Five rules for building apps with AI (12 Dec 2026) https://www.instagram.com/reel/Dg3sta3xHn_/

## 895 · Hooks, not just rules

**Category:** @arshan.adili — AI workflow

**What it does (plain English):** Rules enforced by hooks beat rules written in docs.

**Best used on:** AI-assisted app/site builds, vibe coding

**Copy-paste prompt (replace [BRACKETS]):** Turn the important rules for [project] into automated hooks/checks (lint, tests, pre-commit) instead of only writing them in instructions, so violations fail loudly. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Hooks so strict they block all work.

**Source reel:** @arshan.adili — Five rules for building apps with AI (12 Dec 2026) https://www.instagram.com/reel/Dg3sta3xHn_/

## 896 · Logo drop on pull-to-refresh

**Category:** @arshan.adili — App transitions

**What it does (plain English):** The brand mark drops/drips in when refreshing.

**Best used on:** Apps, delight moments, shareable micro-interactions

**Copy-paste prompt (replace [BRACKETS]):** On pull-to-refresh in [app], drop the [brand] logo in with a soft liquid settle while loading, then fade it out as content arrives; keep a text status too. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Refresh animation longer than the refresh.

**Source reel:** @arshan.adili — Ten app animations users will screen-record (14 Dec 2026) https://www.instagram.com/reel/Dg8Wq1XSJyP/

## 897 · Ticket tear on booking

**Category:** @arshan.adili — App transitions

**What it does (plain English):** The booked ticket tears along its perforation.

**Best used on:** Apps, delight moments, shareable micro-interactions

**Copy-paste prompt (replace [BRACKETS]):** When [ticket/booking] confirms in [app], animate it tearing along a perforated line into stub and ticket, details readable on both parts. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Tearing before payment actually confirms.

**Source reel:** @arshan.adili — Ten app animations users will screen-record (14 Dec 2026) https://www.instagram.com/reel/Dg8Wq1XSJyP/

## 898 · Receipt prints after payment

**Category:** @arshan.adili — App transitions

**What it does (plain English):** The receipt slides out like a printer after paying.

**Best used on:** Apps, delight moments, shareable micro-interactions

**Copy-paste prompt (replace [BRACKETS]):** After payment in [app], print the receipt out from under the card with a slight paper curl, totals exact, share/save actions below. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Receipt animation delaying the confirmation.

**Source reel:** @arshan.adili — Ten app animations users will screen-record (14 Dec 2026) https://www.instagram.com/reel/Dg8Wq1XSJyP/

## 899 · Streak flame grows daily

**Category:** @arshan.adili — App transitions

**What it does (plain English):** The streak flame grows with each day kept.

**Best used on:** Apps, delight moments, shareable micro-interactions

**Copy-paste prompt (replace [BRACKETS]):** Grow the streak flame in [app] a little each consecutive day, size capped, day count always shown as a number beside it. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Flames that shame users for a missed day.

**Source reel:** @arshan.adili — Ten app animations users will screen-record (14 Dec 2026) https://www.instagram.com/reel/Dg8Wq1XSJyP/

## 900 · Bouncing typing dots

**Category:** @arshan.adili — App transitions

**What it does (plain English):** Three coloured dots bounce while the other side types.

**Best used on:** Apps, delight moments, shareable micro-interactions

**Copy-paste prompt (replace [BRACKETS]):** Show three bouncing typing dots in [chat] while the other side is typing, stopping the instant the message arrives or typing stops. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Dots that bounce forever after a disconnect.

**Source reel:** @arshan.adili — Ten app animations users will screen-record (14 Dec 2026) https://www.instagram.com/reel/Dg8Wq1XSJyP/

## 901 · Strike line through done task

**Category:** @arshan.adili — App transitions

**What it does (plain English):** A pen line strikes through the finished task.

**Best used on:** Apps, delight moments, shareable micro-interactions

**Copy-paste prompt (replace [BRACKETS]):** When a task is completed in [app], draw a pen-like strike line through it left to right, then fade the row to done styling; undo restores it. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Strike lines that hide the task text.

**Source reel:** @arshan.adili — Ten app animations users will screen-record (14 Dec 2026) https://www.instagram.com/reel/Dg8Wq1XSJyP/

## 902 · Done stamp slams down

**Category:** @arshan.adili — App transitions

**What it does (plain English):** A DONE stamp slams onto the completed item.

**Best used on:** Apps, delight moments, shareable micro-interactions

**Copy-paste prompt (replace [BRACKETS]):** Stamp DONE onto [completed item] in [app] with a quick scale-down slam and slight rotation, only on real completion, undo removes it. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Stamps covering the content they celebrate.

**Source reel:** @arshan.adili — Ten app animations users will screen-record (14 Dec 2026) https://www.instagram.com/reel/Dg8Wq1XSJyP/

## 903 · Polaroid develops

**Category:** @arshan.adili — App transitions

**What it does (plain English):** A photo develops into a framed instant print.

**Best used on:** Apps, delight moments, shareable micro-interactions

**Copy-paste prompt (replace [BRACKETS]):** Develop [photo] in [app] from washed-out to full colour inside an instant-print frame over about a second, caption space below. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Develop effects that alter the saved photo.

**Source reel:** @arshan.adili — Ten app animations users will screen-record (14 Dec 2026) https://www.instagram.com/reel/Dg8Wq1XSJyP/

## 904 · Envelope invite slides out

**Category:** @arshan.adili — App transitions

**What it does (plain English):** The invitation slides out of its envelope.

**Best used on:** Apps, delight moments, shareable micro-interactions

**Copy-paste prompt (replace [BRACKETS]):** Slide the invitation card out of an envelope in [app] when opened, details readable without further taps, RSVP actions below. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Envelope animation hiding the date or venue.

**Source reel:** @arshan.adili — Ten app animations users will screen-record (14 Dec 2026) https://www.instagram.com/reel/Dg8Wq1XSJyP/

## 905 · Map pin drops and bounces

**Category:** @arshan.adili — App transitions

**What it does (plain English):** The pin drops onto the location and bounces once.

**Best used on:** Apps, delight moments, shareable micro-interactions

**Copy-paste prompt (replace [BRACKETS]):** Drop the map pin onto [location] in [app] with one soft bounce and a small shadow grow, address label appearing beside it. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Bouncing pins that obscure the exact spot.

**Source reel:** @arshan.adili — Ten app animations users will screen-record (14 Dec 2026) https://www.instagram.com/reel/Dg8Wq1XSJyP/

## 906 · One worktree per session

**Category:** @arshan.adili — AI workflow / Tools

**What it does (plain English):** Each AI session gets its own git worktree and feature.

**Best used on:** AI-assisted development, parallel feature work

**Copy-paste prompt (replace [BRACKETS]):** Set up parallel AI coding for [project]: one git worktree per feature ([feature A], [feature B], [feature C]) so sessions never edit the same files; list the exact commands and merge order. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Parallel sessions editing shared files.

**Source reel:** @arshan.adili — Run three AI coding sessions in parallel (12 Dec 2026) https://www.instagram.com/reel/Dg4C-2BRjlC/

## 907 · Background the session

**Category:** @arshan.adili — AI workflow / Tools

**What it does (plain English):** Send a working session to the background, free the terminal.

**Best used on:** AI-assisted development, parallel feature work

**Copy-paste prompt (replace [BRACKETS]):** Document how to send a running AI coding session for [project] to the background and recall it, so the terminal stays free while it works. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Background sessions nobody checks on.

**Source reel:** @arshan.adili — Run three AI coding sessions in parallel (12 Dec 2026) https://www.instagram.com/reel/Dg4C-2BRjlC/

## 908 · Every session on one screen

**Category:** @arshan.adili — AI workflow / Tools

**What it does (plain English):** One view shows which sessions wait, work, or need input.

**Best used on:** AI-assisted development, parallel feature work

**Copy-paste prompt (replace [BRACKETS]):** Create a single status view for parallel AI sessions on [project]: each session's feature, state (working/waiting/needs input) and the question it is blocked on. Timing: 150-400ms ease-out/spring for micro-interactions, never linear or bouncy. No layout shift, never block clicks/reading, visible keyboard focus, tap targets at least 44px, test at 360px, and respect prefers-reduced-motion with an instant/simple fallback. Apply to [component] only; keep the rest unchanged.

**Watch out for:** Status views that go stale silently.

**Source reel:** @arshan.adili — Run three AI coding sessions in parallel (12 Dec 2026) https://www.instagram.com/reel/Dg4C-2BRjlC/
