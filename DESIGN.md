---
name: "Desbloquea tu carrera — Talleres Vivenciales"
description: "Dark 8-bit stage-select visual design system with refined 1px HUD borders, minified 1:1 Lightbox workshop cards, and video-ready hero/closing stages for Instituto Continental."
colors:
  accent-red: "#E4000B"
  accent-red-hover: "#C8000A"
  accent-red-display: "#FF3842"
  accent-red-text: "#FF6B73"
  accent-blue: "#2589F5"
  accent-blue-text: "#7CC0FF"
  accent-orange: "#F59E0B"
  accent-orange-text: "#FFC46B"
  accent-pink: "#FF3E8A"
  accent-pink-text: "#FF8AB8"
  bg-primary: "#1C1C1C"
  bg-deep: "#111111"
  bg-elevated: "#151515"
  bg-panel: "#242424"
  bg-panel-hover: "#2D2D2D"
  border-subtle: "#252525"
  border-strong: "#333333"
  border-highlight: "#F5F5F5"
  text-primary: "#F5F5F5"
  text-secondary: "#CCCCCC"
  text-muted: "#A6A6A6"
  pure-white: "#FFFFFF"
typography:
  closing-display:
    fontFamily: "Big Shoulders Display, Arial Narrow, sans-serif"
    fontSize: "4.25rem"
    fontWeight: 900
    lineHeight: 1.04
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Big Shoulders Display, Arial Narrow, sans-serif"
    fontSize: "3.375rem"
    fontWeight: 900
    lineHeight: 1.06
    letterSpacing: "-0.01em"
  display:
    fontFamily: "Big Shoulders Display, Arial Narrow, sans-serif"
    fontSize: "2.75rem"
    fontWeight: 900
    lineHeight: 1.02
    letterSpacing: "-0.01em"
  headline-fluid-min:
    fontFamily: "Big Shoulders Display, Arial Narrow, sans-serif"
    fontSize: "2.25rem"
    fontWeight: 900
    lineHeight: 1.06
    letterSpacing: "-0.01em"
  subheadline:
    fontFamily: "Big Shoulders Display, Arial Narrow, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 800
    lineHeight: 1.1
    letterSpacing: "0.01em"
  body:
    fontFamily: "Archivo, system-ui, -apple-system, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: "Archivo, system-ui, -apple-system, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
    lineHeight: 1.4
  label:
    fontFamily: "Silkscreen, monospace"
    fontSize: "0.75rem"
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: "0.03em"
rounded:
  none: "0px"
spacing:
  xs: "0.625rem"
  sm: "0.875rem"
  md: "1.25rem"
  gutter: "1.5rem"
  lg: "1.75rem"
  xl: "2.5rem"
  2xl: "4.5rem"
components:
  button-primary:
    backgroundColor: "{colors.accent-red}"
    textColor: "{colors.pure-white}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0.8125rem 1.25rem"
  button-primary-hover:
    backgroundColor: "{colors.accent-red-hover}"
    textColor: "{colors.pure-white}"
  button-secondary:
    backgroundColor: "{colors.bg-panel}"
    textColor: "{colors.pure-white}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0.8125rem 1.25rem"
  button-secondary-hover:
    backgroundColor: "{colors.bg-panel-hover}"
    textColor: "{colors.pure-white}"
  filter-chip:
    backgroundColor: "{colors.bg-elevated}"
    textColor: "{colors.text-secondary}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0.4375rem 0.75rem"
  filter-chip-active:
    backgroundColor: "{colors.accent-red}"
    textColor: "{colors.pure-white}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0.4375rem 0.75rem"
  workshop-card:
    backgroundColor: "{colors.bg-elevated}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.none}"
  workshop-lightbox:
    backgroundColor: "{colors.bg-elevated}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.none}"
  hud-header:
    backgroundColor: "{colors.bg-deep}"
    textColor: "{colors.text-primary}"
    height: "3.75rem"
---

# Design System: Desbloquea tu carrera — Talleres Vivenciales

## Overview

**Creative North Star: "The Stage-Select Console Deck"**

This design system translates the tactile clarity of a modern indie 8-bit RPG stage-select interface into a distilled, youth-oriented educational experience for Instituto Continental. Neutral charcoal surfaces hold stillness while refined `1px` structural seams, subtle `8px` pixel-corner ticks, and directional pixel triangle cursors guide visitors toward playable career workshops without heavy nested borders or arcade clutter.

Because each `1080 × 1080` square workshop graphic already carries the full flyer typography (title, time, facilitator), workshop cards are intentionally minified into sleek `1:1` stage tiles (`5` columns on desktop, horizontal snap rail on mobile) that open an accessible `<dialog>` Lightbox where clicking the image navigates directly to the official registration form (`https://forms.gle/Jbw7zrLPSvjEvqAA7`). Full text metadata remains scannable in the 4-week chronological schedule ("Cronograma 2026") placed after "Antes de jugar".

