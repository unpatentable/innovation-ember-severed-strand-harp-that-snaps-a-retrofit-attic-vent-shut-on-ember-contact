# Ember-Severed Strand Harp That Snaps a Retrofit Attic Vent Shut on Ember Contact

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Construction & Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure)
**Subdomain:** [Disaster-Resistant Construction](https://unpatentable.org/innovation/?domain=construction-infrastructure&subdomain=disaster-resistant-construction)

---

### Why We Invented This Technology
Docket: open problem #12611 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
This vent insert uses embers to close the opening they are trying to enter. Thin fluoropolymer strands cross every cell of a coarse 1/4 in. mesh. An ember too wide to slip past must touch a strand and melt it. Each strand pair restrains its own spring finger, so any single cut releases a common latch and drives two offset slotted plates together. Ember leakage therefore approaches a small, bounded number instead of growing with storm duration. Until tripped, the vent breathes through 14 mm slots and has no fine mesh to clog. The insert fits behind existing louvers, needs no power, and has an estimated retail price about one-fifth that of a listed gable vent.

## Background & Prior Work
Fine mesh trades airflow for ember size, and held embers can burn down until they pass. Fusible-link vents ([US6022271A](https://patents.google.com/patent/US6022271A/en), [US11434641](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11434641)) wait for bulk heating, about 165°F in the latter. [US10207132B2](https://patents.google.com/patent/US10207132B2/en) already discloses offset-hole plates that seal by contact, so the plates are not claimed as new. The difference here is release by individual ember contact anywhere on the face.

The incumbent is the Vulcan 14×24 in. intumescent gable vent, and this insert should cost about 81% less.

**Basis:** Vulcan sells for [about $120](https://www.bestmaterials.com/detail.aspx?ID=17107). This design's estimated factory cost is $12.30, and × 1.9 markup gives about $23. $23 ÷ $120 = 0.19.

## Competitive Landscape & Strategic Edge
Vulcan uses an intumescent-coated honeycomb, and BrandGuard uses baffles; one retailer lists the BrandGuard 14×24 at [$212.50](https://www.animaltrapsandsupplies.com/products/brandguard-gable-vent-14-x-24.html). Both are always-present obstructions that must stop every arriving ember. Self-closing vents do shut, but on air or link temperature, which a few cool-air-borne embers may never raise enough. The blind spot is treating embers only as particles to filter. Each is also a hot tool carrying far more heat than is needed to cut a thin strand. Using that heat removes the need for fine apertures, electronics or a full vent replacement. The insert keeps the owner's existing louver, which removes much of the incumbent's material and installation work.

## Core Concept
**Principle and inversion.** Quantum teleportation cannot solve this problem. It transfers a quantum state, not air, heat or matter, and has no useful effect on embers. The nearest workable principle is its protocol structure: a pre-shared resource, a local measurement that consumes it, a transmitted signal, and an action completed elsewhere. Here the resource is stored strand tension, the measurement is an ember melting one strand, the signal is latch motion, and the action is closure across the whole opening. The spacecraft analogue is the burn-wire release, in which a heater cuts a polymer line to free an antenna. Here the ember is the heater. The inverted assumption is that embers must be kept from affecting the vent.

**Strand harp.** The reference unit fits a 14×24 in. (356×610 mm) opening, with an active face of about 326×580 mm (0.189 m²).

- **Mesh:** 1/4 in. (6.35 mm) galvanized hardware cloth with 0.64 mm wire.
- **Strands:** 0.20 mm PVDF monofilament (melting point about 175°C), resting on the mesh's upstream side and parallel to the short dimension, one along the centerline of each cell column.
- **Clear gap:** (5.71 − 0.20)/2 ≈ 2.75 mm on each side of a strand. An ember wider than this across the strand must touch it. The strands also deter larger insects.
- **Cartridge:** the strands sit on a removable rail, so a tripped harp is replaced as one part.

**Mechanical OR-comb.** One long serpentine strand would fail, because friction at dozens of turns would hide a mid-span cut from the latch. Instead, strands form about 45 independent hairpins at 12.7 mm pitch. Both ends of each hairpin are fixed to one rail, and its loop hooks over one finger of a stamped comb on the opposite rail.

- **Fingers:** full-hard 301 stainless, 58×10×0.4 mm, bent along the vent depth.
- **Preload:** 1 N per strand, or 2 N per finger, giving about 12 mm deflection and 435 MPa bending stress.
- **Action:** a cut in either leg frees that finger. After 8 mm of travel it strikes a trip bar shared by all fingers.
- **Energy:** stored energy is ½ × 2 N × 12 mm = 12 mJ. The latch is designed to release at no more than 0.3 N and 1 mJ.
- **Drift allowance:** estimated creep (0.5%) plus 50 K thermal expansion totals about 3.6 mm, below the 8 mm trip distance. Excess creep closes the vent, which is the safe failure.

**Cutting margin.** A 2.75 mm char ember at 200 kg/m³ and 700°C has a mass of about 2.2 mg. It holds about 1.4 J of sensible heat above 180°C. Melting the strand beneath it takes about 0.04 J, a margin near 30. Contact temperature alone may not melt the strand instantly because char conducts poorly, so continued glowing must supply heat. At an assumed 40 kW/m² contact flux, severing takes about 2 s. The design allowance is τ = 5 s.

**Closure.** Two 0.6 mm aluminized-steel plates have 14 mm slots at 32 mm pitch, offset by half a pitch so each land overlaps the opposing slot by 2 mm per side.

- **Open:** the plates stand 18 mm apart. Air turns through the gap, while ballistic embers tend to strike the rear lands and fall into a 20 mm steel sump.
- **Closing:** a mousetrap-type hold bar releases four springs (30 N total open, 20 N closed). The upstream plate moves inward in under 0.05 s, assisted by wind. The springs also lift the roughly 0.5 kg plate in soffit orientation.
- **Seating:** 3 mm embossed rims surround the rear slots. They concentrate force to crush char, and the pockets between them hold debris. The target residual gap is 0.4 mm or less, finer than 1/16 in. mesh.
- **Flame:** 0.5 mm expandable-graphite intumescent coats the upstream faces of both plates. Flame melts the strands, closes the plates, and then swells the coating to a target of about 10 mm.

**Bounded leakage.** Let p be the probability that an arriving ember lodges and cuts a strand, φ the ember flux, A the face area, and s the fraction of embers passing the open plates. Expected penetration per event is approximately:

N = s[(1 − p)/p + φAτ]

The problem statement implies about 62% of the measured pine embers exceed a 0.06 sq in. opening. Taking roughly half of that gives p = 0.3. With assumed values φ = 1 ember/m²·s and s = 0.1, N = 0.1 × (2.33 + 0.95) ≈ 0.33 ember. About 680 embers would reach the same face in one hour. Longer storms do not raise N after closure.

**Installation and reset.** Screw the 65 mm deep frame behind the louver, seal its perimeter with noncombustible gasket, and pull the arming knob. A red flag visible from outside shows closure. A pull tab permits closure before evacuation. To reset, clear debris, replace the harp and re-arm.

**Optional house link.** Each closing plate can pull a cord that trips the next vent, using that vent's own springs to renew the signal. One ember could then close the house. The risk is that one false trip closes every vent.

## Physics & Logical Feasibility
Two plates in series, each 43.75% open with an assumed discharge coefficient of 0.6, give an effective area near 0.034 m² after mesh loss. This is comparable to about 91 sq in. of single-opening free area, somewhat below the [102 sq in.](https://www.bestmaterials.com/detail.aspx?ID=17107) listed for Vulcan. At 0.5 Pa per vent, flow is about 112 m³/h. If attic air holds 2 g/m³ more moisture than outdoors, one inlet-outlet pair removes about 5.4 kg/day. Roof-specific ventilation calculations remain necessary.

With 10 mm of char (0.08 W/m·K) and a 700°C hot face, a steady heat balance estimates an unexposed temperature near 280°C. The recalled ASTM E2886 limit is 350°C. Char adhesion and plate warping could erase that margin, so furnace testing is essential.

## Implementation Readiness & Key Constraints
All parts use established stamping, spring, coating and monofilament processes. Development should proceed in this order:

1. Measure strand cutting with 1–10 mm glowing embers at 0–15 m/s wind.
2. Test comb release at every strand position, including after dust, ice, corrosion and UV aging.
3. Measure airflow and open-state ember passage in vertical and soffit orientations.
4. Complete ASTM E2886 ember and flame testing, then seek evaluation listing.
5. Pilot armed units through full seasons to record false trips.

The main dependencies are latch friction, long-term strand creep, and ember passage before closure. If ember tests show s above 0.1, a deeper plate gap or third offset plate can be added at some airflow cost. California sales should await the required listing.

## Utility & Purpose
The insert addresses embers entering attics and crawlspaces, where fires grow unseen. Owners of older homes benefit most, because they can keep existing louvers and openings rather than replace each vent. Immediate uses are gable, soffit and foundation openings with at least 65 mm of clear depth. In ordinary weather, 14 mm plate slots and coarse mesh resist dust clogging, and the front face can be brushed clean. During a fire the vent acts without occupants, electricity, communications or firefighters. The flag then tells an owner or crew which vents encountered embers and need inspection. Community programs could protect about five openings for the purchase price of one incumbent unit.

## Potential Applications & Impact
The same trigger could protect sheds, barns, schools, utility enclosures, battery-container ventilation and temporary shelters. Larger openings can use repeated harp modules with an intermediate rail. Researchers could also use tripped strands as inexpensive, power-free records of ember arrival across a building face, improving exposure maps after fires.

As an enabling technology, the strand comb separates detection from closure. It could release existing sliding, pivoting or plate dampers, letting manufacturers upgrade products that currently wait for a thermal link. More broadly, it shifts ember protection from continuous filtration to event-triggered isolation. Ventilation could then be designed for everyday moisture control, with fire resistance supplied only when needed. Test standards might eventually report ember penetration before closure and closure reliability alongside mesh size.

## Market/Adoption Feasibility (If Applicable)
Estimated factory cost for the reference unit is $12.30: steel $3.20, mesh $1.20, intumescent $1.70, springs, comb and latch $1.60, strand $0.10, and forming and assembly $4.50. These are design estimates, not supplier quotes, and they exclude certification and tooling amortization. Even at $35 retail, the unit would cost about 29% of a $120 incumbent. Standard frame sizes should match common gable, soffit and foundation openings, with trim flanges for irregular ones. Hardware stores could sell replacement harps separately. The main adoption barriers are listing, installer trust and the need to reset after activation. Open drawings would allow regional sheet-metal shops to manufacture it, subject to local testing.

## Risk & Counterarguments
The vent does not promise zero penetration: small embers may pass before a larger one cuts a strand. Offset plates reduce this risk, and pre-evacuation closure removes the open-state exposure. Rodents, impact or aged strands may cause false trips, leaving the roof unventilated until reset, so flag inspection matters. Corrosion, paint or ice could jam the latch; if so, only the mesh and labyrinth remain. Large debris may hold the plates apart. PVDF can release toxic hydrogen fluoride when burned, although strand mass is only about 2 g per vent. Existing patents may cover particular plate closures, so manufacturers need a freedom-to-operate review. No unit should be sold as E2886-compliant before testing.

## Open Questions & Future Research Directions
What are p, s and τ for real embers of different species, shapes, moisture histories and wind speeds? Which strand best balances rapid melting against decades of heat and UV: PVDF, polyamide or a bio-based polymer? Can a die-cut film harp cut assembly labor without fluttering? Trials should identify the comb preload that minimizes both false trips and missed cuts. Ridge vents need a shallower mechanism because the reference frame is 65 mm deep. House-link studies should compare fewer leaked embers against the consequences of one nuisance trip. Whole-roof moisture monitoring should determine how long different climates tolerate a closed vent before reset becomes urgent.

## Novelty Threshold Justification
**Medium Novelty.** This is a cross-domain synthesis with a specific new trigger. The closest art is [US10207132B2](https://patents.google.com/patent/US10207132B2/en), which discloses offset plates and fusible-link closure, and [US6022271A](https://patents.google.com/patent/US6022271A/en), which uses a strap and fusible link and permits other heat-responsive materials. Neither excerpt reviewed describes a distributed array severed by individual embers. The asserted advance is the combination of (1) strands subdividing each mesh cell so lodging embers must touch one, (2) independent strand-loaded fingers forming a mechanical OR gate, and (3) closure that bounds pre-trip leakage. Only search excerpts were reviewed, not full claims, so this supports but does not prove novelty.

## References & Prior Art Checks
- [US10207132B2, Self-closing vent](https://patents.google.com/patent/US10207132B2/en)
- [US6022271A, Fire responsive closing air vent](https://patents.google.com/patent/US6022271A/en)
- [US11434641, Resettable automatic soffit vent](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11434641)
- [US8062108, Magnetically actuated vent](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8062108)
- [US20080220714A1, Ember and Fire-Resistant Vent](https://patents.google.com/patent/US20080220714A1/en)
- [Vulcan 14×24 listing](https://www.bestmaterials.com/detail.aspx?ID=17107)
- [BrandGuard 14×24 listing](https://www.animaltrapsandsupplies.com/products/brandguard-gable-vent-14-x-24.html)
- ASTM E2886; California Building Code Chapter 7A (recalled)

**Prior art searched:**
1. Query: "patent wildfire ember vent closure shutter spring-loaded held open by heat-sensitive line string filament melted or burned by ember, attic vent fusible cord release". Used: US6022271A, US11434641, US8062108.
2. Query: "patent vent two perforated plates offset holes spaced apart close together spring fusible fire ember attic soffit vent plate moves to seal openings". Used: US10207132B2, US20080220714A1.
3. Query: "Vulcan Vent OR Brandguard 14x24 gable vent ember flame resistant ASTM E2886 price net free area square inches". Used: Best Materials and Animal Traps & Supplies listings.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/ember-severed-strand-harp-that-snaps-a-retrofit-attic-vent-shut-on-ember-contact)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-ember-severed-strand-harp-that-snaps-a-retrofit-attic-vent-shut-on-ember-contact)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-ember-severed-strand-harp-that-snaps-a-retrofit-attic-vent-shut-on-ember-contact)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Ember-Severed-Strand-Harp-That-Snaps-a-Retrofit-Attic-Vent-Shut-on-Ember-Contact.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Ember-Severed-Strand-Harp-That-Snaps-a-Retrofit-Attic-Vent-Shut-on-Emb.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Ember-Severed-Strand-Harp-That-Snaps-a-Retrofit-Attic-Vent-Shut-on-E.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/8gA10g9eXea9ls9loDRWN8FpmWyfPKiPvjQYbpKrZk0)
- [View Implementation Guide on Arweave](https://arweave.net/aZjpceEiGApSKpyAiBasHdJe_rbF-TadA9wnvIuf7cU)

**Suggested Citation:**
> Unpatentable.org (2026). *Ember-Severed Strand Harp That Snaps a Retrofit Attic Vent Shut on Ember Contact.* Defensive Publication Series.
> https://unpatentable.org/innovation/ember-severed-strand-harp-that-snaps-a-retrofit-attic-vent-shut-on-ember-contact

---

```json
{
  "domain": "Construction & Infrastructure",
  "subdomain": "Disaster-Resistant Construction",
  "published": "2026-12-30",
  "arweave_main_tx": "8gA10g9eXea9ls9loDRWN8FpmWyfPKiPvjQYbpKrZk0",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "aZjpceEiGApSKpyAiBasHdJe_rbF-TadA9wnvIuf7cU",
  "value_unlocked": "$0.225B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
