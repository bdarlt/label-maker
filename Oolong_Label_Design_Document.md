# Oolong Tin & Lid Label — Design Document

**Tea:** Anxi Tie Guan Yin · Southern Fujian Rolled Oolong (origin: China — Anxi County, southern Fujian / Min Nan; stated as a best-guess attribution)
**Set:** wrap-around tin label (26.7 × 9 cm) + square lid label (9 × 9 cm)
**Status:** final; QA-verified (vision-model pass: no text collisions, clean line breaks, correct glyphs, PDF trim exact). All physical sizes are user-measured and confirmed.

---

## 1. Canvas & output standards

| Item | Value |
|---|---|
| Wrap physical size | 26.7 × 9.0 cm (3:1 ≈ 2.97:1 exact) — height already accounts for the lid and bottom lip, so the full 9 cm is usable print area |
| Wrap raster | 3204 × 1080 px = **120 px/cm (~305 dpi)** — fixed rule, not just aspect |
| Lid physical size | 9.0 × 9.0 cm flat top of lid (user-measured) |
| Lid raster | 2048 × 2048 px (~2K, square) = ~577 dpi at 9 cm |
| Print files | PDF at **exact physical trim**: wrap 26.700 × 9.000 cm, lid 9.000 × 9.000 cm (both MediaBox-verified) — print at 100%, no rescaling needed |
| Print mode | 100% / Actual Size, never "Fit to page" |
| Tin allowance | The 9 cm label height already adjusts for the lid and bottom lip (user-confirmed), so the full height is printable. Decorative borders held 34 px (~3 mm) inside the canvas edges as a design margin; still check the tin's corner radius (coin/rubbing method) so text stays on the flat face |

## 2. Design system

### 2.1 Palette

| Role | Hex |
|---|---|
| Cream panel (cartouches/side panel) | `#FBF8EC` |
| Cream solid (badge fill) | `#F7F2E2` |
| Ink — title | `#2F3A33` |
| Ink — body text | `#3E3A2E` |
| Jade — Chinese accents | `#4A6355` (lid spine darker: `#3E5347`) |
| Slate — italic translations | `#5E6B78` |
| Ochre — frames/rules | `#B08D3E` |
| Ochre deep — badge text/inner rules | `#8C6D2F` |
| Accent dark (kicker line) | `#7E5F24` — darkened two steps from ochre for legibility on cream |
| Artwork cream blend base | RGB (246, 241, 224) |

### 2.2 Typography

| Role | Face / treatment |
|---|---|
| Tea name (hero) | **Cinzel 700**, letter-spacing 4.5–5 % of size, ink `#2F3A33` |
| Kickers / badges / headings | **Cinzel 400–600**, tracking 0.14–0.28 em, ochre-deep or accent-dark |
| Body (prose, notes, brew specs) | **Cormorant Garamond 500**, 37–40 px on the 1080-px canvas (≈ 6–9 pt at print) |
| Translations / Spanish | **Cormorant Garamond 500 italic**, slate `#5E6B78` |
| Chinese (铁观音) | **Noto Serif SC 600** (700 on lid), jade, in vertical columns and as horizontal accent line |

Fonts installed in sandbox: Cinzel 400/600/700, Cormorant Garamond 400/500/600 + italics (Google Fonts); Noto Serif SC (system). Text metrics measured with PIL `getlength` so every string is auto-fit to its box (`fit_size` loop) — never eyeballed.

### 2.3 Ornament vocabulary (all drawn as SVG shapes, not font glyphs)

- **Double rule borders**: heavy 4.5 px + hairline 1.4 px, full width, top & bottom of wrap.
- **Diamond rules**: hairline with diamond terminals; line starts *after* the terminal diamond radius so nothing overlaps; optional center diamond.
- **Corner brackets**: L-brackets + diamonds just outside cartouche corners.
- **Cartouche**: cream panel (opacity 0.82–0.9) + outer ochre stroke + inset deep-ochre hairline + corner brackets.
- **Type badge**: double-framed cream box (outer 3.2 px stroke, inner 1 px), rounded corners.
- **Bullets**: small jade diamonds, 7 px.

## 3. Layout architecture

### 3.1 Wrap label (3204 × 1080) — three-zone scan path: name → origin → details

**Left — origin spine (x 0–1000):**
- Vertical 铁观音 column, 150 px glyphs at x=248, step 196, jade; gold rule at x=368 with terminal diamonds.
- ORIGIN block (x 430–966): kicker + diamond rule + 7-line prose (38 px, 49 px leading) on a soft cream backing plate (opacity 0.5) so it stays legible over the mountain wash.

