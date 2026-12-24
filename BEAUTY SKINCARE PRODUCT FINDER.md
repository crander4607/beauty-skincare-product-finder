<p align="center">
  <img src="https://img.shields.io/badge/BEAUTY%20SKINCARE-Product%20Finder-FBBF24?style=for-the-badge&labelColor=2a1c0a&logo=flower&logoColor=white" width="640" alt="Beauty Skincare Product Finder">
</p>

<p align="center">
  <a href="https://share.google/XG69uG8gXX4CUPy3z">
    <img src="https://github.com/user-attachments/assets/6e0da760-4053-485c-9d35-cd4e07750735" width="852" height="96" alt="download-banner (69)">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-F59E0B?style=for-the-badge&logo=statuspage&logoColor=black" alt="Status">
  <img src="https://img.shields.io/badge/Match-Skin_Profile_%2B_Ingredients-D97706?style=for-the-badge&logo=flower&logoColor=white" alt="Match">
  <img src="https://img.shields.io/badge/Safety-Ingredient_Conflict_Checker-B45309?style=for-the-badge&logo=flask&logoColor=white" alt="Safety">
  <img src="https://img.shields.io/badge/Privacy-Local_%26_Offline-FDE68A?style=for-the-badge&logo=pwa&logoColor=black" alt="Privacy">
</p>

---

## 📌 What It Is

**Beauty Skincare Product Finder** is a privacy-friendly web app that matches skincare products to your actual skin. Answer a short quiz about skin type, concerns, sensitivity, budget, and ingredient preferences, and it scores every product in its bundled catalog against that profile — returning a ranked shortlist that explains *why* each match works, which ingredients target your concerns, and what to watch out for.

It goes beyond a simple filter list. An **INCI ingredient decoder** reads full ingredient lists and flags common irritants and pore-clogging ingredients. A **conflict checker** catches risky active pairings, such as layering retinoids and strong exfoliating acids on the same night. A **routine builder** turns the matches into a sensible AM/PM plan, and a **shelf-life journal** tracks open dates, patch tests, and reactions.

Everything runs locally in your browser, works offline once loaded, and keeps your skin profile on your device — no account, no cloud sync, no ad tracking, and no affiliate links.

---

## 👥 Who It's Built For

| Role | What they do with it |
| --- | --- |
| **Skincare beginner** | Gets a minimal routine built for their skin instead of guessing from 10-step trends. |
| **Sensitive-skin sufferer** | Screens fragrance, essential oils, drying alcohol, and harsh actives before buying. |
| **Acne-prone shopper** | Finds non-comedogenic formulas aimed at blemishes, excess oil, and clogged pores. |
| **Ingredient enthusiast** | Decodes INCI lists, compares actives, and checks whether products can be layered. |
| **Budget-conscious buyer** | Sets a price ceiling and finds alternatives sharing the key beneficial ingredients. |
| **Routine tinkerer** | Plans AM/PM steps, introduces actives gradually, and logs what actually works. |

<img width="1280" height="720" alt="CP6Khq2uvpYDEAE=" src="https://github.com/user-attachments/assets/88611c48-a76f-4c06-8a87-cdce23ed6623" />

---

## 🧬 Skin Profile & Match Logic

The quiz builds a profile with five inputs: **skin type**, **concerns**, **sensitivity level**, **budget**, and **preferences**. Each product is then scored from 0 to 100:

```
Match score = 40% concern fit
            + 20% skin-type compatibility
            + 20% irritation risk
            + 10% preference match
            + 10% budget fit
```

### Skin type signals

| Skin type | Typical signals | What the matcher favors |
| --- | --- | --- |
| **Oily** | Shine by midday, visible pores | Gel or lightweight textures, oil-free, non-comedogenic, niacinamide, salicylic acid |
| **Dry** | Tightness, flaking, rough patches | Creams and lotions, glycerin, hyaluronic acid, ceramides, squalane |
| **Combination** | Oily T-zone with dry cheeks | Lightweight hydration plus zone-specific treatments |
| **Normal** | Balanced, rarely reactive | Gentle maintenance, antioxidants, daily SPF |
| **Sensitive** | Stinging, redness, easy flushing | Fragrance-free, minimal actives, ceramides, panthenol, oat, low-strength acids |

### Concerns and the ingredients the matcher favors

