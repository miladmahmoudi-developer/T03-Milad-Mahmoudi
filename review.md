# T03-Milad-Mahmoudi — grading

Graded against `../../reference-task/` using `../../grading/CHECKLIST.md`.

- **Commit graded:** `29065bc` (as submitted, before the fixes below were applied)
- **Files graded:** `index.html`, `css/reset.css`, `css/variables.css`, `css/fonts.css`, `css/style.css`

## Score: raw **62/100** + curve **+15** (raw 50–69) = **final 77 / 100** · Band: خوب (75+)

Raw breakdown: Design 36/60 · Code 26/40. Curve tiers (per `grading/CHECKLIST.md`):
raw `<50`→+20 · `50–69`→+15 · `70–79`→+10 · `≥80`→+0. Band is based on the **final**,
post-curve score.

> The best-organised stylesheet in the set so far — four files split cleanly into
> `reset` / `fonts` / `variables` / `style`, a dedicated `variables.css`, self-hosted
> Vazirmatn in three weights that actually resolve, a real `--font-family` token, and a BEM
> spine (`shopping-cart__…`, `product-item__…`, `payment-summary__value--total`) that is
> genuinely consistent where it is applied. The radio group is done properly too: hidden
> input, `:checked + .content` state, custom check mark, first option preselected.
> What holds it back is a recurring habit of **putting layout and content in the wrong
> place**: two pieces of visible text ("انتخاب آدرس" and the cart badge) live inside CSS
> `content:` strings, and four separators are absolutely-positioned `::after` bars pinned
> to magic offsets (`top: 6rem`, `4rem`, `12rem`, `9.5rem`) that any text wrap will
> desynchronise. Add a single breakpoint for the whole page, no `appearance: none` on the
> selects, zero `min-width: 0`, zero `:hover`, an `outline: none` reset with no
> `:focus-visible` behind it, and a subtotal that duplicates the grand total.

## Breakdown

