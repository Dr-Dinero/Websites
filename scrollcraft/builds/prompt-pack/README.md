# Prompt pack landing page

One-page landing page for an AI video editing prompt pack, sold as a downloadable file.
Plain HTML, CSS and JS with GSAP 3.12.5 and ScrollTrigger. Everything lives in `index.html`.

- GSAP loads from jsDelivr, with local copies in `assets/js/` as a fallback.
- Photos are free Unsplash photos (Unsplash License, commercial use allowed), served from the Unsplash CDN so the page works anywhere you paste it, including GoHighLevel custom code.
- Accent: #FF6A88 to #8B5CF6 gradient. Fonts: Space Grotesk, Instrument Serif italic (Google Fonts).
- Respects prefers-reduced-motion. Sticky Buy bar on phones.
- Lighthouse (local, photos served locally): mobile 91 performance, desktop 99, accessibility 100, SEO 100.

## Placeholders to fill (find and replace the bracket text)

**Product and price**
- `[PRODUCT NAME]` (9 places, including the PDF name, nav, sticky bar, footer, page title)
- `[PRICE]` (6 places) and `[REGULAR PRICE]` (crossed out; delete the `<s>` tag if you don't want it)
- `[CHECKOUT LINK]` (5 Buy buttons)

**Hero and pain**
- `[ONE LINE ABOUT WHAT THE PACK DOES]`
- `[ONE LINE ON THE PAIN YOUR BUYER FEELS]`
- `[HERO DEMO VIDEO]`: replace the label with the `<video>` tag in the comment above it, using `[HERO DEMO VIDEO URL]` and `[HERO POSTER URL]`

**What you get (file card)**
- `[SHORT DESCRIPTION OF THE PACK AND WHO MADE IT]`
- `[FILE SIZE]`, `[NUMBER OF PAGES]`, `[AI TOOLS IT WORKS WITH]`, `[UPDATE DATE]`
- `[WHAT'S INSIDE 1]` to `[WHAT'S INSIDE 5]`, `[BONUS ITEM]`

**How it works**
- `[STEP 1 DETAIL]`, `[STEP 2 DETAIL]`, `[STEP 3 DETAIL]`
- `[PROMPT TITLE]` on the prompt.md card
- The typing window uses `[YOUR BUSINESS]` and `[YOUR OFFER]` as sample text; edit the `script` array in the JS to change it.

**Demo gallery**
- `[DEMO VIDEO 1]` to `[DEMO VIDEO 6]` and `[DEMO 1 CAPTION]` to `[DEMO 6 CAPTION]`. To add a video, swap the label for `<video muted loop playsinline preload="none" data-src="YOUR URL"></video>`; it lazy-loads and plays only when visible.

**Who it's for**
- `[Business owners]`, `[Creators]`, `[Agencies]` and the one line under each

**Price block**
- `[PRICE BLOCK ITEM 1]` to `[PRICE BLOCK ITEM 3]`

**FAQ**
- Six suggested questions in brackets, and `[ANSWER 1]` to `[ANSWER 6: YOUR REFUND POLICY]`

**Footer and sharing**
- `[SOCIAL PROFILE LINK]` (for @aisaiasp), `[CONTACT EMAIL OR LINK]`, `[TERMS LINK]`, `[PRIVACY LINK]`
- `[SOCIAL SHARE IMAGE URL]` (og:image in the head)

## Photo credits (Unsplash)
photo-1601359865491-c47a8d93159d (hero sky), photo-1519370159120-226cb8b70f88 (golden clouds),
photo-1779380033776-ca3c5e64c893 (price sky), photo-1514477917009-389c76a86b68 (final sky),
photo-1531058240690-006c446962d8 (shop owner), photo-1611784728558-6c7d9b409cdf (creator),
photo-1603201667230-bd139210db18 (agency team).
