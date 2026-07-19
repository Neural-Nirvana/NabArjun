# NabArjun — README & Single Source of Truth (SSOT)

> **AI-Driven Cash Flow Prediction & Risk Flagging for Rural Micro Enterprises**
> NABARD Hackathon @ Global Fintech Fest 2026 · Powered by HackCulture
>
> *Working platform name: **NabArjun** (NABARD + Arjun — precision, aim, a steady hand for rural credit). Rename freely; this doc is the source of truth for everything downstream.*

---

## 0. How to use this document

This is the **single source of truth (SSOT)** for the project. Every further asset — new screens, mock-data fixtures, pitch slides, the AI notebook, the demo script — must derive its design tokens, personas, numbers, terminology, and data shapes **from here**. If reality and this doc disagree, fix this doc first, then the asset.

Provenance is marked so you know what's locked vs. proposed:
- 🔒 **Locked** — established in shipped code (`index.html`) or the design system (`_ds/.../styles.css`). Do not change casually.
- 🟡 **Proposed** — canonical for asset-building, but open to your veto (names, cast, schemas, roadmap).

---

## 1. The problem (from the PDF)

Millions of rural micro-enterprises (SHGs, FPOs, individual entrepreneurs) lack formal credit histories, so they can't access structured finance — even though UPI adoption + market/climate data now reflect their real economic activity. Monitoring their financial health is **manual**, so early stress signs are missed → delayed intervention, liquidity crunches, higher credit risk.

**The ask:** a predictive solution that combines financial data + digital-transaction signals (UPI) + market intelligence + external factors to **forecast cash flow (3–6 months)** and **flag risk early**, with simple actions for both enterprises and field officers.

### Objectives
- AI/ML model to **predict cash flows over a 3–6-month horizon**.
- Integrate multi-source data: financial records · UPI proxies · market intelligence & history (commodity prices, demand, crop productivity, climate/seasonality).
- **Early-warning system** for financial stress.
- **Simple, actionable insights** for enterprises and field officers.

### Expected deliverables (a working web/mobile prototype)
| Audience | Must include |
|---|---|
| **Micro-enterprise** | Data entry (savings/loans) · Income & expenses · Risk alerts · Actionable suggestions |
| **Field officer** | List of enterprises + risk status · Detailed profiles · Cash-flow forecast view · Risk panel |
| **Cross-cutting** | Sector-specific risk (dairy, poultry, food processing, handicrafts, rural retail) · Climate + market risk integration · Performance dashboard (cash-flow trends, KPIs) · Risk-alert visualisations |

### Constraints (non-negotiable — §10)
Mock/simulated data · works **offline / low-network** · **no sensitive personal data** (UPI = aggregated proxies only) · multilingual (optional, but we lead with it).

### Value for NABARD
Enhanced credit flow to the underserved · credit-led rural development (repayment capacity → formal credit, not grants) · a **digital public good** for profiling/forecasting/monitoring · better-informed beneficiaries.

---

## 2. Product vision & the two personas

One platform, two faces, one shared data + risk brain:

- **सहेली · Saheli** — the *friend*. A **voice-first** companion for the micro-entrepreneur. Captures the profile, reads the money story, surfaces alerts and "what to do today" in plain language. (Onboarding is **built** — see §9.) 🔒
- **सारथी · Saarthi** 🟡 — the *guide/charioteer*. The **field-officer console**: portfolio at a glance, drill-down profiles, cash-flow forecasts, and a risk panel to act on early warnings across a cluster.

> The Saheli↔Saarthi pairing (friend to the entrepreneur, guide to the officer, both riding with *Arjun*) is a proposed naming system — memorable, culturally resonant, bilingual. Veto welcome.

**Design principles** (apply to every asset):
1. **Voice-first, low-literacy-friendly** — anything critical is spoken and tappable, never text-only.
2. **Dignity** — "entrepreneur," not "poor farmer." Show capability, not pity.
3. **Transparency** — every score and flag names the signals behind it. No black boxes.
4. **One decision per screen** — big targets, plain language, minimal reading.
5. **Offline-first** — self-contained, cached forecasts, degrades gracefully on weak networks.
6. **Bilingual by default** — Hindi + English shipped; 4 more languages queued.

