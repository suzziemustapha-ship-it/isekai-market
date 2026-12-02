# Isekai Market — Project Backlog

Source of truth: [PRD.md](./PRD.md) (v1.0).  
Legend: `✓` = Completed · `[ ]` = Remaining

---

## Phase 1 — Scaffold (PRD Section 6 & 10.1)
- ✓ Create `index.html` with HTML5 boilerplate (`lang="en"`), `<title>`, meta description, Google Fonts (`Bebas Neue`, `Noto Sans JP`), and header text logo (`ISEKAI MARKET` / `異世界マーケット`)
- ✓ Create `style.css` with PRD Section 5 design tokens (`#FF2E4D`, `#00E5FF`, `#B14DFF`, `#0B0B12`, `#161622`, `#F5F5F7`), font variables, and base mobile-first reset
- ✓ Create `script.js` with clean vanilla JS entry point (`DOMContentLoaded`)
- ✓ Create `assets/` directory (`assets/.gitkeep`) for future images/logo
- ✓ Create `README.md` with static-site overview and local preview instructions
- ✓ Create `.gitignore` excluding `.env`, `.env.*`, `.DS_Store`, `Thumbs.db`, `.vercel`
- [ ] Preview Phase 1 scaffold in browser and confirm zero console errors

---

## Phase 2 — Hero + Main Conversion Button (PRD Section 4.1 & 10.2)
- ✓ Build Section 4.1 Hero inside `<main>`:
  - ✓ Headline (`<h1>`): `"Wear Your Own Isekai. 異世界をまとおう。"` (with `lang="ja"` on Japanese phrase)
  - ✓ Sub-headline: `"High-quality, affordable anime-inspired fashion with unique designs, made your way."`
  - ✓ Primary CTA button: `"Order on TikTok"` with sub-label `"TikTokでDMしてね"` (`lang="ja"`), minimum 44 px height
  - ✓ Link CTA to `https://www.tiktok.com/@isekaiMarket` with `target="_blank"` and `rel="noopener noreferrer"`
  - ✓ Image placeholder panel: dark neon gradient panel labelled `"Product image coming soon"` (no official anime characters/logos)
- [ ] Preview Phase 2 and test the main TikTok conversion button on mobile and desktop widths

---

## Phase 3 — Remaining Page Sections (PRD Section 3, 4.2–4.8 & 10.3)
Build remaining sections in exact Section 4 order:

### Must-Have Sections
- ✓ **4.2 Problem and Solution:** Add section with PRD draft copy addressing outdated, overpriced, low-quality merch and introducing Isekai Market's fresh, customisable designs
- ✓ **4.3 Benefits (3 items):**
  - ✓ 1. High quality, affordable (`高品質・お手頃価格`)
  - ✓ 2. Unique designs (`ユニークなデザイン`)
  - ✓ 3. Customise your design (`カスタム対応`)
- ✓ **4.4 Offer and Price (4 items):**
  - ✓ Tote bag — `RM20`
  - ✓ T-shirt — `RM25`
  - ✓ Jeans — `RM35`
  - ✓ Hoodie — `RM75`
  - ✓ Note under table/cards: `"Customised designs: DM us for a quote."`
- ✓ **4.5 Proof / Trust:**
  - ✓ Add trust statement: `"Original and inspired designs only. No official characters or logos."` (strictly no fake testimonials, ratings, sales numbers, or awards)
- ✓ **4.6 How It Works (order and customise by TikTok DM):**
  - ✓ Step 1: Choose your item (`アイテムを選ぶ`)
  - ✓ Step 2: DM us on TikTok (`TikTokでDM`)
  - ✓ Step 3: We confirm the design and price with you (`デザインを確認`)
  - ✓ Step 4: Receive your merch (`お届け`)
- ✓ **4.7 Final Call-to-Action:**
  - ✓ Headline/line: `"Ready to wear your own isekai? 自分だけの異世界を。"` (`lang="ja"` on Japanese phrase)
  - ✓ `"Order on TikTok"` button matching the hero CTA action (`target="_blank" rel="noopener noreferrer"`)
- ✓ **4.8 Footer:**
  - ✓ Brand name: `Isekai Market (異世界マーケット)`
  - ✓ Public TikTok link (`@isekaiMarket`)
  - ✓ Copyright: `© 2026 Isekai Market`
  - ✓ Disclaimer: `"Designs are original or inspired. Not affiliated with any anime studio or brand."`
  - ✓ Privacy note: `"No personal data is collected on this page."`

### Should-Have & Could-Have Enhancements (PRD Section 3)
- ✓ **Should-Have:** Sticky or top navigation links that smoothly scroll to page sections
- ✓ **Should-Have:** Subtle neon cyan/purple hover effects on buttons and cards
- ✓ **Should-Have:** Expand/collapse FAQ section (`script.js` accessible toggle)
- ✓ **Could-Have:** Simple scroll-reveal animation
- ✓ **Could-Have:** Small Japanese-style decorative elements / katakana labels (CSS/text only, no official logos or emojis)

---

## Phase 4 — Responsive Layout & Polish (PRD Section 5, 8 & 10.4)
- ✓ Implement mobile-first one-column layout (`360 px`) and centred laptop layout (`1440 px`) with `overflow-x: hidden`
- ✓ Ensure button/link tap targets are at least `44 px` tall and keyboard-accessible (`:focus-visible`, skip link, ARIA states)
- ✓ Configure typography (`Bebas Neue` headings, `Noto Sans JP` body), dark/neon colour contrast, and `lang="ja"` attributes on all Japanese text
- ✓ Structure logical heading hierarchy (single `<h1>`, ordered `<h2>`/`<h3>`)
- [ ] Preview in browser (`360 px` and `1440 px`) and verify browser console has zero errors

---

## Phase 5 — Final Checks & Pre-Publish Verification (PRD Section 7, 9, 10.5 & 12)
- [ ] Confirm exact TikTok handle (`@isekaiMarket` or updated handle) with team (PRD Section 16)
- [ ] Have Japanese copy reviewed by a Japanese speaker / team (PRD Section 4 & 16)
- [ ] Verify all Functional Requirements (`FR-1` through `FR-9`)
- [ ] Complete PRD Section 12 Manual Test Checklist:
  - [ ] Main TikTok button opens the correct profile cleanly
  - [ ] Every Must-Have section present, no spelling mistakes, no `"Lorem ipsum"` or `"TBC"` left visible
  - [ ] Prices match Section 4.4 (`RM20`, `RM25`, `RM35`, `RM75`)
  - [ ] Japanese text displays properly on phone and laptop
  - [ ] No sideways scrolling on phone width
  - [ ] Text is readable against `#0B0B12` / `#161622`
  - [ ] Contact details are public-safe (TikTok only)
  - [ ] No official anime characters, logos, or studio branding used
  - [ ] No secrets, API keys, `.env` files, or private data in the repository

---

## Phase 6 — Repository & Free Hosting (PRD Section 10.6 & 11)
- [ ] Create public GitHub repository named `isekai-market`
- [ ] Push project files to the `main` branch
- [ ] Deploy on Vercel (free tier): import `isekai-market`, select `"Other"` framework, leave build command empty
- [ ] Open the live Vercel URL on phone and laptop to confirm it matches local preview
- [ ] Record live link and repo link in `PRD.md` Section 11 (and review Vercel free-tier terms for commercial use)
