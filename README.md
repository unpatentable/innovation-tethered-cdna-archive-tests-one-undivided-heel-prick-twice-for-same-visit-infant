# Tethered cDNA Archive Tests One Undivided Heel Prick Twice for Same-Visit Infant HIV Diagnosis

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Life Sciences & Biotechnology](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology)
**Subdomain:** [Infectious Disease Control](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology&subdomain=infectious-disease-control)

---

### Why We Invented This Technology
Docket: open problem #12319 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
Molecular tests normally consume or divide the specimen, so confirming a weak infant HIV result means losing sensitivity or drawing more blood. This invention reverses that assumption. Viral RNA and proviral DNA from 100 µL of heel-prick blood are copied into cDNA covalently anchored to a nylon membrane, and everything else is stripped away with alkali. The anchored copy is never consumed. A controller routes it adaptively: clear negatives exit after one amplification, positives are re-read at a second, untouched HIV locus, and failed runs restart without another prick. Modelled time to result is about 62 minutes for negatives and 97 minutes for confirmed positives. The dried membrane then travels as a ready-made laboratory quality specimen.

## Background & Prior Work
Cepheid Xpert HIV-1 Qual and Abbott m-PIMA already detect HIV nucleic acid in infant blood near the point of care, but they rely on proprietary instruments and single-pass amplification. Low-cost whole-blood RT-LAMP exists in [chemically heated devices](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3285652/) and in [microRAAD](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7384476/), which integrates capture, amplification and readout. Flow-through capture with in situ amplification was described by Schlappi and colleagues (2016).