### A. Design fidelity — 36/60
| # | Item | Score | Note |
|---|------|-------|------|
| A1 | RTL correctness | 8/8 | `<html lang="fa" dir="rtl">` (`index.html:2`) ✓. Right alignment is explicit rather than merely inherited — `.field label { text-align: right }` (`css/style.css:149`) and `.field input, .field select { text-align: right }` (`:162`), matching ref `style.css:263,183`. Desktop column order is correct: `.container { flex-direction: row }` (`:424`) with `.shopping-cart__user-data` first in the DOM, so in an RTL row the form is the visual-right column and the summary the visual-left one, matching ref `style.css:793`. |
| A2 | Persian digits + font features | 2/6 | Mostly Persian ✓ — `۱۰۰ میل`, `۴۵,۰۰۰`, `۸۰,۰۰۰`, `۱ تا ۳`, `۲ تا ۵`, `۸,۴۵۰,۰۰۰`, `۰`. But the product rows are Latin: `1,550,000تومان` ×3 (`index.html:129,146,163` — and with no space before تومان) and the quantity `1` ×3 (`:131,148,165`), against ref `index.html:285,292`. The cart badge `3 محصول در سبد خرید` is Latin too, and lives inside a CSS `content:` string (`css/style.css:73`). `font-feature-settings` is **absent from all four stylesheets**, against ref `style.css:49`. |
| A3 | Vazirmatn font | 4/4 | Full marks — the cleanest font setup in the cohort. Three Vazirmatn `.woff2` weights (400/500/700) genuinely present in `assets/fonts/vazirmatn/`, three matching `@font-face` blocks with correct `font-weight` and `font-display: swap` (`css/fonts.css:1-22`), the file linked directly in `<head>` rather than buried behind an `@import`, and applied **once** through a real `--font-family` token (`css/variables.css:13` → `css/style.css:3`) rather than hardcoded per element. That is exactly the discipline ref `style.css:24` asks for. |
| A4 | Design tokens / colors | 4/8 | A dedicated `variables.css` ✓ with the core palette correct: `--color-primary: rgba(204,49,45,1)` = `#cc312d` ✓, `--color-bg` = `#f7f7f7` ✓, `--color-divider` = `#ebebeb` ✓, `--color-text` = `#1a1814` ✓ (ref `style.css:5,10,11`). Docked for what leaks past it: **no radius scale at all** (ref `style.css:16-20`) — `2rem`, `4rem`, `1rem`, `1.6rem`, `1.2rem`, `5rem`, `4.4rem`, `3.2rem`, `4px` as magic numbers; and hardcoded colours at the call sites — `rgba(229,48,63,0.1)` (`:78`), `#fff` (`:201`), `#ccc` (`:213`), `white` (`:229`), `rgba(20,20,20,0.4)` (`:381`). The worst of these: **`#e53935` twice** (`:223-224`) as the checked-box fill — a *different red* from `--color-primary`, sitting a few pixels from the primary-coloured border on the same card. `--color-black` is declared and never used. |
| A5 | Responsive breakpoints | 6/12 | Mobile single-column base ✓ — `.container` and every form wrapper start as `flex-direction: column` (3/3). But **the entire file contains exactly one media query** (`css/style.css:422`). There is no 560px tier: the 2-column field rows and the 2-up shipping options both wait until **768px** where the reference splits at 560 (`style.css:742-757`) (2/3). That same 768px query is also the desktop two-column layout, at a width where `width: 25%` leaves the sidebar around 190px — very cramped — and **`position: sticky` appears zero times in the file** against ref `style.css:805-808` (1/3). **No 1200px tier** (ref `style.css:816-819`) (0/3). |
| A6 | Restyled native controls | 4/8 | Split result. The radios are done well: `.option input { display: none }` ✓, the selected state via `.option input:checked + .content` ✓, a custom `.check` box with a `::after` tick that only appears when checked ✓, and the first option carries `checked` ✓ (`index.html:96`) — a legitimate equivalent of ref `index.html:229-233` (4/4). The selects are not: **`appearance` appears zero times across all four stylesheets**, and there is no custom caret anywhere, so both `<select>`s keep the native OS arrow on the wrong side for RTL, against ref `style.css:271-286` (0/4). |
| A7 | Component completeness | 7/10 | All six groups present: name and phone; province and city as real `<select>`s, plaque, postal, address textarea; two shipping options with correct prices and the first preselected ✓; three product rows with quantity controls; a totals card; the gateway note and the CTA. Deductions: **the subtotal is wrong** — "خرید شما" reads `۸,۴۵۰,۰۰۰` (`index.html:174`), duplicating the grand total, where ref `index.html:371` has `۱,۴۵۰,۰۰۰` (−1). Two pieces of visible content are **CSS `content:` strings, not markup** — "+ انتخاب آدرس" (`css/style.css:63`) and "3 محصول در سبد خرید" (`:73`) — so neither is selectable, translatable or exposed to a screen reader, against ref `index.html:151,225` (−1). All three rows reuse the same `pr1.png` (−0.5), and the `<select>` ids are crossed: the استان field is `id="user-city"` and the شهر field `id="user-town"` (`index.html:49,59`) — bound correctly, but misleading (−0.5). |
| A8 | Visual polish | 1/4 | Pill radii ✓ (`4rem` inputs, `5rem` shipping, `4.4rem` CTA) and card containers ✓. Everything else fails. **`:hover` appears zero times in the entire stylesheet** — not on the CTA, not on the shipping cards, not on the inputs — while `transition: all 0.2s ease` sits on `.content` and `.check` (`:202,219`) with nothing to transition. **`:focus-visible` appears zero times**, and `reset.css:38` sets `outline: none` on `button, input, textarea, select`, so keyboard focus is invisible on every control in the form, against ref `style.css:96-100`. Separately, the divider system is fragile: **four absolutely-positioned `::after` bars pinned to magic offsets** — `top: 6rem` (`:49`), `top: 4rem` (`:91`), `top: 12rem` (`:277`), `top: 9.5rem` (`:367`) — plus two `content:` pills at `right: 70%` / `right: 60%`. None of them track their content, so a single wrapped line desynchronises the rule from the text it is meant to separate. |

