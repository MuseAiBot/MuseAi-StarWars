# Worker 5 — Interactive Redesign Spec (Fix Round 3)

- **Artifact:** `star-wars-complete-timeline-and-gaps` (live version v4, last edit "Add the new images and gaps to the timeline page"; no build running at spec time)
- **Scope:** Fix the cropped images after §02B Round 2, restyle the page as a Star Wars site, and add an interactive movable timeline. **Do not edit the artifact from this spec; this file is the build brief for the builder.**
- **Hard rules carried over:** Keep ALL existing content. Keep every label exactly as it is: Canon, Legends, Fanfic, Theory, FAN ART, GENERATED (where other Round 3 workers supply generated art), RELATED ONLY, DEPICTS THE EVENT, NO IMAGE FOUND. Keep every contradiction exactly as listed; do not smooth any over. Do not remove any entry, section, gap, or image. Do not invent images. Images supplied by Workers 1–4 in Fix Round 3 are the only new images to add; this worker supplies none.
- **User complaints this spec answers, verbatim in substance:** (1) images after §02B Round 2 are cropped and unreadable; (2) make an interactive timeline the user can move; (3) the site does not look like a Star Wars website.

---

## 1. Diagnosis of the cropping bug

### 1.1 Reported symptom
Every image after §02B Round 2 is cropped and cannot be seen properly. Images before §02B are not reported as broken in the same way, so the fault is most plausibly in the CSS / markup introduced or reused for the Round 2 cards, not in the image URLs themselves.

### 1.2 Most probable cause (builder must confirm, not assume)
A fixed-height image container combined with `object-fit: cover` and `overflow: hidden`. That combination is the standard way this exact symptom appears: the browser fills a short/wide box by cutting the top and bottom (or sides) off the picture. Typical offending pattern to search for in the page stylesheet:

```css
/* SUSPECT PATTERN — find and remove/replace every instance of this shape */
.round2 img, .gap-card img, .timeline-card img {
  height: 180px;          /* or any fixed px height, or aspect-ratio + cover */
  object-fit: cover;
  overflow: hidden;
}
```

Other patterns that produce the same symptom and must also be searched for:
- `figure { height: ...; overflow: hidden; }` on any figure wrapping an image.
- `aspect-ratio: 16 / 9` (or any ratio) combined with `object-fit: cover`.
- `max-height` on `img` combined with `object-fit: cover`.
- A parent `.card` / `.gap-card` with a fixed height and `overflow: hidden` that clips a taller image.
- `background-image` + `background-size: cover` used where an `<img>` should be (a background cannot be "shown whole" the same way; convert to `<img>`).

### 1.3 What the builder must do first (diagnosis step, 5 minutes)
1. Open the live page, scroll to §02B, and confirm the crop visually on at least 3 different Round 2 images (one portrait, one landscape, one square if present).
2. In the page source, search the stylesheet for `object-fit: cover`, `overflow: hidden` on any `figure`/`img`/card selector, and any fixed `height:` on an `img` or `figure`.
3. Record which selectors matched. If NO such rule exists, the crop is coming from the markup (e.g. a wrapper div with a fixed height) — find that wrapper and apply the same fix to it. Do not ship the fix without naming the rule that was removed.

---

## 2. Exact CSS fix — images must show full, uncropped

### 2.1 The non-negotiable rule
**Every image on the page shows its whole picture. No cropping, ever, anywhere on the page — not just §02B.** If an image is portrait, the card grows taller. If it is landscape, the card grows wider/shorter. Card heights are allowed to vary. Uniform card height is NOT a goal and must never be achieved by cropping.

### 2.2 Drop-in replacement CSS (paste verbatim, replacing the suspect rules)