[Microarray patents](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6376191) describe surface-bound cDNA, and [uracil-glycosylase patents](https://patents.google.com/patent/US7687247?oq=7%2C687%2C247) distinguish native DNA from uracil-containing amplicons. None of the material I found uses covalent cDNA as a persistent diagnostic memory, in which the first result decides which reagents next meet the same undivided molecules. That conditional re-reading is the difference claimed here.

## Competitive Landscape & Strategic Edge
Cepheid and Abbott dominate near-patient infant testing. Their strength is automation; their constraints are instrument cost, servicing and cartridge supply. Developers of low-cost isothermal tests mostly compete on heaters and readouts. Both groups share a blind spot: they treat template as a consumable. At low prevalence, a test with 98% sensitivity and 98% specificity gives many false positives. If 2% of tested infants are infected, only about half of positive results are true. Programmes therefore request a second specimen, which some families never return to give. Retaining the template moves an orthogonal check into the first visit, without splitting scarce molecules. It also recovers runs lost to inhibition or power failure.

## Core Concept
**Inversion and routing principle.** Conventional tests move template to reagents once. Here the template stays fixed and reagents are routed past it according to accumulated evidence. The smart-grid analogy is limited but useful: a recloser re-energises a line to separate transient from persistent faults. Here, a random amplification artefact is transient, whereas genuine target persists on the membrane and must also yield a second locus.

**Archive membrane.** The disposable puck holds two stacked 1 cm² carboxylated nylon discs (Biodyne C type, 1.2 µm pores, about 150 µm thick each), with roughly 21 µL total void volume. 5′-amino, C12-spaced oligonucleotides of 35–45 nt are attached through EDC-formed amide bonds at 100 pmol per disc. Biotin, thiol-maleimide and nitrocellulose are excluded because alkali or heat can damage them. Two staggered antisense tethers are used in equal amounts, targeting HXB2 windows 5,050–5,090 and 5,095–5,135, so one mismatch does not remove all capture. Final sequences must be selected by alignment screening against current global HIV-1 group M sequences.

**Locus order.** Both diagnostic loci lie upstream of the tethers in integrase:
- Near locus, for Round 1: HXB2 4,850–5,030.
- Far locus, for Round 2: HXB2 4,580–4,810, including the conserved central polypurine tract.

Reverse transcription starts at the tether, so the near locus is copied first and most reliably. Round 1 sense primers extend towards the tether and leave the far locus single-stranded. Round 1 amplicons contain no far-locus sequence, so they cannot seed Round 2.

**Building the archive.**
1. Mix 100 µL blood with 400 µL of 5 M guanidine thiocyanate lysis buffer containing detergent and reducing agent. Heat at 70 °C for 5 minutes to release RNA and denature proviral DNA. Include 200 copies of non-infectious control RNA with its own tether and two scrambled loci.
2. Add 500 µL hybridisation buffer, giving about 2 M guanidine. Pass the 1 mL through a polyester prefilter and the membrane at 40–45 °C over 12 minutes. Silica and glass filters are avoided because they bind nucleic acid in guanidine. A downstream capillary (about 115 µm bore, 20 mm long) sets flow near 1.4 µL/s at 10 kPa.
3. Wash for 2 minutes, then extend the tethers with thermostable reverse transcriptase and ordinary dNTPs, including dTTP, at 55 °C for 10 minutes.
4. Strip with 0.1 M NaOH at 60 °C for 2 minutes, then rinse for 1 minute with Tris, pH 8. Haemoglobin, guanidine, RNA and non-covalent host DNA leave; covalent cDNA remains.

**Round 1.** Freeze-dried LAMP mix is rehydrated in 40 µL. It contains strand-displacing polymerase, near-locus primers, dUTP replacing dTTP, thermolabile uracil-DNA glycosylase (UDG), and sequence-specific quenched probes in separate red-region channels for HIV and control. UDG destroys stray uracil-containing amplicons during warm-up, but the thymine-containing archive is immune. Reaction conditions are 65 °C for 30 minutes.

**Adaptive routing rule.**

| Round 1 HIV | Control | Route |
|---|---|---|
| Negative | Valid | Report "not detected" and stop |
| Positive | Any | Erase, then run Round 2 |
| Negative | Failed | Strip, then repeat Round 1 once |

Erasure uses fresh UDG for 3 minutes below 40 °C, then 0.1 M NaOH at 60 °C for 2 minutes, which breaks abasic sites and removes amplicons. Round 2 uses far-locus primers at 65 °C for 30 minutes. Two positives give "HIV detected, two loci". A Round 2 negative with valid control gives "reactive, unconfirmed", which prompts immediate clinical review and a fresh specimen; it is never reported as negative. A failed Round 2 control permits one repeat. Because Round 2 protects specificity, the Round 1 threshold can be permissive, tolerating up to an estimated 5% false reactivity.

**Why retention matters.** Let N be target molecules in the sample, η the fraction archived, p the chance that one archived strand starts detectable LAMP, and c the fraction of strands reaching the far locus. For Poisson sampling:

P(both positive) = 1 − e^(−Nηp) − e^(−Nηpc) + e^(−Nη[1−(1−p)(1−pc)])

With design assumptions N = 50, η = 0.4, p = 0.3 and c = 0.85, this gives 99.1%. Splitting the same sample into two independent reactions gives [1 − e^(−Nηp/2)]² = 90.3%. At N = 33, the values are 94.8% and 74.3%. The gain comes from reading all molecules twice.

**Hardware and built-in non-technical workaround.** A handheld, USB-powered unit supplies heat, two-colour fluorescence reading, blister pressure and a small motor that indexes the puck between sealed reagent ports. Waste stays in an absorbent, closed chamber. The user loads blood, presses start and, only if prompted, clips in a separately stocked Round 2 module. Clinics therefore need not buy confirmatory reagents for every infant. The puck geometry and 65 °C protocol are open, so failed units can be swapped and any compatible heater-reader can be used. After testing, the puck is stripped, rinsed, dried over desiccant and sent through existing dried-blood-spot transport for quality audit. If power fails after archiving, the puck resumes at the last completed strip step.

## Physics & Logical Feasibility
Membrane residence is about 15 s. With 200 pmol tether in 21 µL (9.5 µM) and an assumed association constant of 10⁴ M⁻¹s⁻¹, predicted capture is 1 − e^(−1.4), or about 76%. Assuming 55% cDNA conversion gives η near 0.4. Diffusion across a 0.6 µm pore radius takes under one second. Estimated clean-membrane pressure drop is below 1 kPa, leaving clogging margin.

Plasma at 10,000 RNA copies/mL and 50% haematocrit provides about 500 copies per 100 µL blood, ten times the design input. Proviral DNA provides additional target when prophylaxis suppresses RNA, but its abundance varies. Estimated energy is 2–3 Wh per test, compatible with a common power bank. The critical unproven assumptions are η, p, archive survival through alkali, and capture in guanidine.

## Implementation Readiness & Key Constraints
All components exist; their integration is untested. Estimated development sequence:

- **Months 0–9:** Screen tethers and primers; measure strand retention after three alkali cycles. Stop if retention is below 90% or η is below 0.25.
- **Months 9–20:** Integrate puck, reader and dried reagents; establish detection limits across major subtypes using RNA-only and DNA-only samples.
- **Months 15–32:** Run 12-month real-time stability at 10–30 °C and 50% humidity, plus 35 °C and 80% humidity stress studies.
- **Months 24–48:** Conduct multicountry infant evaluation, including prophylaxis-exposed infants, followed by WHO prequalification and national review.

Foil-desiccated enzymes, sealed NaOH blisters and light-protected guanidine are intended to meet the 12-month target. Reagent stability, clot handling and leak-free porting are the principal engineering dependencies. Estimated total cost is $40–80 million, far below the ceiling.

## Utility & Purpose
Infants under 18 months carry maternal antibodies, so diagnosis requires direct viral detection. Delayed laboratory results separate diagnosis from care when mortality risk is high. This system is designed to give caregivers a two-locus result during one appointment from the preferred 100 µL sample, allowing treatment to begin that day under national policy. Beneficiaries include infants, caregivers, maternal clinics, mobile teams and district hospitals. Immediate uses are scheduled testing of HIV-exposed infants and testing of sick infants on paediatric wards. A single early negative cannot exclude later transmission during breastfeeding, so existing repeat-testing schedules remain necessary.

## Potential Applications & Impact
The same puck architecture could support infant hepatitis B or C testing, congenital cytomegalovirus testing and low-volume outbreak diagnostics after new tethers and loci are validated. In HIV programmes, a high-load archive may also permit laboratory sequencing of copied integrase regions relevant to dolutegravir resistance. Low-load archives may contain only tens of strands and could be unsuitable.

The broader enabling contribution is a stable molecular memory between sample preparation and detection. Researchers could compare chemistries on identical template molecules, while manufacturers could recover invalid tests without recollection. If validated, regulators could evaluate sequential evidence from one specimen as a distinct test design. The long-term effect may be to separate sample capture from proprietary amplification platforms, encouraging interchangeable readers and local reagent production.

## Market/Adoption Feasibility (If Applicable)
At scale, estimated manufacturing cost is $8–12 per primary puck, $3–4 per Round 2 module and $80–150 per reader. These are planning estimates, not quotations. Stocking one Round 2 module per ten primary tests, with a minimum reserve, limits idle confirmatory inventory. Existing nylon, oligonucleotide, blister and freeze-drying suppliers can support production. Adoption can begin at sites already collecting dried blood spots, using their transport and data systems. Main barriers are regulatory evidence, enzyme supply and competition from established platforms. Open specifications allow multiple manufacturers, while programmes can purchase readers as replaceable accessories instead of negotiating long service contracts.

## Risk & Counterarguments
The strongest objection is that two loci on one archive are not fully independent: mislabelling, blood contamination or maternal blood would pass both rounds. In-cartridge confirmation therefore cannot automatically replace a second specimen required by policy. Primer artefacts could also be correlated and must be measured. Tethers may capture inefficiently, clog or prime host DNA. Missing Round 1 leaves an infected infant undetected, making infants on prophylaxis the decisive trial group. The powered reader makes this device-minimal, not device-free. Guanidine waste must never contact bleach because toxic gases can form. Mailed pucks contain genetic information and require consent, coded identifiers and controlled destruction. Freedom-to-operate review remains necessary.

## Open Questions & Future Research Directions
First, what fraction of authentic HIV RNA and proviral DNA becomes full-length anchored cDNA at 10–100 input copies? Second, how independent are false signals across the two loci? Third, does repeated alkali exposure lose strands or merely unmask them? Studies should compare retained-template testing directly with split-sample testing at equal input. Clinical work should stratify by age, subtype, maternal treatment and infant prophylaxis. Later versions might add an LTR or gag tether for wider sequence redundancy, replace the motor with a spring mechanism, or shorten LAMP. Shipping studies should determine how long dried archives remain amplifiable and which viral loads support resistance sequencing.

## Novelty Threshold Justification
**Medium Novelty:** the components are known, but their functional arrangement departs from existing practice. The closest found art comprises [surface cDNA methods](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6376191), [nylon solid-phase amplification](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6221635), and integrated HIV testing in [microRAAD](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7384476/). The proposed new combination is a covalent, thymine-containing diagnostic archive; uracil-selective erasure; tether-proximal then tether-distal locus reading; and result-dependent routing without sample division. Three searches did not reveal this complete mechanism, but I reviewed search excerpts, not full patent claims. Undiscovered prior art is possible. Unlike the sibling designs, it uses neither magnetic red-cell removal nor p24 weighing.

## References & Prior Art Checks
**From recall:**
- Schlappi et al., *Analytical Chemistry*, 2016: flow-through capture and in situ amplification.
- Kamerbeek et al., *Journal of Clinical Microbiology*, 1997: spoligotyping by reverse line blot, a method using covalently bound oligonucleotides on nylon.
- Hsieh et al., *Chemical Communications*, 2014: glycosylase-supplemented LAMP.
- Cepheid Xpert HIV-1 Qual; Abbott m-PIMA HIV-1/2 Detect.

**Prior art searched:**

1. Query: "covalently immobilized primer solid-phase cDNA reused as template for repeated sequential amplification, amplicon removed, re-amplify different target confirmatory diagnostic membrane"
   - [US 6,376,191](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6376191)
   - [US 6,221,635](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6221635)
   - [Solid-phase amplification mechanisms](https://pmc.ncbi.nlm.nih.gov/articles/PMC110803/)
2. Query: "HIV early infant diagnosis point-of-care whole blood membrane capture in situ RT-LAMP nucleic acid retained on membrane second confirmatory amplification same sample"
   - [microRAAD](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7384476/)
   - [Chemically heated HIV-1 amplification](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3285652/)
3. Query: "patent immobilized nucleic acid template re-interrogation dUTP amplicon uracil DNA glycosylase digestion reuse original template second amplification confirm positive result same specimen cartridge"
   - [US 7,687,247](https://patents.google.com/patent/US7687247?oq=7%2C687%2C247)
   - [US 5,418,149](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5418149)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/tethered-cdna-archive-tests-one-undivided-heel-prick-twice-for-same-visit-infant-hiv-diagnosis)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-tethered-cdna-archive-tests-one-undivided-heel-prick-twice-for-same-visit-infant-hiv-diagnosis)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-tethered-cdna-archive-tests-one-undivided-heel-prick-twice-for-same-visit-infant-hiv-diagnosis)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Tethered-cDNA-Archive-Tests-One-Undivided-Heel-Prick-Twice-for-Same-Visit-Infant-HIV-Diagnosis.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Tethered-cDNA-Archive-Tests-One-Undivided-Heel-Prick-Twice-for-Same-Vi.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Tethered-cDNA-Archive-Tests-One-Undivided-Heel-Prick-Twice-for-Same-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/J9PeNuXoC_1RArBwcvlyvrABfogh5ognKp1g8H8ipcU)
- [View Implementation Guide on Arweave](https://arweave.net/IFB8IT1h5ezuXXQBdAXVCptTjDRoKt6DWcNOgotd5X0)

**Suggested Citation:**
> Unpatentable.org (2026). *Tethered cDNA Archive Tests One Undivided Heel Prick Twice for Same-Visit Infant HIV Diagnosis.* Defensive Publication Series.
> https://unpatentable.org/innovation/tethered-cdna-archive-tests-one-undivided-heel-prick-twice-for-same-visit-infant-hiv-diagnosis

---

```json
{
  "domain": "Life Sciences & Biotechnology",
  "subdomain": "Infectious Disease Control",
  "published": "2026-12-26",
  "arweave_main_tx": "J9PeNuXoC_1RArBwcvlyvrABfogh5ognKp1g8H8ipcU",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "IFB8IT1h5ezuXXQBdAXVCptTjDRoKt6DWcNOgotd5X0",
  "value_unlocked": "$2B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
