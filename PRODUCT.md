# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML, inline CSS, and vanilla JavaScript in a single self-contained `index.html` file (no frameworks, external runtime dependencies, or build tooling).

## Users

Young prospective higher-education students in Peru exploring technical and professional career options who want to test-drive a discipline in a practical, low-friction two-hour workshop before choosing what to study.

## Product Purpose

"Desbloquea tu carrera" is an experiential career-exploration workshop program ("Talleres Vivenciales") by Instituto Continental in Peru. The program gives prospective students hands-on exposure to real career activities, and the landing page succeeds when visitors browse the ten confirmed sessions, inspect the workshop poster in the Lightbox, and click through to register via the official form (`https://forms.gle/Jbw7zrLPSvjEvqAA7`).

## Positioning

Instead of passive program brochures or abstract vocational talks, "Desbloquea tu carrera" lets prospective students experience specific careers through scheduled, two-hour hands-on sessions led by named facilitators across Gastronomía, Salud (Enfermería, Farmacia), Diseño Gráfico, Desarrollo de Sistemas, Gestión de Negocios (Banca, Contabilidad), Diseño de Modas, and Gestión de la Construcción.

## Operating Context

Ten scheduled workshop sessions take place on Thursdays and Fridays between 29 October 2026 and 20 November 2026, all from 4:00 p.m. to 6:00 p.m. Visitors explore minified `1:1` workshop cards (horizontally scrollable on mobile) or the chronological schedule after "Antes de jugar", view each session's `1080 × 1080` poster in an interactive Lightbox, and click the poster image (or registration CTAs) to complete registration externally via Google Forms (`https://forms.gle/Jbw7zrLPSvjEvqAA7`).

## Capabilities and Constraints

- Confirmed functionality: Single-page responsive Spanish landing page in `index.html` with concise copy; video-ready `16:9` hero section; minified `1080 × 1080` workshop cards (2×5 matrix on desktop, horizontal snap rail on mobile) that open in an accessible Lightbox where clicking the image navigates to the registration form; accessible FAQ accordion ("Antes de jugar") publishing only the confirmed registration question (`¿Cómo me inscribo?`) live while preserving the five unconfirmed questions in clearly marked HTML comments; chronological 4-week schedule ("Cronograma 2026", positioned after "Antes de jugar") whose `"Inscribirme"` buttons open each session's poster in the Lightbox; video-background-ready closing conversion block ("Tu próximo nivel te espera"); and consistent registration CTAs opening `https://forms.gle/Jbw7zrLPSvjEvqAA7` in a new tab with `rel="noopener noreferrer"`.
- Asset maintainability constraints: Replaceable neutral placeholders with exact aspect ratios and HTML replacement comments for the `1920 × 1080` hero image/video (`hero-desbloquea-carrera.webp`), ten `1080 × 1080` workshop posters (which contain workshop title, time, and facilitator and automatically populate both the card and Lightbox), an optional background video URL (`data-video-url`) on the closing block, and the official Instituto Continental logo.
- Explicitly unconfirmed facts (must not be invented or implied): Cost/pricing, physical campus venue or modality, participant eligibility/age limits, seat capacity or scarcity, whether multiple workshops can be booked, required materials to bring, certificates/prizes/career guarantees, registration deadlines, and institutional contact details or social media URLs.

## Brand Commitments

- Campaign and institutional identity: "Desbloquea tu carrera" — "Talleres Vivenciales", by Instituto Continental (Peru).
- Voice: Concise, natural Spanish appropriate for a Peruvian higher-education institution; youth-oriented and energetic without hype, fake scarcity, or unconfirmed claims.
- Binding visual constraint from brief and campaign key visual: Modern retro 8-bit / pixel-art video game interface set on a predominantly dark palette (`#1C1C1C` primary background, near-black secondary surfaces `#111111` / `#151515` / `#242424`, `#E4000B` primary emphasis red, refined `1px` borders, and selective pixel-art blue, orange, and pink category accents derived from the campaign artwork).

## Evidence on Hand

- Campaign key visual reference provided by user (`media_1793207279714_c245d137.jpg`).
- Confirmed 10-session 2026 schedule (exact dates, 4:00 p.m. – 6:00 p.m. time slot, careers/categories, workshop titles, and facilitator names).
- Confirmed official registration URL: `https://forms.gle/Jbw7zrLPSvjEvqAA7`.
- Absent assets that must not be fabricated: Final `1920 × 1080` hero image/video, ten `1080 × 1080` workshop poster files, closing section background video URL, official Instituto Continental logo file, answers to the five unconfirmed FAQ items, and official footer contact/social links.

## Product Principles

1. **Workshops are the hero content**: Center the experience on the ten `1:1` workshop posters, interactive Lightbox preview, and chronological calendar rather than verbose prose.
2. **Zero fabricated program facts**: Never invent costs, venues, seat limits, prerequisites, deadlines, or outcomes; keep unconfirmed FAQ entries commented out in source until verified.
3. **Drop-in media readiness**: Preserve strict `16:9` (video-ready hero), `1:1` (workshop cards + Lightbox), and closing background-video hooks with descriptive filenames and HTML comments so real assets drop in without code rewrites.
4. **Unified, honest conversion**: Route Lightbox poster clicks and every primary registration CTA to `https://forms.gle/Jbw7zrLPSvjEvqAA7` without implying guaranteed seats or completed enrollment.

## Accessibility & Inclusion

Semantic HTML landmarks and native `<dialog>` Lightbox modal, WCAG-compliant contrast across dark surfaces and accent tokens, keyboard-operable navigation, category filters, Lightbox triggers, and FAQ accordions, and full respect for `prefers-reduced-motion`.
