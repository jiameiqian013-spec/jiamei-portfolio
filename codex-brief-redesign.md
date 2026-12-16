# Task: FULL creative redesign of portfolio site — image-first, minimal text, highly interactive

Rebuild the page BODY of `index.html` (this directory) as a bold, award-site-style (think awwwards / madewithgsap / Framer lookbook) image-first portfolio. Keep the same single-file, no-build setup and GSAP + ScrollTrigger from CDN (already present). All data, links, and image paths must remain (listed at bottom). This is a redesign — you have creative freedom WITHIN these rules.

## Creative direction (from the site owner, follow closely)
1. **Hero: ONE subject + a ring.** Center the subject: her headshot (`headshot.png`) inside a large circle, with a **rotating circular ring of text** around it (SVG textPath, slowly spinning: "MARKETING SPECIALIST ✦ CONTENT CREATOR ✦ 85K+ FOLLOWERS ✦ NY/NJ ✦" — repeat to fill the circle). Under/over it: her name in big serif (bilingual small: 钱佳美). Almost NO other text in the hero — no paragraph. Maybe one short line: "I make content people watch. / 我做的内容，有人看。" No stats row in the hero.
2. **Less text everywhere.** If a line of text isn't essential or a big number, delete it. No paragraphs over 15 words on the whole page (the ONLY paragraph allowed: a short About blurb). Cut: the lede paragraph, the ribbon marquee (or keep it as a thin divider strip with just numbers), the section descriptions, the long experience bullets.
3. **Image-first works section.** The 6 RED post screenshots become BIG (300-400px wide), in a horizontal scroll gallery (GSAP ScrollTrigger horizontal pin/scrub OR the existing rail, but bigger and slower). Each card shows: image + ONE number (views) + one-word bilingual tag (e.g. "479K / 校园舞台"). No long titles — max 5 Chinese characters per card. Hover: image scales, others dim.
4. **Diversified section styles** — each section visually distinct:
   - Hero: centered circle + ring (white/cream bg)
   - Works: dark section (#1a1512) horizontal gallery — contrast flip
   - Numbers: kinetic typography band — huge numbers scroll horizontally or count up on scrub (85K · 68K · 600K+ · 479K · 20+ · +15%)
   - Experience: minimal text list — each job is ONE line (role — company — year), maybe hover reveals one more line. Morgan Stanley / BCG / Knox / Brandy Melville / Creator (85K+). 5 lines total.
   - About: the single allowed paragraph (2-3 sentences, bilingual) + M.S. Project Management NYU / B.S. Economics Rutgers as one line
   - Contact: huge "Contact me." + email as the dominant element, links row (RED 68K · Douyin User_Cx330 · LinkedIn · Resume PDF)
5. **More interaction:** custom cursor dot on desktop (grows on hover targets); magnetic effect on contact links; images tilt slightly with mouse; scroll-triggered clip-path image reveals. All disabled on touch and reduced-motion.

## Hard constraints
- Single file. GSAP + ScrollTrigger CDN (already included). No other CDNs, no fonts beyond system stacks (Georgia/Songti serif + Helvetica/PingFang sans are fine).
- Bilingual: every text element that exists should have its EN + 中文 pairing (compact).
- Data integrity: 85K+ cross-platform followers, 68K RED, 600K+ views, 479K views / 6,175 likes (演出), 56.7K / 367 (出发篇), 24.6K / 772 (冬奥滑雪), 13.9K / 425 (SchoolDay), 13.7K / 472 (NYU plog), 11.8K / 324 (NYU 官宣), 20+ brand collabs, +15% engagement, links: mailto:jiameiqian013@gmail.com, rednote.com/user/profile/5ae5bc1911be1031543e2f26, douyin.com/user/User_Cx330, linkedin.com/in/jiamei-qian-2872923b3, Jiamei_Qian_Professional_Resume.pdf
- Images: headshot.png + images/user-shots/*.jpg (6 files: IMG_1911 演出, IMG_1913 departure, IMG_1912 ski, IMG_1908 schoolday, IMG_1909 nyu plog, IMG_1910 nyu admit)
- All content visible without JS/CDN (graceful degradation), prefers-reduced-motion respected, mobile: horizontal gallery becomes native swipe scroll.
- Page must still feel like ONE site (same cream/ink/coral/gold palette) despite diversified sections.

## Verification
node --check the inline JS, tag balance, all img paths exist, and a no-network render test (GSAP absent ⇒ everything visible statically).

## Deliverable
Updated index.html + short summary.