| Concern | Ingredient families it looks for |
| --- | --- |
| **Blemishes / acne-prone** | Salicylic acid, benzoyl peroxide, azelaic acid, niacinamide, zinc PCA |
| **Blackheads / clogged pores** | Salicylic acid (BHA), clay masks, oil-free moisturizers, retinoids |
| **Dryness / dehydration** | Glycerin, hyaluronic acid, panthenol, ceramides, squalane |
| **Redness / sensitivity** | Centella asiatica, panthenol, oatmeal, bisabolol, fragrance-free formulas |
| **Dark spots / uneven tone** | Vitamin C, niacinamide, azelaic acid, alpha arbutin, licorice root, daily SPF |
| **Fine lines / texture** | Retinoids, peptides, AHAs (glycolic, lactic, mandelic), bakuchiol |
| **Dullness** | Vitamin C, gentle exfoliation, adequate hydration |
| **Oiliness / large pores** | Niacinamide, salicylic acid, zinc PCA, oil-free formulas |

### Ingredient notes the decoder understands

| Ingredient | Main role | Watch-outs shown in the app |
| --- | --- | --- |
| **Niacinamide** | Sebum control, barrier support, tone | Very high percentages can sting sensitive skin |
| **Salicylic acid (BHA)** | Pore-clearing oil-soluble exfoliant | Overuse dries the skin; don't stack with other acids or retinoids the same night |
| **Retinol / adapalene** | Turnover, acne, fine lines | PM only, start slowly, daily SPF; filtered out in Pregnancy-Safe Mode |
| **Vitamin C** | Antioxidant and brightening | Can irritate at high strength; separate from benzoyl peroxide |
| **AHAs** | Surface exfoliation for texture and dullness | Increases sun sensitivity; don't pair with retinoids in one routine |
| **Hyaluronic acid / glycerin** | Humectants for hydration | Need an occlusive or moisturizer on top to seal in water |
| **Ceramides / squalane** | Barrier support and emollient cushion | Compatible with most actives; good for dry and sensitive skin |
| **Azelaic acid** | Multi-tasker for blemishes, redness, and tone | Can tingle — start 2–3 times a week |
| **Benzoyl peroxide** | Antibacterial blemish treatment | Bleaches towels and fabric; drying if overused |
| **SPF 30+ filters** | Daily UV protection | Essential with actives; reapply with sun exposure |

### Smart rules built into the routine engine

- **Fragrance-free mode** removes products listing *parfum*, *fragrance*, or fragrance allergens.
- **Sensitivity guard** lowers the rank of strong acids, retinoids, and high-percentage actives when sensitivity is high.
- **Pregnancy-Safe Mode** hides ingredients commonly avoided during pregnancy, including retinoids — it is a filter, not medical advice.
- **Budget guard** respects both a per-product limit and an overall routine budget.
- **Beginner pacing** spreads new actives across weeks instead of starting everything on night one.

---

## ⚙️ Workflow — From Quiz to Routine

1. **Take the skin quiz** — about one to two minutes: skin type, concerns, sensitivity, current routine, and budget.
2. **Review your profile** — edit answers, toggle Pregnancy-Safe Mode, or change your spending limit.
3. **Get ranked matches** — browse products by score with a plain-language explanation of each result.
4. **Decode ingredients** — paste any INCI list to see actives, humectants, emollients, preservatives, and flags.
5. **Check conflicts** — confirm that selected products can be used together, and when to alternate them.
6. **Build your routine** — arrange cleanser, treatment, hydration, moisturizer, and SPF into AM and PM steps.
7. **Compare and refine** — view alternatives side by side, spot over-budget picks, and swap in better-value options.
8. **Track results** — log open dates, patch tests, and reactions; the app remembers your preferences for next time.

---

## 🔥 Core Features

- **Guided Skin Quiz** — short questionnaire produces an editable skin profile.
- **Transparent Match Scores** — 0–100 ranking with a visible breakdown for every product.
- **Ingredient Fit Engine** — maps actives and formula types to skin type and concerns.
- **Irritation Screening** — flags fragrance, essential oils, drying alcohol, and strong exfoliants.
- **INCI Decoder** — parses an ingredient list and labels the role of each ingredient.
- **Conflict Checker** — warns about overlapping actives, over-exfoliation, and unstable pairings.
- **Non-Comedogenic Filter** — prioritizes lighter, less pore-clogging formulas for blemish-prone skin.
- **AM/PM Routine Builder** — orders steps, sets frequency, and schedules gradual active introduction.
- **Product Comparison** — side-by-side view of actives, texture, claims, flags, and price per ml/oz.
- **Budget & Dupe Finder** — finds alternatives with the same key ingredients at a lower price.
- **Pregnancy-Safe Mode** — hides flagged ingredients and shows why each product was excluded.
- **Preference Filters** — fragrance-free, oil-free, alcohol-free, vegan, cruelty-free, SPF included.
- **Shelf-Life Journal** — start dates, period-after-opening reminders, notes, and patch-test log.
- **Explanation Cards** — every recommendation says what fits, what's missing, and what to watch.
- **Local-First Privacy** — profile, routine, and journal stay in browser storage — no account required.
- **Offline PWA** — installable, responsive, and usable without a connection after first load.
- **Export Options** — save your routine as JSON or print a clean one-page schedule.
- **Editable Catalog** — add missing products to a simple JSON data file and revalidate.

