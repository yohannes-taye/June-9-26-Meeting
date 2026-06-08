# Verification Report: Claims in Slides & Speaker Notes

Checked against: LaTeX source files in the literature review (`results.tex`, `discussion.tex`, `conclusion.tex`), `data_extraction_synthesis.md`, and `papers_and_meta_data.csv`.

---

## Issues Found

### 1. ~~FIXED~~ — "115 full texts assessed" (Slide 3, PRISMA flow)

- **Slide says:** 115 full texts assessed
- **Source says (results.tex):** 184 reports sought for retrieval, 127 excluded after full-text assessment, 55 included
- **Problem:** The number 115 does not appear anywhere in results.tex. The actual full-text assessment number is **184**. This may be an outdated figure from an earlier version of the review (the `requirement.txt` file mentions 115, suggesting the slides were initially built from that older draft).
- **Fix needed:** Update the PRISMA flow box from 115 to **184**, or verify with the latest review draft which number is correct.

### 2. MISMATCH — Paper count in CSV is 54, not 55

- **Slide says:** 55 included and synthesized
- **Source (results.tex):** n = 55
- **CSV count:** Only 54 papers have "Added to paper = yes"
- **Problem:** One paper may be missing from the CSV, or the count changed. The LaTeX source consistently says 55.
- **Action:** Verify which paper is missing from the CSV, or confirm whether the correct count is 54 or 55.

### 3. ~~FIXED~~ — Brunet "1,000 synthetic validation samples" (Slide 7)

- **Slide says:** "Validation: 1,000 synthetic samples + ex vivo human liver"
- **Source (CSV):** "1,000 synthetic deformation samples with 800 training and 200 validation samples"
- **Problem:** Only 200 of the 1,000 were validation samples. The slide wording implies all 1,000 were used for validation.
- **Fix needed:** Change to "1,000 synthetic samples (800 training, 200 validation)" or simply "Trained on 1,000 synthetic samples; validated on ex vivo human liver."

### 4. ~~FIXED~~ — Brunet 500x speedup / 1550 ms baseline (Slide 7, Speaker Notes)

- **Slide says:** "Inference: 3 ms — 500x faster than FEM solver (1550 ms)"
- **Source:** The 1550 ms and 500x figures come from the companion paper (Mendizabal 2020), not from Brunet 2019 itself. The Brunet paper states "approximately 100–500x faster."
- **Problem:** Attributing the 1550 ms baseline specifically to Brunet's work is imprecise. The speedup range is 100–500x depending on FEM configuration.
- **Suggested fix:** Say "3 ms — ~100–500x faster than conventional FEM" without the specific 1550 ms figure, or clarify "(FEM baseline from Mendizabal et al. 2020)."

### 5. ~~FIXED~~ — Zargarzadeh RMSE labels (Slide 5)

- **Slide says:** "RMSE under deformation: 4.18–4.83 mm (near/mid/far from tumor)"
- **Source (CSV):** near = 4.39 mm, mid = 4.83 mm, far = 4.18 mm
- **Problem:** The range 4.18–4.83 is correct, but the parenthetical "(near/mid/far from tumor)" suggests those are ordered values. The actual mapping is: near = 4.39 (middle value), mid = 4.83 (highest), far = 4.18 (lowest).
- **Suggested fix:** Either remove the parenthetical or state: "RMSE: 4.39 mm (near), 4.83 mm (mid), 4.18 mm (far from tumor)"

### 6. UNVERIFIED — "3D-printed tumor" in Zargarzadeh (Slide 5, Speaker Notes)

- **Slide says:** "Gelatin breast phantom with 3D-printed tumor and 9 surface tracking markers"
- **Source (CSV):** Mentions "gelatin tissue phantom" and "nine ball-head-pin markers" but does not explicitly say "3D-printed tumor."
- **Problem:** The CSV metadata does not confirm this detail. It may be correct (from the original paper) but cannot be verified from the available metadata.
- **Action:** Check the original Zargarzadeh et al. 2024 paper to confirm.

### 7. NEEDS CONTEXT — "7% of studies report formal user feedback" (Slide 4, Slide 8, Speaker Notes)

- **Slide says:** "Only 7% of studies report formal user feedback"
- **Source (discussion.tex):** Names ~4–5 studies with formal user evidence (Miga, Gmeiner, Qian, Ramalhinho, and possibly Clements). 4/55 = 7.3%, 5/55 = 9.1%.
- **Problem:** The "7%" figure is not explicitly stated in the LaTeX source. It is a reasonable derived approximation (4/55) but depends on how strictly "formal user feedback" is defined.
- **Suggested fix:** Consider saying "fewer than 10% of studies" or "only ~4 studies" for precision. The current 7% is defensible but could be challenged.

### 8. MINOR — End-to-end latency rounding (Slide 4, Slide 11)

- **Slide says:** 159–337 ms
- **Source (results.tex):** 158.7–337.2 ms
- **Problem:** Minor rounding. Acceptable for a presentation but worth noting.

---

## Claims Verified Successfully

| Claim | Location | Status |
|-------|----------|--------|
| 1,064 records identified | Slide 3 | VERIFIED |
| PubMed 99, IEEE 153, ACM 313, Scopus 499 | Slide 3 | VERIFIED |
| 899 after deduplication | Slide 3 | VERIFIED |
| 55 included studies | Slide 3 | VERIFIED (in LaTeX; CSV shows 54) |
| Learning-based surrogates: 3–23 ms | Slide 4 | VERIFIED |
| 100–500x faster than FEM | Slide 4 | VERIFIED |
| 0.07–2.78 mm RMSE | Slide 4 | VERIFIED |
| Phantom TRE: 0.73–4.55 mm | Slide 4 | VERIFIED |
| Ex/in vivo TRE: 0.8–5.3 mm | Slide 4 | VERIFIED |
| ~12 phantom, ~8 ex vivo, ~8 in vivo, ~10 simulation | Slide 4 | VERIFIED |
| 2 of 55 breast studies | Slide 4 | VERIFIED |
| Zargarzadeh overlay accuracy: 6.37 ± 1.23 mm | Slide 5 | VERIFIED |
| 9 surface tracking markers | Slide 5 | VERIFIED |
| First AR-integrated dVRK for breast surgery | Slide 5 | VERIFIED (authors' claim) |
| Brunet synthetic TRE: 1.96 ± 3.46 mm | Slide 7 | VERIFIED |
| Brunet ex vivo TRE: 2.92 mm (max 5.3 mm) | Slide 7 | VERIFIED |
| Brunet inference: 3 ms | Slide 7 | VERIFIED |
| Saint Venant-Kirchhoff model | Slide 7 | VERIFIED |
| Immersed-boundary method, 8-node hexahedral | Slide 7 | VERIFIED |
| Poisson's ratio 0.49 | Slide 7 | VERIFIED |
| ARAMIS 158.7–337.2 ms | Speaker Notes | VERIFIED |
| Out-bore breast biopsy 192±73 ms | Speaker Notes | VERIFIED |
| Component update 3 ms to 200 ms | Speaker Notes | VERIFIED |
