# Task: Six refinements to the deployed portfolio site (index.html in cwd)

The site is live at github pages. Edit `index.html` only (it's the only file to change). Keep ALL existing content, data, links, and the overall design. Make exactly these changes:

## 1. Fix "links fly away" bug (highest priority)
The owner reports text "flies away" when the mouse touches Experience/About/Contact words. In the JS near the bottom, `interactive = document.querySelectorAll('.tilt,.portrait,footer a')` applies a magnetic effect with `{x:x*24,y:y*16}` — way too strong; links jump away from the cursor.
- Reduce magnetic movement to a subtle `{x:x*6,y:y*4}` for links only.
- Remove the `.job:hover{padding-left:1vw}` shift (keep only the color change).
- ADD a tasteful hover animation instead: on `nav a` and `footer .links a`, a coral (footer: gold #ffdf96) underline that grows from left to right on hover (pure CSS, `background: linear-gradient` trick or `::after` with `transform: scaleX(0→1)`, transition ~.3s). Nav links themselves must NOT translate/move.

## 2. Add three shopping-vlog works to the gallery
Insert three new `<figure>` cards into the `.rail` (after the existing six), same markup pattern (`div.tilt > div.crop > img`, `details > summary > strong + span.tag`):
- `images/NY逛街Vlog_2150.jpg`, alt "NY Shopping Vlog 纽约逛街", strong `2,150`, tag `Shopping 逛街Vlog`, details div: `2,150 likes 点赞 · Pinned on RED 置顶`
- `images/PresnDayVlog_455.jpg`, alt "Presidents' Day Shopping Vlog", strong `455`, tag `Shopping 逛街Vlog`, details div: `455 likes 点赞`
- `images/法拉盛云逛街_430.jpg`, alt "Flushing Shopping Vlog 法拉盛云逛街", strong `430`, tag `Shopping 逛街Vlog`, details div: `430 likes 点赞`
(All three files already exist in images/. Verify.)

## 3. Slow down animations (owner says speed is too high)
- `.crop` clip reveal: duration 1 → 1.6, stagger .08 → .14.
- Numbers counter: `end:'top 48%'` → `end:'top 25%'` (counts up more gradually).
- Orbit ring spin: 55s → 90s.
- Do not change anything else in the JS.

## 4. Rewrite the About statement (less AI-sounding)
Replace the about paragraph text:
- EN: `Six years ago I filmed my first vlog on the flight over. 600K people have watched that journey since — now brands pay me to tell theirs.`
- ZH span: `六年前，飞往美国的航班上我拍了第一条vlog。后来有60万人看了这段旅程——现在，品牌付钱让我讲他们的故事。`
Keep the surrounding markup and the degree line unchanged.

## 5. Enlarge the orbit ring text
`.seal svg` font is `bold 12.8px` — increase to `bold 17.5px`, and reduce the repeated phrase in the `<textPath>` from the current 4 phrase instances (2x "MARKETING SPECIALIST ✦ CONTENT CREATOR ✦ 85K+ FOLLOWERS ✦ NY/NJ ✦") to 3 instances, keeping `textLength="1129"` so the text still fits the circle exactly with `lengthAdjust="spacingAndGlyphs"`. Verify no overflow/overlap.

## 6. Bigger cursor dot + slightly bigger small text
- `#dot` width/height 12px → 20px; `#dot.big` scale 3.6 → 4.2.
- `small,nav,.tag,.label` font clamp(11px,.93vw,16px) → clamp(13px,1.05vw,19px).

## Verification
`node --check` the inline JS, balanced tags, all `src` files exist. Do not touch headshot.jpg or any images. Do not change the GSAP CDN script tags.

## Deliverable
Updated index.html + short summary of changes.
