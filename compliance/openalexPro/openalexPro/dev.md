# Compliance report: openalexPro

- **Verdict:** 🟢 compliant (0 MUST, 0 SHOULD to fix)
- **Package:** openalexPro 0.22.0.9000 &middot; [openalexPro/openalexPro](https://github.com/openalexPro/openalexPro) @ dev 94d5949
- **Kind:** writer (prefix `oapro`)
- **Corpus:** built with `oapro_example_corpus()`
- **Standard:** [STANDARD.md](https://github.com/openalexPro/openalexPro_Ecosystem/blob/main/STANDARD.md) 0.2 (checker openalexEcosystemCore 0.2.0)

🔴 MUST fails · 🟡 SHOULD fails or needs review · 🟢 passes · ⚪ n/a or not checked

## To fix

Nothing: every checked rule passes.

## To review

The code cannot check these; a person has to.

- 🟡 **Q2** (SHOULD): _query.json is enough to repeat the download. is `_query.json` enough to repeat the download? (review)
- 🟡 **P8** (MUST): Settings and API keys via openalexEcosystemCore. review environment variable and keyring reads (settings belong in eco_*, keys via eco_key()): `R/api_call.R:282`

<details markdown="1">
<summary>All 55 rules</summary>

| Rule | Level | Status | Details | Fix |
|---|---|---|---|---|
| L1 | MUST | 🟢 pass | 1 Parquet file(s) |  |
| L2 | MUST | 🟢 pass | 1 `query=` partition(s) |  |
| L3 | MUST | 🟢 pass |  |  |
| L4 | MUST | 🟢 pass |  |  |
| L5a | MUST | ⚪ n/a | applies to consumer, transformer, annotator |  |
| L5b | MUST | 🟢 pass |  |  |
| L5c | MUST | ⚪ n/a | applies to consumer, transformer, annotator |  |
| S1 | MUST | 🟢 pass | 1 works file(s) |  |
| S2 | MUST | 🟢 pass | names and top-level types (nested fields not checked) |  |
| S3 | SHOULD | 🟢 pass |  |  |
| S5 | MUST | 🟢 pass | no extra columns |  |
| S5a | MUST | 🟢 pass | reserved: `abstract`, `citation`, `page` (meaning not checked) |  |
| S6 | MUST | 🟢 pass |  |  |
| D1 | MUST | 🟢 pass |  |  |
| D2 | MUST | 🟢 pass |  |  |
| D3 | MUST | 🟢 pass |  |  |
| D4 | MUST | ⚪ n/a | applies to consumer, transformer, annotator |  |
| D5 | MUST | 🟢 pass | sha256:95cd6ff5f701a9c2d8fa205789cb81d9daa7b6e934117ec9ccfe309b08d66eac |  |
| Q1 | MUST | 🟢 pass |  |  |
| Q2 | SHOULD | 🟡 manual | is `_query.json` enough to repeat the download? (review) |  |
| Q3 | SHOULD | 🟢 pass |  |  |
| Q4 | MUST | 🟢 pass | present in the delivered corpus |  |
| I1 | MUST | 🟢 pass | 2 OpenAlex ids |  |
| I2 | MUST | ⚪ n/a | only OpenAlex ids |  |
| I3 | MUST | 🟢 pass | `<id>` |  |
| I4 | SHOULD | 🟢 pass |  |  |
| I5 | MUST | 🟢 pass | `oapro` |  |
| I6 | SHOULD | 🟢 pass |  |  |
| I7 | MUST | 🟢 pass |  |  |
| P1 | MUST | 🟢 pass | `openalexPro` |  |
| P2 | MUST | ⚪ n/a | does not use openalexPro |  |
| P2a | SHOULD | 🟢 pass | standard 0.2 |  |
| P3 | MUST | ⚪ n/a | applies to `openalexImport*` packages |  |
| P4 | MUST | 🟢 pass | test: testthat/test-031-ecosystem_standard.R:17 |  |
| P6 | MUST | 🟢 pass | MIT; listed |  |
| P6a | SHOULD | 🟢 pass | CITATION.cff; pkgdown (dev/main branches not checked) |  |
| P7 | MUST | 🟢 pass | `oapro_example_corpus()` |  |
| P7a | MUST | ⚪ n/a | applies to annotator |  |
| P8 | MUST | 🟡 manual | review environment variable and keyring reads (settings belong in eco_*, keys via eco_key()): `R/api_call.R:282` |  |
| P9 | MUST | 🟢 pass | `R (>= 4.5)` |  |
| P10 | MUST | 🟢 pass | argument names follow P10 |  |
| P11 | SHOULD | 🟢 pass | `openalex-pro` |  |
| K1 | MUST | 🟢 pass | 1 link file(s) |  |
| K2 | MUST | 🟢 pass |  |  |
| K4 | MUST | 🟢 pass | 0 outside end(s), all DOI/URL/`W<n>`/`<scheme>:` |  |
| A1 | MUST | ⚪ n/a | applies to consumer, transformer, annotator |  |
| A2 | MUST | ⚪ n/a | applies to consumer, transformer, annotator |  |
| T1 | MUST | ⚪ n/a | applies to transformer |  |
| T2 | MUST | ⚪ n/a | applies to transformer, annotator |  |
| T3 | MUST | ⚪ n/a | applies to transformer |  |
| N1 | MUST | ⚪ n/a | applies to annotator |  |
| N2 | MUST | ⚪ n/a | applies to annotator |  |
| N3 | MUST | ⚪ n/a | applies to annotator |  |
| C1 | MUST | ⚪ n/a | applies to consumer |  |
| API | MUST | 🟢 pass | `prepare_corpus()` builds the database |  |

</details>

## Provenance

Not derived from another corpus.
