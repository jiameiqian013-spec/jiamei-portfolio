# Task: Rework portfolio site index.html (job seeker: fashion/lifestyle content creator + marketing specialist)

You are editing `index.html` in the current directory (`~/Documents/job-search/portfolio-site`). It is a polished animated portfolio site (cream editorial palette, serif headlines, marquee ribbon, auto-scroll card rail, count-up stats, scroll-reveal). Keep the design language, animations, and ALL existing data/numbers. Make ONLY the changes below. Do NOT rewrite the whole file from scratch. Do NOT break existing CSS/JS.

## Change 1 — Hero headshot
Current: a large 290px centered circular photo (headshot.png, blurry source). 
New: shrink to a small 64–76px circle and place it inline at the start of the kicker line (or next to the nav logo), NOT centered, NOT large. Keep a subtle border. The photo is blurry, so small = intentional identity mark, not a portrait feature.

## Change 2 — Content cards: use the REAL post screenshots
The 6 content cards in the auto-scroll rail currently have colored gradient covers with no photos. Replace the color-block covers with real user-provided RED (Xiaohongshu) post screenshots:
- images/user-shots/dashboard_20261214_130531_249e3865_IMG_1911_367ab1.jpg → 留学演出 Vlog card (479K views · 6,175 likes) — this is the top/爆款 card
- images/user-shots/dashboard_20261214_130531_f68e141d_IMG_1912_62b866.jpg → 迎接冬奥｜高个女生滑雪服推荐 card (24.6K views · 772 likes)
- images/user-shots/dashboard_20261214_130531_182fd125_IMG_1909_1ca5d7.jpg → NYU留学日常 plog card (13.7K views · 472 likes)
- images/user-shots/dashboard_20261214_130531_6f5f1d24_IMG_1908_ecd2f2.jpg → NYU第一视角留学 VLOG · SchoolDay card (13.9K views · 425 likes)
- The remaining 2 cards (和小钱一起去留学·出发篇 56.7K views · 367 likes; 恭喜这位女士成功入学 NYU💜 11.8K views · 324 likes) have no screenshot yet — keep them but give them elegant typographic covers (keep the current colored-gradient style for just these two, or a clean paper-texture look; mark each with a small "·" or nothing, no placeholder text).
Implementation notes:
- Screenshots are phone-sized JPGs (roughly 3:4 or 9:16 portrait, containing RED UI overlays like view counters). Use `object-fit: cover` in a fixed-height cover area (~180px), `object-position` biased toward the top or center so the main subject shows. Add a thin inner shadow or slight darken overlay (e.g. rgba(20,15,10,.18)) so the white likes/views text stays legible on top of them. Keep the existing .pin badge for the 479K card.
- Keep hover pause + the duplicated rail (the JS at the bottom duplicates #rail content — keep it working).
- Cards stay small and side-by-side (~196px wide).

## Change 3 — Kill the AI-sounding copy
The site owner says the copy sounds too AI-generated. Rewrite in a warm, direct, human voice — like a real person wrote their own site, not a copywriter. Rules:
- Delete the contact headline "Let's make something people actually stop scrolling for." — replace with something short and human, e.g. "Say hi." / "Let's talk." style (EN) with the Chinese subline kept. Keep it humble and confident, zero marketing flourish.
- Rewrite the hero h1 if needed, keeping the 85,000+ number and the brands-hire-me idea but plainer: e.g. "85,000+ people follow what I make. Brands pay me to make it for them." — pick wording that sounds like a person, not a slogan.
- Scan every section description/proof line and de-AI them: shorter sentences, fewer em-dashes, no "— and the proof", no "not a list of tasks —". Keep ALL numbers exactly as they are.
- Keep bilingual CN subtitles.

## Verification (do this before finishing)
- Run a quick sanity check that the HTML is valid structure (matching tags) and the JS at the bottom is intact.
- Confirm all image paths referenced exist in the repo.

## Deliverable
The updated index.html, same filename. Report a short summary of the exact changes made.
