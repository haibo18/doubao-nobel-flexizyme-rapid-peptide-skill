# Flexizyme, FIT Genetic-Code Reprogramming, and the RaPID Macrocyclic-Nonstandard-Peptide Discovery Platform

- **Date:** 2026-12-14 06:10 (Asia/Shanghai)
- **Field:** Chemistry (chemical biology / peptide drug discovery)
- **Status:** Open — formal statement, NOT proved (open problem, placeholder only, no completed proof)
- **Chinese topic:** Flexizyme RNA aminoacylation ribozymes, FIT genetic-code reprogramming, and the RaPID nonstandard macrocyclic-peptide platform (Hiroaki Suga)

> Honesty note (required): this repository records a publicly visible "Nobel-candidate" topic. "Nobel-worthy" here is a topic-selection judgment based on public visibility and influence; it is NOT a prize prediction and reports NO original research. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass, and `sorry` does not mean a proof has been completed.

## 1. Background

The natural ribosome can only assemble peptide chains from the 20 proteinogenic amino acids, and the substrate specificity of aminoacyl-tRNA synthetases (ARS) together with the ribosome's elongation rules confine the available building blocks to a small set. Conventional genetic-code expansion follows the "orthogonal ARS/tRNA pair + amber stop-codon suppression" route (e.g., the Schultz group), which usually incorporates only one or a few nonnatural amino acids structurally close to natural ones and can scarcely introduce N-methyl amino acids, D-amino acids, beta/gamma-amino acids, or build macrocyclic backbones at scale.

The Japanese chemist **Hiroaki Suga** (University of Tokyo, b. 1963-02-21) started from the foundational question of the RNA world / artificial ribozymes and bypassed protein ARS altogether: he used an **artificially evolved RNA catalyst (ribozyme)** to charge nonnatural amino acids onto tRNA, then combined this aminoacylation technology with a reconstituted cell-free translation system and mRNA display into an integrated "genetic-code reprogramming + trillion-scale nonstandard macrocyclic-peptide screening" platform.

Three connected technical strands:

1. **Flexizyme (flexible aminoacylation ribozyme):** a family of artificial RNAs obtained by in-vitro evolution that recognize only the tRNA 3' end (RCCA-3', R = G/A, the position-73 discriminator base) and tolerate a broad range of amino/hydroxy-acid side chains and many tRNAs; they acylate activated carboxylic acids (cyanomethyl ester CME, dibenzyl ester DBE, etc.) onto the terminal A76 hydroxyl of tRNA to prepare nearly unrestricted acyl-tRNAs.
2. **FIT (Flexible In-vitro Translation):** in a reconstituted cell-free system the corresponding ARS is omitted to vacate codons, and flexizyme-precharged nonstandard acyl-tRNAs are added to reassign those codons to nonproteinogenic building blocks, so the ribosome expresses nonstandard peptides bearing N-methyl, D-, beta/gamma-amino acids or macrocyclic scaffolds.
3. **RaPID (Random nonstandard Peptide Integrated Discovery):** coupling the nonstandard-peptide library to mRNA display (each peptide covalently linked to its encoding mRNA via a puromycin linker); after several rounds of affinity enrichment against any chosen protein target, de novo high-affinity, selective binders are isolated from a trillion (10^12)-scale library in about one to two weeks.

## 2. Key Researchers and Institutions

- **Hiroaki Suga**, b. 1963-02-21; B.Eng. (1986) and M.Eng. (1989) from Okayama University; Ph.D. in Chemistry from MIT (1994, advisor Satoru Masamune, thesis on catalytic antibodies); postdoctoral work 1994-1997 in Jack W. Szostak's lab at Harvard Medical School / Massachusetts General Hospital (RNA world and artificial ribozymes); joined SUNY Buffalo as Assistant Professor in 1997, tenured Associate Professor in 2002; moved to the University of Tokyo Research Center for Advanced Science and Technology (RCAST) in 2003, Professor from 2005, and Professor in the Department of Chemistry, Graduate School of Science, from 2010.
- Platform translation and industry: founder of **PeptiDream Inc.** (Tokyo; listed on TSE in 2006, now Prime Market; develops nonstandard peptide therapeutics and peptide-drug conjugates PDC with global pharma partners) and, from 2017, MiraBiologics Inc.; team members include Shoji, Miyagawa, Kawakami, Katoh, Goto and others.

