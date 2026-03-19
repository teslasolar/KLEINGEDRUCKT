# PROJEKT KLEINGEDRUCKT

**Sub-$1000 Micro-Resolution 3D Printing**

*"Alex said he's sitting on a fence. Thomas said hold my resin."*

---

## 1. The Resolution Landscape

| Technology | XY Resolution | Cost | Who Uses It |
|---|---|---|---|
| FDM (your Ender 3) | 100–400 µm | $200–500 | Everyone |
| LCD/MSLA (consumer) | 18–50 µm | $150–600 | Jewelry, dental, minis |
| DLP (prosumer) | 25–75 µm | $500–3,000 | Engineering prototyping |
| DLP + optics (lab) | 1–10 µm | $2,000–15,000 | Research labs |
| Micro-SLA (PµSL) | 0.5–5 µm | $10,000–50,000 | Microfluidics |
| Two-photon (2PP) | 0.1–0.5 µm | $100,000+ | Nanoscribe, UpNano |
| Nanoscribe | 0.15–0.5 µm | $300,000+ | Universities |
| Commercial nano | 0.05 µm (50nm) | $250,000+ | nano3Dprint D4200S |
| **THIS PROJECT** | **1–10 µm** | **$400–1,000** | **Your garage** |

**The gap:** consumer printers stop at ~18µm. Lab equipment starts at $10K. Nobody builds the $400–1,000 bridge. We build it three ways.

## 2. Why It's Possible Now

Three things happened that make sub-$1000 micro-printing achievable in 2026:

**First**, LCD/MSLA printers crashed to $150–300. The Elegoo Mars and Anycubic Photon series give you 4K/8K LCD panels with 18–35µm pixels, UV LED backlights, precision Z-axis, and resin vat — all for the cost of a nice dinner. These are complete printing platforms that can be **modified**.

**Second**, microscope objectives became available surplus and on AliExpress for $30–200. A 10X objective (NA 0.28) reduces your effective pixel size by 10x. A $300 printer with 35µm pixels becomes a 3.5µm printer with a $50 objective and a 3D-printed adapter.

**Third**, 405nm laser diodes from Blu-ray drives cost $5. Two-photon polymerization (the $300K Nanoscribe technique) uses a focused laser at half the resin's absorption wavelength. A 405nm diode focused through a microscope objective can achieve two-photon absorption in certain resins at ~800nm effective — you just need enough peak power, which pulsed diodes can provide.

## 3. Three Builds, Three Budgets

### Build A: The Optical Reducer ($400–500)

Simplest approach. Take a consumer LCD printer. Add a microscope objective between the LCD and the resin vat. The objective magnifies the image, but in reverse — it **reduces** the projected pixel size.

| Component | Cost | Source |
|---|---|---|
| Elegoo Mars 4 Ultra (9K LCD) | $220 | Amazon/Elegoo |
| 10X microscope objective (plan) | $50–120 | AliExpress / surplus |
| 3D-printed objective mount | $5 | Print on existing FDM |
| FEP sheet (replacement vat film) | $10 | Amazon |
| Precision resin (high-res capable) | $40/500ml | Anycubic/Siraya |
| Optical alignment jig | $15 | 3D printed + hardware |
| Focus adjustment (micrometer) | $30 | AliExpress |
| UV bandpass filter (optional) | $20 | Thorlabs surplus |
| **TOTAL** | **$390–460** | |

**How it works:**

```
Normal LCD printer:
  LCD panel ──UV light──▶ resin
  pixel = 18─35 µm

Modified:
  LCD panel ──UV light──▶ [10X objective] ──▶ resin
  pixel = 1.8─3.5 µm (10x reduction)

Build volume shrinks proportionally:
  Normal: 218 × 123 mm → Modified: 21.8 × 12.3 mm

You trade build area for resolution.
For micro-parts: this is the correct trade.
```

The 2023 Nature Microsystems paper (Zheng et al.) demonstrated exactly this approach at 1µm resolution using a commercial DLP projector + 10X objective. Their LAMP (Large Area Micro-Printer) system produced centimeter-scale parts with micron-scale features. We're replicating their architecture with consumer hardware.

**Challenges and mitigations:**

