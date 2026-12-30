# Trim Card / Tech Pack Line-Item Template — Buttons

Copy this template into your tech pack, one block per button position. A complete line item has **six blocks** — if any is blank, vendors quote different things and your approval-sample round gets burned. State both units for size (L + mm); never one alone.

**Why it pays:** a complete trim card gets comparable quotations on the first round, cuts one sample cycle (typically 1–2 weeks), and becomes the reference QC inspects against. A missing block usually costs more time than filling it in.

---

## 1. Identification

| Field | Fill in |
|---|---|
| Style ref / PO no. | |
| Trim position | e.g. front placket, cuff, sleeve, back belt |
| Qty per garment | |
| Vendor / nominated supplier | |
| Garment category | e.g. woven shirt, denim jacket, knit polo, childrenswear |
| Target market | e.g. EU, US, UK — drives compliance documents |

## 2. Size — always BOTH units

| Field | Fill in |
|---|---|
| Size in ligne | e.g. 20 L |
| Size in mm | e.g. 12.7 mm (L × 0.635) |
| Tolerance | e.g. ±0.2 mm on diameter |
| Thickness (if critical) | mm |
| Conversion ref | `button-ligne-size-chart.csv` in this repo |

## 3. Material & construction

| Field | Fill in |
|---|---|
| Material | shell / corozo / wood / horn / polyester-resin sheet / urea / metal (brass, zinc alloy) |
| Construction | 2-hole / 4-hole / shank / sew-through / snap |
| Hole count & spacing | e.g. 4-hole, 1.5 mm holes, 3.2 mm pitch |
| Tooling note | natural & sheet-material buttons: **cutting die / punching die**; metal buttons: **die-casting or stamping mould** |
| Edge treatment | rimmed / bevelled / raw |
| Surface finish | polished / matte / laser logo / engraved / plated (specify colour e.g. light gold, gunmetal) |

> Why tooling language matters: cutting dies for natural and sheet-punched buttons can be changed in days and cost little; a die-cast metal mould is real tooling with weeks of lead time. Using "mould" for a shell button in an RFQ signals inexperience and skews quotations.

## 4. Colour standard

| Field | Fill in |
|---|---|
| Pantone ref | TCX / TPX code |
| Physical standard | master button / lab dip ref no. |
| Tolerance | e.g. greyscale 4–5 / vendor-quoted tolerance |
| Light source for approval | D65 |

"Colour as per approval sample" alone is **not** a standard — pin a Pantone code or a retained master button.

## 5. Sampling chain

| Stage | What it proves | Who keeps it |
|---|---|---|
| Counter sample | vendor's answer to your spec | buyer |
| Approval sample | agreed reference for bulk | **both — seal one each side** |
| PP sample | bulk-line proof before mass production | buyer signs off |

Full guide: [Counter sample vs approval sample vs PP sample](https://senfamfg.com/guides/counter-sample-vs-approval-sample-vs-pp-sample)

## 6. Compliance documents — request with the quotation, not after shipment

| Document | When to require |
|---|---|
| RSL declaration | every order |
| OEKO-TEX / REACH evidence | EU-bound goods |
| CPSIA / Prop 65 evidence | US-bound goods |
| Nickel release (EN 1811) | metal buttons near skin |
| Colourfastness / wash test report | where the button sits next to light fabric or is washed frequently |

## Commercial block (vendor fills per RFQ)

| Field | |
|---|---|
| Quotation ref / Incoterms (e.g. FOB) | |
| MOQ per colour / size | *quoted per RFQ — typically tiered by size × colour* |
| Lead time — sampling / bulk | *quoted per RFQ* |
| Payment terms | |
| Packaging | e.g. polybag per colour, carton count, label format |

## 7. Worked example (reference only — replace with your spec)

| Field | Example value |
|---|---|
| Style ref / position | SH-204 / front placket |
| Size | 18 L / 11.4 mm |
| Material / construction | polyester-resin sheet, 4-hole, rimmed edge, polished |
| Colour standard | Pantone 19-4025 TCX, master button ref MB-118, D65 |
| Tooling | cutting die (no mould) |
| Sampling | counter sample due 7 days; approval sample sealed both sides |
| Compliance | RSL declaration; OEKO-TEX evidence for EU |
| MOQ / lead time | per RFQ (tiered by size × colour) |

## Five RFQ mistakes that cost a sample round

1. **"18 mm button"** instead of `18 L / 11.4 mm` — the vendor may read 18 L.
2. **No Pantone or master button** — "as per sample" means two people remember two colours.
3. **Wrong tooling word** — "mould" for a shell button inflates the quote and the lead time.
4. **Compliance asked after shipment** — RSL / nickel / OEKO-TEX evidence should be on the quotation.
5. **No sealed approval sample** — if only one side keeps it, bulk disputes have no referee.

---

*Template maintained by [Senfa Mfg](https://senfamfg.com/) — garment buttons & trims, Shenzhen, China. Free to reuse with attribution. More guides: [button size chart](https://senfamfg.com/guides/button-size-chart) · [cutting die vs mould](https://senfamfg.com/guides/cutting-die-vs-mould-buttons) · [custom development timeline](https://senfamfg.com/guides/custom-button-development-timeline).*