```css
/* === IMAGE FIX — full image, never cropped (applies to the whole page) === */

/* 1. Kill every cropping rule. Delete, do not comment out, any rule that
      sets object-fit: cover on an img, or a fixed height on img/figure,
      or overflow: hidden on a figure/img wrapper. Then add: */
.timeline-card img,
.gap-card img,
.round2 img,
figure img,
.card img,
.entry img,
img {
  display: block;
  width: 100%;
  height: auto;              /* natural aspect ratio — the card adapts to the image */
  max-width: 100%;
  object-fit: contain;       /* belt and braces: even if a height is ever set, do not crop */
  object-position: center;
  background: #000;          /* letterbox colour if contain ever leaves space */
}

/* 2. Figures and card image wrappers must not clip anything. */
figure,
.timeline-card figure,
.gap-card figure,
.round2 figure,
.img-wrap,
.card-media {
  width: 100%;
  height: auto;
  max-height: none;
  overflow: visible;         /* NEVER hidden on an image wrapper */
  margin: 0 0 12px 0;
  padding: 0;
  background: #000;
  border: 1px solid #333;
  border-radius: 6px;
}

/* 3. No fixed height anywhere on a card that holds an image. */
.timeline-card,
.gap-card,
.round2 .card,
.card {
  height: auto;
  max-height: none;
  overflow: visible;
}

/* 4. Grid rows must stretch to the tallest card in the row, never clip it. */
.timeline-grid,
.gap-grid,
.cards {
  align-items: start;        /* not stretch-with-clip; each card keeps its full height */
}
```

### 2.3 Rules the builder must NOT reintroduce
- No `object-fit: cover` on any `img` on this page.
- No fixed `height:` / `max-height:` on any `img`, `figure`, or image wrapper.
- No `overflow: hidden` on any `figure`, image wrapper, or card containing an image. (`overflow: hidden` is allowed only on elements that contain no image, e.g. a text-only badge.)
- No `aspect-ratio` on any image container.
- No `background-image` used to display a timeline/gap image; always a real `<img>` with an `alt` attribute.

### 2.4 Click to enlarge (required, part of the fix)
Every timeline/gap image must be clickable to see it full size:
- Wrap each image in a `<button class="img-enlarge">` or add `onclick` opening a lightbox; cursor must be `zoom-in`.
- Lightbox: fixed full-screen overlay, black background `rgba(0,0,0,0.92)`, the image centred at `max-width: 92vw; max-height: 88vh; width: auto; height: auto; object-fit: contain;`.
- Lightbox shows the image caption + its label (Canon / Legends / FAN ART / GENERATED / RELATED ONLY / DEPICTS THE EVENT) underneath.
- Close on: X button, click outside the image, `Esc` key. Focus returns to the image that opened it.
- The lightbox image itself must also never be cropped (`object-fit: contain`, `height: auto`).

### 2.5 Broken / still-missing images
- Keep the existing `onerror` behaviour ONLY as a fallback: if a remote host blocks hotlinking, hide that one broken `<img>` and show a labelled placeholder box reading `NO IMAGE FOUND — [entry name]` in Star Wars yellow on black. Never show a broken-image icon, never substitute a different picture, never leave a blank cropped box.
- Tier 1 confirmed-no-image entries (9 entries, plus other Round 2 confirmations) stay image-free with their "Still blank" panel unchanged.

---

## 3. Star Wars website design

### 3.1 Overall look
Black space, stars, yellow type. The page must read as Star Wars at first glance, before any text is read. Dark only — no light theme, no white background anywhere.

### 3.2 Palette (exact values)
| Use | Value |
|---|---|
| Page background | `#000000` |
| Starfield / panel background | `#050508` to `#0a0a12` |
| Star Wars yellow (headings, accents, key lines) | `#FFE81F` |
| Body text | `#E8E8E8` on black |
| Muted text | `#9a9a9a` |
| Card background | `#0d0d14` |
| Card border | `#2a2a35`, yellow `#FFE81F` on hover / active card |
| Links | `#FFE81F`, underline on hover |
| Danger / contradiction highlight | `#ff4d4d` (sparingly, only for contradiction flags) |
| Era colours | see §3.5 |