| Challenge | Mitigation |
|---|---|
| UV light uniformity | Add diffuser sheet between LED and LCD |
| Objective alignment | Kinematic mount (3-point adjustable) |
| Focus depth | Micrometer-driven Z offset for objective |
| Resin viscosity | Use low-viscosity micro-printing resins |
| Layer adhesion | Reduce layer height to 1–5µm |
| Vat transparency | Quartz glass vat bottom ($30 upgrade) |

### Build B: The Galvo Micro-SLA ($600–800)

Instead of an LCD mask, use a focused laser beam steered by galvanometer mirrors. This is how Formlabs SLA printers work, but we use a tighter focus for higher resolution.

| Component | Cost | Source |
|---|---|---|
| 405nm laser diode (200mW) | $15 | AliExpress/Osram |
| Galvo mirror pair (XY) | $80–150 | AliExpress (ILDA compatible) |
| Galvo driver board | $40–80 | AliExpress |
| 20X microscope objective | $80–150 | AliExpress / surplus |
| ESP32 or STM32 controller | $10 | Standard |
| Stepper motor + leadscrew (Z-axis) | $30 | Standard |
| Resin vat (custom, quartz bottom) | $40 | Quartz glass + 3D print |
| Linear rail (Z) | $20 | AliExpress |
| Power supply + optics mount | $30 | Standard |
| Precision resin | $40/500ml | Anycubic/Siraya |
| **TOTAL** | **$385–565** | |

**How it works:**

```
405nm laser ──▶ galvo mirrors (XY steering)
            ──▶ 20X objective (focus to ~2µm spot)
            ──▶ resin surface

Z-axis lowers build platform.
Galvo traces each layer like a laser printer.

Spot size = laser wavelength / (2 × NA of objective)
         = 0.405µm / (2 × 0.40)
         = 0.51 µm theoretical minimum
         ≈ 2─5 µm practical (accounting for resin scattering)
```

This is micro-SLA. The galvo provides XY, the objective provides focus, the Z-stage provides layer height. Slower than LCD (serial vs parallel exposure) but achieves 2–5µm resolution without exotic components.

### Build C: The Two-Photon Budget Hack ($800–1000)

This is the ambitious one. Two-photon polymerization (2PP) is how Nanoscribe achieves 150nm resolution. The key: a photon at 800nm doesn't have enough energy to cure 405nm resin. But **two** photons at 800nm, arriving simultaneously, combine their energy to equal one 400nm photon. This only happens at the focal point where intensity is highest. Result: curing **only** at the focal point, not above or below. True 3D resolution in all axes.

The trick: you need a pulsed laser (femtosecond or picosecond) to achieve the peak intensity needed for two-photon absorption. Femtosecond lasers cost $50K+. But...

**Budget 2PP approaches:**

- **Option 1: Pulsed 405nm diode** (NOT true 2PP, but enhanced focal curing)
  - Pulsing at high peak power improves focal selectivity
  - Not true two-photon, but exploits nonlinear absorption threshold
  - Resolution: 1–3µm (better than CW, worse than true 2PP)
  - Cost of pulsed driver: $40

- **Option 2: 780nm femtosecond fiber laser** (surplus/used)
  - Used fs fiber lasers appear on eBay/surplus for $500–2000
  - If you find one under $700, this becomes true 2PP
  - Resolution: 0.2–1µm
  - This is the holy grail under $1000

- **Option 3: Gain-switched laser diode at 780nm**
  - Gain-switched diodes produce ~50ps pulses
  - Not femtosecond but enough for some 2PP resins
  - Gain-switched 780nm diode: $30
  - Pulse driver circuit: $50
  - Resolution: 0.5–2µm (partial 2PP)

| Component | Cost | Source |
|---|---|---|
| 780nm gain-switched laser diode | $30 | Thorlabs/DigiKey |
| Pulse driver (50ps capable) | $80 | Custom PCB or eval board |
| Galvo mirror pair | $120 | AliExpress |
| 40X oil immersion objective | $150–250 | AliExpress / surplus |
| XYZ piezo stage (used/surplus) | $150–300 | eBay surplus |
| Controller (STM32 + DAC) | $30 | Standard |
| 2PP-optimized resin | $80/100ml | Nanoscribe IP-Dip compatible |
| Optical mounts and cage system | $60 | Thorlabs surplus |
| Power supply | $30 | Standard |
| **TOTAL** | **$730–980** | |

## 4. Resolution Comparison

