# Yuk-Ming Dennis Lo: Discovery of Cell-Free Fetal DNA in Maternal Plasma and Non-Invasive Prenatal Testing (NIPT)

> Date: 2026-12-15 17:07 (Asia/Shanghai)
> Field: Physiology or Medicine
> Status: Open — formal statement, NOT proved
> Type: Archive of a candidate topic considered promising for a future Nobel Prize (a selection judgment, not a prize prediction)

---

## 1. Background

Traditional diagnosis of fetal chromosomal aneuploidies (most commonly trisomy 21 / Down syndrome) relied on invasive procedures such as amniocentesis and chorionic villus sampling (CVS). These are accurate but carry an estimated 0.5%–1% risk of miscarriage or fetal injury and are performed in the second trimester. Researchers long sought fetal genetic material in maternal peripheral blood without puncture, but early efforts focused on isolating rare nucleated fetal blood cells, which are scarce and hard to enrich.

Yuk-Ming Dennis Lo (born 1963-10-12 in Hong Kong; BA preclinical medicine, Emmanuel College, University of Cambridge, 1986; MBBS 1989, PhD 1994, MD 2001, University of Oxford; formerly Junior Research Fellow at Hertford College, Oxford, University Lecturer in Clinical Biochemistry and Honorary Consultant Chemical Pathologist at the John Radcliffe Hospital; returned to Hong Kong in 1997 to join the Faculty of Medicine, The Chinese University of Hong Kong, where he is the Li Ka Shing Professor of Medicine, Chair of Chemical Pathology and Director of the Li Ka Shing Institute of Health Sciences) shifted the search from blood cells to plasma. His representative contributions include:

1. Discovery of cell-free fetal DNA in maternal plasma (1997): Lo, Corbetta, Chamberlain, Rai, Sargent, Redman and Wainscoat published 'Presence of fetal DNA in maternal plasma and serum' in Lancet 350:485–487 (DOI 10.1016/S0140-6736(97)02174-0), detecting Y-chromosome-specific sequences in the plasma of women carrying male fetuses and proving that the fetus releases cell-free DNA into the maternal circulation; plasma, long discarded as waste, turned out to be the enriched source.
2. Elucidation of biological features (1999): Lo et al. published 'Rapid clearance of fetal DNA from maternal plasma' in Am. J. Hum. Genet. 64:218–224, measuring a half-life of about 16 minutes and near-complete clearance within about 2 hours after birth, showing that plasma fetal DNA is a real-time, dynamic window on the fetus.
3. Non-invasive aneuploidy detection (2008): Chiu, Chan, Gao and colleagues (Lo team) published 'Noninvasive prenatal diagnosis of fetal chromosomal aneuploidy by massively parallel genomic sequencing of DNA in maternal plasma' in PNAS 105:20458–20463 (DOI 10.1073/pnas.0810641105), using massively parallel sequencing (MPS) to count maternal plasma DNA fragments and correctly identifying all 14 trisomy-21 and 14 euploid samples; Stephen Quake's group at Stanford (Fan et al.) independently reported a parallel method in the same year.
4. Large-scale clinical validation (2011): Chiu et al. published a large validity study in BMJ 342:c7401, establishing high detection and very low false-negative performance for trisomy 21; in 2010 the Lo/Chiu team reported in Science Translational Medicine 2:61ra91 the genome-wide genetic and mutational profile of the fetus reconstructed from maternal plasma sequencing, laying the groundwork for non-invasive monogenic diagnosis.
5. Clinical rollout and extension to liquid biopsy: NIPT was commercialized around 2011, covering trisomies 21, 18 and 13 and sex-chromosome abnormalities, and was applied to fetal sex determination and fetal Rhesus D genotyping to guide anti-D immunoglobulin use; more recently the team extended plasma cell-free nucleic acid methods to cancer liquid biopsy, notably early detection and monitoring of nasopharyngeal carcinoma (EBV DNA) and multi-cancer screening.

## 2. Open Question

This archive records an open question and does not claim a proof:

> Can cell-free DNA analysis of maternal plasma be extended from well-validated aneuploidy screening toward fully non-invasive, genome-wide, base-level prenatal diagnosis of monogenic disease and fetal haplotype reconstruction, remaining analytically robust under low fetal fraction, maternal copy-number variation and low-coverage sequencing, without invasive sampling?

This question involves fetal-fraction estimation, deconvolution of maternal background and genotype, relative haplotype dosage analysis, statistical interpretation of low-coverage sequencing, and the cost and ethical boundaries of MPS. The `candidateStatement` in `Topic.lean` is only a placeholder proposition (`True`); `sorry` marks an open goal and an unfinished proof.

## 3. Expected Contribution

- Replacing or preceding invasive puncture with a tube of maternal peripheral blood turns chromosomal aneuploidy screening into a safe, first-trimester routine test that has benefited tens of millions of pregnant women worldwide.
- Establishing plasma cell-free DNA as a new analytical object and a quantitative counting paradigm that later underpinned cancer liquid biopsy, transplant-rejection monitoring and early cancer screening.
- Demonstrating the full translation chain from a basic biochemical finding (fetal DNA in plasma) to large-scale sequencing engineering and then to global clinical guidelines.