---

## 3. Solution architecture (the map)

```
                         ┌───────────────────────────────────────────┐
                         │        NabArjun data + risk brain          │
   Multi-source data ───▶│  ingest → features → forecast → risk score │───▶ shared store
   (§7 schemas)          │        + early-warning rules (§8)          │     (mock JSON now)
                         └───────────────────────────────────────────┘
                              ▲                              │
   Financials (self-reported  │                              ▼
   via Saheli), UPI proxy     │                    ┌──────────────────┐
   aggregates, market/climate │                    │  presentation    │
   feeds (mock)               │                    └──────────────────┘
                              │                     ┌────────┴─────────┐
                         ┌────┴─────┐          ┌─────▼─────┐    ┌───────▼────────┐
                         │ Saheli   │          │  Saheli   │    │   Saarthi      │
                         │ capture  │          │ enterprise│    │ field-officer  │
                         │ (built)  │          │  app      │    │  console       │
                         └──────────┘          └───────────┘    └────────────────┘
```

Everything is **static, self-contained HTML** (inline CSS/JS, SVG data-URIs, tokens as CSS vars) so it runs offline and imports cleanly into the Claude Design project. The "AI" is mock/rule-based now (§8), swappable for a real model later without touching the UI contract.

---

## 4. Design system — "Organic" (canonical tokens) 🔒

Source of truth: `_ds/organic-702a3b09-b016-4558-b237-36389b27ea18/styles.css`, already inlined in `index.html`. **Never hardcode a hex that has a token.**

### 4.1 Core palette
| Token | Hex | Use |
|---|---|---|
| `--color-bg` | `#f5ead8` | app background (warm sand) |
| `--color-surface` | `#ebddc5` | cards, panels |
| `--color-text` | `#201e1d` | ink / primary text |
| `--color-accent` | `#c67139` | **terracotta** — primary action, income-debit accent |
| `--color-accent-2` | `#7a8a5e` | **olive** — success, verified, income-credit |

### 4.2 Tonal ramps (100 → 900, shared lightness scale)
- **Accent (terracotta):** `100 #fff2eb` · `200 #ffe1d0` · `300 #ffc6a5` · `400 #f6a06b` · `500 #d67f48` · `600 #b2622d` · `700 #8c491a` · `800 #643312` · `900 #402310`
- **Accent-2 (olive):** `100 #f0fae1` · `200 #e1eecc` · `300 #ccdbb2` · `400 #aebf92` · `500 #8fa073` · `600 #728157` · `700 #56633f` · `800 #3d472b` · `900 #272e1b`
- **Neutral:** `100 #f9f4ed` · `200 #eee7db` · `300 #dcd3c4` · `400 #c0b6a5` · `500 #a19786` · `600 #82796a` · `700 #645c50` · `800 #474238` · `900 #2e2b25`

### 4.3 Semantic risk palette 🟡 (add these tokens; used by every risk/alert asset)
Higher score = healthier. Three bands, drawn from the Organic warmth:

| Band | HI / EN | Solid | Surface (bg) | Text-on-surface |
|---|---|---|---|---|
| **Healthy** | हरा / Healthy | `--risk-healthy: #7a8a5e` | `#f0fae1` | `#56633f` |
| **Watch** | निगरानी / Watch | `--risk-watch: #c98a1e` | `#f9edcf` | `#6e4c12` |
| **Stress** | जोखिम / Stress | `--risk-stress: #e5484d` | `#fbe3e3` | `#8f2b2e` |

Severity ↔ band mapping for flags: `info → Healthy/neutral`, `watch → Watch`, `alert → Stress`.

