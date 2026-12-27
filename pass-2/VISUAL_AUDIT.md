# Visual Similarity Audit: `www.sebg.ch` vs. Pranjal Verma Portfolio

**Audit Date:** 2026-12-27  
**Project:** `/Users/apple/Downloads/Portfolio`  
**Local URL:** `http://127.0.0.1:4321/`  
**Reference Materials Analyzed:**  
- 2 high-resolution reference screenshots (`ref-img-01-sierre-desktop.jpg`, `ref-img-02-mobile-collage.jpg`)  
- 10 reference MP4 videos (`36` extracted full-res `1600×1200` frames across `hero-intro`, `hero-grab`, `face-blink-sleep`, `menu-punching-bag`, `tour-jlc`, `tour-handoff`, `tour-scratch`, `allwork-to-detail`, `footer-copy-404`, and `full-walkthrough` = **38 reference visual assets total**)  
- Reference DOM/CSS/JS extracted from `www.sebg.ch-full.har` and `project-detail.har`  
- Previous baseline comparison (`mascot_reference_comparison.md`)  
- **140 baseline screenshots** captured across `1440×1000`, `1280×800`, `768×1024`, `390×844`, and `360×800`

---

## Executive Summary

The structural Astro + Tailwind v4 grid, color tokens (`#2261e9`, `#0b0b0c`, `#fbfbf8`, `#f1f1ec`), typography (`Space Grotesk Variable`, `Funnel Display Variable`), 1-bit Bayer halftone rendering concept, and 11 interactive mascot actions are solidly in place with **0 console errors** and **0 horizontal overflow**. However, direct side-by-side comparison against the 38 reference visual assets reveals **10 concrete visual & layout mismatches**—most critically around **hero background cleanliness**, **mascot bust scale & porcelain halftone shading**, **lingering speech bubble collisions during tour/All Work**, **project detail hero parity**, **mobile card metadata wrapping**, **footer bottom-link collision**, and **tablet `/404` hat overlap**.

---

## 18-Dimension Comparison Matrix

| # | Dimension | Reference (`www.sebg.ch`) | Current Baseline (`before/`) | Match Status |
| --- | --- | --- | --- | --- |
| 1 | **Overall composition** | Clean architectural Swiss grid (`4`/`12` cols), generous breathing space, unobscured showcases | Faithful grid & proportions; lingering bubbles clutter transition frames | Needs Polish |
| 2 | **Character size & position** | Large bust-up (`~54–60svh` desktop, `~42svh` mobile), shoulders flush to bottom edge | `420px` desktop / `260px` mobile pushed low (`+74px`), slightly undersized | **Critical Gap** |
| 3 | **Mascot proportions & silhouette** | Wide rounded shoulders, crisp collar, rounded head & ears, expressive waving/pointing arms | Friendly rounded bust; beanie & jaw shadow slightly dense; arm & bust can scale +20% | High Gap |
| 4 | **Face design & expressions** | Bright open eyes with sclera contrast, crescent happy squints on wave/smile, clear nose & jaw highlight | Dark capsule eyes blend slightly toward dark beanie rim; jaw undershadow slightly heavy | High Gap |
| 5 | **Hand gestures & articulation** | Expressive waving open palm, pointing index finger aimed toward project mockups, clear thumbs-up | Pointing/waving/thumbs poses present; pointing angle can extend cleaner into viewport | Medium Gap |
| 6 | **1-bit Bayer 4×4 dithering** | Fine crisp 1-bit ink/paper halftone (`#0b0b0c` + `#fbfbf8`) with smooth tonal transitions | Authentic 1-bit Bayer shader; pixel step `2.35` slightly coarse & contrast slightly heavy | High Gap |
| 7 | **Ink/paper contrast & texture** | Luminous porcelain skin halftone (`~75–85%` paper dots), mid-gray sweater (`~50%`), crisp dark eyes | Chin & cheeks carry slightly dense ink dots; beanie rim merges visually near brow line | High Gap |
| 8 | **Background colors** | Solid crisp `#2261e9` hero blue (`rgba(255,255,255,0.09)` grid); `#0a3149`, `#c2a7f4`, `#ffe64e`, `#f1f1ec`, `#0b0b0c` | `heroShader.ts` draws noticeable circular dither blotches behind Hero headline & header | **Critical Gap** |
| 9 | **Typography, sizes & line heights** | `Funnel Display` display + `Space Grotesk` body; crisp contrast between bold & `font-light` accent words | Matches font families & scale closely; All Work card subtitle wraps on mobile | Medium Gap |
| 10 | **Section spacing & grid alignment** | `4` cols mobile / `12` cols desktop, exact `--margin` & `--gutter`, sticky About & Tour stages | Exact `--cols`, `--margin`, `--gutter` tokens; footer bottom links occupy all 12 cols under Koko | High Gap |
| 11 | **Borders & section transitions** | Crisp `4px` Bayer seam between chapters; `border-ink/15` subtle frames | Seam & frame borders match accurately | Strong Match |
| 12 | **Navigation appearance** | Minimal top row (`Name / Role` left, pill `Get in touch` right), no bulky navbar | Exact match | Strong Match |
| 13 | **Speech bubble design** | Rounded `1.5rem` paper bubble, dither shadow, blue/accent word highlight, single active bubble at a time | Bubble styling matches; lingering About/All Work bubbles collide with tour bubbles & thumbnails | **Critical Gap** |
| 14 | **Animation duration & easing** | Crisp `expo.out` text reveal, `back.out` bubble pops, elastic drag bounce, smooth velocity skew | Matches GSAP curves closely | Strong Match |
| 15 | **Scroll-based behavior** | Sticky About word-by-word scrub; side-by-side (`left`/`right`) tour choreography; badge dock in All Work | Works smoothly; lingering `about` bubble did not auto-clear on entering `tour__chapter` | **Critical Gap** |
| 16 | **Hover & click interactions** | Card hover iris, email copy thumbs-up, interactive boxing-glove punch mode, 3-col action menu | All interactive behaviors functional; All Work badge shouldn't auto-cover cards with text bubble | Medium Gap |
| 17 | **Mobile & tablet behavior** | `390×844` clean framing, Title+Year single-line cards, uncluttered tour bubbles, `/404` clean layout | Mobile All Work wraps 5-line category strings; Tablet `768px` `/404` Hat overlaps `"404"` | **Critical Gap** |
| 18 | **Page transition effects** | Circular flood wipe from badge, sibling cover dim `0.35`, full-tint project detail hero above fold | Flood wipe & dim present; detail hero (`[slug].astro`) splits abruptly to white above the fold | **Critical Gap** |

