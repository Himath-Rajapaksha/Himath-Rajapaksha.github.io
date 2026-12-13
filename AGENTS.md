# AGENTS.md — Personal Branding Repo

> Note: mirrored to `/home/anorak/Himath-Rajapaksha/AGENTS.md` (working dir copy
> without the git repo). Update both when this file changes.

## What this repo is

Personal branding hub for **Himath Rajapaksha** — a static portfolio site
(GitHub Pages) plus resume binaries. No build system, no framework: one
self-contained `index.html` with inline CSS/JS.

**Design authority: the deployed himath.work build.** Its index.html bytes are
`19dc66e` on origin/main; the owner's own migration commit `7dd1ba2` ("feat:
serve site on custom domain himath.work", in local history) already carried
CNAME/robots/sitemap and the six index.html URLs to himath.work. On 2026-10-27
the owner rejected the rajib-kabir restyle at preview ("design is not the same
as i thought — major issues") and `index.html` was restored to the deployed
design: origin's index bytes re-based with `7dd1ba2`'s URL migration preserved
and only sanctioned invisible fixes on top — `git diff 7dd1ba2 HEAD --
index.html` shows exactly those. Restyle history `824531a..7e66d19` is kept as
rejected reference; do not re-theme or restyle without explicit owner direction.

**2026-12-10 — current build (owner-directed).** Four changes replaced parts of
that design: (1) the 18-card projects grid is now the perspective carousel
(`section.pgx#work`); (2) the top pill nav (`.cir-tabs`) was removed completely;
(3) the page is set in self-hosted **Neue Haas Grotesk Display Pro** — Bold 700
for the hero headline and its rotating phrase, Roman 400 for everything else —
with Inter kept only as the fallback stack (Space Grotesk dropped); (4) the
tech-sticker wallpaper now fades out around the carousel band instead of the
carousel going transparent. Where the paragraphs below still describe the grid,
the pill nav, the glass-tile hover or the Inter/Space Grotesk pairing, they are
**history**, not instructions.

**2026-12-11 — current build (owner-directed, from the `dummy-autoscroll.html`
preview).** The page is now a three-screen autoscroll deck: `#hero`, `#work` and
`#contact` each fill `100svh`, `html` carries `scroll-snap-type: y mandatory`
with `scroll-snap-align: start` / `scroll-snap-stop: always`, and the trailing
`<script id="autoscroll-js">` advances one screen every `DWELL` 5000 ms, loops
hero → work → contact, and resumes 8 s after a wheel/touch/key pointer input.
Controls: a fixed `.page-hud` top-right (the coral `Autoscroll on` / `Paused`
pill — play/pause glyph, `aria-pressed`) and `.page-dots` on the right edge; both
are excluded from the interrupt handler, dots are `aria-current="true"` and
tapping one goes to that part. `prefers-reduced-motion` starts it paused and
swaps snaps to instant. The
footer is now *inside* `#contact` (absolutely bottom-pinned, no top border), so
the `© Himath Rajapaksha · 2026` line is visible on the contact screen. The
contact CTAs are three Uiverse-style `.cbtn` pills (Email me / LinkedIn /
GitHub, solid coral `#E85D4A` → `#F5907E` on hover, dark ink, 44 px tall,
envelope / LinkedIn / octocat icons with a bespoke hover mini-animation each). The
Tools & Technologies marquee now lives **inside `#work`**, below the carousel
(with 28 px bottom padding so the hover ring is not clipped), and its chip hover
still lights the tech-field wallpaper — `syncFieldMask()` fades the field out
over the carousel band and back in over the strip (measured against the strip's
top, not `#work`'s bottom), and `body.tech-on #work { background: transparent }`
lets the fixed layer through. The hero doodle is enlarged (`min(80vw, 50svh)`,
desktop `min(64vw, 58svh)`). The old `#contact` fragment-strip script was
removed because `#contact` is now a real autoscroll stop.

## Brand facts (single source of truth)

- **Name:** Himath Rajapaksha (full: R M Himath Hansada Rajapaksha)
- **Title/tagline:** Application Security Engineer & Full-Stack Developer
- **Hero flip-track titles:** "FullStack Security Developer", "DevSecOps Architect", "Application Security Engineer", "IT Support", "Security Operations"
- **Location:** Colombo, Sri Lanka
- **Email:** himath.work@gmail.com
- **Phone:** +94-772610027
- **Site:** https://himath.work/
- **GitHub:** https://github.com/Himath-Rajapaksha
- **LinkedIn:** https://www.linkedin.com/in/himath-rajapaksha/
- **Education:** BSc (Hons) Cyber Security & Digital Forensics, Kingston University (2026–2027); Pearson BTEC Level 5 HND Computing (Cyber Security), ESOFt Metro Campus — Distinction (2025–2026)
- **Focus:** AppSec, RBAC, PostgreSQL RLS, hardened APIs; open to remote/hybrid AppSec internships
- **Tooling stack (marquee):** TypeScript, React, Node.js, Next.js, Tauri, Python, Rust, C#, PostgreSQL, Docker, Git, WebRTC, AppSec, Redis, Linux, JavaScript, eBPF, CI/CD

Keep these consistent across `index.html`, the JSON-LD `Person` block, OG/Twitter
meta, and the resume files. If one changes, update all.

## Layout

```
Himath-Rajapaksha/                  # working dir (not a git repo)
├── AGENTS.md                       # mirror of this file
├── profile/                         # clone of public repo Himath-Rajapaksha/Himath-Rajapaksha (GitHub profile) — synced with origin: 77ab13b "unslop banners — one accent, true dates, quieter motion" (unslop polish: single #ef4444 accent, honest weekday dates, no glow, slow rain, ?v=20261109 cache-busters), published 2026-11-09
├── R M Himath Hansada Rajapaksha - Rsesume 2026aug07.docx
├── R M Himath Hansada Rajapaksha - Rsesume 2026aug07.pdf
└── Himath-Rajapaksha.github.io/    # the actual git repo (GitHub Pages)
    ├── index.html                  # entire site (HTML + inline CSS/JS)
    ├── CNAME                       # himath.work (GitHub Pages custom domain)
    ├── robots.txt                  # FROZEN — never edit
    ├── sitemap.xml
    ├── favicon.ico + favicon-16x16.png + favicon-32x32.png + apple-touch-icon.png + android-chrome-192x192.png + android-chrome-512x512.png + site.webmanifest   # favicon set unwrapped from favicon_io.zip (2026-10-27); keep at ROOT
    └── assets/                     # portrait + project tile images (screenshots + mock tiles)
        ├── fonts/                  # NeueHaasDisplayBold.woff2 + NeueHaasDisplayRoman.woff2 (Latin subsets, 2026-12-10)
        ├── portrait.jpg            # studio photo, 1469×1071 — retired from the hero 2026-11-15, kept as source art
        ├── himath-work-animated.gif   # hero (2026-12-06): animated illustrated portrait (blink + tie loop), 80 × 50 ms, 734×764, 77 KB
        ├── himath-work-animated.png   # hero still frame (734×764, 51 KB) — swapped in for prefers-reduced-motion
        ├── MacTop.png              # single tracked casing
        ├── Huddl.png, AFO.png, Cap.png
        ├── devpad.png, shipnotes.png, whitespace.png, smartcrm.png, kickblast.png, sadl.png, 3y3.png   # regenerated 2026-10-27 replacing the six SVG placeholder tiles — 3 live screenshots + 4 Apple-style mock tiles
        ├── founder-skill.png, bytesmith.png, prompt-vault.png   # 2026-11-02 skills+prompts batch — 2 mocks (founder-skill, prompt-vault) + 1 live hero capture (bytesmith), all 1672×941
        ├── j0bhunter.png, goblins-grimoire.png, shadeshift.png   # 2026-12-08 batch — headless-Chrome mocks, 1672×941
        ├── passy.png               # 2026-12-08 batch — live capture of passy-nine.vercel.app, 1672×941
        ├── og-cover.png            # 2026-11-14 social preview card (1200×630) — retired 2026-12-11 (carried the studio photo)
        └── og-cover-doodle.png     # 2026-12-11 social preview card (1200×630) — og:image / twitter:image / JSON-LD image target, type-led with the illustrated doodle on the right (no personal photo)
```

The git repo is `Himath-Rajapaksha.github.io/` (remote: origin/main). The
owner pushes manually — never push. Local main was merged with origin/main
(2026-10-27), so `git push origin main` fast-forwards whenever the owner
chooses to publish.

## Tech stack

- Static HTML/CSS/JS only — no package.json, no bundler, no framework.
- Fonts: self-hosted **Neue Haas Grotesk Display Pro** — `assets/fonts/NeueHaasDisplayBold.woff2` (weight 700: `.headline` and the `.flip-word` scramble) and `NeueHaasDisplayRoman.woff2` (400: everything else), Latin subsets via `pyftsubset`, 14–15 KB each, both `preload`ed. Inter (300–700) is still requested from Google Fonts and sits second in `--sans` as the fallback; Space Grotesk is gone. Weights 500/600 resolve by CSS font-matching to Roman or Bold — no synthetic fake-bold. Don't add a third family.
- Deployed via GitHub Pages (branch deploy, not Actions).
- Live URL: https://himath.work/

## Common tasks

- **Preview locally:** open `index.html` in a browser (or `python3 -m http.server` in the site dir).
- **Deploy:** owner commits + pushes to `main` of `Himath-Rajapaksha.github.io`; Pages rebuilds. Do not push on the owner's behalf.
- **Update resume:** regenerate both `.docx` and `.pdf` (keep the `2026aug07`-style date suffix; note the existing "Rsesume" typo in filenames — decide whether to rename and update any links).
- **Add a project:** add screenshot to `assets/`, add an `<a class="project-card">` in `projects-grid`, and update alt text.
- **Update SEO:** edit the meta/JSON-LD in `<head>` of `index.html` and bump `sitemap.xml`'s `lastmod`; `robots.txt` is frozen — do not edit it.

## Conventions

- Single file: all markup, styles, and scripts live in `index.html`. Keep it that way unless there's a strong reason to split.
- Inline CSS uses the deployed token set in `:root` — `--bg #FFFFFF`, `--text #1A1A1A`, `--accent #E85D4A`, `--muted #6B6B6B`, `--border #E8E6E1`, `--card-bg #FFFFFF`, `--sans` Inter. Reuse tokens; don't hardcode colors. Accent use is sparing (active nav label, flip words, eyebrow dot, hover accents). The white page + coral accent is the owner-approved default; a blue-field trial (2026-12-06) was rejected the same day — see Known issues 17.
- **Nav: removed (2026-12-10).** The `.cir-tabs` pill (radios + labels), its CSS and the scroll-spy/smooth-scroll script are gone — the page has no header and the hero starts at the top of the document (it was `position: fixed`, so nothing shifted). Scrolling is the only navigation. Don't re-add a fixed bar without explicit owner direction.
- **Hero title rotator = character scramble (2026-11-14)**: `.flip-wrap` is an `inline-grid` of five stacked `.flip-word` spans (the five titles in brand facts) — only `.is-active` is `visibility:visible`, the others keep their width so the block never resizes — plus a `.sr-only` `aria-live="polite"` line (`#flipSr`) that carries the announcement (the visual words are `aria-hidden`). Every 3.7 s the visible word jumbles out (~190 ms) and the next decodes left→right (~760 ms). Each character is a `.ch` box whose width is frozen to the real glyph advance (`getBoundingClientRect` before the glyph swap), so random glyphs cannot reflow the line; a `setTimeout` fallback settles the word if rAF is throttled, and reduced motion swaps instantly. Accent face: Space Grotesk 600, `letter-spacing:-0.032em`.
- Reveal system: `.fi` (opacity 0 + translateY(20px), 0.7 s) gains `.v` via IntersectionObserver (threshold 0.12, rootMargin bottom −30px, unobserve after reveal); stagger classes `.fi-d1..d5` (0.1–0.5 s); no-IO fallback adds `.v` to everything. The `<head>` `<noscript>` guard (`.fi { opacity:1 !important; transform:none !important }`) keeps content visible without JS — keep it after the font link, before the `<style>`.
- **Hero subtitle blur reveal (2026-12-10):** `.hero-subtitle` splits into `.br-word` / `.br-char` spans at runtime and decodes with a per-character `opacity` + `blur(12px)` + `translateY(10px)` transition (0.5 s ease, delay `var(--i) * 6ms + 0.18s`), triggered once by IntersectionObserver (threshold 0.12). Ported from Motion's `<BlurReveal>` to plain CSS/JS — **no React, no Motion runtime**. The split happens in the trailing `<script>`, which also strips `.fi fi-d2` from the paragraph, so it fades in only through the char stagger; an `.sr-only` copy carries the announcement and the visual spans are `aria-hidden`. Reduced motion or no IntersectionObserver → the paragraph is left untouched and keeps its normal `.fi` reveal; with JS off the `<noscript>` guard shows it. Tune the `6ms` stagger for pace (147 chars ≈ 1.1 s here, vs 2.9 s at the Motion default of 20ms).
- **Tech-field wallpaper (2026-12-10):** `#techbg` (fixed, `inset:0`, `z-index:-1`, `pointer-events:none`, `aria-hidden`) holds two children — `.tb-wash` (a `--tc` colour wash at 4 %) and `.tb-layer` (the sticker grid, `inset:-18%`, 46 s `tb-drift` loop). Hovering a `.marquee-item` calls `activate(name)`: it sets `--tc` on `:root`, rebuilds a randomised grid of that tool's SVG stickers (`--s` 78–190 px, `--r` ±24°, `--o` .82–1, step 188 px), and adds `body.tech-on`. Leaving `.marquee-section` clears it; a **click pins** the field (Esc unpins) so touch users can hold it. `#techbg` carries a radial `mask-image` that keeps the centre column clean, and `carvePortrait()` rewrites `.tb-layer`'s mask to punch a hole where the hero doodle sits so its white plate never reads as a rectangle — that is why `body.tech-on .hero-portrait` switches to `mix-blend-mode: multiply` and `body.tech-on .marquee-section` goes transparent. The carousel band keeps its white background (`.pgx`), and instead `syncFieldMask()` masks `#techbg` itself: the stickers fade out over `FIELD_FADE` 190 px before `#work` starts and back in 190 px after it ends, re-aimed on `scroll`/`resize` while the field is on. The wash (`.pgx-wash`) keeps its own long eased `mask-image` at the section edges. Reduced motion kills `tb-drift` and the transitions. `window.__tech` (`list`/`activate`/`deactivate`/`pin`) is the console hook. SVG paths for all 21 logos live in the trailing `<script>`; a new marquee chip needs a matching `TECHS` entry or its hover is a no-op. The preview-only corner badge and its CSS were stripped before shipping — the field is wordless by design.
- Tools marquee: one `.marquee-track` row, 16-item list duplicated 2×, `@keyframes marquee-scroll` translateX 0→−50%. Animated by CSS only (no JS pause). (Now 22 chips ×2 after 2026-12-08: Vite, Tailwind CSS, Playwright, GNOME Shell added; halves byte-identical — keep it that way. The 38 s duration holds the ~80 px/s pace set at 18 chips.)
- **DevTools easter egg (2026-10-27):** the trailing `<script>` block logs a `%c`-styled console banner on load and exposes `window.himath` (`whoami`, `contact`, `version`) — console-only, zero page visuals. Owner-approved; don't strip it in cleanup passes.
- **Projects = perspective carousel (2026-12-10):** `section.pgx#work` (`aria-roledescription="carousel"`, `tabindex="0"`, `aria-label="Selected Work"`) holds 18 `.pgx-slot` wrappers, each a plain `<a class="pgx-card">` carrying the real tile and href. Vanilla IIFE: rAF lerp (`pos += (target - pos) * 0.1`) with a ring-wrapped delta, `translate3d` + `rotateY` + `scale` + `opacity` + `zIndex`, stage `perspective: 1700px`, height 19rem → 29rem at ≥640 px, `ZOOM 0.08`, `AUTOPLAY_MS 3400`. Hover never pauses it; pause paths are the `.pgx-pause` button, `:focus-visible` inside the section, IntersectionObserver ratio < 0.35, `document.hidden`, and reduced motion. **Clicks are resolved geometrically** — the 3D stack's compositor hit-testing returns the stage, so a stage handler maps the pointer to a card: `indexAtPoint` walks rings outward from the active card (nearer cards are painted on top) and forwards to `cards[i].click()`; `e.detail === 0` lets keyboard activation pass through. **Touch/mouse swipe (2026-12-12):** the stage is `touch-action: pan-y pinch-zoom`; pointerdown/move/up track a horizontal drag, translate the whole stage with the finger, and step ±1 past `max(42px, min(110px, 10% width))` (left → next, right → previous); a 400 ms `suppressClick` flag keeps the trailing click from opening a card, and vertical drags fall through to page scroll. Controls are a `1fr auto 1fr` grid (`1fr auto` + `.pgx-extra`), `.pgx-extra` hidden under reduced motion. `<noscript>` shows one centred card with the controls hidden.
- **Project-tile glass hover (2026-11-14, owner-chosen "V1 sheet"):** every `.project-card` carries `style="--img:url('assets/X.png')"` plus an `aria-hidden` overlay — `<span class="pc-glass">` holding `.pc-frost` and `.pc-body` (`.pc-title`, `.pc-meta`, `.pc-cta` as a `<span>`, **never** a nested `<a>`, so the whole card stays one link). At rest `.pc-glass` sits at `translateY(101%)` and rises in 440 ms `cubic-bezier(.22,1,.36,1)`; title/meta/cta fade + rise on a 70/110/170 ms stagger (340/340/300 ms), the `<img>` eases to `scale(1.02)`, and two 1px masked borders fade in (`::before` white radial from the top-left corner, `::after` accent radial from the bottom-right — radial, not `135deg/315deg`, or the accent paints a red hairline down the whole right edge). Exit is 240 ms, un-staggered. `.pc-frost::before` is a **blurred duplicate of the tile** (`background-image:var(--img)`, `blur(32px) saturate(1.15)`, `scale(1.08)`), masked so the top of the screenshot stays sharp — do **not** swap it for `backdrop-filter`: a mask on the same element makes it a backdrop root in Chrome and the blur silently stops rendering. Touch (`hover:none`) hides the overlay entirely, `:focus-visible` shows the settled state, and `prefers-reduced-motion` collapses it to an instant swap. Rest state is pixel-identical to the pre-change page (verified by diffing full-page captures).
- Contact: `contact-heading` (with `<em>` on "Drop me a line.") + three `.cbtn` anchors (Email me / LinkedIn / GitHub) — the Uiverse "Explore" pill (`vinodjangid07/chilly-newt-81`, MIT) ported to plain CSS with the site accent, `.cbtn-icon` + `.cbtn-label`, per-button hover mini-animation (`cbtn-mail` lift/wiggle, `cbtn-in` pop, `cbtn-octo` spin), `:focus-visible` outline and reduced-motion freeze. Footer is a single copyright line.
- Breakpoints: `max-width:900px` (dead `.project-row` rules — see Known issues), `768px` (headline 26px, flip-wrap block, tighter `.btn`, projects-grid → 1fr @ :519), `640px` (hero padding; a redundant second `.projects-grid` 1fr rule @ :721).
- `prefers-reduced-motion: reduce` freezes `.eyebrow-dot` + `.btn` transitions and makes the hero rotator swap words instantly (JS-level, live-updated through `matchMedia`); it also swaps the animated hero portrait for `himath-work-animated.png` (same live `matchMedia` pattern, `data-still` on the `<img>`), since a GIF cannot honour the setting itself. It does NOT zero `.fi` reveals — extending coverage is a sanctioned nicety (see Known issues).
- Images: `loading="lazy"` except the hero portrait (`loading="eager"`). The hero is now the animated doodle (`assets/himath-work-animated.gif`, 734×764, `class="hero-portrait hero-portrait--doodle fi fi-d5"`, `data-still` for the reduced-motion PNG). Its class caps width at **620 px** and applies the bottom fade (`mask-image: linear-gradient(to bottom, #000 86%, transparent 100%)`) so the source art's hard shoulder cut dissolves; the art's plate is flattened to pure `#FFF`, so it disappears on the white page with no blend mode (the rejected 2026-12-06 blue-field build used `mix-blend-mode: multiply` plus `.hero-content{z-index:auto}` to drop the plate on `#8EC3F7`; both went with the field). Any new width/height attr must pair with `height:auto` on `.hero-portrait` or the hint locks and distorts. Card `<img>`s currently have NO attrs (deployed parity; see Known issues). Keep `alt` text descriptive.
- **Favicons live at repo ROOT, not assets/** (`favicon.ico` auto-discovery + `<head>` link tags + `site.webmanifest` with name/short_name from brand facts). Don't move them into assets/ unless re-wiring the links in the same change.
- **Dead CSS (render-none — don't activate):** `.hero-portrait img` + `.hero-portrait:hover img` (the grayscale/hover pair targets a child `<img>` that does not exist — the hero `<img>` itself carries `.hero-portrait`, so neither rule ever matches), `.project-row`/`.project-row.reverse` (no such elements), `.contact-info` (unreferenced). Re-aiming or deleting them changes/postpones visuals — owner's call.
- Git commits: short imperative subject, often `feat:`/`fix:`/`Update`. Keep subjects concise.

## SEO / structured data — don't break these

- `<title>`, meta description/keywords, canonical URL, OG + Twitter cards, and the JSON-LD `Person` block in `<head>`.
- **`<title>` is just `Himath.work`** (2026-10-27, owner directive — clean browser tab). The descriptive tagline stays in og:title / twitter:title / JSON-LD `name` / meta description — don't re-expand `<title>` without owner direction.
- **Social preview (2026-12-11, owner-directed):** `og:image`, `twitter:image` and the JSON-LD `Person.image` all point at `assets/og-cover-doodle.png` (1200×630, 1.91:1, ~150 KB) with `og:image:width/height/type/alt` and `twitter:image:alt` alongside; `twitter:card` stays `summary_large_image`. The owner asked to stop showing the personal studio photo in link previews, so the card is the 2026-11-14 layout with the illustrated hero doodle (`himath-work-animated.png`, scaled to 500 px wide and bottom-anchored at the right edge) composited over the erased portrait panel — no personal photo. The filename changed on purpose: chat clients cache the old scrape, and WhatsApp, X and Facebook only refetch when the image URL changes or the scraper is re-run. `assets/og-cover.png` is retired but kept as source art; do not re-point the meta at it. Regenerating the doodle card means compositing at exactly 1200×630 and exporting to `og-cover-doodle.png` (or a new filename to bust caches again).
- **Canonical URL = `https://himath.work/` everywhere** in index.html (canonical, og:url, og:image, twitter:image, JSON-LD `url`/`image`) and in `sitemap.xml` (`lastmod 2026-12-06`). The old-domain himath-rajapaksha.github.io refs were migrated to himath.work by the owner's `7dd1ba2`; the 2026-10-27 restore preserved those URL strings.
- `robots.txt` is FROZEN: locally it already reads `Sitemap: https://himath.work/sitemap.xml` (the owner's `7dd1ba2` migration; publishes on the next push), while origin's copy still shows the old domain, which resolves via the Pages redirect in the meantime. Do not modify robots.txt.
- If the canonical/site URL changes, update all of the above plus `sameAs` links.

## Known issues / gotchas (fix when touching related code)

Status after the 2026-10-27 restore to the deployed himath.work design. The
restore deliberately re-imported some deployed code debt (it was only ever
cleaned in the unpushed restyle builds). Keep this list live: add new findings
here, don't reopen the closed ones.

> **2026-12-10:** items below that describe the nav pill, the projects grid,
> `.project-card` / `.pc-glass`, or `.section-label` no longer apply — those
> elements are gone from `index.html`. The old CSS blocks are still present,
> unused. Treat those entries as history.

1. **RESOLVED (2026-10-27, restore): duplicate `checked` on nav radios** — single `checked` on `#nav-home`; `#nav-work`/`#nav-contact` carry none. (Spec resolves dup:checked to the LAST member, so the deployed build's no-JS first paint briefly showed "Work" active; scroll-spy sets the radio on load for everyone else — effectively zero delta.)
2. **OPEN (deployed debt, inert): duplicate `.btn` rules** (~:294 px-based, ~:586 rem-based) — the later rem rule wins by cascade; consolidation must keep the later values, or nothing changes visually.
3. **RESOLVED (2026-12-11, autoscroll port): orphan CSS fragment removed** — the selectorless `outline`/`transition` declarations with a dangling `}` that followed `.contact-info` were deleted when the autoscroll build went in; CSS brace counts now balance in every `<style>` block.
4. **RESOLVED (2026-10-27, restore): stray extra `</div>`** in the projects section (after the grid close) — removed; markup balanced.
5. **OPEN (deployed debt): dead selectors** `.hero-portrait img`/`.hero-portrait:hover img` (the hero `<img>` is the `.hero-portrait` element, so the descendant rule never matches), `.project-row`/`.project-row.reverse`, `.contact-info`. Deleting = invisible; RE-AIMING any of them = a visual change needing owner approval.
6. **OPEN (deployed debt): `.section-label`/`.section-desc` unstyled** — "Selected Work" heading renders as a default-weight h2/p (deployed look). Styling them = visual change, owner's call.
7. **RESOLVED (2026-10-27, restore + merge): asset casing** — tree + HTML both reference `assets/MacTop.png` (origin's dual-case blobs were consolidated to the single `MacTop.png` by the local rename, and the restore re-cased the HTML ref; on case-sensitive Pages either side alone would have 404'd the card image).
8. **OPEN (CLS nicety): card imgs lack width/height attrs** (`MacTop.png` 1672×941, Huddl/AFO/Cap too) — below-fold lazy images, deployed parity. Adding attrs requires the `height:auto`-paired pattern (see Conventions).
9. **OPEN (a11y nicety): prefers-reduced-motion doesn't cover `.fi` reveals** — extending the frozen set is sanctioned; don't shoehorn other motion changes at the same time.
10. **LOCKED: robots.txt** — locally reads `Sitemap: https://himath.work/sitemap.xml` (owner's `7dd1ba2` migration; publishes on push). Never edit robots.txt; treat as correct-by-construction.
11. **HISTORY NOTE: the rajib-kabir restyle (commits `824531a..7e66d19`) is rejected design history** — its extra sections (training, education, frosted cards, sticky section heads, ticker, footer nav) do NOT exist in this design. mined for content only, never for style, without owner direction.
12. **RESOLVED (2026-10-27): 11-card odd grid** — 3y3 moved to the closing row and spanned full-width via `.project-card.full { grid-column: 1 / -1; }`: the grid now ends in five full rows plus one full-width quiet closer — no empty cell. If cards are added or removed later, re-check parity (even counts keep the tight grid; an odd count needs a spanning closer).
13. **RESOLVED (2026-11-02): 14-card grid (skills+prompts batch)** — founder-skill + bytesmith added as a pair row after ShipNotes, prompt-vault added **full-width** before 3y3. Grid = six pair-rows + two full-width rows (12 regular + 2 full), no empty cell. Tile sources: `founder-skill.html`/`prompt-vault.html` mocks + Round-3 CSS in `mocks-apple/`, rendered by `render3.sh` (canonical flags, md5 determinism, `qa3.js` bleed-aware QA); `bytesmith.png` is a live capture of bytesmith-rust.vercel.app. Rule intact: mocks bleed by design (founder-skill card → right edge; prompt-vault chips → both edges) while prose never touches the tile margins.

14. **RESOLVED (2026-11-14): hero accent overflowed sideways at 769–1100 px** — `white-space:nowrap` on `.flip-word` let the longest title (`Application Security Engineer`, 1007 px at 72 px Inter) exceed the viewport: 1051 px of content at a 900 px window, i.e. a horizontal scrollbar and a clipped accent line. `.flip-word` is now `white-space:normal`, so the phrase wraps when it cannot fit; it still sits on one line at ≥1150 px and at ≤768 px. Verified: `scrollWidth ≤ innerWidth` at 500/720/780/900/1024/1280.

15. **BY DESIGN (2026-11-14): the glass overlay repeats text baked into the tile** — MacTop, AFO, Cap, Smart CRM and friends already carry their own headline in the screenshot, so a hover shows that headline above the frost and the overlay's `.pc-title` below it. That is intended: the overlay is the tile's label plus its destination URL, and it is the only place a project's name/URL appears in this design (the alt text is for AT only). Don't "solve" it by hiding the title or by editing the tile art without owner direction.

16. **CHANGED (2026-12-06, owner-directed): new hero animation** — the hero art is now `assets/himath-work-animated.gif` (734×764, 80 frames × 50 ms, loop 0, 77 KB) with still `assets/himath-work-animated.png` (51 KB) for reduced motion; the 2026-11-15 `portrait-doodle.*` pair is retired and removed. Source was the owner's 960×882 GIF (blink + tie loop) with a `#F9F7F8` plate and a 145 px top margin: cropped to the union ink bbox + 28 px padding (52,118,786,882), near-white pixels (min channel > 232) flattened to pure `#FFF` so the plate vanishes on the white page, then re-encoded with PIL's optimiser (19 → 10 colours; the art is flat, so nothing is lost). Do not point the hero at an uncropped export: the off-white plate shows as a faint rectangle and the figure shrinks inside the 620 px cap. `assets/portrait.jpg` (studio photo) stays retired source art and no longer feeds the social card (since 2026-12-11 the card uses `og-cover-doodle.png`). Reduced-motion users get the PNG via the `data-still` swap — keep the two assets in the same crop.

17. **REVERTED (2026-12-06, owner-directed): the blue page field was rejected.** A `#8EC3F7` field with a hue-matched palette (ink `#08213A`, muted `#2C4763`, accent `#0B4384`, border `rgba(8,33,58,.18)`), translucent-white chips/buttons, transparent section bands and ink-mixed shadows shipped for a few hours; the owner asked to keep the default coordination, so `:root` and every retuned rule are back to the deployed white-page values (`--bg #FFFFFF`, `--text #1A1A1A`, `--accent #E85D4A`, `--muted #6B6B6B`, `--border #E8E6E1`, opaque `.projects`/`.marquee-section`, `#888/#999/#666/#aaa` page greys). Do not re-apply the blue variant without a new owner directive. The trial build outside the repo at `blue-preview/` is now history, not a target.

18. **RESOLVED (2026-12-08): 18-card grid (agent-skill + tooling batch)** — `j0bhunter`, `goblins-grimoire`, `passy` and `shadeshift` added as two pair rows between bytesmith and prompt-vault. Grid = eight pair-rows (16 regular) + two full-width rows (prompt-vault, 3y3) — no empty cell. Tiles all 1672×941: j0bhunter / goblins-grimoire / shadeshift are HTML mocks rendered in headless Chrome (Inter, no live deploy); passy is a live capture of `passy-nine.vercel.app` (viewport 1248×702 at 2×, downscaled) with the phrase filled so the generated password is visible. Card links: GitHub for the three repos, the Vercel deployment for Passy. A project-name oddity to remember: the ShadeShift asset is `shadeshift.png` (lowercase, matching the other tile filenames) while the repo is `ShadeShift`.
19. **CHANGED (2026-12-11): three-screen autoscroll lock shipped** — the page is no longer a free-scrolling document; `html` is `scroll-snap-type: y mandatory` with `#hero`/`#work`/`#contact` each at `100svh` and `.footer` at `scroll-snap-align: none`. Autoscroll (`<script id="autoscroll-js">`) runs 5 s per screen, loops, and pauses 8 s on manual input; the `.page-hud` toggle and `.page-dots` are the only navigation. Verified `#hero`/`#work`/`#contact` all have `offsetHeight == scrollHeight == innerHeight` at 1440×900 and 390×844 (mobile `svh` can read ~6 px above `innerHeight` in headless emulation — a known emulation artifact, not page overflow). The hero doodle is larger (`min(80vw, 50svh)`; desktop `min(64vw, 58svh)`). The `#contact` fragment-strip script was deleted — contact is now a real stop. If adding sections, add them to the `parts` array and give them the same snap CSS, or the lock will skip them.
20. **OPEN (2026-12-11, cosmetic): `.contact-info` / `.project-row` dead rules still present** — kept as deployed debt (see item 5). `.contact-info`'s orphan fragment is gone; the rules themselves remain and are inert.
21. **FIXED (2026-12-12): mobile hero typography.** The desktop `#hero .headline { font-size: clamp(28px, 6.2svh, 64px) }` is declared after the older 768 px rule and out-specifies it, so phones rendered the name at ~48 px and the rotating title wrapped mid-scramble. A new `@media (max-width: 768px)` block right after the `@media (min-width: 769px)` portrait rule now sets `#hero .headline { font-size: clamp(21px, 7vw, 30px); line-height:1.14; text-wrap: balance }`, `#hero .flip-word { white-space: nowrap }` (longest title = 344 px at 390, 318 at 360, 282 at 320 — all inside the viewport), `#hero .hero-portrait--doodle { max-width: min(66vw, 42svh) }`, `#hero .hero-subtitle { max-width: 36ch }`, and a compact `.page-hud .page-toggle` (10 px). Keep the flip font tied to the same vw scale: if you raise it, the longest title will overflow a 320 px screen. Hero still measures exactly one screen at 320/360/390 px.
22. **CHANGED (2026-12-12, owner-directed): Uiverse CTA pill + swipe + HUD restyle.** The contact CTAs are no longer `.gsb` sliding-icon buttons: they are three `.cbtn` pills ported from Uiverse `vinodjangid07/chilly-newt-81` (credit comment above the CSS block and the markup), retaining the source's hover lighten, press scale and icon motion, but in the site coral (`#E85D4A` → `#F5907E`) with Neue Haas and one bespoke mini-animation per destination (`cbtn-mail`, `cbtn-in`, `cbtn-octo`). The old `.gsb` CSS/markup was removed entirely — don't reintroduce it. The `.page-toggle` HUD is now the same coral pill with a play/pause glyph (swapped via `data-playing`); its label lives in `.page-toggle-label`, so the autoscroll JS writes to that span rather than `button.textContent`. `.page-dots` fill and scale with the accent on hover. The carousel gained pointer swipe (see the carousel bullet) with `touch-action: pan-y pinch-zoom` and click suppression, and the `.pgx-desc` copy now reads "Swipe or use the arrow keys to browse; click a card to open it." All three verified at 1440×900 and 390×844: toggle state sync, arrow keys, swipe forward/back, tiny/vertical drags ignored, no horizontal overflow, `#contact` exactly one screen.

23. **FIXED (2026-12-13): two carousel cards were missing their live deployment URLs** — Huddl linked to its GitHub repo though `huddl-nine.vercel.app` is live, and bytesmith linked to GitHub though `bytesmith-rust.vercel.app` is live (both are the GitHub repo homepage fields, both HTTP 200 with matching titles). The cards now point at the deployments. Still placeholders: Smart CRM, SADL and 3y3 point at `https://himath.work/` until the owner supplies real URLs. Do not attach a Vercel URL by name alone: `founder-skill.vercel.app` is an unrelated site, not this project's deployment.

## Do not

- Don't push to origin — **the owner pushes manually.**
- Don't commit secrets, tokens, or `.env` files.
- Don't rename the site directory or break the `Himath-Rajapaksha.github.io` GitHub Pages naming.
- Don't change the canonical URL without updating sitemap + JSON-LD + meta (robots.txt stays frozen).
- Don't add a build step or framework unless explicitly requested — this is intentionally a zero-dependency static site.
- Don't re-theme (Quartz/rajib-kabir or otherwise) — the deployed look is the owner-approved design; 2026-10-27's restyle was rejected at preview.
- Don't "fix" the resume filename typo (`Rsesume`) silently — confirm with the owner first, since external links may reference it.