### 4.4 Chart palette 🟡 (for cash-flow & dashboard viz — keep consistent everywhere)
- **Income / credits** series → `#728157` (olive)
- **Expense / debits** series → `#c67139` (terracotta)
- **Net cash** line → `#201e1d` (ink)
- **Forecast** → `#f6a06b` (accent-400), **dashed**; confidence band → `#ffe1d0` (accent-200) at ~45% opacity
- **Risk-band backgrounds** → healthy `#f0fae1` / watch `#f9edcf` / stress `#fbe3e3`
- Read the `dataviz` skill before building any chart; swap its placeholder palette for the above.

### 4.5 Type · space · shape · elevation
- **Headings:** `--font-heading: "Caprasimo", serif` (display, weight 400). **Body/UI:** `--font-body: "Figtree", sans-serif` (400/600/700). Numerals in cards use the heading face for a "ledger" feel.
- **Spacing scale:** `1 4.4px · 2 8.8 · 3 13.2 · 4 17.6 · 6 26.4 · 8 35.2`.
- **Radius:** `sm 8 · md 16 · lg 28`; small controls (buttons, chips, inputs) go **pill** (`999px`).
- **Shadow:** `sm 0 1px 2px` · `md 0 3px 10px` · `lg 0 12px 32px` (all ink-tinted via `color-mix`).

### 4.6 Motion vocabulary 🔒 (named keyframes already in `index.html` — reuse, don't reinvent)
`rise` (enter/stagger) · `pop` (confirm/checkmark) · `dropin` (map pin lock) · `pulse`/`pulseRed` (live CTA) · `ring` (incoming call) · `eq` (equalizer bars) · `breathe` (video feed) · `wobble` (ringing avatar) · `sweepY`/`scanmove` (scan lines) · `pinpulse` · `blink` · `dots` · `fall` (confetti). Stagger lists by `~0.05–0.12s` per item.

### 4.7 Components (classes in the DS + app)
Buttons (`.btn`, `.primary`, `.opt`, `.chip`, `.langbtn`), cards (`.card`, `.txn`, `.summary-card`, `.score-card`), tags (`.tag-accent`, `.tag-accent-2`, `.tag-neutral`), forms (`.input`, `.radio`, `.seg`), nav/table/dialog. New risk/chart components (§9 C1) should extend these, not fork them.

### 4.8 Iconography & imagery
- Icons: inline **Feather-style** strokes (2.4–2.75 width, round caps), `currentColor`.
- Illustrations: **flat SVG data-URIs** (the Saheli avatar, workplace, vehicle, self-view). Warm, dignified, no photos. Keep the same illustration language for new sectors (dairy shed, papad unit, loom, kirana shelf).

---

## 5. Brand & voice

- **Tone:** warm, respectful, plain. Short sentences. Saheli speaks like a trusted friend ("बहुत बढ़िया!", "अच्छा, समझ गई।").
- **Bilingual label pattern (code):** every user string is `L(hi, en)` — Hindi primary, English secondary. Numbers via `inr(n)` → `₹86,400` (en-IN grouping).
- **Chain-of-thought is a feature:** the AI *shows its reasoning* ("आय दर्ज — बाद में UPI से मिलान करूँगी", "जोखिम प्रोफ़ाइल में जोड़ा ✓"). Every score/flag is explainable.
- **Emoji:** sparing, functional (💡 insight, ✍️ noting, 📍 location, 📊 analysis). Never decorative clutter.
- **Never:** fake precision, hidden data use, condescension, dense paragraphs on a capture screen.

---

## 6. Canonical personas & reference data (the cast) 🟡

Use **these exact names/numbers** across all assets so screens agree. Region: one field officer's **Ajmer, Rajasthan** cluster.