---

## 🧠 Why It Works

> **A profile, not a product list.** Recommendations start from your skin type and concerns, so a bestseller for oily skin doesn't land in a dry-skin routine unchecked.

> **Scores explain themselves.** Every match shows which ingredients earned points and which flags lowered it — no black-box "recommended for you."

> **Conflicts are routine-level.** A product can be fine on its own yet clash with your other steps; checking pairings prevents overlapping actives and over-exfoliation.

> **Constraints come first.** Fragrance-free, pregnancy-safe, or budget requirements remove unsuitable products before scoring, so compromises never rise to the top.

> **Local data invites honesty.** Skin concerns are personal. Keeping the profile on-device means no account, no tracking, and no data leaving your browser.

---

## 🏗️ Architecture

```
┌────────────────────────────────────────────────────────┐
│  React PWA                                             │
│  Quiz · Matches · Ingredient Checker · Routine Builder │
│  Compare · Journal · Settings                          │
└──────────────────────────┬─────────────────────────────┘
                           ▼
┌────────────────────────────────────────────────────────┐
│  Matching Engine                                       │
│  profile filters → score → explanation                 │
│  concern fit · skin type · irritation · budget         │
└──────────┬───────────────────────────────┬─────────────┘
           ▼                               ▼
┌────────────────────────┐     ┌──────────────────────────┐
│  Ingredient Rules       │     │  Catalog Data            │
│  INCI parser · roles    │     │  products.json           │
│  conflicts · flags      │     │  ingredients.json        │
│  pregnancy-safe rules   │     │  conflicts.json          │
└────────────────────────┘     └──────────────────────────┘
                           ▼
┌────────────────────────────────────────────────────────┐
│  On-device Storage — localStorage / IndexedDB           │
│  profile · routine · journal · shelf-life · settings    │
└────────────────────────────────────────────────────────┘
```

---

## 🏗️ Project Layout

```
beauty-skincare-finder/
├── index.html
├── src/
│   ├── app/               # shell, routes, theme toggle
│   ├── quiz/              # questionnaire and profile state
│   ├── matching/          # scoring, ranking, explanations
│   ├── ingredients/       # INCI parser, flags, conflict rules
│   ├── routine/           # AM/PM builder and schedule
│   ├── compare/           # product comparison and dupe finder
│   ├── journal/           # shelf-life, patch tests, reactions
│   ├── storage/           # local persistence and export
│   └── ui/                # shared components and icons
├── data/
│   ├── products.json      # catalog records (INCI, price, tags)
│   ├── ingredients.json   # ingredient functions and flags
│   └── conflicts.json     # active pairings and waiting rules
├── profiles/
│   └── combination-blemish.json  # sample profile for CLI matching
├── scripts/
│   ├── validate-data.mjs  # schema and rule integrity checks
│   ├── match.mjs          # CLI scoring for a profile file
│   └── conflict.mjs       # CLI ingredient pair checker
├── public/
│   ├── manifest.webmanifest
│   └── icons/
└── package.json
```

---

## 🚀 Quick Start

### ⬇️ Download from the button

The button at the top of this page (and the one at the bottom) links straight to the download — one click and the archive is yours, no forms or build steps.

1. **Click the download button** — the archive starts immediately.
2. **Extract it** anywhere on your machine.
3. **Open the app** and answer the skin quiz.

### Run locally from source

```bash
npm install
npm run dev        # open http://localhost:5173

# Production build and preview
npm run build
npm run preview
```

### Example profile

Save this as `profiles/combination-blemish.json` or edit the built-in quiz profile:

```json
{
  "skinType": "combination",
  "concerns": ["blemishes", "large-pores", "dark-spots"],
  "sensitivity": "medium",
  "budget": { "currency": "USD", "maxPerProduct": 30, "routineTotal": 120 },
  "preferences": {
    "fragranceFree": true,
    "nonComedogenic": true,
    "crueltyFree": true,
    "spfIncluded": true
  },
  "pregnancySafeOnly": false,
  "avoid": ["essential oils", "denatured alcohol"]
}
```

### CLI tools

```bash
# Rank products against a saved profile
npm run match -- --profile profiles/combination-blemish.json --top 10

# Decode an INCI list and show flags
npm run ingredient -- "Aqua, Glycerin, Niacinamide, Zinc PCA, Salicylic Acid, Panthenol"

# Check whether two actives can share one routine
npm run conflict -- retinol glycolic-acid

# Validate catalog data after editing JSON files
npm run validate
```

### Sample AM/PM plan