### 3.3 Starfield background
- Fixed full-page starfield behind everything: pure black base + two layers of tiny white dots (CSS `radial-gradient` dots or a tiny repeating background), one layer static, one layer very slow drift animation (60s, subtle). Stars must be behind content (`z-index: 0`, content `z-index: 1`) and must never reduce text contrast — body text sits on a near-opaque panel (`rgba(5,5,8,0.92)`) where needed.
- Optional: a faint nebula wash (very dark blue/purple radial gradients, opacity under 0.15). Keep it faint; readability first.

### 3.4 Hero — crawl-style, but readable
- Top hero: black starfield, huge yellow title `STAR WARS` (see fonts §3.6), subtitle `THE COMPLETE TIMELINE AND GAPS` in yellow, then a short crawl-style intro block.
- The crawl must NOT be the classic tilted scrolling crawl as the only way to read the intro: a scrolling tilted crawl is hard to read and the user needs the facts. Do BOTH: (a) a short tilted crawl animation (max 3 lines, e.g. "A long time ago, in a galaxy far, far away… the story was never told in one place. Until now.") that plays once and stops, and (b) the full plain intro text directly underneath in normal horizontal left-aligned text. The crawl is decoration; the plain text is the content.
- Add a thin yellow rule under the hero and a small line: `Canon • Legends • Fanfic • Theory — labelled, never merged.`

### 3.5 Era colour coding (keep the existing 9 eras; colour is an addition, not a rename)
| Era | Accent colour | Use |
|---|---|---|
| Ancient / Dawn of the Jedi | `#7ec8ff` (pale blue) | left border + era chip |
| Old Republic | `#c77dff` (purple) | left border + era chip |
| Prequel / Clone Wars | `#4dff88` (green) | left border + era chip |
| Dark Times / Original Trilogy | `#ff6b35` (orange) | left border + era chip |
| New Republic | `#ffd166` (gold) | left border + era chip |
| Sequel / First Order | `#ff4d6d` (red-pink) | left border + era chip |
| After Exegol / Right Now | `#FFE81F` (yellow) | left border + era chip |
| Spinoffs / Formats | `#9a9a9a` (grey) | left border + era chip |
| Fanfic / Theory bridges | `#00e5ff` (cyan) | left border + era chip, plus its existing label badge |

Every timeline card gets a 4px left border in its era colour and a small era chip. The interactive timeline rail (§4) uses the same colours for its nodes so the two views match.

### 3.6 Fonts and type
- Headings: heavy, condensed, uppercase, wide letter-spacing. Preferred stack: `"Star Jedi", "Orbitron", "Arial Black", "Helvetica Neue", sans-serif` — but do NOT depend on a webfont that may fail to load; the fallback stack must still look bold and condensed. If a Google Font is used, it must be `Orbitron` (headings) + `Inter`/`system-ui` (body) with `font-display: swap`, and the page must look correct with fonts blocked.
- Body: clean sans-serif, `16px` minimum, line-height `1.6`, colour `#E8E8E8`.
- Section numbers (§01, §02, §02B, §02C, §06, §07…) stay exactly as they are.
- Labels (Canon / Legends / Fanfic / Theory / FAN ART / GENERATED / NO IMAGE FOUND) are badges: uppercase, `11–12px`, bold, letter-spacing `0.08em`, black text on yellow for Canon, black on white for Legends, black on cyan for Fanfic/Theory, outlined yellow for FAN ART / GENERATED. Badges must be readable at a glance and must never be removed or restyled into invisibility.

### 3.7 Aurebesh-style accents (decoration only — readability rule)
- Aurebesh-style lettering may be used ONLY as decoration: a faint oversized Aurebesh-style glyph strip behind a section heading, or a small decorative divider. It must be `aria-hidden="true"`, low opacity (under 0.25), and must NEVER replace real text, never be the only label for anything, and never sit on top of body text.
- If no Aurebesh font is reliably available, use plain geometric glyphs / the existing section numbers as the decorative element instead. Do not ship a broken-font box (tofu) anywhere.
- Real headings, labels, dates, and body text stay in normal Latin characters at all times.