---

## Recorded Visual Mismatches & Remediation Plan

### Mismatch 1 — Hero Background Dither Noise vs. Clean Cobalt Canvas *(Critical)*
- **Reference:** `ref-hero-intro-f3-2.2s.png` — pure `#2261e9` background with crisp vertical grid lines; zero pixel-dot noise behind text.
- **Baseline:** `before/desktop/a01-hero-initial.png`, `before/mobile/01-hero.png` — large visible radial dither pattern over entire hero.
- **Why it matters:** Reduces crispness of the white `Funnel Display` headline and looks busy compared to the reference's clean editorial blue field.
- **Fix:** Tone `src/scripts/heroShader.ts` down to an ultra-subtle cobalt shimmer (`alpha <= 0.08`, subtle ambient gradient without harsh contrasting dots across text), keeping `#2261e9` crisp and clean.

### Mismatch 2 — Lingering Speech Bubbles Overlapping Tour Chapters & All Work Cards *(Critical)*
- **Reference:** `ref-tour-jlc-f1-0.2s.png`, `ref-allwork-to-detail-f1-0.3s.png`, `ref-img-02-mobile-collage.jpg` — only the active section's bubble is displayed; All Work shows Koko quietly inside his circular badge without blocking thumbnails.
- **Baseline:** `before/desktop/c-bizpilot-stage-1.png`, `before/mobile/04-bizpilot.png`, `before/desktop/d01-all-work-grid.png`, `before/mobile/07-allwork.png` — Koko's `"Pranjal builds scalable Java backends..."` bubble lingers over BizPilot's narrative bubble, and `"Click any project card..."` covers thumbnails in All Work.
- **Why it matters:** Directly obscures project content and creates double-bubble clutter.
- **Fix:** In `src/scripts/mascot/controller.ts`, hide Koko's bubble immediately on entering `tour__chapter`, `badge` (`#work`), and keep `about` quiet on fast scroll transitions so no lingering bubble ever overlaps chapter bubbles or project cards.