## 3. Milestone Papers and Evidence

1. **Saito, Kourouklis & Suga (2001)**, *EMBO Journal* 20:1797-1806, "An in vitro evolved precursor tRNA with aminoacylation activity": the first precursor-tRNA ribozyme with aminoacylation activity, evolved from a random RNA pool by in-vitro selection; the origin of flexizyme.
2. **Bessho, R. & Suga (2002)**, *Nature Biotechnology* 20(7):723-728: a programmable ribozyme charging nonnatural amino acids onto tRNA.
3. **Murakami, Saito & Suga (2003)**, *Chemistry & Biology* 10:655-662: a 45-nt broad-spectrum tRNA-aminoacylation catalyst active toward many tRNAs and Phe analogs, later named flexizyme.
4. **Murakami, Ohta, Goto, Sako & Suga (2006)**, *Nucleic Acids Symposium Series* 50:35-36 (DOI 10.1093/nass/nrl018): the flexizyme system coupled to cell-free translation for site-specific/multiple incorporation of nonnatural amino and hydroxy acids via amber/frameshift or sense-codon suppression.
5. **Yamagishi, Shoji, Miyagawa, Kawakami, Katoh, Goto & Suga (2011)**, *Chemistry & Biology* 18(12):1562-1570 (DOI 10.1016/j.chembiol.2011.09.013): the first RaPID paper. A ribosome-expressed "natural-product-like" macrocyclic N-methyl-peptide de novo library (N-(2-chloroacetyl)-D-tryptophan ClAc-D-Trp intramolecularly cyclizes with the downstream Cys thiol via a nonreducible thioether), coupled to mRNA display, yielded the anti-E6AP macrocyclic N-methyl peptide CM11-1 (Kd approx. 0.60 nM), strongly inhibiting polyubiquitination of p53, demonstrating rapid discovery of potent binders against arbitrary therapeutic targets.

**Predecessor (honest note):** mRNA display was introduced by Roberts & Szostak (1997) as a general in-vitro display/selection method and is NOT Suga's original contribution; Suga's original contribution is the fusion of flexizyme + FIT genetic-code reprogramming of nonstandard/macrocyclic peptides with mRNA display into RaPID.

## 4. Applications and Production Process

- **Applications:** de novo inhibitors and agonists in the "middle molecule" space between small molecules and antibodies; blocking protein-protein interactions; peptide-drug conjugates (PDC); macrocyclic ligands for undruggable targets; N-methylation, D-configuration and macrocyclic scaffolds confer structural rigidity, high target affinity, protease resistance and some membrane permeability.
- **Process points:**
  1. Flexizyme catalysis: activated CME/DBE esters acylate the tRNA A76 hydroxyl in the presence of Mg2+, giving pure nonstandard acyl-tRNAs without competing acylation;
  2. FIT reprogramming: the corresponding ARS is removed from the reconstituted system, target codons are reassigned to precharged acyl-tRNAs, and the ribosome synthesizes N-methyl/D-/beta/gamma-nonstandard peptides; ClAc-D-Trp cyclizes intramolecularly with downstream Cys to form a nonreducible thioether macrocycle;
  3. mRNA-display selection: a peptide-puromycin-mRNA covalent library undergoes multiple rounds of affinity enrichment against a biotinylated target, amplification and sequencing to yield nM-scale selective binders.

## 5. Open Problem (qualitative profile, not a single provable theorem)