### B. Code structure — 26/40
| # | Item | Score | Note |
|---|------|-------|------|
| B1 | Pure HTML + CSS | 6/6 | Full marks. **Zero** `<script>` tags, no framework, no bundler, no build step, no CDN dependency — matching the reference exactly, with the shipping selection done as real CSS (`:checked + …`). |
| B2 | BEM naming | 5/8 | The BEM spine is real and consistent where it is applied: `shopping-cart__user-data`, `shopping-cart__title`, `shopping-cart__section-title--address`, `shopping-cart__section-title--shipping`, `product-item__img`, `product-item__data`, `product-item__desc`, `product-item__price`, `payment-summary__label`, `payment-summary__value--total`, `shopping-cart__btn` — genuine `block__element--modifier` triples matching ref `.panel__header--split`, `.field__input--select`. Docked because the **entire form subtree abandons it** for bare single-word globals: `.box`, `.item`, `.field`, `.option`, `.content`, `.check`, `.title`, `.price` (`css/style.css:123-247`). `.title`, `.price`, `.content` and `.check` are collision magnets in any shared stylesheet. Docked again for **positional styling instead of classes** — `.product-item__desc span:nth-child(1)`, `.product-item__price span:nth-child(1)`, `span:nth-child(3)` (`:310,322,328`) — which breaks the moment a `<span>` is inserted, and for location-coupled chains like `.shopping-cart__receiver .box .field` (`:441`). |
| B3 | CSS custom properties reused | 5/8 | Above average — a **separate `variables.css`** is better structure than most of the cohort, its 7 tokens are genuinely reused throughout `style.css`, and the font is tokenised rather than repeated. Docked for the gaps listed in A4: no radius, spacing or size tokens at all; `#e53935`, `#fff`, `#ccc`, `white`, `rgba(229,48,63,0.1)` and `rgba(20,20,20,0.4)` hardcoded at call sites; and `--color-black` declared but never referenced. The `#e53935` case is the costly one — it is a colour that *should* have been `var(--color-primary)` and visibly is not. |
| B4 | Mobile-first responsive | 5/5 | Full marks on direction. Base styles are the mobile layout, the sole media query is `min-width` (`css/style.css:422`), and there is not a single `max-width` query anywhere in the four files — the cascade is built the way ref `style.css:742,791,816` builds it. Having only one tier is graded in A5; the direction is right. |
| B5 | Grid/flex overflow guard | 0/4 | **`min-width: 0` appears zero times across all four stylesheets**, against ref `style.css:122,127-130,229,241,275` where it is load-bearing. The layout instead leans entirely on percentage widths — `95%`, `98%`, `70%`, `65%`, `55%`, `45%`, `30%`, `25%` — on flex children that hold `<input>` and `<select>` elements whose intrinsic min-width the percentages cannot override. `.shopping-cart__product { width: 25% }` at the 768px tier is the sharpest case: a ~190px column asked to hold a 3-column product row. |
| B6 | Semantic markup + labels | 3/6 | Labels are the strong part: all 7 controls carry a `<label for>` with a matching, unique `id` ✓ (`index.html:30,35,48,58,70,75,82`) and the two radios are wrapped in their `<label class="option">` for implicit association, exactly as ref `index.html:229` does. There is also a real `<h1>` ✓, which most of the cohort lacks. Against that: **no `<main>` and no `<aside>`** — the page opens on `<section class="shopping-cart">` and the summary column is a bare `<div>` (`:17,117`), against ref `index.html:104,257` (−1.5); the three product rows are `<div>`s where the reference uses `<ul role="list">`/`<li>` (`index.html:268`) (−0.5); the CTA is **`<a class="shopping-cart__btn" href="">`** (`:189`) — an anchor with an empty `href`, which reloads the page on click and is not a button (ref `index.html:404`) (−0.5); and the quantity controls are bare `<img>` with `alt=""` (`:130,132`), so they are neither focusable nor named (−0.5). No `<fieldset>`/`<legend>`, not penalised per the Skip list. |
| B7 | Icon reuse (DRY) | 2/3 | The DRY requirement is met by a different route than the reference's: the plus and trash icons are **external `add.svg` / `trash.svg` files** referenced by `<img src>` and reused three times each, so no icon geometry is pasted anywhere in the document — a clean, non-repetitive approach, which B7 explicitly allows. Docked one point because an SVG loaded through `<img>` is an opaque replaced element: page CSS cannot reach inside it, so `currentColor` is impossible and the icons can never inherit their colour — which is precisely what the quick pre-check asks for. |

## Gaps found (fixed in the working tree)