### 3.8 Cards, sections, controls
- Cards: `#0d0d14` background, `1px #2a2a35` border, `8px` radius, `16px` padding; hover: border turns `#FFE81F`, slight lift (`translateY(-2px)`), yellow glow shadow `0 0 0 1px #FFE81F, 0 8px 24px rgba(255,232,31,0.12)`.
- Section headings: yellow, uppercase, letter-spacing, with a yellow left bar.
- Buttons / filter chips: black background, `1px #FFE81F` border, yellow text; active state: yellow background, black text. Focus state must be visible (2px yellow outline) for keyboard users.
- Search box: black background, yellow border, light text, yellow placeholder.
- The existing filters and search must keep working exactly as before; restyle them, do not rebuild their logic.
- Mobile: single column, hero title scales down, timeline rail (§4) is swipeable, cards stack, no horizontal page scroll except inside the timeline rail itself.

---

## 4. Interactive movable timeline (the main new feature)

### 4.1 What it is
A new horizontal, movable timeline rail placed **directly under the hero and above §01** (and linked from the nav as "Interactive Timeline"). It is a second VIEW of the same entries — it does not replace the existing filterable master timeline, the gap tables, or any section. Every node on the rail opens the full existing card for that entry. No content is duplicated in a way that can drift: the rail is built from the same entry data the page already has (same titles, dates, labels, image URLs).

### 4.2 Layout
- One horizontal strip, full page width, height about `260–320px` on desktop (`220px` on mobile).
- A horizontal spine line runs through the middle (yellow, 2px). Era bands sit behind it as faint coloured washes in the §3.5 era colours, with era labels on the band.
- Each entry is a node on the spine: a dot (era colour, 14px, yellow ring when active) + a short label above/below it (date + short title, max 2 lines, truncated with ellipsis). Nodes are spaced by story order, not by true year gaps (25,000 years cannot be drawn to scale and stay usable) — but the date is always shown, and era bands make the scale jump visible. Add a small note under the rail: `Nodes are in story order, not to true year scale — 25,000 years will not fit on one screen.`
- A detail panel sits directly under the rail (or a modal — panel is preferred, it keeps the rail visible). Clicking a node fills the panel with that entry's FULL card: title, date, era, label badges, full text, and its full uncropped image (§2 rules apply inside the panel too).

### 4.3 Movement — every method must work
1. **Drag to scroll (mouse):** press and drag left/right on the rail (pointer events). While dragging, cursor is `grabbing`; otherwise `grab`. Dragging must not trigger a node click — a click only fires if the pointer moved less than 6px between down and up.
2. **Touch swipe:** same drag behaviour via touch; vertical page scroll must still work (use `touch-action: pan-y` on the rail so horizontal swipes move the rail and vertical swipes scroll the page).
3. **Mouse wheel:** vertical wheel over the rail scrolls the rail horizontally (convert `deltaY` to horizontal scroll). Do not hijack the wheel when the pointer is NOT over the rail.
4. **Scrollbar:** the rail keeps a visible thin custom scrollbar (yellow thumb on dark track) as a fallback.
5. **Arrow buttons:** `‹` and `›` buttons at each end of the rail scroll it by one screenful.
6. **Zoom in / out:** `+` / `−` buttons and a slider (range 0.5×–2×, default 1×). Zoom changes node spacing/label size via a CSS variable (`--tl-zoom`), e.g. node width and gap multiplied by the zoom factor; the rail re-lays-out without reloading. Zoom must never crop images or labels. Keyboard `+`/`-` also zoom when the rail is focused.
7. **Era jump buttons:** one button per era (§3.5 list) above the rail. Clicking one smoothly scrolls the rail so the first node of that era is at the left edge, and highlights that era's band. Also: `Start` (earliest entry) and `Right Now` (latest / 35 ABY and after) buttons.
8. **Keyboard:** when the rail (or a node) is focused, `←` / `→` move selection to the previous / next entry (and scroll it into view + open its card in the detail panel); `Enter` / `Space` opens the focused node's card; `Home` goes to the first entry, `End` to the last. Nodes are real `<button>` elements so Tab reaches them in order.
9. **Search and filter still work:** the existing search box and era/label filters must filter the rail as well as the master list. Filtering hides non-matching nodes (and dims their era band if empty) and shows a count `Showing X of Y entries`. Clearing the filter restores all nodes. Do not build a second, separate search box for the rail unless the existing one cannot reach it — one search drives both views.

