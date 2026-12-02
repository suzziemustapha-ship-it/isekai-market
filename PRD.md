# Isekai Market (異世界マーケット) — Landing Page PRD v1.0

## 0. Document Control
| Item | Detail |
|---|---|
| Project | Isekai Market one-page landing page |
| Team | Not given |
| Date | 2 December 2026 |
| Version | 1.0 (workshop prototype) |
| Website language | Mixed: English main text with Japanese accents (headlines, button sub-labels) |
| Built by | AI coding agent (Google Antigravity; backup: Google AI Studio), reviewed by the team |
| Status | Draft for build |

## 1. Summary and Goal
- **What it is:** Isekai Market sells affordable, high-quality anime-inspired merchandise (hoodies, tote bags, t-shirts, jeans) with original designs that customers can customise.
- **Single conversion goal:** Visitor taps the TikTok button to open the Isekai Market TikTok profile and send a DM to order or customise.
- **Success looks like:** the page opens live on a public free-hosting link (Vercel), works on phone and laptop, and the main button works.

## 2. Customer and Positioning
- **Target customer:** Otaku / anime enthusiasts who want fresh, stylish anime-inspired clothing and accessories.
- **Their problem:** Most anime merch is not up to date in design, is expensive, and is low quality.
- **Positioning sentence:** For anime fans who are tired of outdated, overpriced, low-quality merch, Isekai Market is an anime-inspired merch shop that offers high-quality, affordable, unique and customisable designs, unlike typical generic anime merch sellers.

## 3. Scope (MoSCoW)
| Priority | Items |
|---|---|
| Must-Have | Hero with TikTok button; Problem and Solution; 3 Benefits; Products and Prices (4 items); How it works (order and customise by TikTok DM); Final Call-to-Action; Footer |
| Should-Have | Sticky or top navigation links that scroll to sections; subtle neon hover effects on buttons and cards; FAQ (expand and collapse) |
| Could-Have | Simple scroll-reveal animation; small Japanese-style decorative elements (e.g. katakana labels) |
| Won't-Have (this version) | Login, payment or checkout, database, back-end, user accounts, admin panel, chatbot with API key, multi-page site. Also: product photo gallery (no images yet), customer testimonials, email contact, official anime character or logo artwork |

## 4. Page Structure and Draft Copy
Build the sections in this order. All text below is DRAFT COPY for the team to review. **Japanese text must be checked by a Japanese speaker or the team before publishing.**

### 4.1 Hero
- Headline: "Wear Your Own Isekai. 異世界をまとおう。"
- Sub-headline: "High-quality, affordable anime-inspired fashion with unique designs, made your way."
- Main button: label "Order on TikTok" (small line under it: "TikTokでDMしてね") → opens `https://www.tiktok.com/@isekaiMarket` in a new tab (TEAM TO CONFIRM exact handle)
- Image: labelled placeholder block reading "Product image coming soon" (no photo available yet). Style it as a dark neon gradient panel, not an empty box.

### 4.2 Problem and Solution
Tired of anime merch that looks outdated, costs too much, and falls apart after a few washes? Isekai Market brings you fresh, original designs in quality materials at prices that make sense, plus the option to customise your own.

### 4.3 Benefits
1. **High quality, affordable (高品質・お手頃価格):** Merch that feels good and lasts, without the high price tag.
2. **Unique designs (ユニークなデザイン):** Original, up-to-date designs you will not see everywhere.
3. **Customise your design (カスタム対応):** Have an idea? Send it to us and we make it yours.

### 4.4 Offer and Price
Prices are displayed on the page (as decided by the team):

| Item | Price |
|---|---|
| Tote bag | RM20 |
| T-shirt | RM25 |
| Jeans | RM35 |
| Hoodie | RM75 |

Note under the table: "Customised designs: DM us for a quote." (Assumption, see Section 16.)

### 4.5 Proof / Trust
No real testimonials or sales numbers yet, so none are shown. Trust comes from: clear prices, the simple how-it-works steps, and a short line "Original and inspired designs only. No official characters or logos." **NO fake testimonials, ratings, sales numbers or awards.**

### 4.6 How It Works (order and customise by DM)
1. **Choose your item:** hoodie, tote bag, t-shirt or jeans. (アイテムを選ぶ)
2. **DM us on TikTok:** tell us your design idea, size and colour. (TikTokでDM)
3. **We confirm the design and price with you.** (デザインを確認)
4. **Receive your merch.** (お届け)

### 4.7 Final Call-to-Action
- Line: "Ready to wear your own isekai? 自分だけの異世界を。"
- Button: "Order on TikTok", same action as the hero button

