# Artificer adaptations

## 2026-12-26 · Artificer 2.0 look (unreleased)

Artificer 2.0 is merged upstream but not on npm yet, so `package.json` still
pins the current version. **Bump it to 2.0 before merging.**

- The theme button left the bar. `.theme-switch` (Dark, Light, Auto) closes the
  footer and the phone menu.
- The intro is a `.t-display` title with one sentence under it. The words are the
  same. The three badges are one plain line.
- `.surface-tool` is gone from the app root, so prose and labels leave mono; mono
  stays for diagram labels, code, paths and step counts.
- Lost: the box around the color key, uppercase labels, language badges, and every
  colored left edge. Diagram steps and wire blocks carry their color along the top.
- **Two missing fonts.** 0.28 changed the fonts the CSS loads, but this repo still
  committed only the old files, so the live site has been using a fallback system
  font. Bricolage Grotesque, Recursive and the JetBrains Mono block glyphs are now
  in `site/public/artificer/assets/fonts/`.
- Also fixed, from an axe scan: the intro is a labelled section, the comparison row
  can be scrolled by keyboard, and the terminal's comment text is readable.

## 2026-10-14 — Remaining sidenav button shim retired (#19)

Artificer 0.27.0 already ships the SPA button form of its sidenav grammar
(#79). The local copy is removed, including its stale font override and
unconditional hover rule; native styling now owns resting, hover, focus,
and current-item states. The native hover rule is gated to hover-capable
pointers instead of leaving a touch highlight latched.

The hamburger (#114) and responsive shell (#116) shims were already retired
in the August chrome-component adoption below. The app-specific content
gutter correction from October (#532) stays; it is not a duplicated primitive.

## 2026-10-12 — v0.24.2 → v0.27.0, facelift

**Ledger walk.** `primitives.json` at 0.27.0 records no breaking events between 0.24.2 and 0.27.0. The only nearby event, 0.24.0's removal of the copy-consumed React `useTheme` hook, was crossed in the 0.24.1 migration above, and this repo uses the compiled `ThemeToggle`.

**Local override, filed upstream.** `.app-shell__content` is a bleed grid with a fixed `var(--s-lg)` gutter track on each side and no knob to change it. Here the shell sits inside `.app.container--lg`, which already owns the inline gutter. `.stack`'s `gap` on the same element also became a 24px column gap. The two together put 72px between the rail and the content and cost the phone column 48px. `src/styles.css` zeroes the gutter tracks and the column gap under `.app .app-shell__content`. Upstream: cameronsjo/artificer-design-system#532.

**Also fixed.** The phone compare-card breakout is gone: `.app-shell__content`'s `overflow-x: clip` cut it off. The transport's play button is `.btn--primary`; as a bare `.btn` it painted the UA grey fill. The lede is the page `<h1>`. The footer dropped its inner `.container`.

## 2026-08-19 — v0.23.0 → v0.24.1, chrome components adopted

Migrated App.tsx onto `@cameronsjo/artificer/react`'s compiled chrome
adapter — `Appbar`, `NavDrawer`, `SideNav`, `SideNavFooter`, `ThemeToggle`,
`AppShell`/`AppShellContent`. All hand-rolled appbar/drawer/sidenav/toggle
markup is gone from App.tsx, replaced by imports.

**Divergences closed** (previously tracked entries this repo carried by
hand — now the canonical component owns the markup, so there's nothing
local left to diverge):

- **#79 `.sidenav`/`.nav-drawer` hand-rolled inert + focus-trap glue** — the
  `drawerRef`/`menuBtnRef`/`useLayoutEffect` that toggled `inert` and drove
  `ArtificerFocus.trap` by hand (2026-05-31 entry) is gone; `NavDrawer` owns
  all of it internally, including the scrim and the `[data-nav-open]` host
  attribute (previously set on the outer `.app` div by hand).
- **#114 hamburger glyph/contrast** — the app's `data-icon-size="32"` +
  `.appbar__menu-btn { color: var(--fg) }` overrides (2026-05-31 entry) are
  gone; `Appbar`'s `menu` prop renders the button itself, at whatever size
  and `.btn--icon-prominent` contrast the component ships. Un-verified
  whether the default now reads as well as the old override at a glance —
  flagged for the next on-device pass rather than assumed.
- **#116 responsive app-shell** — the hand-rolled `.app-shell` grid CSS +
  `.app-sidenav` sticky wrapper (2026-05-31 entry) are gone, replaced by
  `<AppShell rail="200px" gap="var(--s-lg)">` + `<AppShellContent>` and
  `<SideNav sticky style={{'--sidenav-sticky-top': 'var(--s-md)'}}>`. The
  vendored `.app-shell` CSS is built for a full-page shell (an optional
  `bar` grid row for a child `.appbar`); this app doesn't put the appbar
  inside the shell, so that row stays empty — the `min-height: 100dvh` on
  `.app-shell` still applies to the sidebar+content region alone, which
  could read as extra trailing space below short content. Flagged, not
  fixed locally — matches how this composition was specced.

**One real upstream type conflict, worked around, not silently absorbed:**
the react adapter's own `Modal` primitive (`dist/react/primitives.d.ts`)
declares a second, narrower `Window.ArtificerFocus.trap` global
(non-nullable `el: HTMLElement`) alongside the canonical nullable one
(`types/focus.d.ts`). Both merge into the same ambient `Window` interface;
the narrower one won at `GraphModal.tsx`'s call site. Fixed there by
narrowing `modalRef.current` before the call (satisfies either merged
signature) rather than casting around it.

**Types:** `src/focus.d.ts` / `icons.d.ts` / `tabs.d.ts` / `whimsy.d.ts`
(hand-transcribed ambient globals) replaced by one
`src/artificer-modules.d.ts` of type-only imports
(`import type {} from '@cameronsjo/artificer/theme.js'`, etc.) — pulls in
the package's own shipped `declare global` blocks instead of a hand-kept
copy that could drift. Runtime is unchanged: the vendored `<script defer>`
tags in `index.html` still ship the actual behavior.

**Kept — app-specific, no chrome-component equivalent to migrate onto:**

- `.compare-dot`'s `min-width`/`min-height: 8px` floor (dot-pager pips).
- `.app`'s container gutter `max(var(--s-lg), env(safe-area-inset-*))`.
- `viewport-fit=cover` in `site/index.html`'s viewport meta.
- `.topbar-theme-toggle` hide at `<=800px` (now passed as the imported
  `ThemeToggle`'s `className`, same rule, same selector).

`npm run build`, `npm test` (31/31), and `npx tsc --noEmit` all clean.

- **Lane:** 3.

## 2026-08-19 — v0.22.1 → v0.23.0, #21 shims retired (verify-then-delete)

Artificer 0.23.0 published to npm shipping everything the mobile-fixes round
of shims mirrored. Executed #21: for each shim, grepped the installed
`node_modules/@cameronsjo/artificer/src/artificer.css` to confirm the
upstream rule was present at 0.23.0 before deleting.

**Retired (confirmed present upstream, byte-equivalent or better):**

- **Brand ellipsis carriers** (`.appbar__brand.wordmark` /
  `.appbar__brand > .wordmark`, + the coarse-pointer `min-width: 44px`
  re-floor) — present verbatim (`artificer.css:1773-1779, 1917`).
- **`.appbar__brand { white-space: nowrap }`** — folded into upstream's base
  `.appbar__brand` rule now (`:1761`); the standalone override is redundant.
- **`brand-flex-basis` one-liner** (`.appbar__brand { flex: 1 1 auto }`) —
  upstream's `.appbar__brand` now declares `flex: 1 1 auto` natively
  (`:1756`), with a comment citing the exact `#127` shrink-without-losing-content-basis
  reasoning this repo's shim used. Verified via `PR #24`.
- **Drawer safe-area relocation** (`.nav-drawer > .sidenav`'s
  `padding-bottom: calc(var(--s-md) + env(safe-area-inset-bottom, 0px))`,
  bottom inset moved off `.nav-drawer` itself) — present verbatim
  (`:1883-1884`); this repo's extra `.nav-drawer { padding-bottom: 0 }` and
  `.nav-drawer > .sidenav { min-height: 100%; height: auto }` were already
  redundant (upstream's base `.nav-drawer > .sidenav` rule already sets
  `min-height: 100%`, and nothing sets a `.nav-drawer` bottom padding to
  zero against).
- **Stuck-hover reset** — upstream now gates `.sidenav a:hover` /
  `.sidenav button:hover` inside `@media (hover: hover)` (`:1620-1623`)
  rather than shipping an unconditional `:hover` this repo had to counter
  with `@media (hover: none)`. Functionally equivalent, upstream's approach
  is cleaner (scopes the hover rule itself, not a countermanding reset) —
  deleted this repo's reset.
- **`.sidenav__footer`** — present verbatim (`:1704-1711`), same shape as
  upstream's own #17 pattern this repo mirrored ahead of publish.
- **`.sidenav__footer .theme-toggle` pill restore** — present verbatim,
  including the exact comment explaining the `.sidenav button` nav-row reset
  it counters (`:1712-1722`).

**Kept (app-specific, not shims — no upstream equivalent to retire against):**

- **`.compare-dot` `min-width`/`min-height: 8px` floor** — permanent. This
  is the sanctioned pattern for overriding Artificer's `@media (pointer:
  coarse)` 44px button escalation on an intentionally-small control; no
  upstream primitive replaces a bespoke dot-pager pip.
- **`.app` container gutter `max(var(--s-lg), env(safe-area-inset-*))`** —
  permanent. `.app` is this site's own root class (composed with
  `.container.container--lg`), not an Artificer-owned selector; upstream has
  no equivalent to retire against.
- **`viewport-fit=cover`** in `site/index.html`'s viewport meta — permanent,
  app-level HTML, not CSS Artificer ships.
- **`.topbar-theme-toggle` hide at `<=800px`** — permanent. App-specific
  placement logic (which of the two toggle instances is visible), not a
  shim mirroring an upstream rule.

Re-verified `npm run build` / `npm test` (31/31) / `npx tsc --noEmit` clean
after every deletion.

- **Lane:** 3.

## 2026-08-19 — on-device fixes: container gutter + drawer toggle pill

Cameron's on-device check on the mobile-fixes 0.22.1 build (previous entry)
found two remaining bugs, both also present on spec-compare — see #21.

- **Edge-butted content:** `.app`'s safe-area shim
  (`padding-left: env(safe-area-inset-left, 0px)`) is a longhand that
  overrides the vendored `.container { padding-inline: var(--s-lg) }` at
  equal specificity (later sheet). In portrait, the inset is 0, so the
  longhand zeroed the gutter entirely and content butted the viewport
  edges. Fixed to `max(var(--s-lg), env(safe-area-inset-left))` (and the
  `-right` counterpart) in `site/src/styles.css` — the gutter floor never
  drops below the app's own `--s-lg`, and only grows for a real notch/pill
  inset.
- **Giant drawer theme toggle:** the `.sidenav__footer` toggle sits inside
  `.sidenav`, so `.sidenav button { width: 100%; background: none; border:
  0; font: inherit }` (upstream) stripped the toggle's pill styling and
  stretched it full-width. Added `.sidenav__footer .theme-toggle` in
  `site/src/styles.css` to restore `width: auto`, the raised background,
  border, and padding — wins on specificity (two classes vs. one class +
  tag) regardless of source order.
- **Shims added to the #21 tracker:** the container-gutter `max()` and the
  `.sidenav__footer .theme-toggle` pill restoration join the prior round's
  shims — all rules the published 0.22.1 npm package doesn't cover.
- **Lane:** 3.

## 2026-08-18 — v0.21.0 → v0.22.1, mobile shims + canonical theme toggle

- **Upstream issues:** cameronsjo/agentic-harnesses#20 (brand ellipsis + legacy
  theme toggle), #12 (compare-dot pip size), #21 (retirement tracker for the
  shims below).
- **Install path unchanged:** pin bumped in `site/package.json`, `npm install`.
- **`.compare-dot` pip size (#12):** Artificer's `@media (pointer: coarse) {
  button { min-width/min-height: 44px } }` (since v0.13.0) inflated the bare
  `<button>` dot pager pips from an 8px visual dot to a 44px blob on real
  touch devices. Added `min-width`/`min-height: 8px` in
  `site/src/styles.css`. WCAG-safe: the existing `::before` `inset: -18px`
  hit area already meets the 44px touch-target floor independent of the
  paint size.
- **Brand ellipsis (#20):** mirrored upstream's `.appbar__brand.wordmark` /
  `.appbar__brand > .wordmark` ellipsis-carrier rules + the coarse-pointer
  `min-width: 44px` re-floor into `site/src/styles.css`. **Verified against
  the vendored `public/artificer/artificer.css` at 0.22.1: these rules are
  not in the published npm package** — they exist only in upstream's
  in-progress source. Fixes a mid-glyph hard-clip on ~440px viewports —
  `text-overflow` is inert on the flex `.appbar__brand` container, so the
  truncation needed a block-level carrier.
- **Safe-area (new this session):** added `viewport-fit=cover` to
  `site/index.html`'s viewport meta (was entirely missing, so
  `env(safe-area-inset-*)` resolved to 0 everywhere). Mirrored upstream's
  `.nav-drawer` / `.nav-drawer > .sidenav` inset-padding shim (bottom inset
  lives on the scrolling `.sidenav` child, not the drawer) and added
  left/right inset padding on `.app`. Added an `@media (hover: none)` reset
  to clear the stuck `:hover` state a finger tap leaves on `.sidenav` items.
- **Canonical theme toggle:** `ThemeToggle` in `site/src/App.tsx` was
  hand-rolled legacy markup (`className="theme-toggle"` + a `.dot` + text
  label, with its own `useState`/`useEffect` tracking `data-theme` +
  `localStorage`). Replaced with the canonical empty
  `<button className="theme-toggle theme-toggle--inline" data-theme-toggle
  aria-label="Toggle theme" />` — the vendored `artificer-theme.js`
  (v0.19.0+) auto-observes SPA mounts and injects the glyph itself, keeping
  every instance on the page in sync with no React state. Mobile placement:
  the topbar instance hides `<=800px` (the drawer/hamburger takeover
  breakpoint — `.appbar__menu-btn`); a new `.sidenav__footer` row in the
  drawer (mirrored from upstream's own #17 pattern — also verified absent
  from the published 0.22.1) becomes the mobile home for the control.
  `HarnessNav` takes an optional `footer` prop so only the drawer instance
  renders the footer row.
- **Shims are temporary — see #21.** `.compare-dot`'s floor, the brand
  ellipsis carriers, the `.sidenav__footer` rules, and the safe-area padding
  are all rules the *published* 0.22.1 npm package doesn't yet ship (checked
  directly against `site/public/artificer/artificer.css` after vendoring,
  not assumed from the version number). Retire each at the first Artificer
  publish that ships the rule natively or supersedes it — re-diff against
  the newly-vendored `public/artificer/artificer.css` at that time.
- **Lane:** 3 (no palette/token value changes; all shims mirror upstream
  selectors and rule shapes verbatim).

## 2026-08-02 — v0.21.0 → v0.22.0 (#97 `.colophon__spine` adopted)

- **Upstream issue:** cameronsjo/artificer-design-system#97 — closed by adoption.
- `@cameronsjo/artificer` bumped to the exact pin `0.22.0`, which mints
  `.colophon__spine` on the existing `.colophon` primitive. Retired the
  hand-rolled `AppFooter` grid (`.app-footer`, `.site-footer`'s `1fr auto 1fr`
  track, `.footer-tagline`, `.footer-greeting`, `.footer-links`, and the
  `.app-footer, .app-footer *` sans-font specificity fix — `.colophon` now
  carries that escape itself) in favor of the primitive's three positional
  slots (first/middle/last). No footer CSS remains in `site/src/styles.css`.
- `AboutView.tsx` / `DisclosureView.tsx` keep their own small `.stack`-based
  footers — unrelated, left alone.
- **#97 is now Adopted** — see the two "Kept" mentions below, both superseded.

## 2026-08-02 — v0.18.1 → v0.21.0 (npm was stale since June; real 99+163+40-line delta)

- **Upstream issue:** none filed this session — a version-bump + reword pass, not a
  friction session. `@cameronsjo/artificer@0.21.0` had just published to npm (0.19.0
  and 0.20.0 were never published at all, so npm sat at 0.18.1 since June).
- **Install path unchanged:** pin bumped in `site/package.json`, `npm install`,
  `scripts/vendor-artificer.mjs` re-ran via `prebuild` and re-stamped
  `public/artificer/artificer.css` to `--art-version: "0.21.0"`. `src/primitives.json`
  is now part of the vendored payload (new upstream mint ledger, `#190`/`#191`).
- **Build, tests, validate all pass unchanged** — no code in this app broke across the
  0.18.1→0.21.0 crossing.
- **Newly-absorbed upstream — NOT migrated this session (out of scope for a version bump
  + reword), flagged for a follow-up pass:**
  - **#79 `.sidenav a, .sidenav button`** — upstream now styles both selectors
    natively (comment cites mirroring `.tabs`). This repo's `.sidenav button` shim in
    `site/src/styles.css:61-90` is now redundant but harmless (identical rules, source
    order gives ours no effect over upstream's).
  - **#114 hamburger glyph** — `menu` icon path is now `M3 4h10M3 8h10M3 12h10`
    (upstream comment cites `#114` directly) — full-height bars, no longer squished.
    This repo's `data-icon-size="32"` override in `App.tsx:204` and the
    `.appbar__menu-btn { color: var(--fg) }` boost in `styles.css` can likely shrink or
    drop once someone re-checks the glyph at default size. Also ships
    `.btn--icon-prominent` for the same friction (icon button resting at `--fg` instead
    of `--fg-secondary`) — a cleaner primitive than the hand-rolled color override.
  - **#116 responsive app-shell** — `.app-shell` / `.app-shell__content` primitives now
    ship (`primitives.json` mint), including the `minmax(0, 1fr)` overflow-safe mobile
    track this repo already carries by hand at `styles.css:622`. Re-platforming onto
    the primitive is a real refactor, not a reword — left as a follow-up.
  - **#97 footer/colophon** — `.colophon` / `.colophon__label` / `.colophon__fine` ship,
    with the sans-escape from `.surface-tool`'s mono trap built in. This repo's
    hand-rolled `.app-footer` + `.footer-fine` (styles.css:564-571) do the same job and
    are candidates to retire in favor of the primitive. **→ Adopted in v0.22.0** (see
    the 2026-08-02 entry above).
- **Kept (still unowned upstream, re-checked this version):**
  - No change found for the sole remaining "architectural" item from the v0.18.0 entry
    that isn't listed above — re-verify against the full ledger on the next real
    friction session rather than this reword pass.
- **Lane:** 3 (no palette/token value changes touched this app's code; the pin bump and
  footer reword are the only diffs).


How this project bends the Artificer design system, and why. Each entry mirrors a
feedback issue filed upstream. Entries marked **→ Shed in v0.18.0** are kept for
the historical *why*; upstream now covers them (see the v0.18.0 crossing below).

## 2026-07-23 — the spacing scale has no step below `--s-xs`

- **Upstream issue:** not yet filed — candidate for the next `/artificer-feedback` batch.
- **Type:** gap, Lane 3.
- **Friction:** a control row wanted a gap tighter than `--s-xs`, and `--s-2xs` reads
  like it should exist — the scale runs `xs · sm · md · lg · xl · 2xl · 3xl`, so it
  extends with a `2x` step on the **large** end but stops dead at the small end. Writing
  `gap: var(--s-2xs)` produced no error, no warning, and no visible console complaint.
- **Why it bites harder than a typo:** an unresolvable `var()` makes the whole
  declaration **invalid at computed-value time**, so `gap` silently falls back to its
  initial value. On an element that also carries `.cluster`, that invalid local rule
  still **wins the cascade** and beats the primitive's correct gap — so adding the
  primitive appeared to do nothing. A misspelled token is not inert; it is an override
  that computes to nothing.
- **Fix (consumer):** dropped the local `gap` entirely and used `.cluster`'s documented
  `--gap` hook (`--gap: var(--s-xs)`), with `.cluster--end` for alignment.
- **Wished existed:** either a `--s-2xs` step for control-density rows, or a documented
  statement that `--s-xs` is the floor. A build-time check for unknown `--s-*` / `--t-*`
  names would catch the whole class — this is the second time a token name has been
  assumed rather than looked up (cf. `--dia-rail` in the v0.18.0 entry).
- **Don't upstream:** the specific control-row composition.

## 2026-06-10 — v0.10.1 → v0.18.1 (npm delivery, re-true, adaptations shed)

- **Upstream issue:** filed this session via `/artificer-feedback` (the skill assembles it).
- **Install path:** switched **A (hand-vendored `gh api` fetch) → npm devDependency**
  `@cameronsjo/artificer@0.18.1` (exact pin). The served `public/artificer/*.{css,js,json}`
  are now GENERATED by `scripts/vendor-artificer.mjs` (wired to `predev`/`prebuild`)
  and gitignored — the lockfile is the single version source. `assets/` (fonts,
  favicon, og) stays committed (version-stable url() paths). The script copies the
  whole `src/` module set **by glob**, retiring the old `revendor` FILES array (the
  omission class upstream #205 named) — a future module rides in by existing.
- **Reduced-motion gap — closed at the source, not worked around:** 0.18.0's
  `artificer-whimsy.css` let `.whimsy--glacial.whimsy` `(0,2,0)!important` out-rank the
  reduced-motion `.whimsy` `(0,1,0)!important` kill switch, so the glacial wordmark kept
  drifting under `prefers-reduced-motion`. Filed upstream (#221) and **fixed in 0.18.1**;
  this consumer took the patch bump rather than shipping an app-level guard — no
  divergence to carry. (Why this is *not* its own adaptation entry: we didn't adapt.)
- **Headline — the re-true (upstream #211):** `html { font-size: 100% }` re-trued the
  root 14→16px, so every rem renders **+14.3%**. The app's own rem font-sizes grew in
  lockstep, so the visual hierarchy held and **all five views stay overflow-free at
  390px** (measured in-browser, not assumed). Snapped the ~25 ad-hoc per-component rem
  sizes in `styles.css` onto the nearest `--t-*-size` tier (11/12/13/14/16px) — "bind,
  don't compensate" — and bound the SVG diagram text to the same tokens.

### Adaptations shed (upstream absorbed)

- **#83 `.appbar--contained`** ships → replaced `.app .appbar { padding-inline: 0 }`.
- **#84 `.appbar--static`** ships → replaced `.app .appbar { position: static }`.
- **#88 `.modal--xl`** ships at the exact value `min(96vw, 1100px)` → replaced the
  `.graph-modal` width override (kept the height/padding/column bits it doesn't own).
- **#91 `.btn--sm`** ships (`padding: 6px 12px; font: label-sm`) → replaced the
  `.graph-expand` custom sizing (kept position + gap).
- **#92 tabs** → migrated to `ArtificerTabs.nextIndex` (artificer-tabs.js). See the rule below.
- **#95 icons** → already on the canonical `ArtificerIcons.observe()` SPA pattern; no change.
- **#96 `--dia-rail`** → upstream re-tuned the token from "`--border` at 50%" (invisible)
  to `--border-lifted` (`rgb(90,96,110)` — brighter than the `--dia-node-border`
  substitution), so the sequence lifeline reverts to `var(--dia-rail)`.

### Kept (still unowned upstream)

- **#114 hamburger glyph** — the `menu` icon path is STILL `M3 6h10M3 8h10M3 10h10`
  (squished 3-bar at y=6/8/10), so `data-icon-size="22"` + `.appbar__menu-btn { color:
  var(--fg) }` stay. Re-tested this version: not absorbed.
- **#97 footer / `.surface-tool` mono** — no footer/colophon primitive; the mono-prose
  trap is unchanged. Architectural. **→ Adopted in v0.22.0** (see the 2026-08-02 entry
  above).
- **#116 responsive app-shell** — still no canonical app-shell; the hand-rolled grid +
  carousel stay. Architectural.

### The React-consumer rule (the #92 doctrine)

**State machines from the module; the framework owns the DOM.** `App.tsx` `onTabKeyDown`
sources the roving-tabindex index from `ArtificerTabs.nextIndex(key, cur, count,
{orientation})` and lets React keep `setTab` + focus-follows-selection. Full `enhance()`
is rejected — it toggles `panel.hidden` / `aria-selected` on React-owned nodes and
snapshots a tab set that's **dynamic per harness** here. Guard: `nextIndex` returns
`undefined` (global absent) or `null` (non-nav key); a loose `== null` collapses both to
a no-op **before** `preventDefault`. No inline-math fallback — it would resurrect the
duplicated state machine the migration retires.

### Primitive sweep (0.11–0.18 mints) — no hand-rolled equivalents to migrate

`.menu`/`.listbox`, `.tree`, `.pagination`, `.banner`, `.toast-region`/`.notif`, `.stat`,
`.live-value`, `.section-title`, `.figure`, `--radius-pill` all ship now; the app has no
hand-rolled counterpart for any (no menus, trees, toasts, stats, or KPI strips). The
compare carousel's dot/chevron pager is bespoke carousel navigation, not `.pagination`
page-list semantics — kept as-is.

> **Corrected 2026-07-23.** This sweep only covered the **newly minted** 0.11–0.18
> primitives, so it missed hand-rolled equivalents of primitives that had shipped
> all along. The wire view carried two: `.wire-col` re-declared `.card`'s
> background/border/radius/padding, and `.wire-tags` re-declared `.cluster`'s
> flex/align/gap. Both predate the sweep and neither was flagged. **A mint-scoped
> sweep is not an audit** — the next one should diff local rules against the whole
> primitive set, not just the diff since the last upgrade.

### Notes

- **`scripts/vendor-artificer.mjs` is a stopgap** — retires when upstream ships its
  canonical vendor script (#219).
- **`var()` DOES resolve in SVG presentation attributes in Chrome** (verified live:
  `font-size="var(--t-label-sm-size)"` computes to 12px), and the diagrams already use
  `fill`/`stroke`/`fontFamily` var-attributes — so the SVG sizes were bound via the
  **attribute form**, not a lone `style` prop, for consistency. (The upgrade plan
  assumed var() doesn't resolve in attributes; it does here.) The 10px loop edge label
  stays raw — off-scale (no 10px tier), deliberately micro for dense graphs.
- **Lane:** mostly 3; the `--dia-rail` revert tracks an upstream token re-tune.

## 2026-05-31 — v0.6 → v0.10.1 full re-vendor

- **Upstream issue:** cameronsjo/artificer-design-system#77
- **Install path:** A (vanilla vendored copy under `site/public/artificer/`)
- **Pivot:** Crossed every boundary (0.8→0.9→0.10.0→0.10.1) in one All-in re-vendor via `/artificer-upgrade`.
- **Finding:** All three matrix-flagged high-risk boundaries were already no-ops here:
  - px→rem (0.10.0): app already fully `rem`-based, no `--t-*-size` overrides.
  - theme key (0.10.0): already `'artificer.theme'` (dot) in `artificer-theme.js` + `App.tsx`.
  - brandPurpleBright/`.tok-keyword` (0.10.1): app emits no `tok-*` spans; syntax CSS dormant.
- **Only real change:** Added an inline FOUC bootstrap `<script>` to `site/index.html`'s `<head>` (runs before first paint — no separate `theme-bootstrap.html` artifact); kept the deferred `artificer-theme.js` for the runtime API. `App.tsx` unchanged (its `.theme-toggle` class never collides with the new `[data-theme-toggle]` `bind()`).
- **Upstream bug reported:** `main/src/artificer.css` banner still says "v0.6" while `--art-version` is `0.10.1` — banner-based detection misleads.
- **Lane:** 3 (no palette value or role-name changes).

## 2026-05-31 — adopting v0.10 nav primitives (discoverability)

- **Upstream issue:** cameronsjo/artificer-design-system#78
- **Type:** confusion (docs/clarity gap), Lane 3.
- **Friction:** Learning which nav primitives exist and their roles required grepping ~1,700 lines of `site/public/artificer/artificer.css` (taxonomy buried at `:1015–1024`). The upstream catalogs (`cheatsheet.md`, `live-spec/components.html`, react adapters) aren't part of the vendored payload — a vendored consumer only gets CSS/JS + `tokens.json`.
- **Decision:** Map `.sidenav` → harness selection (scales vertically; rail/drawer on mobile), `.tabs` → view, `.appbar` → brand/theme. Hooks/Wire become Claude-Code-pinned tabs. (Topology is product-specific — explicitly *not* upstreamed.)
- **Wished existed:** a vendorable `primitives.json` / `CHEATSHEET.md` riding alongside the runtime files like `tokens.json` does.
- **Related cluster:** #28 (SPA consumption contract), #35 (provenance contract).

## 2026-05-31 — nav refactor: `.sidenav`/`.nav-drawer` assume `<a>` nav

- **Upstream issue:** cameronsjo/artificer-design-system#79
- **Type:** gap (×2), Lane 3.
- **Pivot:** Re-platformed nav onto v0.10 primitives — harness → `.sidenav`, view → `.tabs`, chrome → `.appbar`.
- **Friction:** `.sidenav` styles only `.sidenav a` (`:1053`), but an SPA section-switch is a `<button>`, so every sidenav item got zero styling. Replicated the link grammar (resting/hover/`:focus-visible`/`[aria-current=page]` rail) against `.sidenav button` in `site/src/styles.css`. Note the asymmetry: `.tabs` already styles `button, a` (`:1141`); `.sidenav` doesn't.
- **Second gap:** `.nav-drawer` stays in the DOM off-canvas with no closed-state focus handling, so its buttons stayed tab-reachable (and duplicated the persistent sidenav on desktop). Toggle `inert` imperatively in `App.tsx` (closed ⇒ inert, open ⇒ `ArtificerFocus.trap`).
- **Wished existed:** widen `.sidenav` selectors to `a, button` (mirror `.tabs`), plus a drawer-pattern note on closed-state `inert`/`hidden`.
- **Don't upstream:** sticky offset `top: calc(56px + var(--s-md))` (app-specific appbar height); harness/Claude-Code-pinned tab logic (product topology).

## 2026-05-31 — `.wordmark` period detaches on a flex parent

- **Upstream issue:** cameronsjo/artificer-design-system#81
- **Type:** misfit, Lane 3.
- **Friction:** `.wordmark::after { content: "." }` (`:1169`) becomes a flex item when `.wordmark` is on a flex/grid container — including Artificer's own `.appbar__brand` (`display:flex; gap: var(--s-sm)`, `:1119`). The container `gap` opens a space, so the brand reads `agentic harnesses .` not `agentic harnesses.`. Reappeared on a second surface composed the same way — a system trap, not a typo.
- **Fix (consumer):** apply `.wordmark` to the inline `<span>` inside `.appbar__brand`, not to the flex container itself, so `::after` stays inline with the text. See `site/src/App.tsx` brand markup.
- **Wished existed:** guard the period against parent gap, or document "`.wordmark` goes on an inline text element, never a flex/grid container."
- **Don't upstream:** nothing product-specific.

## 2026-05-31 — `.appbar` inline padding double-insets inside a container

- **Upstream issue:** cameronsjo/artificer-design-system#83
- **Type:** misfit, Lane 3.
- **Friction:** `.appbar { padding: 0 var(--s-md) }` (+ safe-area `padding-left/right: max(...)`, `:1192`) is the full-bleed gutter, but our appbar sits inside `.container--lg` (already padded), so the brand double-insets one `--s-md` right of the lede/sidenav and the bar's divider starts left of the mark.
- **Fix (consumer):** `.app .appbar { padding-inline: 0 }` in `site/src/styles.css` — higher specificity to beat both the base rule and its safe-area variant.
- **Wished existed:** a contained-appbar note or `.appbar--contained` modifier that drops the inline padding when the container owns the gutter.
- **Don't upstream:** nothing product-specific.
- **→ Shed in v0.18.0:** `.appbar--contained` shipped; override removed (header carries the class).

## 2026-05-31 — `.appbar` hardcodes `position: sticky`

- **Upstream issue:** cameronsjo/artificer-design-system#84
- **Type:** misfit, Lane 3.
- **Friction:** `.appbar` hardcodes `position: sticky` with no opt-out; we wanted a static (non-sticky) chrome bar. Overrode `.app .appbar { position: static }` in `site/src/styles.css`.
- **Wished existed:** a `.appbar--static` modifier (or a sticky toggle) so consumers can choose.
- **Don't upstream:** nothing product-specific.
- **→ Shed in v0.18.0:** `.appbar--static` shipped; override removed (header carries the class).

## 2026-05-31 — `.modal` has no large/content-viewer variant

- **Upstream issue:** cameronsjo/artificer-design-system#88
- **Type:** gap, Lane 3.
- **Pivot:** Built `GraphModal`, an enlarge-to-modal diagram viewer, on `.scrim`/`.modal`.
- **Friction:** `.modal` maxes at 480 / 720 (`.modal--lg`) — sized for dialogs, not a media/diagram viewer. Overrode `.graph-modal` to `width: min(96vw, 1100px)` + `max-height: 92vh` + `padding: 0`.
- **Wished existed:** a `.modal--xl` / `.modal--full` or a documented content-viewer modal pattern.
- **Don't upstream:** the graph-specific two-column layout.
- **→ Shed in v0.18.0:** `.modal--xl` shipped at `min(96vw, 1100px)`; the width override removed.

## 2026-05-31 — `.scrim` padding fights a mobile full-screen sheet

- **Upstream issue:** cameronsjo/artificer-design-system#89
- **Type:** misfit, Lane 3.
- **Friction:** `.scrim { padding: var(--s-lg) }` keeps a gap around the modal, preventing a true edge-to-edge mobile sheet. Overrode `.graph-scrim { padding: 0 }` at the tablet breakpoint so the modal fills the viewport.
- **Wished existed:** a way to opt the scrim out of its padding for full-screen content.
- **Don't upstream:** nothing product-specific.

## 2026-05-31 — `.btn` has a role axis but no size axis

- **Upstream issue:** cameronsjo/artificer-design-system#91
- **Type:** gap, Lane 3.
- **Friction:** `.btn` offers `--primary/--secondary/--ghost/--icon` (role) but no size variant; tried `.btn--sm` (no-op) and sized the compact Expand chip via `.graph-expand` custom CSS.
- **Wished existed:** a `.btn--sm` size modifier composable with the role variants.
- **Don't upstream:** nothing product-specific.
- **→ Shed in v0.18.0:** `.btn--sm` shipped; `.graph-expand` sizing removed (keeps position + gap only).

## 2026-05-31 — `.tabs` ships the look but not the WAI-ARIA behavior

- **Upstream issue:** cameronsjo/artificer-design-system#92
- **Type:** gap, Lane 3.
- **Friction:** `.tabs` styles the `[aria-selected]` underline but ships no behavior — no roving tabindex, no ←/→/Home/End nav, no tab↔tabpanel association. Hand-rolled the full WAI-ARIA tabs pattern in `App.tsx`.
- **Wished existed:** a JS helper (like `ArtificerFocus`) or a documented tabs pattern.
- **Don't upstream:** the harness/Claude-Code-pinned tab topology.
- **→ Shed in v0.18.0:** `artificer-tabs.js` ships; migrated to its `nextIndex` export (the React-consumer rule in the v0.18.0 entry).

## 2026-05-31 — icon script one-shot-hydrates, blanks SPA-mounted `<i data-icon>`

- **Upstream issue:** cameronsjo/artificer-design-system#95
- **Type:** confusion / default gap, Lane 3.
- **Friction:** `artificer-icons.js` auto-inits a one-shot `hydrate()` on `DOMContentLoaded` and never arms `observe()`, so an `<i data-icon="x">` React mounts on click (the modal close button) rendered as an invisible empty button. Call `window.ArtificerIcons.observe()` once at app mount (`App.tsx`) to hydrate + watch for inserted nodes.
- **Wished existed:** auto-init calls `observe(document.body)` when a `MutationObserver` exists, or the include snippet notes SPAs must call it.
- **Don't upstream:** nothing product-specific. (Same SPA-lifecycle seam as the theme/focus/whimsy scripts.)
- **→ Shed in v0.18.0:** no change needed — already on the canonical `ArtificerIcons.observe()` SPA pattern.

## 2026-05-31 — `--dia-rail` too faint to see as a lifeline

- **Upstream issue:** cameronsjo/artificer-design-system#96
- **Type:** override / misfit, Lane 3 (maybe 1 — it's a token value).
- **Friction:** `--dia-rail` is `--border` at 50% opacity — effectively invisible on the dark canvas, so sequence-diagram lifelines disappeared. Swapped them to `--dia-node-border` at 1.5px.
- **Wished existed:** a rail token tuned for visibility as a thin dashed guide line (not derived as "border, but fainter").
- **Don't upstream:** the `--dia-node-border` substitution (nearest visible token, not a considered rail color).
- **→ Shed in v0.18.0:** `--dia-rail` re-tuned to `--border-lifted` (`rgb(90,96,110)`, now visible); lifeline reverted to `var(--dia-rail)`.

## 2026-05-31 — no footer/colophon pattern; `.surface-tool` mono traps prose

- **Upstream issue:** cameronsjo/artificer-design-system#97
- **Type:** misfit + gap, Lane 3.
- **Friction:** `.surface-tool, .surface-tool *` forces `--font-mono` on every descendant, so a prose disclaimer footer can't escape to `--font-sans` (lost at equal specificity; Artificer loads last). No footer/colophon primitive exists either. Hand-rolled `.app-footer` + a two-column `.footer-grid` + full-width `.footer-fine`, and accepted mono prose.
- **Wished existed:** a prose/document escape hatch inside a tool surface, and a `.footer`/`.colophon` pattern (columns + a fine-print tier).
- **Don't upstream:** the exact column proportions and copy. See also `docs/disclaimer-footer-pattern.md`.

## 2026-05-31 — hamburger as primary mobile nav (size + contrast)

- **Upstream issue:** cameronsjo/artificer-design-system#114
- **Type:** misfit + override, Lane 3.
- **Friction:** As the sole nav affordance on a phone, Artificer's hamburger under-serves on two axes. (1) The `menu` glyph (`artificer-icons.js`, `M3 6h10M3 8h10M3 10h10`) packs its three bars at y=6/8/10 — 2px gaps in the middle third of a 16-tall viewBox — so at the default 16px it reads squished. (2) `.btn--ghost.btn--icon` rests at `--fg-secondary`, too faint for a primary control. The faint-ghost repeat was already flagged for the modal close button in the SPA consumer brief.
- **Fix (consumer):** `data-icon-size="22"` on `<i data-icon="menu">` in `site/src/App.tsx`; `.appbar__menu-btn { color: var(--fg) }` in `site/src/styles.css`. Kept the library glyph — size, not an override of the path.
- **Wished existed:** a full-height `menu` glyph (bars ≈ y 4/8/12) that reads at 16px; a `.btn--icon--prominent` (or guidance) for icon buttons used as primary controls.
- **Don't upstream:** the `22` size value, the `.appbar__menu-btn` selector, and the mobile compare carousel composition (product-specific).

## 2026-05-31 — responsive app-shell layer is unowned (cross-consumer)

- **Upstream issue:** cameronsjo/artificer-design-system#116
- **Type:** gap, Lane 3. Layout sibling of #114 (the hamburger glyph/contrast slice).
- **Pivot:** A mobile-friendliness pass on the SPA — all hand-rolled on top of Artificer primitives, because Artificer ships nav primitives (`.sidenav`/`.tabs`/`.appbar`) but no canonical responsive **app-shell**.
- **Friction (the traps):**
  - `.app-shell` mobile track was a bare `1fr` = `minmax(auto, 1fr)`, which refuses to shrink below content — one wide child blew the page ~2000px wide. Fixed to `minmax(0, 1fr)` (`site/src/styles.css:622`, comment at `:617-621`).
  - `.compare-grid` filmstrip never reflowed for mobile → rebuilt as a full-bleed scroll-snap carousel: negative-margin breakout (`margin-inline: calc(-1 * var(--s-lg))`, `:303`) + `flex-basis:100%` + dot pager. The mobile rule MUST follow the desktop `flex:0 0 290px` (equal specificity, source order decides — `:293-296`). **2026-08-18:** the dot pager's `.compare-dot` also needed a `min-width`/`min-height: 8px` floor against Artificer's `@media (pointer: coarse)` 44px button escalation — see the 0.22.1 mobile-fixes entry above.
  - Fixed-px single-view SVGs overflowed → `svg { max-width:100%; height:auto }` at mobile (`:287-288, 636-638`).
- **Cross-consumer:** spec-compare (`/Users/cameron/Projects/spec-compare/site`) re-hand-rolls the identical scaffolding and still carries the bare-`1fr` mobile trap this repo fixed: `.app-shell` `styles.css:32-34` (desktop `minmax(0,1fr)`) vs mobile `:950` (bare `1fr`); `.compare-grid` overflow-x scroller `:170-173` (no reflow); SVG fit `:184, 585`; hamburger `appbar__menu-btn` `App.tsx:68-74`; off-canvas drawer `App.tsx:149`.
- **Wished existed:** a responsive app-shell pattern, an overflow-safe-track note (`minmax(0,1fr)`), a full-bleed utility, media/diagram-fit guidance, and a drawer pattern.
- **Don't upstream:** the carousel composition (dot pager, snap topology), the exact breakout values, and per-app graph sizing — product-specific. The missing piece is the shell underneath them.