1. `css/style.css:63,73` — **two pieces of visible text lived inside CSS `content:` strings** ("+ انتخاب آدرس" and "3 محصول در سبد خرید"), positioned by percentage offsets over the heading → both moved into real markup as a `<button class="link-btn">` and a `<span class="cart-badge">` inside a flex `.shopping-cart__section-head` row (ref `index.html:150-155,225`). They are now selectable, translatable and reachable by assistive tech, and they no longer drift when the heading wraps.
2. `css/style.css:49,91,277,367` — **four separators were absolutely-positioned `::after` bars pinned to magic offsets** (`top: 6rem` / `4rem` / `12rem` / `9.5rem`), none of which track their content → all replaced with real `border-bottom` / `border-top` on the elements they actually separate, so they follow the text at any width.
3. `index.html:174` — **the subtotal duplicated the grand total** (`۸,۴۵۰,۰۰۰` for "خرید شما") → `۱,۴۵۰,۰۰۰`, matching ref `index.html:371`.
4. `css/reset.css:38` — `outline: none` on `button, input, textarea, select` with **no `:focus-visible` anywhere** left keyboard focus invisible on every control → the blanket `outline: none` removed and a global `:focus-visible` ring added (ref `style.css:96-100`), plus an `.option__input:focus-visible + .option__content` rule so the shipping card surfaces focus for its `display: none` radio.
5. `css/style.css` — **zero `:hover` rules in 452 lines** (while `transition: all 0.2s` sat on elements with nothing to transition) → added hover states on the CTA, the shipping cards, the inputs/selects/textarea, the quantity buttons and the new address link, plus `:active` on the CTA (ref `style.css:215,354,579,729`).
6. `css/style.css` — **no `appearance: none`, no custom caret** → added to `.field select` along with a data-URI chevron at `background-position: left 1.6rem center`, i.e. the visual left in RTL, matching ref `style.css:279-286`.
7. `css/style.css:223-224` — the checked box was filled with **`#e53935`, a different red from `--color-primary`**, right beside a primary-coloured border → both switched to `var(--color-primary)`.
8. `css/variables.css` — **no radius scale, several colours hardcoded downstream** → added `--radius-sm`…`--radius-pill` plus `--color-divider-2`, `--color-primary-dark`, `--color-primary-soft`, `--color-text-2`, `--color-text-muted`, `--color-page-bg`, and routed every call site through them. A grep for hex/`rgba(` in `style.css` and `reset.css` now returns **hits only inside comments**.
9. `index.html:129,131,146,148,163,165` — **Latin digits in the product rows** (`1,550,000تومان`, quantity `1`) → `۱,۵۵۰,۰۰۰ تومان` and `۱`, with the missing space before تومان restored. Combined with the badge move in fix 1, zero Latin digits remain in rendered text.
10. `css/reset.css` — no `font-feature-settings` → added `"ss01" 1, "ss02" 1, "ss03" 1, "calt" 0` on `html` (ref `style.css:49`).
11. `css/style.css` — **zero `min-width: 0`** → added to `.container`, `.shopping-cart__user-data`, `.shopping-cart__product`, `.box`, `.item`, `.field`, the inputs/selects/textarea, `.shipping-options`, `.option`, `.option__content`, `.option__title`, `.product-item`, `.product-item__data`, `.product-item__name`, `.payment-summary` and `.payment-gateway` (ref `style.css:122,127-130,229,241,275`). The percentage widths that were standing in for it (`70%` / `25%` / `65%` / `55%` / `45%` / `30%`) were replaced with `flex: 1` + `min-width: 0` so the columns can genuinely compress.
12. `css/style.css:422-452` — **the whole page had one breakpoint (768px)** → rebuilt as **560 / 992 / 1200**, matching the reference: field rows and shipping options split 2-up at 560; the two-column page layout moves to 992 and gains the **sticky sidebar** that was absent, with a `40rem` fixed sidebar instead of `width: 25%`; and a new 1200 tier widens it to `44rem` (ref `style.css:742,791,816`).
13. `index.html:17,117` — no `<main>`, no `<aside>` → `<main class="shopping-cart">` and `<aside class="shopping-cart__product">` with `aria-label`/`aria-labelledby` (ref `index.html:104,257`).
14. `index.html:121-169` — the three product rows were `<div>`s → a real `<ul class="product-list">` / `<li class="product-item">` (ref `index.html:268`).
15. `index.html:189` — the CTA was **`<a href="">`**, an anchor with an empty href that reloads the page → `<button type="button">` (ref `index.html:404`).
16. `index.html:130,132` — the quantity controls were bare `<img alt="">`, neither focusable nor named → wrapped in `<button type="button" class="qty__btn" aria-label="…">` inside a `.qty` group (ref `index.html:289-295`).
17. `css/style.css:310,322,328` — **`:nth-child()` used to style content** (`.product-item__desc span:nth-child(1)`, `.product-item__price span:nth-child(1)`, `:nth-child(3)`), which breaks if a span is inserted → replaced with real classes: `.product-item__name`, `.product-item__volume`, `.product-item__amount`, `.qty__value`.
18. BEM cleanup (B2): the shipping group's bare globals `.content`, `.check`, `.title`, `.price` → `.option__content`, `.option__check`, `.option__title`, `.option__price`, and the radio given `.option__input` instead of being selected by element. `.shipping-options` also became a real grid so its `gap` drives the layout at both tiers.
19. `index.html:7` — `<title>Jeawaz | Shopping Cart</title>` → `اطلاعات کاربری - تسویه حساب`; the gateway `<img alt="">` given a real alt and "درگاه زیبال" wrapped in `<strong>` (ref `index.html:397`).
20. `css/style.css` — added the page chrome the reference has and this file lacked: `min-height: 100vh`, the `--color-page-bg` body background with a white `.container` surface, and a `prefers-reduced-motion` guard. The container's `gap: 10rem` (a 100px gutter between the two columns on mobile) was brought down to `2rem`.

