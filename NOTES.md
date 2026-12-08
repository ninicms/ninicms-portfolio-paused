# Work Notes — December 4, 2026

**Site:** https://ninicms.github.io  
**Repository:** `ninicms/ninicms.github.io`

## Portfolio work

- Built a recruiter-focused portfolio with project case studies, experience, skills, education, and LinkedIn/email contact options.
- Added a welcoming “Hi!” greeting, light-blue background, coordinated blue-family text and panels, and subtle scroll-reveal animations with reduced-motion support.
- Refined the profile photo through several iterations to make it appropriately sized, show the face clearly, and avoid cropping the bottom.
- Improved the responsive layout for mobile browsers; earlier checks covered 320px, 390px, 768px, and 1440px widths without horizontal overflow.

## Latest portrait update

- Made the portrait crop slightly less wide with a 5:4 aspect ratio.
- Added a subtle, dotted blue frame with a light-blue surface and soft shadow for a professional lace-inspired detail.
- Published as commit `c2b6dbc` (`Frame portrait with dotted blue trim`) on `main`.
- GitHub Pages deployment completed successfully, and the live site was verified to serve the new portrait styling.

## Recent related commits

- `c2b6dbc` — Frame portrait with dotted blue trim
- `d636971` — Deepen blue theme for cards and typography
- `9dcd054` — Show more of portrait bottom

The earlier conversation also included requests to organize screenshots from Desktop/Documents; their completion status is not recorded in these website work notes.

## December 5, 2026 — View and paper refinements

### Research-paper view

- Keep the portfolio's real content; the paper presentation is not a claim that the site is a scholarly study and must not gain invented research details or citations.
- The paper view shows the facts once, in its APA-inspired Table 1. The default and notebook views retain the facts list. Current figures: 5 selected projects; 2 research labs; 5 languages (Georgian, English, French, Russian, Spanish); 3 countries (Georgia, US, UK).
- The paper scene uses a darker walnut base (`#4b3020`) with restrained CSS grain, a stapled paper stack, and a diagonally placed pencil. The pencil is hidden on narrower screens to avoid crowding.
- Page turns remain available through page-edge drag/click, horizontal trackpad gestures, and arrow keys. The turn was shortened to 900ms, with current/next pages prepared for transform compositing and unnecessary page scrolling removed. Browser frame-rate/screenshot verification was unavailable; check the real interaction in a browser.

### View switching and motion

- The on-screen view navigator follows a fixed left-to-right order: **Portfolio → Research paper → Python notebook**. It identifies the current view, disables arrows at either end, and keeps the separate “Back to normal view” link.
- Every theme switch, including returning to a previous view, must move left. The implementation uses one explicit right-to-left wipe and swaps the theme while the wipe covers the screen, avoiding browser-dependent back-navigation direction.
- The default view has gentle section reveals on scroll only. They are subtle (opacity and a small vertical shift), use `IntersectionObserver`, and are disabled for `prefers-reduced-motion`. Paper and notebook views do not use these scroll reveals.
- Keep all theme switching within the same static HTML/CSS/vanilla-JavaScript page; no framework, build step, or npm dependencies.

### Future content and asset updates

- Nino will provide future changes to copy, projects, charts/figures, PDFs, and links. Treat those updates as authoritative and apply them consistently across the default, research-paper, and Python-notebook views.
- Keep figure captions/numbers, table facts, alt text, case-study links, and CV links accurate and synchronized; never fabricate a chart or project detail. Check responsive layout and the view transitions after content or asset changes.
- Session preview used: `http://127.0.0.1:8765/`.

### Publishing and deployment

- GitHub Pages is configured to publish from `main` (legacy branch source). Pushing `public-site-refresh` alone does not update the live site; changes need to be merged into `main` and the Pages build must complete.
- After Nino approved merging and deployment, PR [#1](https://github.com/ninicms/ninicms.github.io/pull/1) was merged on December 5, 2026. Pages built merge commit `91b6d2f018d207da5611e27f01dee40bc947eaa2`, and the live site at `https://ninicms.github.io/` was verified to include the new view navigator and transitions.
- `NOTES.md` is in the repository root. Keep recording design decisions, confirmed content, and deployment status here.