## 4. Applications and Workflow

Applications: non-invasive screening of trisomies 21/18/13 and sex-chromosome aneuploidy, fetal sex and X-linked disease management, fetal Rhesus D typing, research on monogenic non-invasive diagnosis; extension to plasma-DNA early detection and monitoring of tumors such as nasopharyngeal carcinoma.

Molecular-diagnosis workflow:
1. Collect maternal peripheral blood in early pregnancy, separate plasma and extract circulating cell-free DNA (a mixture of maternal and fetal fragments).
2. Sequence the cell-free DNA fragments by massively parallel sequencing (MPS/NGS) or digital PCR and count fragments by chromosome of origin.
3. Estimate fetal fraction and use a statistical model to compare relative chromosome dosage to judge trisomy deviation.
4. Refer high-risk results for genetic counseling; confirm by invasive sampling when needed.
5. For monogenic targets, infer fetal genotype from parental haplotypes and relative mutant dosage.

## 5. Limitations and Risks

- NIPT is a screening, not a diagnosis, for aneuploidy; low fetal fraction, twins, maternal copy-number variation or mosaicism can cause false negatives/positives and cannot replace amniocentesis.
- Non-invasive monogenic diagnosis and genome-wide fetal reconstruction remain research/niche-stage with limited cost, coverage and regulatory maturity.
- Ethical and social risks: the method can be used for non-medical sex selection and must be constrained by regulation and informed consent; sequencing-data privacy and misuse of genetic information require protection.
- A Nobel award may be split between Lo, Quake and the large-scale sequencing engineering teams, and personal contribution weight varies in narrative.

## 6. Honesty Boundary

- 'Promising for an award' is a selection judgment based on public visibility, citation impact and public signals such as the 2022 Lasker–DeBakey Clinical Medical Research Award and the 2021 Breakthrough Prize in Life Sciences; it is not a prize prediction and does not represent original research results. Nobel nominations are sealed for 50 years, and no publicly verifiable formal nomination record was found.
- Lo has not received the Nobel Prize in Physiology or Medicine to date; the 2022 Lasker–DeBakey award, the 2021 Breakthrough Prize in Life Sciences, the 2014 King Faisal International Prize for Medicine and the Royal Society Royal Medal are not Nobel Prizes.
- The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed; the `sorry` in `Topic.lean` does not represent a completed proof, and `candidateStatement : Prop := True` is only a consistency placeholder.
- Demarcation: this archive differs from the already awarded 2023 mRNA vaccines, 2018 immune checkpoint blockade, 2017 cryo-EM, 2016 autophagy, 2025 peripheral immune tolerance (Treg) and 2026 optogenetics; it focuses on the discovery of cell-free fetal DNA in maternal plasma and NIPT, distinct from the archived extracellular-vesicle communication and AAV in-vivo gene replacement therapy.

## 7. References

- PNAS QnAs: Winner of the 2022 Lasker–DeBakey Clinical Medical Research Award (2022-09-28): https://www.pnas.org/doi/10.1073/pnas.2213996119
- Lo et al., Lancet 1997, 350, 485–487 (fetal DNA in maternal plasma), DOI 10.1016/S0140-6736(97)02174-0: https://doi.org/10.1016/S0140-6736(97)02174-0
- Chiu et al., PNAS 2008, 105, 20458–20463 (MPS non-invasive aneuploidy diagnosis), DOI 10.1073/pnas.0810641105: https://doi.org/10.1073/pnas.0810641105
- Chiu et al., BMJ 2011, 342:c7401 (large trisomy-21 validity study), DOI 10.1136/bmj.c7401: https://doi.org/10.1136/bmj.c7401
- Lo/Chiu et al., Science Translational Medicine 2010, 2, 61ra91 (fetal genome from maternal plasma), DOI 10.1126/scitranslmed.3001720: https://doi.org/10.1126/scitranslmed.3001720
- CUHK Office of Academic Links, 2021 Breakthrough Prize in Life Sciences for Prenatal Testing: https://www.oal.cuhk.edu.hk/cuhkenews_202009_breakthrough_prize/
- ISPD, 2022 Pioneer Award — Dennis Lo (education, honors and publication list): https://www.ispdhome.org/ISPD/ISPD/Conference/Awards_DennisLo.aspx
- Nobel Prize in Physiology or Medicine laureate list (check awarded prizes and avoidance): https://www.nobelprize.org/prizes/lists/all-nobel-laureates-in-physiology-or-medicine/

## 8. Repository Structure

```
doubao-nobel-nipt-cell-free-fetal-dna-skill/
├── README.md          # Chinese summary (this file's counterpart)
├── README.en.md       # English summary, aligned section by section with the Chinese
├── Topic.lean         # Lean 4 open-question placeholder stub (sorry, unproved)
├── lakefile.toml      # Lake build config, lean_lib name NobelDaily
├── lean-toolchain     # leanprover/lean4:v4.37.0-rc1
├── .gitignore         # ignore /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md       # 0.1.0 initial entry (bilingual)
```

## 9. License

This repository is released under Apache-2.0 for public academic archival and method recording only; it does not constitute medical, investment or prize advice.