**Key Characteristics:**
- Neutral dark charcoal ground (`#1C1C1C`, `#151515`, `#111111`, `#242424`) with zero blue-slate temperature drift.
- Saturated Continental Red (`#E4000B`) for primary CTAs and active states, paired with high-contrast display crimson (`#FF3842`, `>= 4.79:1`) and label tint (`#FF6B73`, `>= 5.8:1`).
- Refined `1px` structural borders (`#252525` subtle seams, `#333333` active controls) accented by lightweight `8px × 2px` 4-corner pixel ticks (`.pixel-corners`).
- Minified `1:1` Lightbox-enabled workshop tiles (5-column desktop matrix, horizontal `scroll-snap-type: x mandatory` mobile rail) plus a video-background-ready closing stage.

## Colors

### Primary
- **Continental Command Red** (`#E4000B`): Primary registration CTA fills, active filter chip fill, primary corner ticks, and closing stage frame.
- **Continental Red Press** (`#C8000A`): Hover and focus-active fill state for primary registration buttons.
- **Continental Display Crimson** (`#FF3842`): High-contrast (`>= 4.79:1` on `#1C1C1C`, `>= 5.01:1` on `#151515`) vivid red for uppercase display emphasis spans inside `.hero-title` and `.closing-title`.
- **Signal Red Label Tint** (`#FF6B73`): High-contrast (`>= 5.8:1`) red tint restricted to `12px` (`0.75rem`) pixel metadata labels and red-category schedule tags.

### Secondary & Tertiary
- **Pixel Stage Blue** (`#2589F5`) & **Pixel Blue Label Tint** (`#7CC0FF`): Hover border, corner ticks, Lightbox frame, and `12px` label tint for Salud, Diseño Gráfico, and Desarrollo de Sistemas sessions.
- **Pixel Ember Orange** (`#F59E0B`) & **Pixel Amber Label Tint** (`#FFC46B`): Hover border, corner ticks, Lightbox frame, and `12px` label tint for Gestión de Negocios and Gestión de la Construcción sessions.
- **Pixel Stitch Pink** (`#FF3E8A`) & **Pixel Rose Label Tint** (`#FF8AB8`): Hover border, corner ticks, Lightbox frame, and `12px` label tint for Diseño de Modas.

### Neutral
- **Console Void Black** (`#111111`): Sticky HUD header, hero stage backdrop, card/Lightbox topbars, `1:1` media wells, filter bar, closing section backdrop, and footer.
- **Chamber Charcoal** (`#151515`): Alternating section ground ("Antes de jugar"), elevated workshop card & Lightbox shell, schedule week blocks, and hero/closing stage frames.
- **Stage Slate Charcoal** (`#1C1C1C`): Primary document body ground (`#talleres`, `#cronograma`), hero command dock fill, and FAQ accordion items.
- **Control Deck Gray** (`#242424`) & **Control Deck Hover** (`#2D2D2D`): Secondary button resting/hover fill and interactive row hover highlight.
- **Seam Hairline Gray** (`#252525`) & **Bezel Stroke Gray** (`#333333`): Minified `1px` structural seams and control borders.
- **HUD Stark White** (`#F5F5F5`), **Briefing Silver** (`#CCCCCC`), **Telemetry Ash** (`#A6A6A6`), & **Pure Signal White** (`#FFFFFF`): WCAG AA (`>= 4.5:1`) foreground hierarchy.

### Named Rules
**The Neutral Charcoal Ground Rule.** Every dark surface stays strictly neutral (`R = G = B`). Never tint dark backgrounds toward navy or blue-slate.

**The Minified 1px Border Rule.** Structural borders default to `1px solid #252525` (`#333333` on interactive controls) with single-layer `8px × 2px` corner ticks—avoiding heavy `2px` grids or nested double inner borders.

**The Edge-Confined Category Rule.** Supporting pixel hues (`#2589F5`, `#F59E0B`, `#FF3E8A`) appear only on `1px` active/Lightbox borders, `8px` corner ticks, `6px` card indicator dots, and `12px` label tints.

## Typography

**Display Font:** `Big Shoulders Display` (`800`, `900`)
**Body Font:** `Archivo` (`400`, `500`, `600`, `700`)
**Label/Mono Font:** `Silkscreen` (`400`, `700`)