### Mismatch 3 — Mascot Bust Scale, Luminous Porcelain Halftone & Beanie/Eye Contrast *(Critical)*
- **Reference:** `ref-hero-intro-f3-2.2s.png`, `ref-tour-jlc-f1-0.2s.png`, `ref-face-blink-sleep-f1-0.3s.png` — large `~540px` desktop bust anchored flush at bottom, fine Bayer grid, bright luminous skin face, crisp eye contrast & happy crescent squint on wave/smile, waving hand lifted cleanly beside shoulders.
- **Baseline:** `before/desktop/a01-hero-initial.png`, `before/mobile/01-hero.png` — smaller `420px`/`260px` stage, dark beanie rim close to eyes, denser ink dots along chin/jaw, and `rightArm` slightly clipped near bottom edge on desktop.
- **Why it matters:** Koko is the centerpiece character; crisp halftone luminance and generous scale define the entire visual personality.
- **Fix:**
  - Increase desktop stage size to `520px` (anchored flush at bottom) and mobile stage to `320px`, with slightly finer halftone resolution (`pixelScale: 1.95` desktop / `1.8` mobile).
  - Lighten beanie (`0x5c5c60` dome / `0x36363a` band) and add front-fill light (`fillLight` at `z = 6, y = -0.2`) so skin reads luminous porcelain with soft jaw contour.
  - Add crisp happy crescent eye squints when waving (`wave` / `dance`) and widen eye separation from beanie rim.
  - Add `#2261e9` cobalt accent highlight support inside Koko's hero speech bubble (`"Hi! I'm Koko."`).

### Mismatch 4 — Project Detail Hero Composition & Color Continuity *(Critical)*
- **Reference:** `ref-allwork-to-detail-f4-3.2s.png` — `← All work` on left, `Visit ... ↗` on far right, large title, crisp 3-column metadata (`Year` | `Role` | `Stack`), and primary browser frame visible immediately above the fold on the project's continuous tint color (`#0a3149` / `#c2a7f4` / `#ffe64e` / `#133a2e`), with the mascot standing large on bottom-right pointing left.
- **Baseline:** `project-details/before-bizpilot-01-hero.png` — buttons grouped together on left, long summary pushes browser showcase halfway off-screen onto a stark white section break.
- **Fix:** Refactor `src/pages/projects/[slug].astro` header/hero so `← All work` and `Visit {project.host} ↗` sit at opposite ends of the top bar, followed by `h1`, the clean 3-column `Year / Role / Stack` strip, and the full primary browser showcase right above the fold on `project.tint`! Move the summary + highlights cleanly into the section immediately below, while tuning Koko's `detail` speech bubble clearance.

### Mismatch 5 — Mobile All Work Card Metadata Wrapping *(High)*
- **Reference:** `ref-img-02-mobile-collage.jpg` (`All work` panel) — card footer shows `Title` left and `Year` right on a single crisp line.
- **Baseline:** `before/mobile/07-allwork.png` — long category string (`Editorial Movie Reservation Platform · 2026`) wraps into 5 cramped lines inside the 2-column mobile grid.
- **Fix:** Update `src/components/AllWork.astro` card metadata to display `project.title` left and `project.year` right (clean single line at every viewport from `360px` to `1440px`).

### Mismatch 6 — Footer Bottom Row Collision Under Koko on Desktop *(High)*
- **Reference:** `ref-footer-copy-404-f1-0.2s.png`, `ref-full-walkthrough-f4-18.2s.png` — bottom footer row places `© 2026`, `Dress me up`, `Do a trick` cleanly inside the left 9 columns (`3 × col-span-3`), leaving columns 10–12 completely clear for the mascot.
- **Baseline:** `before/desktop/e01-contact-footer.png` — 4th footer item (`Back to top ↑`) sits in columns 10–12 directly underneath Koko's chest/arm.
- **Fix:** In `src/components/ContactFooter.astro`, constrain the bottom metadata row cleanly to columns 1–9 on `md:` (or pair `Do a trick ✨` & `Back to top ↑` neatly within `md:col-span-9`) so nothing sits behind Koko on desktop!

### Mismatch 7 — Tablet (`768×1024`) `/404` Hat Overlapping `"404"` *(High)*
- **Reference:** `ref-footer-copy-404-f4-3.8s.png` — floating accessories sit clearly outside the `404` numerals.
- **Baseline:** `before/tablet/06-404-768.png` — `md:top-[22%] md:left-[44%]` places `Hat` directly over the bottom-right corner of the `"4"` at `768px` width.
- **Fix:** Use `lg:top-[22%] lg:left-[44%]` (and clean mid-stage placement at `md:` `768px`) in `src/pages/404.astro` so mobile (`360/390px`), tablet (`768px`), and desktop (`1280/1440px`) all have zero overlap!