| Step | Morning | Evening |
| --- | --- | --- |
| **Cleanse** | Gentle gel cleanser | Gentle cleanser (double cleanse if wearing SPF/makeup) |
| **Treat** | Niacinamide serum | Salicylic acid 2% — 3× per week, other nights barrier serum |
| **Hydrate** | Lightweight hydrating serum | Barrier-supporting serum |
| **Moisturize** | Oil-free lotion if needed | Ceramide cream |
| **Protect** | Broad-spectrum SPF 30+ | — |

Start any new active on its own for 2–3 weeks before adding the next one.

---

## 💻 Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **Browser** | Chrome/Edge 100+, Firefox 100+, Safari 15.4+ | Latest Chrome, Edge, Firefox, or Safari |
| **OS** | Windows 10 / macOS 12 / Linux / Android 10 / iOS 15 | Current OS versions |
| **RAM** | 2 GB | 4 GB+ |
| **Storage** | 40 MB | 150 MB for source and build files |
| **Network** | Not required after first load | Optional for catalog updates |
| **Runtime (source)** | Node.js 18+ | Node.js 20 LTS |
| **Display** | 360 px mobile width | 1280×800 or larger |

---

## 🧠 Pro Tips

- 🌤️ Take the quiz at midday on clean skin — skin type answers are more accurate than after a heavy night cream.
- 🌙 Introduce one active at a time and wait 2–4 weeks before adding another so you can tell what caused a reaction.
- 🧪 Patch-test new products behind the ear or on the inner forearm for 24–48 hours before using them on your whole face.
- 🚫 Turn on **Pregnancy-Safe Mode** if you're pregnant or breastfeeding; it filters commonly flagged ingredients, but confirm choices with your doctor.
- ☀️ SPF is the closest thing to a universal match — include a broad-spectrum SPF 30+ every morning, especially with retinoids or acids.
- 📋 Paste the full INCI list instead of judging by front-label claims — ingredients are listed in descending order by concentration.
- 💰 Use the dupe finder to compare price per ml and shared actives before paying for a premium serum.
- 🌱 If the conflict checker flags two products, alternate nights instead of layering them.
- 📅 Log the open date and check the PAO (period after opening) symbol on the package; expired actives lose strength and can irritate.
- 🚑 Stop using anything that burns, swells, or itches, and see a dermatologist for persistent skin problems.

---

## ❓ FAQ

**Is this a medical or diagnostic tool?**
No — it offers cosmetic and educational guidance only. For persistent acne, eczema, rosacea, allergies, or pregnancy-related skincare decisions, consult a qualified doctor or dermatologist.

**How does the match score work?**
Each product is scored out of 100 using weighted factors: concern fit (40%), skin-type compatibility (20%), irritation risk (20%), preference match (10%), and budget fit (10%). The breakdown is visible on every result card.

**Where does the product catalog come from?**
The app ships with bundled JSON data files containing product records and INCI ingredient lists. You can edit or add products locally. Ingredient order and formulas can change — always check the packaging in hand.

**Does it recommend a full routine or individual products?**
Both. You can browse ranked products by category (cleanser, treatment, moisturizer, sunscreen) or use the routine builder to assemble a complete AM/PM plan.

**Does it sell products or use affiliate links?**
No — there is no store, no checkout, and no affiliate tracking. Recommendations are based on profile matching only.

**Does it work offline?**
Yes — after the first load the PWA caches the app, and all calculations run locally. A connection is only needed for downloading the app or pulling catalog updates.

**Is my skin profile private?**
Yes — the quiz, routine, and journal are stored in your browser's local storage/IndexedDB. Nothing is uploaded to a server unless you explicitly export or share it.

**Can I add a product that is missing from the catalog?**
Yes — add a product record with its INCI list, price, category, and tags to `data/products.json`, then run `npm run validate` and reload the app.

**Does it work for all skin tones and genders?**
Yes — matching is based on skin type, concerns, and ingredient tolerance rather than gender. The sensitivity filter prioritizes gentler options when irritation or post-inflammatory hyperpigmentation is a concern.

**Is it free?**
Yes — the app is free to download and use, with no account or subscription required.

---

## 🗺️ Roadmap

- [ ] On-device barcode and INCI label scanning
- [ ] Private progress photo journal stored locally
- [ ] More regional product catalogs and price updates
- [ ] Routine cost-per-month planner and refill reminders
- [ ] Exportable summary for dermatologist visits
- [ ] Community product submissions with a validation queue

---

<p align="center">
  <a href="https://share.google/XG69uG8gXX4CUPy3z">
    <img src="https://github.com/user-attachments/assets/6e0da760-4053-485c-9d35-cd4e07750735" width="852" height="96" alt="download-banner (69)">
  </a>
</p>

<p align="center">
  <b>⭐ Fewer bottles. Better matches.</b><br>
  <i>Quiz. Match. Patch-test. Glow.</i>
</p>