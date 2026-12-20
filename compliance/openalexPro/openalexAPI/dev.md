# Compliance report: openalexAPI

- **Verdict:** 🟢 compliant (0 MUST, 0 SHOULD to fix)
- **Package:** openalexAPI 0.1.10.9000 &middot; [openalexPro/openalexAPI](https://github.com/openalexPro/openalexAPI) @ dev f42c40e
- **Kind:** consumer
- **Corpus:** not a writer or transformer: no corpus built
- **Standard:** [STANDARD.md](https://github.com/openalexPro/openalexPro_Ecosystem/blob/main/STANDARD.md) 0.2 (checker openalexEcosystemCore 0.3.0)

🔴 MUST fails · 🟡 SHOULD fails or needs review · 🟢 passes · ⚪ n/a or not checked

## To fix

Nothing: every checked rule passes.

## To review

The code cannot check these; a person has to.

- 🟡 **L5a** (MUST): Deduplicating readers keep all partition values
- 🟡 **L5c** (MUST): Readers accept mixed partition depths and keys
- 🟡 **D4** (MUST): Readers work without _dataset.json
- 🟡 **A1** (MUST): Inputs are read-only. review writes for targets inside the input corpus: `R/corpus.R:100`, `R/corpus.R:120`, `R/corpus.R:142`, `R/corpus.R:857`, `R/execute.R:186`, … (6 in all)
- 🟡 **A2** (MUST): Accept any compliant corpus. no OpenAlex-only id patterns found; run it on a non-OpenAlex corpus
- 🟡 **C1** (MUST): Non-OpenAlex records converted or reported

<details markdown="1">
<summary>All 55 rules</summary>

| Rule | Level | Status | Details | Fix |
|---|---|---|---|---|
| L1 | MUST | ⚪ n/a | applies to writer, transformer |  |
| L2 | MUST | ⚪ n/a | applies to writer, transformer |  |
| L3 | MUST | ⚪ n/a | applies to writer, transformer |  |
| L4 | MUST | ⚪ n/a | applies to writer, transformer |  |
| L5a | MUST | 🟡 manual | review: Deduplicating readers keep all partition values |  |
| L5b | MUST | ⚪ n/a | applies to writer, transformer |  |
| L5c | MUST | 🟡 manual | review: Readers accept mixed partition depths and keys |  |
| S1 | MUST | ⚪ n/a | applies to writer, transformer |  |
| S2 | MUST | ⚪ n/a | applies to writer, transformer |  |
| S3 | SHOULD | ⚪ n/a | applies to writer, transformer |  |
| S5 | MUST | ⚪ n/a | applies to writer, transformer |  |
| S5a | MUST | ⚪ n/a | applies to writer, transformer |  |
| S6 | MUST | ⚪ n/a | applies to writer, transformer |  |
| D1 | MUST | ⚪ n/a | applies to writer, transformer |  |
| D2 | MUST | ⚪ n/a | applies to writer, transformer |  |
| D3 | MUST | ⚪ n/a | applies to writer, transformer |  |
| D4 | MUST | 🟡 manual | review: Readers work without _dataset.json |  |
| D5 | MUST | ⚪ n/a | applies to writer, transformer |  |
| Q1 | MUST | ⚪ n/a | applies to writer, transformer |  |
| Q2 | SHOULD | ⚪ n/a | applies to writer, transformer |  |
| Q3 | SHOULD | ⚪ n/a | applies to writer, transformer |  |
| Q4 | MUST | ⚪ n/a | applies to writer, transformer |  |
| I1 | MUST | ⚪ n/a | applies to writer, transformer |  |
| I2 | MUST | ⚪ n/a | applies to writer, transformer |  |
| I3 | MUST | ⚪ n/a | applies to writer, transformer |  |
| I4 | SHOULD | ⚪ n/a | applies to writer, transformer |  |
| I5 | MUST | ⚪ n/a | applies to writer, transformer, annotator |  |
| I6 | SHOULD | ⚪ n/a | applies to writer, transformer |  |
| I7 | MUST | ⚪ n/a | applies to writer, transformer, annotator |  |
| P1 | MUST | 🟢 pass | `openalexAPI` |  |
| P2 | MUST | ⚪ n/a | does not use openalexPro |  |
| P2a | SHOULD | 🟢 pass | standard 0.2 |  |
| P3 | MUST | ⚪ n/a | applies to `openalexImport*` packages |  |
| P4 | MUST | ⚪ n/a | applies to writer |  |
| P6 | MUST | 🟢 pass | MIT; listed |  |
| P6a | SHOULD | 🟢 pass | CITATION.cff; pkgdown (dev/main branches not checked) |  |
| P7 | MUST | ⚪ n/a | applies to writer, transformer |  |
| P7a | MUST | ⚪ n/a | applies to annotator |  |
| P8 | MUST | 🟢 pass | no own settings found |  |
| P9 | MUST | 🟢 pass | `R (>= 4.5)` |  |
| P10 | MUST | 🟢 pass | argument names follow P10 |  |
| P11 | SHOULD | 🟢 pass | `openalex-api` |  |
| K1 | MUST | ⚪ n/a | applies to writer, transformer |  |
| K2 | MUST | ⚪ n/a | applies to writer, transformer |  |
| K4 | MUST | ⚪ n/a | applies to writer, transformer |  |
| A1 | MUST | 🟡 manual | review writes for targets inside the input corpus: `R/corpus.R:100`, `R/corpus.R:120`, `R/corpus.R:142`, `R/corpus.R:857`, `R/execute.R:186`, … (6 in all) |  |
| A2 | MUST | 🟡 manual | no OpenAlex-only id patterns found; run it on a non-OpenAlex corpus |  |
| T1 | MUST | ⚪ n/a | applies to transformer |  |
| T2 | MUST | ⚪ n/a | applies to transformer, annotator |  |
| T3 | MUST | ⚪ n/a | applies to transformer |  |
| N1 | MUST | ⚪ n/a | applies to annotator |  |
| N2 | MUST | ⚪ n/a | applies to annotator |  |
| N3 | MUST | ⚪ n/a | applies to annotator |  |
| C1 | MUST | 🟡 manual | review: Non-OpenAlex records converted or reported |  |
| API | MUST | ⚪ n/a | applies to writer, transformer |  |

</details>

## Provenance

No corpus checked.