### 4.4 Node click behaviour (step by step)
1. User clicks / taps / Enters a node.
2. The node gets the active style (yellow ring, enlarged dot, label in yellow).
3. The rail scrolls just enough to bring the node fully into view (if it is not already).
4. The detail panel below the rail updates to that entry's full card (title, date, era chip, all label badges, full text, full uncropped image with click-to-enlarge lightbox per §2.4).
5. A `View full entry` link in the panel jumps to that entry's place in the master timeline below (anchor scroll + brief yellow highlight flash on the target card).
6. Pressing `Esc` while the panel is focused returns focus to the node.

### 4.5 Data and build steps (for the builder, in order)
1. Confirm the live page's entry data source: reuse whatever array/object the master timeline already renders from. If the page renders from hard-coded HTML, build the rail by reading the existing timeline cards from the DOM at load (title, date, era, labels, image URL, anchor id) — do not retype the entries and do not invent new ones.
2. Render the rail from that data: one `<button class="tl-node">` per entry, in the same order as the master timeline, with `data-entry-id`, `data-era`, `data-labels` attributes for filtering.
3. Implement drag-to-scroll with pointer events (pointerdown → track startX/scrollLeft → pointermove → set scrollLeft → pointerup; 6px click threshold). Add `touch-action: pan-y`.
4. Implement wheel-to-horizontal (`wheel` listener on the rail, `preventDefault` only when over the rail, `scrollLeft += deltaY`).
5. Implement zoom via `--tl-zoom` and a range input; re-render spacing only, not content.
6. Implement era jump (scrollIntoView / scrollTo on the first node of the era, smooth behaviour) and Start / Right Now.
7. Implement keyboard navigation (roving selection index, ArrowLeft/Right, Home/End, Enter/Space).
8. Wire the existing search/filter to also filter rail nodes (same predicate, same count text).
9. Wire node click → detail panel render → anchor link to the master entry.
10. Add the lightbox (§2.4) and make sure rail images and panel images both use it.
11. Test on desktop mouse, touch-sized viewport, and keyboard-only (no mouse) before calling it done.

### 4.6 Performance and safety
- Images in the rail are thumbnails of the same URLs (CSS `width: 100%; height: auto` still applies; rail node labels carry no image — images live in the detail panel, so the rail stays fast). Do not load a second copy of every image for the rail.
- All rail images use `loading="lazy"`.
- No backend, no new scripts from a CDN, no new dependencies. Vanilla JS + CSS only, hard-coded into the page like everything else on this artifact.

---

## 5. What must NOT change
- No entry, gap, section, table, label, contradiction, or source note is removed or rewritten.
- The master timeline, §02 gap cards, §02B Round 2, §02C new gaps, §06 Old Republic, §07 formats, fanfic bridge, Muse AI theory, everything-else shelf, and Right Now sections all stay, in order, with their existing ids (so existing links/anchors keep working). The interactive rail is an addition at the top, not a replacement.
- The existing search/filter logic keeps working; the rail is wired into it, not a parallel system.
- No Cloudflare workers.dev URL, no new account, no posting, no external send anywhere in this build.

---

## 6. Builder verification checklist (check visually, tick each one)