**Not fixed / left as recommendations:**
- `.box`, `.item` and `.field` keep their generic names. `.field` matches the reference's own
  class (`style.css:237`) so it stays; `.box` and `.item` are vague but are scoped by the
  descendant chains around them, and renaming both ripples through every form rule for no
  functional gain. Recorded in B2 instead.
- All three product rows still point at `pr1.png` — it is the only product image committed
  to the repo, so there is nothing to point the other two at.
- The `<select>` ids remain `user-city` (استان) and `user-town` (شهر). They bind correctly
  and uniquely, which is what B6 grades; renaming is cosmetic.
- The `<fieldset>`/`<legend>` grouping ref `index.html:116-117` uses was not introduced —
  bonus-only per the Skip list.

## Deviations of note (different but acceptable)
- Product thumbnails and the gateway mark are real image files rather than the reference's
  CSS-gradient placeholders and inline SVG — explicitly fine per the checklist preamble,
  and payment-icon branding is on the Skip list.
- Icons are **external `.svg` files loaded through `<img>`** rather than an inline
  `<symbol>` sprite. This satisfies B7's DRY requirement by a different route and was kept
  as-is; the only cost, noted in B7, is that `currentColor` is unreachable through `<img>`.
- Vazirmatn is **self-hosted** as three local `.woff2` weights rather than pulled from
  Google Fonts as ref `index.html:12` does — a legitimate and arguably better choice, and
  it scores full marks on A3.
- The stylesheet is **split across four files** (`reset` / `fonts` / `variables` / `style`)
  where the reference uses one. This is better structure, not a deviation to correct.
- `font-size: 62.5%` on `html` with `rem` sizing throughout, versus the reference's 16px +
  `px` — a different but consistently applied scaling strategy.

## Status

All fixes above are applied and committed on branch `review/T03-Milad-Mahmoudi-fixes`.
The score reflects the **as-submitted** code at commit `29065bc`; a re-grade after these
fixes would score substantially higher on A2, A4, A5, A6, A7, A8, B2, B3, B5 and B6.

**Note:** changes were verified by direct inspection plus tag- and brace-balance checks
(HTML: 36/36 `<div>`, 1/1 `<main>`, 1/1 `<aside>`, 1/1 `<ul>`, 3/3 `<li>`, 9/9 `<label>`,
8/8 `<button>`, 1/1 `<h1>`; no duplicate `id`s and all 7 `for=` attributes resolve; no Latin
digits in rendered text; CSS 78/78 + 10/10 + 3/3 + 1/1 braces) and by cross-checking every
class in the markup against a rule in the stylesheet (no orphans in either direction) — not
by opening the page in a browser. A manual check at ~375/560/992/1200px is still
recommended, particularly for the new sticky sidebar and the rebuilt separators.