### Mismatch 8 — Featured Work Mobile Stage & Bubble Balance *(Medium)*
- **Reference:** `ref-img-02-mobile-collage.jpg` — on mobile Featured Work, the browser/phone mockup frames clearly above while Koko sits bottom-left (`scale ~0.7`) and the narrative bubble sits alongside on the right (`max-width: calc(100% - beside)`).
- **Baseline:** `before/mobile/04-bizpilot.png` — browser frame renders nicely, while Koko's stage sits slightly low and overlaps the bottom toolbar.
- **Fix:** Tune mobile `left`/`right` chapter slots in `controller.ts` and `.tour__stage` mobile vertical framing in `FeaturedShowcase.astro` so mobile chapters frame browser, phone, Koko, and narrative bubble cleanly.

---

## Unverifiable Items
- Exact Blender/GLB mesh vertex counts and internal vertex-weight topology of Sebastien Graf's proprietary human character (excluded intentionally; Koko uses an original geometric bust design).
- Exact audio sample frequencies of `sebg.ch` (HAR `.mp4` uploads were inspected visually without audio tracks; procedural Web Audio synths remain original).

---

## Pass 2 Refinement Addendum (2026-12-27)

### Focused Refinements Applied
1. **Hero Background Cobalt Accuracy (`src/scripts/heroShader.ts`):**
   - Root cause of earlier lighter cyan tint (`#40bcff` / `(64, 188, 255)`) was non-premultiplied RGB output blended additively in default `premultipliedAlpha: true` WebGL over `.bg-blue`, combined with Bayer background stippling.
   - Replaced shader drawing with a clean transparent clear so `.bg-blue` and `.bg-grid` render natively.
   - **Verified final pixels (`after/desktop/a01-hero-initial.png`):** `#2261e9 (34, 97, 233)` across all three open-field sample points, with zero halftone blotches or cyan wash.
2. **Koko Character Proportions, Textured Hair & Hand Orientation (`src/data/mascot.ts`, `src/scripts/mascot/character.ts`, `src/scripts/mascot/stateMachine.ts`, `src/scripts/mascot/controller.ts`):**
   - Switched `DEFAULT_WARDROBE.hat` to `'none'` so Koko's new original 21-sphere sculpted curly hair silhouette is the default (keeping `'beanie'` selectable in the Wardrobe tab and draggable on `/404`).
   - Enlarged Koko's stage by ~15% (`500px → 575px` desktop, `310px → 355px` mobile), widened camera (`fov: 36`, `z: 6.1`) with softer matte porcelain lighting (`roughness: 0.94`), broadened knit shoulders (`0xa4a4a0`), raised crew collar & bow tie Z clearance (`z = 0.72`), refined head ovoid-squircle proportions, inner-recess ears, contoured nose, and lifted speech bubble clearance (`hitSize * 0.90`).
   - Reoriented `open`, `point`, and `thumbs` fingers outward from the wrist cuff (`-Y`) and added `facingLeft` inward-arm logic so waving, pointing, and thumbs-up gestures read cleanly without clipping inside the canvas or viewport edges.
3. **All Work 3-Column Desktop Grid & Tablet `/404` Clearance (`src/data/projects.ts`, `src/pages/404.astro`):**
   - Added `lg:col-span-4` on desktop (`>=1024px`) so `BizPilot`, `FlickSeat`, and `DeskDrop` form a 3-column first row with `syntaX` in row 2 at matching card width and single-line `Title / 2026` metadata. Preserved 2×2 on tablet (`768×1024`) and `4 / 2+2 / 4` on mobile (`<768px`).
   - Adjusted tablet (`md:`) accessory coordinates on `/404` so `Hat`, `Glasses`, and `Bow tie` sit clear of Koko's enlarged speech bubble at `768×1024`.

### Final Pass 2 Verification Summary (After Last Edit)
- **Production build (`npm run build`):** 6 static pages built in **2.93s**, 0 errors (Vite chunk-size warning remains on the Three.js + GSAP bundle at `613.97 kB` / `157.60 kB` gzip).
- **Playwright full 5-viewport QA (`capture-audit.mjs after`):** **140 screenshots** across `1440×1000`, `1280×800`, `768×1024`, `390×844`, and `360×800`; **0 console errors**; **0 overflow/broken-image health issues**.
- **Reduced motion check (`prefers-reduced-motion: reduce` at `1440×1000`):** `prefersReduced: true`, `overflow: 0`, Koko default wardrobe `{"hat":"none","glasses":"none","bowtie":"blue","outfit":"cobalt"}`, **0 console errors**.
- **Comparison sheets regenerated:** `homepage-comparison.png`, `mascot-comparison.png`, `featured-work-comparison.png`, `project-details-comparison.png`, `mobile-comparison.png` (`323` total indexed images in `SCREENSHOT_INDEX.md`).