### 6.1 Hero enterprise — **Sunita Devi** (`ENT-0001`) — *the Saheli demo persona*
- **Sector:** Poultry (layer eggs) · **Entity:** individual, SHG-linked · **Tenure:** 7 yrs · **Flock:** ~1,500 birds
- **Location:** Bagpura village, Kishangarh tehsil, Ajmer, Rajasthan · geo `26.4712° N, 74.6390° E` (±6 m)
- **Verified UPI income:** ~**₹86,400/mo** (142 msgs / 6 mo) · **Inputs (feed etc.):** ~₹34k · **Labour:** ~₹8k (1–2 helpers) · **Household:** ~₹12k · **EMI:** ₹4,000 (< ₹5k) → **net surplus ~₹28k/mo**
- **Verified assets:** motorcycle (Hero Splendor+, ₹52,000, 96% match)
- **Readiness score:** **82 → Healthy** · **Open flag:** heatwave watch (Aug output dip risk)
- **Interview ref:** `NB-495760`

### 6.2 Field-officer portfolio (6 enterprises — spans all PDF sectors + a risk spread)
| ID | Name (HI · EN) | Sector | Entity | Location (Ajmer) | Score | Band | Headline early-warning |
|---|---|---|---|---|---|---|---|
| ENT-0001 | सुनीता देवी · Sunita Devi | Poultry | Individual/SHG | Bagpura | **82** | Healthy | Heatwave → Aug layer mortality/output dip |
| ENT-0002 | मीना महिला SHG · Meena Mahila SHG | Dairy | SHG (12) | Nasirabad | **61** | Watch | Milk procurement price ↓ + fodder cost ↑; buffer tightening |
| ENT-0003 | राजेश पापड़ · Rajesh Papad & Namkeen | Food processing | Individual | Kishangarh | **38** | **Stress** | Liquidity < 1 wk · income volatility high · heavy EMI |
| ENT-0004 | बगरू हस्तशिल्प · Bagru Handicrafts | Handicraft (block-print) | Collective/FPO | near Ajmer | **74** | Healthy | Festival export orders → positive seasonal spike |
| ENT-0005 | अंजली किराना · Anjali Kirana Store | Rural retail | Individual | Sarwar | **55** | Watch | Thin margins · wholesale prices ↑ · UPI credits ↓ MoM |
| ENT-0006 | सुरेश मत्स्य · Suresh Fish Farm | Fish / aquaculture | Individual | Foy Sagar | **68** | Watch | Monsoon water-level dependency; inputs stable |

**Cluster KPIs (for Saarthi dashboard):** 6 enterprises · exposure ₹—(mock) · **1 Stress, 3 Watch, 2 Healthy** · avg score **63** · 5 open flags (2 climate, 2 market, 1 liquidity).

### 6.3 Sector risk priors 🟡 (seed weights for the mock model — tune later)
| Sector | Dominant risks | Seasonality peak |
|---|---|---|
| Poultry | heat mortality, feed-price, disease (bird flu) | Oct–Nov (festival) |
| Dairy | procurement price, fodder cost, cattle health | winter flush |
| Food processing | input-price, demand swings, working-capital gaps | festival season |
| Handicraft | order lumpiness, export demand, raw material | pre-festival / wedding |
| Rural retail | margin squeeze, wholesale price, local competition | harvest/festival cash cycles |
| Fish | water levels, monsoon, temperature, feed | monsoon-dependent |

---

## 7. Data model / schemas 🟡

Illustrative JSON5 (comments allowed). These are the **UI contract**: build fixtures and screens to these shapes; the real model later fills the same fields.

### 7.1 Enterprise profile
```json5
{
  "id": "ENT-0001",
  "name": { "hi": "सुनीता देवी", "en": "Sunita Devi" },
  "sector": "poultry",           // poultry|dairy|food_processing|handicraft|rural_retail|fish|horticulture|fpo
  "subSector": "layer_eggs",
  "entityType": "individual",    // individual|shg|fpo|collective
  "linkage": "SHG",              // NABARD linkage context
  "location": { "village": "Bagpura", "tehsil": "Kishangarh", "district": "Ajmer",
                "state": "Rajasthan", "geo": { "lat": 26.4712, "lng": 74.6390, "accuracyM": 6 } },
  "tenureYears": 7,
  "scale": { "unit": "birds", "value": 1500 },
  "verifiedAssets": [ { "type": "motorcycle", "model": "Hero Splendor+", "value": 52000, "confidence": 0.96 } ],
  "assetsTotal": 52000,
  "existingCredit": { "hasLoan": true, "emiMonthly": 4000 },
  "language": "hi",
  "readinessScore": 82,          // 0–100, higher = healthier
  "riskBand": "healthy",         // healthy|watch|stress
  "consent": { "upiProxy": true, "location": true, "video": true, "grantedAt": "2026-07-19" },
  "lastInterviewRef": "NB-495760",
  "updatedAt": "2026-07-19"
}
```