**Center — cartouche (1010, 168 → 1180 × 744):**
- Cream panel 0.88 opacity, double frame + corner brackets.
- Kicker `ANXI · SOUTHERN FUJIAN · CHINA` (accent-dark, 0.28 em tracking).
- `TIE GUAN YIN` Cinzel 700 auto-fit to 1060 px (~150 px size).
- 铁观音 horizontal, 96 px, jade.
- *Iron Goddess of Mercy* — Cormorant italic 58 px, slate.
- Badge box 900 × 96: `SOUTHERN FUJIAN ROLLED OOLONG`, Cinzel 600, 0.14 em tracking.

**Right — framed panel (2230, 130 → 840 × 820), cream 0.88:**
- TASTING NOTES: 3 diamond bullets, 40 px text.
- BREWING: HOT and ICED spec blocks — 27 px Cinzel 600 labels + 37 px Cormorant lines.

### 3.2 Lid label (2048 × 2048)

- Double gold border (76/92 px insets) + corner diamonds.
- Vertical 铁观音 spine left of cartouche (94 px, weight 700, `#3E5347`) with diamond-terminated rule.
- Central cartouche 1420 × 800: `TIE GUAN YIN` → `Té Tie Guan Yin` (italic, smaller) → `ROLLED OOLONG TEA` → `Té Oolong` (italic, smaller). Clean from above; nothing else on the lid.

## 4. Final copy (verbatim)

**Wrap**
- ANXI · SOUTHERN FUJIAN · CHINA
- TIE GUAN YIN · 铁观音 · *Iron Goddess of Mercy*
- SOUTHERN FUJIAN ROLLED OOLONG
- ORIGIN — *From the misty hills of Anxi County, in southern Fujian's Min Nan tea country — the birthplace of Tie Guan Yin — where leaf is rolled into tight little spheres that unfurl slowly, infusion after infusion.*
- TASTING NOTES — Orchid and lilac fragrance · Honeyed, creamy body · Sweet, lingering finish — lovely over ice
- BREWING — HOT: 195–205 °F (90–96 °C) · 1–2 min · 1 tbsp per 8 oz water · re-steep 4–5 infusions. ICED: cold brew 1 tbsp in 8 oz cool water, 6–8 h in the fridge — or brew double strength, pour over ice.

**Lid**
- TIE GUAN YIN / *Té Tie Guan Yin* / ROLLED OOLONG TEA / *Té Oolong* · 铁观音 (spine)

No invented taglines, dates, weights, or prices (per strict text discipline).

## 5. Artwork pipeline (reproducible)

**Generation** (z-ai SDK `images.generations`; sizes must be multiples of 32 within 512–2880 — the CLI accepts only a fixed list, so call the SDK directly):
- Wrap, 2048 × 640: *"Extremely light and delicate Chinese ink and watercolor wash painting on a warm cream paper background: soft misty rolling mountains of southern Fujian receding in the distance, a single graceful tea branch with oval tea leaves entering from the right side, muted slate-blue and soft sage-green tones with a whisper of warm ochre, very pale, airy, lots of empty cream space, no text, no words, no letters, no seals, no stamps, no people, horizontal composition, high quality"*
- Lid, 1536 × 1536: same family of prompt with *"graceful tea branch in the upper right corner, generous empty cream space in the center"*.

**Post-processing** (`scripts/prep_art.py`):
- Cover-crop to exact canvas; blend toward cream base (wrap α 0.22, lid α 0.30); linear cream veil fading in from top/bottom edges (wrap 0.30/0.30, lid 0.28/0.32) to protect the border zones; desaturate (wrap ×0.92, lid ×0.85). Lid is processed harder **on purpose** so both pieces share the same pale ink-wash register.
- Red-seal detection pass on generated art (AI adds rogue chops); none survived on final art.

**Build** (`scripts/build_labels.py`): SVG assembly with PIL-measured text fitting → cairosvg render → PNG + exact-size PDF. SVG sources kept at `assets/wrap_label.svg`, `assets/lid_label.svg`.

## 6. Decisions & improvements over the original guideline