### 4.8 Footer
Isekai Market (異世界マーケット) · TikTok link (`@isekaiMarket`) · `© 2026 Isekai Market` · Small note: "Designs are original or inspired. Not affiliated with any anime studio or brand." No personal data is collected on this page.

## 5. Design Specification
- **Style:** Mix of "Dark and neon (Tokyo night)" and "Bold street style". Near-black background, bold white typography, red as the main street-style colour, neon cyan/purple glow used sparingly on hover, borders and highlights. Strong, clean, high contrast.
- **Colours:** primary `#FF2E4D` (bold red), accent `#00E5FF` (neon cyan), secondary accent `#B14DFF` (neon purple, glows and gradients only), background `#0B0B12`, surface/cards `#161622`, text `#F5F5F7` (text must be easy to read against the background)
- **Fonts:** Heading: Bebas Neue (Google Fonts, fallback `Impact, sans-serif`). Body: Noto Sans JP (Google Fonts, handles English and Japanese, fallback `system-ui, sans-serif`). Max 2 fonts.
- **Layout:** mobile-first, one column on phone, centred content on laptop, generous spacing, buttons at least 44 px tall
- **Images:** none supplied. Use labelled CSS placeholders and simple CSS/emoji-free decorative shapes. If any image is added later it must be own work or free-licence, have `alt` text and be compressed (target under 300 KB).
- **Logo:** text logo: "ISEKAI MARKET" in the heading font with small "異世界マーケット" beneath

## 6. Tech Stack and Constraints (fixed)
- Static site: `index.html`, `style.css`, `script.js`, folder `assets/`
- Plain HTML5, CSS3 and JavaScript only. **No framework, no build step, no npm install required.**
- No back-end, no database, no API keys, no secrets anywhere in the code
- Contact and forms only through external links or embeds (here: TikTok profile link only)
- Folder structure:
  - `index.html`
  - `style.css`
  - `script.js`
  - `assets/` (images, logo)
  - `README.md`
  - `.gitignore`
- Repository: GitHub, **public**
- Hosting: Vercel, free tier

## 7. Functional Requirements
| ID | Requirement | Acceptance test |
|---|---|---|
| FR-1 | Page shows all Must-Have sections in the order in Section 4 | Scroll top to bottom, nothing missing |
| FR-2 | Main button performs the conversion action | Tap button on phone: the Isekai Market TikTok profile opens correctly |
| FR-3 | Navigation links (if any) scroll to the right section | Click each link |
| FR-4 | Page is responsive from 360 px to 1440 px wide | Browser device toolbar at phone, tablet and laptop sizes: no sideways scrolling, no overlapping text |
| FR-5 | All images and placeholders load and any image has `alt` text | Check each image |
| FR-6 | External links open safely (`target="_blank"` with `rel="noopener noreferrer"`) | Inspect links |
| FR-7 | Prices for all 4 items are shown correctly (tote RM20, t-shirt RM25, jeans RM35, hoodie RM75) | Compare page to Section 4.4 |
| FR-8 | Japanese text displays correctly (no broken characters) on phone and laptop | View on both devices |
| FR-9 | FAQ items expand and collapse (only if FAQ is built) | Click each question |

## 8. Non-Functional Requirements
- Opens with **no errors** in the browser console
- Total page size reasonable on mobile data (target under 2 MB including images and fonts)
- Basic SEO: `<title>`, meta description, one `<h1>`, logical heading order, `<html lang="en">` with `lang="ja"` on Japanese phrases
- Basic accessibility: readable contrast, `alt` text, buttons reachable by keyboard
- Works in current Chrome on phone and laptop

## 9. Security and Content Safety (light-touch, sized for a static page)
**Project:**
- No passwords, tokens, API keys or `.env` files in the repository. `.gitignore` is present.
- The repository is public: only public information goes in. No IC numbers, personal addresses or private phone numbers.
- Contact details shown (the TikTok profile) are owned by the team and approved for public display.
- No form on this page, so no personal data is collected.
- No fake testimonials, fake ratings, fake awards, or "guaranteed" claims that are not true.
- **Copyright:** designs and artwork must be original or inspired. Do not use official anime characters, logos or studio names as product artwork or branding. Fonts are Google Fonts (free licence).

**Working with the AI agent:**
- Never paste passwords, tokens or API keys into any AI chat or file.
- Keep the agent set to **ask before running terminal commands** (do not allow auto-run), if the tool has this setting.
- **Review every change** before accepting it. No "accept all".
- Do not let the agent install packages or add libraries that this PRD does not need.
- If the agent wants to open an unknown website or run an unexpected command, stop and ask the trainer.