### 7.2 Cash-flow series (actuals + 3–6-mo forecast) — *the core deliverable*
Today = **2026-07-19**. Actuals Jul-2025→Jun-2026; forecast Jul→Dec-2026. Values ₹.
```json5
{
  "enterpriseId": "ENT-0001", "currency": "INR", "granularity": "monthly",
  "trailing12moAvgIncome": 86400, "forecastHorizonMonths": 6,
  "model": { "name": "seasonal-naive + market/climate adj (mock)", "version": "0.1" },
  "series": [
    { "month": "2025-07", "income": 82000, "expense": 57000, "net": 25000, "type": "actual" },
    { "month": "2025-08", "income": 79000, "expense": 58000, "net": 21000, "type": "actual" },
    { "month": "2025-09", "income": 85000, "expense": 57000, "net": 28000, "type": "actual" },
    { "month": "2025-10", "income": 96000, "expense": 60000, "net": 36000, "type": "actual" },  // festival demand
    { "month": "2025-11", "income": 101000,"expense": 61000, "net": 40000, "type": "actual" },  // winter peak
    { "month": "2025-12", "income": 98000, "expense": 60000, "net": 38000, "type": "actual" },
    { "month": "2026-01", "income": 94000, "expense": 59000, "net": 35000, "type": "actual" },
    { "month": "2026-02", "income": 90000, "expense": 58000, "net": 32000, "type": "actual" },
    { "month": "2026-03", "income": 84000, "expense": 57000, "net": 27000, "type": "actual" },
    { "month": "2026-04", "income": 80000, "expense": 57000, "net": 23000, "type": "actual" },
    { "month": "2026-05", "income": 72000, "expense": 58000, "net": 14000, "type": "actual" },  // summer dip
    { "month": "2026-06", "income": 74000, "expense": 58000, "net": 16000, "type": "actual" },
    { "month": "2026-07", "income": 76000, "expense": 59000, "net": 17000, "type": "forecast", "ci": { "low": 66000, "high": 86000 }, "confidence": 0.82 },
    { "month": "2026-08", "income": 71000, "expense": 61000, "net": 10000, "type": "forecast", "ci": { "low": 58000, "high": 84000 }, "confidence": 0.74, "flag": "climate" }, // heatwave + feed spike
    { "month": "2026-09", "income": 88000, "expense": 59000, "net": 29000, "type": "forecast", "ci": { "low": 72000, "high": 104000 }, "confidence": 0.70 },
    { "month": "2026-10", "income": 97000, "expense": 61000, "net": 36000, "type": "forecast", "ci": { "low": 78000, "high": 116000 }, "confidence": 0.66 }, // festival recovery
    { "month": "2026-11", "income": 103000,"expense": 62000, "net": 41000, "type": "forecast", "ci": { "low": 82000, "high": 124000 }, "confidence": 0.63 },
    { "month": "2026-12", "income": 99000, "expense": 61000, "net": 38000, "type": "forecast", "ci": { "low": 77000, "high": 121000 }, "confidence": 0.60 }
  ]
}
```
Story the numbers must tell: steady winter peak → **summer dip → an Aug trough that the early-warning system flags *before* it happens** → festival recovery. This single series demonstrates forecast + risk + action in one screen.

