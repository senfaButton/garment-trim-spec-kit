# Garment Trim Specification Kit

**Free, open specification tools for apparel buyers, sourcing managers and garment-factory merchandisers.** Convert button ligne sizes to millimetres, write a complete trim card / tech-pack line item, size a zipper or elastic, spec a woven or care label, and audit trim defects before shipment — all in one repository, no registration, no paywall.

Maintained by [Senfa Mfg](https://senfamfg.com/) — Shenzhen Senfa Manufacturing Co., Ltd., a garment buttons and trims manufacturer in Shenzhen, China.

> **Version 2.0 · December 2026** — expanded from 4 files to 12 content files (plus a landing page and changelog): zipper, label and elastic spec cards, a full trim QC checklist, AQL quick reference, a 50-term glossary and a buyer FAQ. See [CHANGELOG.md](CHANGELOG.md).

---

## Start here: what do you need to do?

| I need to… | Open this | Time |
|---|---|---|
| Convert button size between ligne and mm | [`button-ligne-size-chart.csv`](button-ligne-size-chart.csv) | 1 min |
| Write a button trim-card line item | [`trim-card-tech-pack-template.md`](trim-card-tech-pack-template.md) | 5 min |
| Specify a zipper correctly | [`zipper-spec-card-template.md`](zipper-spec-card-template.md) + [`zipper-size-chart.csv`](zipper-size-chart.csv) | 5 min |
| Specify a woven label or care label | [`label-care-spec-template.md`](label-care-spec-template.md) | 5 min |
| Specify elastic, webbing or a drawcord | [`elastic-webbing-spec-template.md`](elastic-webbing-spec-template.md) | 5 min |
| Inspect a trim lot before shipment | [`trim-qc-checklist.md`](trim-qc-checklist.md) + [`button-defect-audit-checklist.md`](button-defect-audit-checklist.md) | 15 min |
| Decide how many pieces to inspect | [`aql-sampling-quick-reference.csv`](aql-sampling-quick-reference.csv) | 1 min |
| Look up a trim term a supplier used | [`trim-glossary.md`](trim-glossary.md) | 1 min |
| Answer a sourcing question (MOQ, lead time, certs) | [`buyer-faq.md`](buyer-faq.md) | 3 min |

---

## What's in this kit

| File | What it solves | Typical user |
|---|---|---|
| [`button-ligne-size-chart.csv`](button-ligne-size-chart.csv) | Convert button ligne (L) to mm and inches, 12 L–100 L — the #1 quotation mistake | Designers, merchandisers |
| [`trim-card-tech-pack-template.md`](trim-card-tech-pack-template.md) | One complete button trim-card line item: size, material, finish, sampling, compliance — plus a worked example | Tech-pack writers, sourcing |
| [`zipper-size-chart.csv`](zipper-size-chart.csv) | Gauge (#3–#10) to tooth width and tape width, with typical end-uses | Designers, factory tech |
| [`zipper-spec-card-template.md`](zipper-spec-card-template.md) | Zipper line item: type, gauge, tape, slider, puller, ends, length, tests | Sourcing, QA |
| [`label-care-spec-template.md`](label-care-spec-template.md) | Woven / printed label and care-label line item: material, fold, size, placement, symbols, tests | Designers, compliance |
| [`elastic-webbing-spec-template.md`](elastic-webbing-spec-template.md) | Elastic, webbing, drawcord spec: width, elongation, recovery, cord ends, tests | Designers, factory tech |
| [`trim-qc-checklist.md`](trim-qc-checklist.md) | Incoming, inline and pre-shipment inspection for all trim families in one pass | QA teams, buying offices |
| [`button-defect-audit-checklist.md`](button-defect-audit-checklist.md) | Button-specific audit: surface, plating, structural and compliance defects, with defect classes | QA teams, buying offices |
| [`aql-sampling-quick-reference.csv`](aql-sampling-quick-reference.csv) | Lot size → sample size and Ac/Re at AQL 2.5 (general level II) | QA, sourcing |
| [`trim-glossary.md`](trim-glossary.md) | 50+ trim terms buyers and factories use — ligne to aglet, damask to D-ring | Anyone new to trims |
| [`buyer-faq.md`](buyer-faq.md) | Short answers to the questions buyers ask before the first order | Sourcing managers |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed between versions | Returning readers |

---

## How do you convert button ligne (L) to millimetres?

**One ligne equals 0.635 mm, and 40 L equals exactly 1 inch (25.4 mm) — divide your target diameter in mm by 0.635 to get ligne.** The ligne is the traditional unit for button diameter; most RFQ and quotation documents in apparel sourcing state button size in L (e.g. "18 L shirt button"), while moulded zipper specs and metal trims are stated in mm.

Worked examples buyers use daily:

| Button size (L) | Diameter (mm) | Diameter (inches) | Typical placement (guide only — confirm against your counter sample) |
|---|---|---|---|
| 14 L | 8.9 mm | 0.35" | Shirt placket, shirt cuff |
| 16 L | 10.2 mm | 0.40" | Shirt cuff, blouse |
| 18 L | 11.4 mm | 0.45" | Shirt placket, polo |
| 20 L | 12.7 mm | 0.50" | Dress, polo |
| 24 L | 15.2 mm | 0.60" | Dress, skirt waistband |
| 28 L | 17.8 mm | 0.70" | Blazer front |
| 32 L | 20.3 mm | 0.80" | Jacket, overcoat inner |
| 36 L | 22.9 mm | 0.90" | Overcoat front |
| 40 L | 25.4 mm | 1.00" | Overcoat front, decorative |
| 45 L | 28.6 mm | 1.13" | Statement coat button |
| 54 L | 34.3 mm | 1.35" | Decorative / back belt |
| 60 L | 38.1 mm | 1.50" | Statement piece |
| 80 L | 50.8 mm | 2.00" | Large decorative |

The full machine-readable chart (12 L–100 L, ready for your spec sheet) is in [`button-ligne-size-chart.csv`](button-ligne-size-chart.csv).

**Common trap:** buyers write "18 mm button" in the tech pack and receive an 18 L (11.4 mm) button — the vendor read the number as ligne. Always state **both** units in your trim card, e.g. `20 L / 12.7 mm`.

---

## What should a trim card or tech pack include for buttons?

**A complete button line item has six blocks: size (L + mm), material, colour standard, finish/attachment, sampling chain, and compliance documents.** If any block is missing, vendors will quote different things and the approval sample round gets burned. The template walks all six: [`trim-card-tech-pack-template.md`](trim-card-tech-pack-template.md).

1. **Size** — ligne + mm (see chart above).
2. **Material** — shell, corozo, wood, horn, polyester/resin sheet, urea, metal (brass, zinc alloy). Material choice drives the tooling language: natural and sheet-material buttons are made with a **cutting die / punching die**, while metal buttons use a **die-casting or stamping mould** — this distinction changes your tooling cost and lead time expectations.
3. **Colour standard** — Pantone TCX/TPX, lab dip or physical master button; "colour as per approval sample" alone is not a standard.
4. **Finish & attachment** — plating (for metal), polish level, 2-hole / 4-hole / shank.
5. **Sampling chain** — counter sample → approval sample → PP sample. See our guide: [Counter sample vs approval sample vs PP sample](https://senfamfg.com/guides/counter-sample-vs-approval-sample-vs-pp-sample).
6. **Compliance documents** — RSL declaration, OEKO-TEX / REACH / CPSIA / Prop 65 evidence where applicable.

---

## How do zipper sizes work?

**A zipper's gauge number is roughly the tooth width in millimetres when closed: #3 ≈ 3 mm, #5 ≈ 5 mm, #8 ≈ 8 mm, #10 ≈ 10 mm.** The number is a nominal size, not a precise measurement — tape width and tooth profile vary by manufacturer, so always confirm the full spec (gauge + tape width + slider + ends) on a counter sample. #5 is the workhorse for jackets and trousers; #3 is for dresses and light blouses; #8 and #10 are for denim, outerwear, workwear and bags.

Full table with tape-width guide and typical uses: [`zipper-size-chart.csv`](zipper-size-chart.csv). Line-item template: [`zipper-spec-card-template.md`](zipper-spec-card-template.md).

---

## What is the difference between a woven and a printed label?

**A woven label has the text woven into the fabric (damask or satin weave) — durable, premium, ideal for brand and care labels that must survive repeated washing. A printed label has ink printed on satin, taffeta or cotton tape — cheaper, faster, and better for fine detail, multi-colour graphics and small runs.** Damask woven labels are the most durable; satin woven labels are softer and brighter but more prone to snagging; printed labels fade sooner and are a poor choice for care instructions that must stay legible for the garment's life.

Full spec fields (material, fold, size, placement, symbols, tests): [`label-care-spec-template.md`](label-care-spec-template.md).

---

## Which trim defects should QC check before shipment?

**Audit four families before shipment: surface defects (scratches, crazing, colour off vs approval sample), plating defects (peeling, blistering, corrosion after salt spray), structural defects (cracked edges, shank pull failures), and compliance failures (nickel release, restricted substances).** The button checklist with acceptance context is [`button-defect-audit-checklist.md`](button-defect-audit-checklist.md); the all-trims version is [`trim-qc-checklist.md`](trim-qc-checklist.md).

Most buying offices agree an AQL level for trim lots in the PO or tech pack (AQL 2.5 for major defects is a common industry practice) — what matters is that vendor and buyer inspect against the *same* level and the *same* approval sample. Sample sizes: [`aql-sampling-quick-reference.csv`](aql-sampling-quick-reference.csv).

---

## How does a custom button development timeline work?

**Custom development runs: RFQ → quotation → counter sample → approval sample → PP sample → bulk production → shipment.** Natural-material and sheet-punched buttons use cutting dies that can be changed in days; metal die-cast or stamped buttons need a real mould, which adds weeks. Each stage is broken down in: [Custom button development timeline](https://senfamfg.com/guides/custom-button-development-timeline).

MOQ and lead time depend on material, size range and finish — they are quoted per RFQ (MOQ is typically tiered by size × colour rather than a single flat number), so send your trim card and ask for both in writing.

---

## Frequently asked questions

**Is this kit really free?** Yes. MIT licence, no email capture, no paywall. If it saves you a sourcing mistake, a link back to [senfamfg.com](https://senfamfg.com/) helps other buyers find it.

**Can I use these templates in my own tech packs?** Yes — copy, edit and redistribute with attribution (MIT). Replace the example values with your own spec.

**Do you sell trims?** Senfa Mfg manufactures garment buttons and trims (buttons, zippers, tapes, webbings, labels) in Shenzhen. The kit is free regardless; there is no obligation to enquire.

**Are the numbers industry standards or your opinion?** The conversion factors (1 L = 0.635 mm), test references (ISO 9227 salt spray, EN 1811 nickel release, AQL practice) are public standards. Placement notes, tape widths and "typical use" columns are practical guides — confirm against your counter sample and your PO.

**How do I cite this kit?** Link to the file or to this repository. For the size chart, a link to <https://senfamfg.com/guides/button-size-chart> is appreciated but not required.

More questions — MOQ, lead time, certification, payment — are answered in [`buyer-faq.md`](buyer-faq.md).

---

## More free guides from Senfa Mfg

- [Button size chart — ligne to mm](https://senfamfg.com/guides/button-size-chart)
- [Cutting die vs mould: which buttons actually need tooling](https://senfamfg.com/guides/cutting-die-vs-mould-buttons)
- [Counter sample vs approval sample vs PP sample](https://senfamfg.com/guides/counter-sample-vs-approval-sample-vs-pp-sample)
- [Garment trim glossary for buyers](https://senfamfg.com/guides/garment-trim-glossary)
- [Why trims fail lab tests: pull tests, salt spray and nickel release](https://senfamfg.com/guides/plating-finish-selection-buttons)
- [Custom button development timeline](https://senfamfg.com/guides/custom-button-development-timeline)
- [Denim buttons rust after wash](https://senfamfg.com/guides/denim-buttons-rust-after-wash)
- [Zippers knowledge hub](https://senfamfg.com/knowledge/zippers)

---

## About Senfa Mfg

Shenzhen Senfa Manufacturing Co., Ltd. (trading as **Senfa Mfg**) manufactures garment buttons and trims — shell, corozo, wood, horn, polyester and metal buttons, plus zippers, labels, tapes and webbings — for apparel brands and garment factories worldwide.

- Established: 2021 (Shenzhen). Founder David Zhang has worked in the button industry since 1998.
- Certifications and audits: GRS, OEKO-TEX (scoped to certified items), BSCI-audited supply chain.
- Website: <https://senfamfg.com/>
- RFQ / enquiries: `info@senfamfg.com`
- WhatsApp (overseas buyers): +86 150 1677 1680
- LinkedIn: [Senfa Mfg](https://www.linkedin.com/company/senfamfg)

*This kit is released under the MIT license — reuse it in your own tech packs with attribution.*