| Approach | XY Res | Z Res | Build Area | Cost | Difficulty |
|---|---|---|---|---|---|
| A: Optical | 1.8–3.5µm | 1–5µm | 21×12 mm | $400–500 | Easy |
| B: Galvo | 2–5 µm | 1–5µm | 10×10 mm | $600–800 | Medium |
| C: 2PP | 0.5–2 µm | 0.5–2µm | 5×5 mm (scan) | $800–1K | Hard |
| Consumer | 18–35 µm | 10–50µm | 200×120 mm | $200–500 | Trivial |
| Nanoscribe | 0.15 µm | 0.3µm | unlimited (scan) | $300K | Expert |

Build A gets you **10x better than consumer** for $400.
Build C gets you **within 3x of Nanoscribe** for $1000.
That's a **300x cost reduction**.

## 5. What Can You Print at 1–5µm?

| Application | Feature Size | Which Build |
|---|---|---|
| Microfluidic channels | 10–100µm wide | A or B |
| MEMS prototyping | 5–50µm | A or B |
| Micro-optics (lenses) | 1–10µm | B or C |
| Metamaterial structures | 1–5µm | C |
| Cell scaffolding | 5–20µm | A or B |
| Micro-molds for PDMS | 10–50µm | A |
| Printed electronics test | 2–10µm trace | B or C |
| Educational microscopy | Any | A (cheapest) |
| Diffractive optics | 1–2µm | C |
| Micro-needles | 5–50µm tip | A or B |

## 6. Resin Chemistry Notes

Standard 405nm resins work for Builds A and B. For Build C (2PP), you need resins optimized for two-photon absorption:

| Resin Type | Works With | Notes |
|---|---|---|
| Standard 405nm (Anycubic) | A, B | Cheap, good for micro features >5µm |
| High-res resin (Siraya) | A, B | Lower viscosity, better fine detail |
| PEGDA-based (DIY) | A, B | Lab on Chip 2024 paper formula |
| IP-Dip (Nanoscribe) | C | 2PP optimized, expensive (~$80/100ml) |
| SU-8 (micro photoresist) | B, C | Standard MEMS photoresist, available |
| Custom PEGDA + photoinitiator | C | Published 2PP recipes in literature |
| OrmoComp (micro-optics) | C | Optimized for optical structures |

The Lab on a Chip 2024 paper published a PEGDA-based ink recipe (PLInk) optimized for LCD printing at micro-resolution. Open access. Reproducible at home with standard lab chemicals (~$30 for enough resin to last months).

## 7. Build Order

**PHASE 1 (Week 1–2): Build A — the optical reducer**
- Buy Elegoo Mars 4 Ultra
- Buy 10X objective
- Print mounting adapter on FDM
- Test with standard resin
- Validate resolution with calibration targets
- Cost: ~$400

**PHASE 2 (Week 3–4): Optimize Build A**
- Upgrade to quartz vat bottom
- Add diffuser for UV uniformity
- Try PLInk resin recipe
- Print first microfluidic channel
- Validate with microscope

**PHASE 3 (Month 2): Build B — the galvo micro-SLA**
- Assemble galvo + laser + objective
- Custom controller firmware
- Test XY resolution
- Compare to Build A
- Cost: ~$600 additional

**PHASE 4 (Month 3+): Build C — the 2PP attempt**
- Source gain-switched laser diode
- Build pulse driver
- Test 2PP in commercial IP-Dip resin
- If successful: sub-micron achieved
- If not: gain-switched pulses insufficient, hunt for surplus fs laser
- Cost: ~$800 additional

## 8. References

- **Zheng et al. 2023** — Ultra-resolution scalable microprinting, *Nature Microsystems & Nanoengineering* (1µm PµSL with 10X objective)
- **Lab on a Chip 2024** — High-resolution low-cost LCD 3D printing ($150–600 LCD printers at 18–35µm pixels, PLInk resin recipe)
- **Nature 2025** — 3D printing of micro-nano devices (comprehensive review of all micro-printing techniques)
- **UpNano** — 2PP technology at <100nm (what we're chasing with Build C)
- **Nano Dimension Exa 250vx** (7.6µm commercial reference)

---

*Alex is sitting on a fence. Thomas is building a printer. The fence costs more than the printer. $400 gets you 10x better than consumer. $1000 gets you within 3x of a $300K machine. The trick was always optics — a microscope objective on a cheap LCD turns pixels into microns, turns a garage into a lab.*

**Projekt Kleingedruckt** — the fine print, literally.