### 7.3 Risk flag (early-warning unit)
```json5
{
  "id": "RF-0007", "enterpriseId": "ENT-0001",
  "type": "climate",             // liquidity|income_volatility|market|climate|credit|operational
  "severity": "watch",           // info|watch|alert  → Healthy|Watch|Stress styling
  "title":  { "hi": "गर्मी की लहर", "en": "Heatwave forecast" },
  "detail": { "hi": "IMD चेतावनी: अगले 2 हफ़्तों में अजमेर में 3+ दिन 42°C से ऊपर — मुर्गियों में मृत्यु व दाना-रूपांतरण जोखिम।",
              "en": "IMD alert: 3+ days >42°C in Ajmer over the next 2 weeks → higher layer mortality & feed-conversion risk." },
  "signalSource": "imd_forecast",
  "impact": { "metric": "income", "estPctChange": -7, "window": "2026-08" },
  "suggestedActions": [
    { "hi": "पानी में इलेक्ट्रोलाइट दें, शेड की हवादारी बढ़ाएँ; अगस्त में ~6–8% उत्पादन घट सकता है।",
      "en": "Add electrolytes & improve ventilation; expect a ~6–8% output dip in August." } ],
  "raisedAt": "2026-07-19", "status": "open"  // open|acknowledged|resolved
}
```

### 7.4 UPI proxy signal (aggregated, **no counterparty PII**)
```json5
{
  "enterpriseId": "ENT-0001", "window": "2026-06",
  "creditCount": 142,            // inbound txns over 6 mo
  "creditMonthlyAvg": 86400, "debitMonthlyAvg": 34000,
  "distinctPayers": 38,          // proxy for customer-base breadth
  "medianTxn": 2850, "cvIncome": 0.14,   // coefficient of variation = volatility proxy
  "channelMix": { "PhonePe": 0.46, "GPay": 0.39, "BHIM": 0.15 },
  "note": "Aggregated only. No names, numbers, or counterparty identifiers stored."
}
```

### 7.5 Market / climate signal (mock external feed)
```json5
{
  "sector": "poultry", "region": "Ajmer, RJ", "window": "2026-07",
  "commodity": [
    { "name": "egg_necc",   "unit": "₹/100 eggs", "value": 615,  "momPct": -4.0, "note": "recovers from Sep (festival)" },
    { "name": "feed_maize", "unit": "₹/quintal",  "value": 2380, "momPct": +3.2, "note": "rising" } ],
  "weather": { "source": "imd", "alert": "heatwave", "daysAbove42C": 3, "window": "2026-08-01/14" },
  "demandIndex": { "value": 0.92, "seasonalPeak": "Oct–Nov" }
}
```

### 7.6 Suggestion (enterprise-facing "आज क्या करें")
Derived from open flags; plain, single-action. `{ id, enterpriseId, fromFlag, priority: high|med|low, title{hi,en}, why{hi,en}, done: bool }`.

---

## 8. The AI core (mock now → real later)

Honest framing per the constraints: **all datasets are mock/simulated**; the intelligence is rule-based today and swappable without changing the UI contract (§7).

**Pipeline**
1. **Ingest** — self-reported financials (via Saheli) + UPI proxy aggregates (§7.4) + market/climate feed (§7.5) + sector priors (§6.3).
2. **Features** — trailing income/expense, income **CV** (volatility), seasonality index, **DTI** (EMI ÷ income), asset coverage, **buffer weeks** (liquid ÷ monthly expense), sector risk prior, climate/market multipliers.
3. **Forecast (v0 mock)** — `seasonal-naive × trend × market/climate multiplier`, with CI bands widening by horizon (§7.2). **v1** → gradient boosting / Prophet / lightweight LSTM on richer series.
4. **Readiness score (0–100, higher = healthier)** — weighted rubric 🟡:
   `income stability 25 · liquidity/buffer 20 · DTI 15 · sector+climate+market risk 20 · asset coverage 10 · tenure 10`.
   Bands: **70–100 Healthy · 45–69 Watch · 0–44 Stress**. (Sunita = 82.)