### Images — the reported bug
- [ ] §02B Round 2: open the page, scroll through every Round 2 image — each one shows its WHOLE picture, no top/bottom/side cut off.
- [ ] Same check on a portrait image, a landscape image, and a square image (at least one of each, anywhere on the page).
- [ ] No image anywhere on the page is cropped at desktop width (1440px) or mobile width (390px).
- [ ] Clicking any image opens the lightbox with the full image, caption, and label; Esc / X / click-outside closes it.
- [ ] A deliberately broken image URL (test with one) shows the labelled `NO IMAGE FOUND` placeholder, not a broken icon.
- [ ] Search the built stylesheet for `object-fit: cover` on any `img` — zero matches. Search for fixed `height:` on `img`/`figure` — zero matches. Search for `overflow: hidden` on any `figure`/image wrapper — zero matches.

### Star Wars look
- [ ] First screen reads as Star Wars: black starfield, yellow `STAR WARS` title, yellow section headings.
- [ ] Starfield is visible but body text stays fully readable (contrast check on a paragraph over the starfield).
- [ ] Crawl animation plays once and stops; the full plain intro text is readable underneath without waiting for the crawl.
- [ ] Every era has its §3.5 colour on card left borders, era chips, and rail nodes — and the colours match between cards and rail.
- [ ] No Aurebesh-style text replaces any real text; any decorative glyph strip is faint, `aria-hidden`, and does not overlap body text.
- [ ] Labels (Canon / Legends / Fanfic / Theory / FAN ART / GENERATED) are all still present, readable, and unchanged in meaning.
- [ ] Page still looks correct with webfonts blocked (fallback stack) and at 390px width with no page-level horizontal scroll.

### Interactive timeline
- [ ] Rail is visible directly under the hero, above §01, with spine, era bands, and labelled nodes.
- [ ] Mouse drag scrolls the rail left/right; releasing after a drag does NOT open a card; a plain click (under 6px movement) DOES open the card.
- [ ] Touch swipe scrolls the rail; vertical swipe still scrolls the page.
- [ ] Mouse wheel over the rail scrolls it horizontally; wheel elsewhere scrolls the page normally.
- [ ] `+` / `−` and the zoom slider change node spacing (0.5×–2×) without cropping anything or reloading.
- [ ] Every era jump button lands on that era's first node; Start goes to the earliest entry; Right Now goes to the latest.
- [ ] Clicking a node fills the detail panel with the FULL card (title, date, era, badges, full text, full uncropped image) and the `View full entry` link jumps to the master entry.
- [ ] Keyboard only (Tab to the rail, ArrowLeft/Right to move, Enter to open, Home/End, Esc) works end to end with a visible focus ring.
- [ ] Typing in the existing search box filters BOTH the master list and the rail nodes, and the count (`Showing X of Y`) is correct; clearing restores everything.
- [ ] Rail nodes, era bands, and detail panel use the same entry data as the master timeline — spot-check 5 random nodes against their master entries (title, date, label, image all match).

### Content preservation
- [ ] All sections present in order, all 178 new gaps (§02C) still present, all contradictions still listed as written.
- [ ] No content removed, no label changed, no image invented, no backend added.

---

## 7. Sources used for this spec
- User reports in this chat (19:18–19:19 EST, 2026-11-29): images after §02B cropped/unreadable; interactive movable timeline requested; site to look like a Star Wars website.
- Artifact status for `star-wars-complete-timeline-and-gaps` (checked at spec time): live v4, no build running, not shared.
- Prior build handoffs in this chat: Edit 1 (48 images, IMG map, lazy-load + onerror), Edit 2 (§06 Old Republic, §07 formats), Edit 3 (§02B Round 2, 40 images across 41 cards; §02C, 178 gaps = 48+28+24+24+54). The cropping symptom is reported against the Edit 3 (§02B) images specifically.
- No artifact source was read to write this spec (source reads are not the route for a fix brief); the builder must confirm the exact offending selector per §1.3 before shipping.