### Hierarchy
- **Closing Display** (`900`, `clamp(2.75rem, 5vw, 4.25rem)`, line-height `1.04`, tracking `-0.01em`, uppercase): Closing conversion headline (`TU PRÓXIMO NIVEL TE ESPERA`).
- **Headline** (`900`, `clamp(2.25rem, 4vw, 3.375rem)`, line-height `1.06`, tracking `-0.01em`, uppercase): Major section headings (`ELIGE TU PRÓXIMO NIVEL`, `ANTES DE JUGAR`, `CRONOGRAMA 2026`).
- **Display** (`900`, `clamp(2.25rem, 3.1vw, 2.75rem)`, line-height `1.02`, tracking `-0.01em`, uppercase): Hero command dock headline (`DESBLOQUEA TU CARRERA`).
- **Subheadline** (`800`, `1.5rem`, line-height `1.1`, uppercase): `Semana 1–4` schedule block titles.
- **Body** (`400–700`, `1rem`, line-height `1.5`, max measure `52ch–64ch`): Brand wordmark, section descriptions, FAQ questions/answers, schedule workshop titles, and closing copy.
- **Body Small** (`400`, `0.875rem`, line-height `1.4`): Hero intro, schedule times, facilitator names, Lightbox hint, and footer metadata.
- **Label** (`400` / `700` on `.btn-primary`, `0.75rem` (`12px` floor), line-height `1.25`, tracking `0.03em`, uppercase): Buttons, nav links, filter chips, card topbars, card career headings, schedule `"Inscribirme"` triggers, and Lightbox chrome.

## Layout

All sections align to a `1240px` max-width container with `1.5rem` desktop gutters (`1rem` at `<= 768px`) and `4.5rem` vertical section padding (`3.25rem` at `<= 768px`), separated by `1px solid #252525` horizontal seams.

- **Section Order:** `#inicio` (Hero 16:9 + Dock) → `#talleres` (Minified 1:1 Workshop Cards) → `#preguntas` ("Antes de jugar" FAQ) → `#cronograma` ("Cronograma 2026" 4-Week Matrix) → `.closing-section` ("Tu próximo nivel te espera" Video-Ready Stage) → Footer.
- **Desktop 5×2 Card Matrix & Mobile Horizontal Rail:** `.workshop-grid` renders `repeat(5, minmax(0, 1fr))` on desktop (`repeat(3, ...)` at `<= 1100px`) and switches at `<= 768px` to a horizontal snap track (`display: flex; overflow-x: auto; scroll-snap-type: x mandatory`) with `flex: 0 0 min(72vw, 15.5rem)` cards so the next card peeks cleanly without causing document-level overflow.

## Elevation & Depth

- **Active Stage Card & Lightbox Depth** (`box-shadow: 0 12px 24px -8px rgba(0, 0, 0, 0.8)` on hovered cards; `0 14px 28px -8px rgba(0, 0, 0, 0.82)` on `.lightbox__frame` over a crisp `rgba(17, 17, 17, 0.88)` `<dialog>` backdrop).
- **HUD Calibration Plate Depth** (`box-shadow: 0 12px 28px -8px rgba(0, 0, 0, 0.8)`) and **Display Text Shadow** (`0 2px 6px rgba(0, 0, 0, 0.75)`).

## Shapes & Components

- **Minified Pixel Corners (`.pixel-corners`):** `0px` border-radius with `1px` outer border and four `8px × 2px` orthogonal corner ticks (`::after`).
- **Minified Workshop Card (`.workshop-card`):** Compact `#111111` topbar (`01` + `JUE 29 OCT`), clickable `1:1` `.workshop-card__media` button (with bottom-right `#px-zoom` chip) opening `#workshop-lightbox`, and `#151515` footer holding the `0.75rem` `Silkscreen` career `<h3>` + category accent dot.
- **Poster Lightbox (`<dialog class="lightbox">`):** Displays the `1080 × 1080` poster inside `<a href="https://forms.gle/Jbw7zrLPSvjEvqAA7" target="_blank" rel="noopener noreferrer">` (opened from both card images and `#cronograma` `"Inscribirme"` buttons), closing on backdrop click, `#px-close` button, or `Escape` while restoring focus.
- **Video-Ready Closing Stage (`.closing-stage[data-video-url]`):** Supports pasting a `.mp4`/`.webm` or YouTube URL in `data-video-url=""` (or uncommenting `<video>` in `.closing-stage__bg`) behind a dark `linear-gradient(90deg, rgba(17, 17, 17, 0.90), rgba(17, 17, 17, 0.72))` readability scrim.

## Do's and Don'ts

- **Do** keep borders crisp at `1px` (`--border-px: 1px`) and let the `1080 × 1080` poster images carry workshop title, time, and facilitator inside the cards while preserving full text details in `#cronograma`.
- **Do** ensure clicking any card image or `#cronograma` `"Inscribirme"` button opens `#workshop-lightbox`, and clicking the poster inside `#workshop-lightbox` opens `https://forms.gle/Jbw7zrLPSvjEvqAA7`.
- **Don't** place kickers above headings, render UI text below `0.75rem` (`12px`), use `border-radius > 0`, `backdrop-filter: blur`, hard `4px 4px 0` block shadows, or Unicode/emoji icons.