5. **Early-warning rules** (raise flags): buffer < 2 wks → *liquidity alert* · CV rising > 0.25 → *volatility watch* · feed price MoM > +8% → *market watch* · IMD heat/flood alert in a sensitive sector+region → *climate watch* · missed input payments ≥ 2 → *operational alert*.
6. **Explainability** — every score and flag lists the named signals behind it (principle §2.3).

### 8.1 Explainability is shipped, not promised — the **verbose assessment** screen 🔒
The Saheli app now renders the scoring live: after the UPI scan, a streaming **"आँकलन · Assessment"** step collates every captured signal and ticks the readiness score up to 82 as each contributes, in plain bilingual language (`kind:'analysis'` in `index.html`; script in the `ANALYSIS` array). This is §8's rubric made watchable — the demo's proof that the score is earned, not asserted. Contribution ladder (sums to 82): experience **+9** · income stability **+20** · buffer **+17** · low DTI **+14** · assets **+8** · market cross-check **+2** · risk/climate **+12**.

### 8.2 Geolocation is a **cross-cutting** signal, not one score bucket 🔒
One geotag (`26.4712° N, 74.6390° E`) is leveraged in **five** distinct judgments — the assessment screen surfaces each as a tagged card in a dedicated 📍 *Location intelligence* cluster ("एक जियोटैग, पाँच काम · one geotag, five uses"):
| Aspect (HI · EN) | How location is used | Feeds |
|---|---|---|
| सत्यापन · **Verification** | Geotag matches the workplace video → a real, on-site enterprise (anti-fraud) | trust / enables all |
| पात्रता · **Eligibility** | Bagpura is census-rural → fits NABARD's micro-enterprise mandate | program fit |
| बाज़ार पहुँच · **Market access** | ~6 km from Kishangarh mandi **and** a UPI credit from "Mandi Samiti, Kishangarh" → market linkage cross-confirmed | income confidence **(+2)** |
| मौसम जोखिम · **Climate risk** | Ajmer agro-climatic zone → IMD heatwave (3 days 42°C+ in Aug) → flock heat-risk | risk bucket **(sets +12)** |
| क्षेत्रीय तुलना · **Benchmark** | Income in the top ~30% of poultry units in the same district | context |
Two of the five (market cross-check, climate) move the number directly; three establish trust, eligibility, and context. **Every future asset that uses location must show *which* judgments it informs — never a bare "location captured ✓".**

---

## 9. Asset inventory & roadmap (mapped to PDF deliverables)

Status: ✅ built · 🔶 partial · ⬜ to build. Filenames 🟡 proposed (self-contained HTML each).

| # | Asset | File | Deliverable served | Status |
|---|---|---|---|---|
| — | **Saheli capture / voice loan interview** | `index.html` (→ rename `saheli.html`) | ME: data entry, income & expenses (voice) | ✅ |
| — | **Verbose assessment** (live score build + 📍 location-intelligence panel) | `index.html` `kind:'analysis'` | Explainability of §8; geolocation multi-use | ✅ |
| A2 | Saheli home — "मेरा कारोबार" (cash-flow snapshot, buffer weeks, this-month net) | `saheli-home.html` | ME dashboard + cash-flow trend | ⬜ |
| A3 | Saheli **risk alerts** feed | `saheli-alerts.html` | ME: risk alerts + visualised early warnings | ⬜ |
| A4 | Saheli **"आज क्या करें"** (actionable suggestions) | `saheli-actions.html` | ME: actionable suggestions | ⬜ |
| A5 | Quick income/expense entry (voice + tap) | `saheli-entry.html` | ME: data entry on savings/loans, income/expenses | ⬜ |
| B1 | **Saarthi** portfolio list + risk status + filters | `saarthi.html` | FO: list of enterprises + risk status | ⬜ |
| B2 | Saarthi enterprise **detail profile** | `saarthi-profile.html` | FO: detailed profiles | ⬜ |
| B3 | Saarthi **cash-flow forecast view** (chart, CI band) | `saarthi-forecast.html` | FO: cash-flow forecast view | ⬜ |
| B4 | Saarthi **risk panel** (flags, drivers, actions) | `saarthi-risk.html` | FO: risk panel + alert visualisations | ⬜ |
| B5 | Saarthi **cluster dashboard** (KPIs, sector/risk distribution, trends) | `saarthi-dash.html` | Cross: performance dashboard | ⬜ |
| C1 | Design-system reference page (risk + chart components) | `_ds/... ` | consistency | ⬜ |
| C2 | Mock-data fixtures (JSON from §6–7) | `data/*.json` | shared brain | ⬜ |

