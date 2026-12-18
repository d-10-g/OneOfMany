# OneOfMany — Carbon Edition & V1 Archive

**Live Interactive Website:**
- **🌱 Carbon Edition (Flagship):** [`/`](index.html) & [`/carbon/`](carbon/index.html)
- **🕰️ Version 1 Archive (Oct 2026 Original):** [`/v1/`](v1/index.html)

---

## 🌱 Carbon Edition (December 2026 SOTA)

An inviting, joyful, data-grounded interactive atlas of **150 Master Pathways (300 Markdown artifacts: 150 Deep Reports + 150 Visual Storyboards)** examining how breakthroughs across science, mathematics, clean energy, medicine, space, and pragmatic politics dissolve the human scarcity mindset and unfreeze *“things have always been this way”* social conventions—directly countering modern cynicism with real companies, clinical/lab proofs, unmeasured consumer-surplus telemetry, human stories, and working Tuesday-morning international precedents.

### Interactive Marketing & Discovery Features
- **December 2026 Acceleration Dispatch:** Live newsroom strip highlighting verified 2026 milestones with accessible Pause/Play controls.
- **“What Keeps You Up at Night?” Hope Prescription Matcher:** Maps six everyday worries (bills, illness, climate, political gridlock, AI & jobs, wonder) to curated 3-part technical + civic + human prescriptions.
- **Future Postcard Studio (`1200×630` PNG Minting):** Client-side HTML5 Canvas postcard generator with 3 palettes, ready-made social captions, and native Web Share / clipboard integration—also accessible inside every pathway reader and the Hope Spotlight modal.

### Six Converging Pillars
1. **⚡ Pillar 01 — Abundant Clean Energy (`carbon/01-abundant-energy`, 23 Pathways):** 20T-compact fusion & EPFL plasma turbulence thresholds, 35.5% perovskite-silicon & bismuth-sulfide solar, Global South rooftop & EV leapfrogging (Pakistan, Africa, India & China CO₂ peak), \$0-upfront subscriber community solar gardens, millimeter-wave superhot geothermal, symbiotic district-heating civic data centers, 1-atm solid-state & 200+ GW storage, and sub-penny desalination rivers.
2. **🤖 Pillar 02 — Embodied AI, Robotics & Self-Driving Science (`carbon/02-automation-science`, 29 Pathways):** *Science* 2026 Breakthrough of the Year (AI Math Revolution + 4 ICM Philadelphia Fields Medals), BESIII's $X(2370)$ pure-force glueball confirmation, 99.99% fault-tolerant magic states & live factory Atlas humanoids, Extropic Z1 thermodynamic computing, altermagnetic THz spintronics, Thorium-229 solid-state nuclear clocks, homochiral asymmetric catalysis, citizen-AI LiDAR archaeology, Vesuvius Challenge scroll unwrapping, Geometric Langlands & 3D Kakeya / Hilbert's 6th proofs, Lean 4 formal math, and self-driving wet labs.
3. **🧬 Pillar 03 — Bioscience, Medicine & Planetary Regeneration (`carbon/03-bioscience-regeneration`, 28 Pathways):** Daraxonrasib doubling metastatic pancreatic cancer survival (ASCO 2026), twice-yearly HIV lenacapavir & R21 malaria eradication rollouts, Vertex zimislecel Type 1 diabetes stem-cell islets & OTOF congenital hearing restoration, *SpudCell* 90-kbp synthetic cell & Billion Cell Atlas Virtual Cell AI, Dutch *Buurtzorg* 15,000-nurse zero-boss care, Trieste & Geel open-door mental health, Dutch *De Hogeweyk* dementia villages, Medellín Green Corridors, GLP-1 craving resets, AlphaGenome 2, and single-dose *in vivo* CRISPR cures.
4. **🤝 Pillar 04 — Reimagining Society, Economics & Flourishing (`carbon/04-social-norms`, 42 Pathways):** UN High Seas Treaty (BBNJ) entering binding force across 66% of oceans & debt-for-nature swaps, late-2026 bipartisan BAAJA clean-grid permitting & data-center ratepayer shields, open Digital Public Infrastructure (UPI/Pix/X-Road) & sovereign public AI commons, Finland *Neuvola* baby boxes, UK Employee Ownership Trusts & Mondragon, Hoboken 9-year zero-traffic-death daylighting, Iceland *Planet Youth* belonging, medical debt abolition, Austin/Minneapolis/Montana zoning liberation, Alaska/Norway/Connecticut citizen wealth dividends, Vienna/Singapore/Tokyo abundant housing, and Taiwan Polis consensus.
5. **🚀 Pillar 05 — Space & Orbital Stewardship (`carbon/05-space-frontier`, 19 Pathways):** Artemis II crewed lunar voyage (>252,000 mi) & Nancy Grace Roman Space Telescope's 99.9999% starlight-suppressing coronagraph at L2, Vera C. Rubin citizen sky patrols, DESI + Euclid dynamical dark energy, Nobel IceCube neutrino astronomy, reusable Starship Mechazilla heavy lift, zero-water 3-Kelvin orbital radiative compute, and 3-minute orbital wildfire shields.
6. **🌈 Pillar 06 — The Synergy Engine & Human Agency (`carbon/06-synergy-horizons`, 9 Synthesis Pathways):** The December 2026 Acceleration Manifesto, healing the zero-sum scarcity mindset via free energy & automation, the invisible \$35,000 consumer-surplus raise (GDP-B), the 70% household cost-of-living collapse, citizen-science + AI discovery renaissance, and the empirical antidote to doomerism.

---

## 🕰️ Version 1 Archive (`/v1/`)

All original **85 subtopics (170 Markdown documents: Vision 01 2026–2040 & Vision 02 2026–2030 Leapfrog)** and the original V1 web explorer are preserved intact under [`/v1/`](v1/index.html) and can be compared side-by-side from inside any Carbon Edition pathway.

---

## Running & Rebuilding Locally

Serve from the repository root:

```bash
python3 -m http.server 8080
```

- Open Carbon Edition: `http://localhost:8080/` or `http://localhost:8080/carbon/`
- Open Preserved V1 Site: `http://localhost:8080/v1/`

Rebuild the bundled catalogs after editing Markdown files:

```bash
# Rebuild Carbon Edition catalog (data/carbon-catalog.js)
python3 scripts/build_carbon_catalog.py

# Rebuild archived V1 catalog (v1/data/catalog.js)
python3 v1/scripts/build_catalog.py
```