## 10. Build Plan (phases for the agent)
1. **Scaffold:** create the file structure and a working empty page. Stop and show the preview.
2. **Hero + main button:** build and test the conversion action first. Stop and show the preview.
3. **Remaining sections** in the order of Section 4.
4. **Responsive and polish:** phone first, then laptop, spacing, colours, neon effects.
5. **Checks:** run through Section 12 and fix problems.
6. **Publish:** push to the GitHub repo and switch on free hosting (Section 11).

## 11. Repository and Free Hosting
1. Create a **public** GitHub repository named `isekai-market`.
2. Put the project files in the main branch.
3. Hosting: Vercel (free tier). Sign in to Vercel with GitHub, import the `isekai-market` repo, choose "Other" as the framework, leave the build command empty and deploy.
4. Open the live link on a phone and confirm it matches the local preview.
5. Free-plan limits change. The team checks Vercel's current terms before using the page for a real business (Vercel's free Hobby plan is generally intended for non-commercial use, so check this).
- **Live link:** TBC (filled in after publishing)
- **Repo link:** TBC

## 12. Test Checklist (manual, before presenting)
- [ ] Opens on phone and on laptop from the live link
- [ ] Main button works (tap it) and opens the correct TikTok profile
- [ ] Every section present, no spelling mistakes, no placeholder text such as "Lorem ipsum" or "TBC" left visible
- [ ] Prices match Section 4.4
- [ ] Japanese text is correct and displays properly
- [ ] No sideways scrolling on phone width
- [ ] Text is readable against the dark background
- [ ] Contact details are correct and public-safe
- [ ] No official anime characters or logos used
- [ ] No secrets or private data in the repository

## 13. Definition of Done
Done means: the page is live on a free-hosting link, all Must-Have sections work, the main button works, the Section 12 checklist is fully ticked, and the team can explain the target customer, the marketing angle and how they improved the page with AI.

## 14. Risks and Mitigations
| Risk | Likelihood | Mitigation |
|---|---|---|
| Prompt too vague, agent adds unwanted features | High | Follow this PRD only; Won't-Have list is binding |
| Agent free usage limit runs out | Medium | Switch to Google AI Studio with the backup prompt in the Appendix |
| Page looks broken on phone | Medium | Build mobile-first, test at phone width after every phase |
| Missing images or content | High | Use labelled placeholders; replace later with own or free-licence images |
| TikTok handle is wrong, so the main button fails | Medium | Team verifies the link before publishing; test on phone |
| Copyright complaint from using official anime characters | Medium | Original or inspired designs only; footer disclaimer |
| Japanese text has errors | Medium | Have a Japanese speaker review all Japanese copy |
| Secret or private data pushed to public repo | Low | Section 9 rules; review before every commit |

## 15. Future Features (not in this version)
Online payment or checkout, login and customer accounts, product photo gallery, customer testimonials (once real), online design customiser, order form, blog. Each would need a back-end or real content and moves to a later project.

## 16. Open Items and Assumptions
- Open (TBC):
  - Exact TikTok handle and link (currently `@isekaiMarket`, to be verified)
  - Team name (skipped)
  - Product photos and logo image (none yet)
  - Japanese copy review
- Assumptions made by default:
  - Website language: English main text with Japanese accents
  - Customised items: "DM us for a quote" (extra charge not given)
  - How it works: Choose item, DM design idea on TikTok, we confirm, you receive it
  - Style: dark base with red (street) plus neon cyan/purple (Tokyo night) accents
  - Images: labelled placeholders only
  - Copyright: original or inspired designs only, no official characters or logos
  - Contact: TikTok only; email and Instagram not used
  - Repo name: `isekai-market`

## Appendix A — Kickoff Prompt for the AI Coding Agent (paste into Antigravity)
"You are building a one-page business landing page. Read the file PRD.md fully before doing anything. Follow it exactly: static HTML, CSS and JavaScript only, no frameworks, no back-end, no installs, no new features beyond the PRD. Do Phase 1 (Scaffold) only, then stop and show me the preview. Ask me before running any terminal command. If anything in the PRD is unclear, ask me instead of guessing."

Then, one phase at a time: "Now do Phase 2." / "Now do Phase 3." and so on.

## Appendix B — Backup Prompt for Google AI Studio
"Read the PRD below. Build this as plain HTML, CSS and JavaScript in exactly three files (`index.html`, `style.css`, `script.js`). Do not use React, Vue, Node or any build tool. Follow the scope in the PRD and add nothing extra. Show each file in a separate code block with its file name. [Paste the full PRD here]"
Then copy each file into the project folder and continue the build plan.
