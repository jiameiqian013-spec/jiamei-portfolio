# Task: Upgrade portfolio site to GSAP-powered scroll experience (like madewithgsap / Framer portfolio references)

Edit `index.html` in the current directory. The site is a bilingual (EN/中文) editorial portfolio for a job-seeking content creator: cream paper palette, serif headlines, marquee ribbon, auto-scroll card rail, count-up stats, scroll-reveal, gradient blobs. All content, copy, numbers and links must stay EXACTLY as they are. This is an INTERACTION UPGRADE only — the design language stays.

## What to add (GSAP 3 + ScrollTrigger via CDN)
Load GSAP from a CDN (e.g. https://cdn.jsdelivr.net/npm/gsap@3.13.0/dist/gsap.min.js and ScrollTrigger.min.js). Wrap all GSAP usage so the site still works if the CDN fails (feature-detect `window.gsap`, keep the existing CSS/JS fallbacks running otherwise).

1. **Hero entrance**: staggered rise of kicker → headline → lede → stats → CTA (replace the CSS keyframe `.rise` staggering with a GSAP timeline; keep CSS animation as no-JS fallback). Headline: split into words and stagger them in with a slight y+rotation. The gold underline on `em` should draw in at the end of the headline animation.
2. **Parallax**: hero photo and blobs move at different scroll speeds (scrub). Subtle — this is a job portfolio, not a game.
3. **Section reveals**: replace the basic IntersectionObserver fade-up with ScrollTrigger reveals for `.shead`, `.cap` cards (staggered), `.job` rows, `.deg` cards, `.band` — small y-offset + fade, once.
4. **Stats count-up**: keep existing logic, no change needed.
5. **Cards**: on hover, the card image does a slow scale (Ken Burns-lite). Keep existing hover pause of the rail.
6. **Contact CTA**: subtle magnetic hover on the buttons (translate toward cursor a few px, spring back on leave).
7. **Marquee ribbon**: keep as-is (CSS).
8. Add `prefers-reduced-motion` handling: if set, skip all GSAP animations (elements visible immediately).
9. Keep the final script section's rail-duplication and count-up logic intact.

## Constraints
- Single file, no build step. CDN <script> tags only.
- No new sections, no copy changes, no color changes.
- The page must look identical in a screenshot at rest (before animations): same layout, fonts, spacing. Only motion changes.
- Mobile: disable parallax and magnetic effects on touch (fine to gate by `matchMedia('(hover: none)')`).

## Verification before finishing
- Open the file, check that `node --check` passes on the inline JS (extract and lint), all `img` paths exist, and the HTML tag stack balances.
- Confirm the site still renders without network access to the CDN (fallback path).

## Deliverable
Updated index.html + a short summary of the animation changes.