Given a target protein and the FIT system, can one establish predictive design rules mapping the available building-block library (N-methyl/D-/beta/gamma-/aryl analogs), codon-reprogramming scheme, cyclization chemistry and library diversity to the affinity, selectivity, protease stability and membrane permeability of enrichable peptides, moving screening success and cycle time from empirical to predictable design?

## 6. Expected Contribution

- Provide a fast, iterative de-novo ligand-discovery engine for the "middle molecule" region between small molecules and antibodies;
- Extend the genetic code beyond the 20 natural amino acids to arbitrary chemical building blocks for chemical and synthetic biology;
- The platform has entered drug pipelines through PeptiDream and other companies with global pharma partners, showing translation from a foundational ribozyme to industry.

## 7. Limitations and Risks

- "Nobel-worthy" is a topic-selection judgment based on public visibility and influence; it does NOT predict a prize and reports no original research. Suga has not received the Nobel Prize in Chemistry; there is no Clarivate Citation Laureate endorsement, and the 2023 Wolf Prize in Chemistry was shared with Chuan He and Jeffery W. Kelly.
- mRNA display is a mature general display method whose original attribution belongs to Roberts/Szostak; commercial success of the platform does not equal a single scientific theorem prize.
- Reprogramming efficiency, building-block accessibility, regioselectivity of cyclization, and permeability/oral bioavailability remain empirically constrained; lead peptides require long pharmaceutical development to reach the clinic.
- `candidateStatement` is a placeholder True and `sorry` is an unproved goal; the cloud has no Lean/Mathlib and lake build is not guaranteed.

## 8. Key References

- Wolf Foundation: 2023 Wolf Prize in Chemistry (Chuan He / Hiroaki Suga / Jeffery W. Kelly) — https://wolffund.org.il/congratulations-2023-wolf-prize-laureates-were-announced/
- The University of Tokyo: Professor Hiroaki Suga wins 2023 Wolf Prize in Chemistry — https://www.u-tokyo.ac.jp/focus/en/articles/z0106_00854.html
- Japan Academy Prize (2024) to Hiroaki Suga, work outline (flexizyme / FIT / RaPID) PDF — https://www.japan-acad.go.jp/pdf/youshi/114en/suga_hiroaki.pdf
- Saito, Kourouklis & Suga 2001, EMBO J. 20:1797-1806 (first in-vitro evolved aminoacylating ribozyme)
- Murakami, Saito & Suga 2003, Chemistry & Biology 10:655-662 (flexizyme)
- Murakami, Ohta, Goto, Sako & Suga 2006, Nucleic Acids Symp. Ser. 50:35-36, DOI 10.1093/nass/nrl018 — https://academic.oup.com/nass/article/50/1/35/1340822
- Yamagishi, Shoji, Miyagawa, Kawakami, Katoh, Goto & Suga 2011, Chemistry & Biology 18(12):1562-1570, DOI 10.1016/j.chembiol.2011.09.013 (first RaPID paper, anti-E6AP macrocyclic peptide) — https://www.cell.com/cell-chemical-biology/fulltext/S1074-5521(11)00354-1
- Stanford Sarafan ChEM-H speaker biography (Suga CV, awards, PeptiDream/MiraBiologics) — https://chemh.stanford.edu/events/macrocyclic-peptides-and-neobiologics-therapeutic-innovation
- American Peptide Society Suga Group profile (flexizyme / FIT / RaPID account) — https://www.americanpeptidesociety.org/global-peptide-groups/suga-group/

## 9. Repository Structure

```
doubao-nobel-flexizyme-rapid-peptide-skill/
├── README.md          # Chinese summary (this paired document)
├── README.en.md      # English version, section-by-section aligned with the Chinese
├── Topic.lean        # Lean 4 open-problem stub (namespace NobelDaily, sorry unproved)
├── lakefile.toml     # lake config, lean_lib NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## 10. License

This repository is licensed under the **Apache License 2.0**. It records a public
topic for research tracking only and constitutes no medical or investment advice.
