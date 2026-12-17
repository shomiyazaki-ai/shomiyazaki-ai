# Sho Miyazaki

**Computational biophysics · Molecular modeling · Scientific reproducibility**

[ORCID](https://orcid.org/0009-0001-1577-1217) · [LinkedIn](https://www.linkedin.com/in/sho-miyazaki-97141332b) · [Google Scholar](https://scholar.google.com/citations?user=3EaCFtwAAAAJ&hl=ja)

My background is in molecular dynamics, protein–nucleic acid interactions, AI-based biomolecular modeling, and communications engineering. This page brings together my publicly available independent research records and a historical master's research overview.

The independent studies focus on specific questions about experimental references, structural comparisons, benchmark assumptions, and computational evidence. They are intended as bounded, reusable records rather than broad claims about model performance or biological mechanisms.

## Research records

### Structural biology and molecular modeling

#### Space- and ground-grown nucleic acid crystals — local geometry (2026)

Across ten deposited DNA/RNA hybrid and racemic RNA structures and 13 fixed comparisons, this study quantified local sugar conformation and base-ring geometry. In the hybrids, median absolute sugar phase differences were 1.336° and 0.622° for the Na and K pairs, respectively. In the racemate, sugar phase and projected overlap-area difference ranges overlapped their corresponding ground–ground ranges at all evaluated positions or contacts. Four contacts showed larger normal-separation differences in the space–ground comparisons than in all ground–ground comparisons; two retained that relationship with a separate comparator. These deposited-model comparisons do not establish causality, equivalence or experimental distinguishability.

**Resources:** Technical Report, supplementary information, fixed coordinates and mappings, analysis and independent verification code, numerical results and provenance.

[Report and archived evidence (Zenodo, v1.0.0)](https://doi.org/10.5281/zenodo.25317940) · [Repository and reproducibility](https://github.com/shomiyazaki-ai/nucleic-acid-crystal-local-geometry)

#### Protein–RNA NMR ensembles — comparison-set sensitivity (2026)

In five experimental systems, residue pairs with submitted intermolecular NOE restraints had lower median distance dispersion under the primary contact definition. The difference was sensitive to the comparison set: the median across systems changed from −0.576 Å to −0.023 Å when restricted to the specified close-distance subset. A comparison of two depositions from the same experiment also illustrated how changes in the ensemble and contact set can offset each other. These are descriptive observations, not evidence of a causal effect of NOEs on molecular flexibility.

**Resources:** Technical Report, supplementary information, qualified restraint labels, deposited coordinates, analysis and verification code.

[Report and archived evidence (Zenodo)](https://doi.org/10.5281/zenodo.24640122) · [Repository and reproducibility](https://github.com/shomiyazaki-ai/protein-rna-nmr-comparison-set-sensitivity)

#### Boltz-2 — experimental-reference sensitivity of MPC1L–MPC2 (2026)

A fixed Boltz-2 complex prediction was compared with four experimental structures under a common interface alignment protocol. Agreement depended on the experimental reference; an exploratory fixed AlphaFold-derived structure showed the same qualitative ordering. This is a selected-coordinate comparison, not a general ranking of prediction models.

**Resources:** Technical Note, supplementary information, fixed structures, interface masks, comparison results and verification code.

[Report and archived evidence (Zenodo)](https://doi.org/10.5281/zenodo.23910491) · [Repository and reproducibility](https://github.com/shomiyazaki-ai/boltz2-mpc-reference-structure-comparison)

#### BioEmu — sensitivity to sequential structural filtering (2026)

Using a fixed benchmark of 154 systems and 112 matched comparisons, this study examined how geometry and peptide-ω screening changed operational foldedness and stability estimates. Changes were heterogeneous, and matched-pair subtraction could amplify or cancel system-level shifts. The results do not establish thermodynamic correction or general predictive improvement.

**Resources:** Technical Note, supplementary information, frozen numerical outputs and independent saved-array verification.

[Report and archived evidence (Zenodo, v1.1.0)](https://doi.org/10.5281/zenodo.23660292) · [Repository and reproducibility](https://github.com/shomiyazaki-ai/bioemu-filter-sensitivity-ntbe-x2-omega)

#### HPacker — stage-wise extreme atomic proximity (2026)

A fixed set of 200 BioEmu frames was examined across six side-chain reconstruction stages. In 147 frames, at least one identical atom pair showed extreme proximity, its absence, and subsequent reappearance. The reconstruction stages are algorithmic updates, not physical time; the results do not estimate a general packing failure rate.

**Resources:** Technical Note, supplementary information, archived stage structures and read-only verification scripts.

[Report and archived evidence (Zenodo, v1.1.0)](https://doi.org/10.5281/zenodo.23717073) · [Repository and reproducibility](https://github.com/shomiyazaki-ai/hpacker-stagewise-proximity-x4)

#### TankBind — local stereochemistry audit (2026)

Five selected tetrahedral carbon centers in two public PoseBusters test fixtures retained their local orientation under a fixed crystal-derived graph and atom mapping. A December 2026 follow-up using the PoseBusters 0.7.0 identity module on three fixed fixtures returned True for 3AR and MTI and False for T1C for both stereochemistry checks. The historical cause of the published 3AR False label remains unresolved; the local and whole-molecule measurements have not been established as equivalent. No general TankBind performance or PoseBusters error claim is made.

**Resources:** Fixed-case analysis, atom mappings, source-file retrieval instructions, numerical controls and a separate post-release README addendum (not part of the archived v1.0.0 files).

[Archived software and technical record (Zenodo, v1.0.0)](https://doi.org/10.5281/zenodo.23293259) · [Repository and reproducibility](https://github.com/shomiyazaki-ai/tankbind-local-stereo-case-audit) · [Fixed follow-up documentation](https://github.com/shomiyazaki-ai/tankbind-local-stereo-case-audit/blob/17ec7ae134d74e9aa0be78feb6922ac9364392d3/README.md#post-release-follow-up-provenance-of-the-3ar-result-14-december-2026)

### Computational chemistry

#### SAMPL8 pKa — experimental-reference version sensitivity (2026)

For a selected three-compound remeasurement subset, changing the experimental reference values while holding predictions and state-transition assignments fixed changed the relative error ordering of two calculations. This illustrates reference-version sensitivity within the selected subset, not benchmark-wide ranking instability.

**Resources:** Research Note, supplementary information, frozen inputs, analysis code and numerical results.

[Research Note and archived evidence (Zenodo)](https://doi.org/10.5281/zenodo.23112909) · [Repository and reproducibility](https://github.com/shomiyazaki-ai/sampl8-pka-reference-sensitivity)

### Computational and engineering technical records

#### Boltz-2 — CPU execution and diagnostic boundaries (2026)

This cumulative technical record retains two 263-token Boltz-2 CPU attempts that ended at memory stops on Windows 11. Version 1.1.0 adds two smaller nucleic-acid attempts that returned coordinates: an 18-token hybrid retained 63/63 evaluated sugar stereochemical signs under limited retrospective checks, while a 16-token L-RNA case retained 0/64 expected signs and showed severe local bond-geometry distortion. Isolated official potential checks were completed, but a further steering attempt stopped before model load. The record distinguishes execution, output completeness and chemical suitability; it does not establish general CPU feasibility, minimum RAM requirements or steering effectiveness.

**Resources:** Execution logs, monitoring summaries, diagnostic evidence, saved coordinates, chemical checks and read-only verification.

[Archived technical record (Zenodo, v1.1.0)](https://doi.org/10.5281/zenodo.25081754) · [Repository and verification](https://github.com/shomiyazaki-ai/boltz2-cpu-execution-diagnostic-boundaries) · [Previous version (v1.0.0)](https://doi.org/10.5281/zenodo.23934898)

#### BIDMC — respiratory-rate reference-path comparison (2026)

A fixed-window comparison across 53 BIDMC records examined numerical discordance between stored monitor respiratory rates and annotation-derived rates. Both paths originate from the same impedance-respiration signal; the results are not independent physiological ground truth or clinical validation.

**Resources:** Derived window-level tables, source-data retrieval instructions, analysis scripts and controls.

[Archived dataset and technical record (Zenodo)](https://doi.org/10.5281/zenodo.23334241) · [Repository and reproducibility](https://github.com/shomiyazaki-ai/bidmc-rr-reference-path-audit)

#### RTL-SDR — indoor spectral observations (2026)

Qualitative observations of displayed spectral transitions in the 875–890 MHz range using an RTL-SDR receiver, including changes associated with antenna connection and receiver settings. These are not calibrated bandwidth measurements or identification of a specific transmitter or signal.

**Resources:** Technical Report, original observation screenshots and image metadata; no raw IQ recordings.

[Report and supplementary archive (Zenodo)](https://doi.org/10.5281/zenodo.22907016)

## Historical master's research

#### Molecular dynamics of partially 2′,5′-linked RNA duplexes (circa 2020)

An overview of master's research at Tokyo Institute of Technology on RNA backbone connectivity, local conformation, molecular interactions and pressure conditions. The public overview describes the background, aims and computational methods only; simulation results and underlying data are not included.

[Historical research overview (GitHub)](https://github.com/shomiyazaki-ai/historical-2prime-5prime-rna-md)

## Using and citing these records

- Start with the Zenodo record for the archived report or technical resource and its version-specific DOI.
- Use the corresponding GitHub repository for available code, data provenance, verification instructions and documented limitations.
- Check the individual record's scope and licensing before reusing materials; third-party inputs may require separate retrieval or have different terms.

The independent records are not peer-reviewed journal articles. Their findings and reproducibility claims are limited to the conditions documented in each record.