1. **Resolution pinned to 120 px/cm (~305 dpi)**, not just "3:1 aspect" — and PDFs carry the exact trim size (wrap 26.700 × 9.000 cm, lid 9.000 × 9.000 cm, both user-measured and MediaBox-verified), so print-at-100% is unambiguous.
2. **Third wrap zone added — the ORIGIN story block.** The guideline required name/type/notes/brewing only; the origin prose column makes the "China / Anxi" guess legible as provenance, not just a word on a badge.
3. **Vertical han accent spine** on both pieces (Chinese reads vertically) — a concrete, tea-native realization of the guideline's "native script accent" instead of a loose secondary mark.
4. **Bilingual split by face, not just size:** lid carries English + Spanish — **Spanish appears on the lid only** (user ruling); the wrap's tertiary language is Chinese + English translation (*Iron Goddess of Mercy*), keeping every block scannable.
5. **Legibility system for text-over-art:** cream backing plates (0.5 under origin prose, 0.82–0.9 panels) and a two-step-darker accent (`#7E5F24`) for the kicker line — fixes flagged in QA where gold-on-cream and prose-over-mountains dipped below contrast.
6. **Typography engineering:** all strings auto-fit by measurement; letter-spacing specified per role (0.14 em badges, 0.28 em kickers, ~0.05 em hero); **non-breaking spaces inside multi-word proper nouns** (Anxi County, Min Nan, Tie Guan Yin) with line wrapping on ASCII space only — phrases never split mid-name.
7. **Ornaments drawn as SVG geometry** (diamonds, rules, brackets) rather than font glyphs — the render path dropped the ◆ glyph; also rules inset by terminal-diamond radius so ornaments never collide.
8. **Set cohesion enforced in post:** lid art additionally lightened/desaturated to match the wrap's misty register; lid Chinese spine darkened to `#3E5347` so it survives over art.
9. **Brewing parameters chosen for rolled TGY specifically** (short steeps, 4–5 re-infusions, cold-brew alternative) instead of generic oolong instructions.
10. **Vision-model QA loop before delivery** — collision check, verbatim text readback, glyph check, contrast check, set-cohesion check; three fix iterations logged (ICED diamond collision, kicker contrast, Min Nan line break).
11. **Corner-curvature caution kept from the guideline** but made concrete: borders live 34 px in from the edge; measure flat face + radius before trimming.

## 7. Reusing this spec for the next tea (variable map)

Swap only these; everything else is the design system:

| Variable | This label | Next tea |
|---|---|---|
| Tea name (EN) | TIE GUAN YIN | e.g. NILGIRI |
| Native script accent | 铁观音 (vertical + horizontal) | e.g. நீலகிரி |
| Meaning/translation line | *Iron Goddess of Mercy* | e.g. *Blue Mountains* |
| Origin kicker | ANXI · SOUTHERN FUJIAN · CHINA | region · district · country |
| Origin prose | Anxi hills / Min Nan / rolled spheres story | 2–3 sentences, ≤ 7 lines at 38 px |
| Type badge | SOUTHERN FUJIAN ROLLED OOLONG | ORTHODOX BLACK TEA etc. |
| Tasting bullets | orchid/lilac, honeyed cream, sweet finish | 3 bullets, ≤ 42 chars each |
| Brew specs | 195–205 °F · 1–2 min · re-steep / cold brew 6–8 h | tea-appropriate numbers |
| Spanish lid lines | *Té Tie Guan Yin* / *Té Oolong* | name + type in Spanish |
| Art motif prompt | misty Fujian mountains + tea branch, right entry | origin-driven motif (e.g. blue-slate peaks for Nilgiri) |
| Accent hue | jade `#4A6355` + slate `#5E6B78` | swap per origin, keep cream/ochre framework |

## 8. Print checklist

- [ ] Print at 100% / Actual Size — both PDFs are trim-exact (26.7 × 9 cm wrap; 9 × 9 cm lid)
- [ ] Check the tin's corner radius (coin/rubbing method) so borders/text sit on the flat face
- [ ] Test-print one wrap + one lid on plain paper before committing label stock
- [ ] Verify smallest text (brew spec lines, ≈ 6–9 pt) reads at arm's length
- [ ] Keep wrap seam away from the right panel (start/finish the overlap under the left origin zone)
- [ ] Spanish appears on the lid only — confirm the wrap carries none before print

*Build scripts for full reproduction (delivered alongside this document): `gen_image.mjs` (art generation via SDK) → `prep_art.py` (cover-crop + cream blend) → `build_labels.py` (SVG assembly, PNG + trim-exact PDF) → `vision_check.mjs` (vision-model QA of each render). Pipeline order and prompts are in SS5.*
