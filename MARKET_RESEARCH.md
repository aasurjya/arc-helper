# VR Archviz Market Research — India & Dubai/UAE

> **Last updated:** June 2026
> **Purpose:** This is the sourced dataset behind the **Market Benchmark** panel in `design_cal.html`.
> The benchmark constants (`MARKET_BENCHMARKS`, `MARKET_REFERENCE`, `MARKET_SOURCES`) and the
> recalibrated `PROJECT_DEFAULTS` rates are all derived from the numbers below. Update this file
> first when you refresh the data, then re-tune the constants (see "How to update" at the bottom).

Currency notes: USD→INR converted at **₹83/USD**; AED→INR at **~₹23/AED** (matching the
calculator's `INR_TO_AED = 1/23`).

---

## 1. India — observed pricing (2025–2026)

| Service | Budget / freelancer | Standard / studio | Premium / luxury |
|---|---|---|---|
| Still render (per image) | ₹1,500 – ₹10,000 | ₹10,000 – ₹30,000 | ₹30,000 – ₹2,00,000+ |
| Per-sqft 3D modeling | ₹5/sqft | ₹15–25/sqft | ₹40–60+/sqft |
| 1-min walkthrough / animation | ₹10,000 | ₹30,000 | ₹75,000+ |
| 360° virtual tour | ₹8,000 | ₹15,000 | ₹25,000+ |
| VR / UE interactive tour (freelancer) | ₹24,000 | ₹37,000 | ₹83,000 (full Quest APK) |
| VR experience (studio) | ₹1,25,000 | ₹4,00,000 | ₹9,50,000+ |
| Enterprise VR build | ₹12,00,000 | ₹24,00,000 | ₹33,00,000+ |
| Freelancer hourly | ₹500 | ₹1,500 (median) | ₹2,500+ |

**Full-project reference points (India):**
- 1BHK full interior viz: ₹25,000 – ₹1,10,000
- 3BHK full interior viz: ₹55,000 – ₹1,90,000
- Villa (exterior + interior + walkthrough): ₹5,00,000 – ₹12,00,000
- City premium: Mumbai > Delhi NCR > Bangalore/Pune/Hyderabad > Kolkata

**Market sentiment:** India is 40–60% cheaper than Western markets without quality loss.
Two-tier market — IndiaMART/Fiverr commodity (₹1,800–₹6,000) vs. studio quality
(₹25,000–₹1,00,000+). Race-to-bottom is real at the bottom; an emerging luxury segment exists.
**Implication for us:** do **not** compete at the commodity floor — position premium-value.

---

## 2. Dubai / UAE — observed pricing (2025–2026)

| Service | Basic | Professional | Premium |
|---|---|---|---|
| Still render (per image) | $250–$400 (AED 920–1,470) | $400–$900 (AED 1,470–3,310) | $900–$1,500+ (AED 3,310–5,500+) |
| Walkthrough animation | $80/sec (AED 290) | $200/sec (AED 735) | $300–$600+/sec (AED 1,100–2,200+) |
| 60-sec walkthrough | — | $5,000–$12,000 | — |
| 360° / VR tour | $2,500 (AED 9,175) | $5,000–$10,000 | $10,000+ (AED 37,000+) |
| Local studio entry render | AED 899 (4K/8K, 5–7 days) | — | — |

**Market sentiment:** Luxury-first; VR is *expected*, not optional. Competes on quality +
turnaround + proven ROI, not price. ~30–40% cheaper than USA. India:Dubai price ratio runs
roughly 1:2.5–10 depending on deliverable — captured in the higher AE benchmark markups.

---

## 3. Global / enterprise VR benchmarks (context)

| Project type | USD | ₹ |
|---|---|---|
| Real-estate VR walkthrough (basic immersion) | $15,000–$40,000 | ₹12.4L–₹33.2L |
| Basic VR MVP (single env, minimal interaction) | $10,000–$50,000 | ₹8.3L–₹41.5L |
| Mid-level VR app (multi-scene, moderate interactivity) | $50,000–$200,000 | ₹41.5L–₹1.66Cr |
| Advanced VR platform (multiplayer, simulation) | $200,000–$1M+ | ₹1.66Cr+ |
| WebXR project (freelancer, fixed) | $150–$450 | ₹12,500–₹37,500 |
| VR headset rental | $50–$200/**day** | ₹4,150–₹16,600/day |

---

## 4. Marketplace data points (live, June 2026)

**Fiverr** — entry 3D render $35 (₹2,900), extra angle $10 (₹830); UE/VR interactive tours
$200–$600 (₹16,600–₹49,800); full standalone Quest APK $1,000 (₹83,000).
**Upwork** — architectural rendering specialists ~$25/hr (₹2,075); India VR/Unreal devs
₹1,245–₹2,905/hr. **₹1,500/hr blended (our model) ≈ realistic Indian median.**

---

## 5. Sources

**India studios / guides:**
- Peninsular Artworks — https://peninsularartworks.com/blogs/3d-architectural-rendering-cost-in-india-2026-pricing-guide
- Renderby — https://renderby.com/3d-rendering-pricing-guide-in-india/
- Viz Kingdom — https://vizkingdom.com/blog/architectural-3d-rendering-price-in-india/
- Coohom — https://www.coohom.com/article/understanding-3d-rendering-charges-in-india
- Orange IT Softwares — https://www.orangeitsoftwares.com/3d-walkthrough-price-india-homes-offices-projects/
- NoBroker — https://www.nobroker.in/interiors/design-guides/3d-interior-design-pricing/
- 360Biznus — https://360biznus.com/benefits-of-360-virtual-tours/how-much-does-360-virtual-tour-development-cost-in-india-hidden-expenses/

**Dubai / UAE:**
- Dubai 3D Max — https://www.dubai3dmax.com/3d-rendering-cost-dubai-2026/
- Ravelin 3D — https://ravelin3d.com/blog/3d-rendering-prices-in-2026-real-estate-developers-cost-guide-(us-vs-uae).html
- Daanbi Services — https://daanbiservices.com/3d-architectural-visualization-uae

**Marketplaces / enterprise / hourly:**
- Fiverr 3D Artist costs — https://www.fiverr.com/resources/guides/costs/3d-artist
- Upwork 3D rendering cost — https://www.upwork.com/hire/3d-rendering-artists/cost/
- Upwork India VR devs — https://www.upwork.com/hire/virtual-reality-developers/in/
- DesignRush VR cost — https://www.designrush.com/agency/ar-vr/trends/virtual-reality-development-cost
- Visiofy archviz 2026 — https://marketing.visiofy.com/articles/how-much-does-archviz-cost
- PayScale India 3D rendering — https://www.payscale.com/research/IN/Skill=3D_Rendering/Hourly_Rate
- Arc.dev WebXR — https://arc.dev/hire-developers/webxr

**Note on social media:** Instagram / Facebook / LinkedIn feeds / X are login-walled and not
publicly crawlable, so no live social scraping is possible. The data above comes from public
rate cards, live marketplace gigs, and indexed articles / LinkedIn-pulse posts / Quora threads.
Maintain a competitor watchlist by periodically re-checking the URLs above.

---

## How to update the benchmark

1. Refresh the numbers in this file from the sources above (or new ones you find).
2. In `design_cal.html`, re-tune:
   - **`MARKET_BENCHMARKS`** — markup bands (`[low, high]` × internal production cost) per region.
     Calibrate so the resulting bands bracket the absolute project totals in §1–§2.
   - **`MARKET_REFERENCE`** — the per-deliverable strings shown in the collapsible reference card.
   - **`MARKET_SOURCES`** — the source attribution line.
   - **`PROJECT_DEFAULTS`** ₹/sqft and the default `margin` — set so a standard configured
     project lands in the **Standard → Premium** band (premium-value positioning).
3. Update the `updated:` date in `MARKET_BENCHMARKS` and the heading of this file.
4. Re-verify in a browser (see the calculator's verification steps), then redeploy
   (`wrangler pages deploy`).