**Coverage vs. PDF today:** ME data-entry/income-expenses 🔶 (capture built; ongoing entry + alerts + suggestions pending) · ME risk alerts ⬜ · FO everything ⬜ · forecast/risk core ⬜ · sector-specific risk 🔶 (captured, not yet scored in UI) · climate+market ⬜ · dashboard ⬜.

**Suggested build order:** C2 fixtures → B3 forecast view (the headline "wow") → B4 risk panel → B1 portfolio → B5 dashboard → B2 profile → A2–A4 Saheli surfaces. (Forecast + risk first because they *are* the problem statement.)

---

## 10. Constraints & non-negotiables (from the PDF)

- **Mock data only** — everything simulated; label demos "सभी आँकड़े काल्पनिक हैं · all data is illustrative" (already on the Saheli caption).
- **Offline / low-network** — self-contained HTML, cached/precomputed forecasts, no runtime network dependency for core flows. (Google Fonts is the only external fetch today; inline or self-host if truly offline is required.)
- **No sensitive personal data** — UPI = **aggregated proxies** only (§7.4); no counterparty names/numbers stored. Consent is explicit and revocable in-app.
- **Multilingual** — Hindi + English shipped; मराठी · বাংলা · తెలుగు · தமிழ் queued ("जल्द · soon").

---

## 11. File & naming conventions

- **Builds:** `kebab-case.html`, one self-contained file each (inline CSS/JS, SVG data-URIs). **Design-canvas sources:** `*.dc.html` in the Claude Design project (`_ds` framework).
- **Colors:** only via tokens (§4). No stray hex where a token exists.
- **Strings:** `L(hi, en)` bilingual pattern; currency via `inr(n)`.
- **Motion:** reuse the named keyframe library (§4.6).
- **Data:** conform to §7 schemas; keep fixtures in `data/` and derived from §6.
- **IDs:** enterprises `ENT-000n` · flags `RF-000n` · interview refs `NB-######`.

---

## 12. Glossary (bilingual)

| Hindi | English |
|---|---|
| सहेली | Saheli — the entrepreneur's voice friend |
| सारथी | Saarthi — the field-officer console |
| ऋण / लोन | loan · जमा credit · किश्त EMI |
| आय / खर्च | income / expense · नकदी बफ़र cash buffer |
| जोखिम | risk · निगरानी watch/monitor · चुकौती तत्परता repayment readiness |
| कार्यस्थल | workplace · जियोटैग geotag · संपत्ति assets |
| मुर्गी पालन · पशुपालन · मछली पालन | poultry · dairy · fish farming |

---

## 13. Build / run

```bash
# from repo root
python3 -m http.server 8000      # voice (TTS/STT) needs a real origin + Chrome
# open http://localhost:8000/index.html
```
- **Voice** (Saheli speaks; hold-to-talk) needs a secure origin (localhost is fine) + Chrome; degrades to tap-only elsewhere.
- **Design import:** files sync to the Claude Design project `7fb051c8-2ace-4776-a94e-4e7111887aa8` ("NABARD Microentrepreneur Lending App") via the DesignSync tool.

### Repo today
```
NabArjun/
├─ index.html                     # Saheli capture / voice loan interview  (BUILT)
├─ README.md                      # ← this SSOT
└─ design/
   └─ Saheli Call v2.dc.html      # design-canvas source (reference)
```

---

*Change this doc first, then the code. Keep 🔒 locked, debate 🟡 proposals early — a shared SSOT is what keeps six screens looking like one product.*
