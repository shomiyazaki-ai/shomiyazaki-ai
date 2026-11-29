# Sho Miyazaki

**Computational biophysics · Molecular modeling · Scientific reproducibility**

[ORCID](https://orcid.org/0009-0001-1577-1217)

My background is in molecular dynamics, protein–nucleic acid interactions, AI-based biomolecular modeling, and communications engineering. This page brings together my publicly available independent research records and a historical master's research overview.

The independent studies focus on specific questions about experimental references, structural comparisons, benchmark assumptions, and computational evidence. They are intended as bounded, reusable records rather than broad claims about model performance or biological mechanisms.

## Research records

### Structural biology and molecular modeling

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

Five selected tetrahedral carbon centers in two public PoseBusters test fixtures retained their local orientation under a fixed crystal-derived graph and atom mapping. A difference from a published whole-molecule stereochemistry verdict remains unresolved; the two measurements have not been established as equivalent.

**Resources:** Fixed-case analysis, atom mappings, source-file retrieval instructions and numerical controls.

[Archived software and technical record (Zenodo)](https://doi.org/10.5281/zenodo.23293259) · [Repository and reproducibility](https://github.com/shomiyazaki-ai/tankbind-local-stereo-case-audit)

### Computational chemistry

#### SAMPL8 pKa — experimental-reference version sensitivity (2026)

For a selected three-compound remeasurement subset, changing the experimental reference values while holding predictions and state-transition assignments fixed changed the relative error ordering of two calculations. This illustrates reference-version sensitivity within the selected subset, not benchmark-wide ranking instability.

**Resources:** Research Note, supplementary information, frozen inputs, analysis code and numerical results.

[Research Note and archived evidence (Zenodo)](https://doi.org/10.5281/zenodo.23112909) · [Repository and reproducibility](https://github.com/shomiyazaki-ai/sampl8-pka-reference-sensitivity)

### Computational and engineering technical records

#### Boltz-2 — CPU execution and diagnostic boundaries (2026)

Two Boltz-2 inference attempts on a Windows 11 CPU-only system with approximately 16 GiB RAM ended at a memory stop. Neither returned a successful prediction. This companion technical record documents the execution evidence and the limits of isolated diagnostic checks; it is not a solution to full-model CPU inference.

**Resources:** Execution logs, monitoring summaries, diagnostic evidence and read-only verification.

[Archived technical record (Zenodo)](https://doi.org/10.5281/zenodo.23934898) · [Repository and verification](https://github.com/shomiyazaki-ai/boltz2-cpu-execution-diagnostic-boundaries)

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
