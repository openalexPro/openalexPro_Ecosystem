# Compliance report: openalexPro

- **Verdict:** 🟢 compliant (0 MUST, 0 SHOULD to fix)
- **Package:** openalexPro 0.19.0.9000 &middot; [openalexPro/openalexPro](https://github.com/openalexPro/openalexPro) @ dev 2a7805d
- **Kind:** writer (prefix `oapro`)
- **Corpus:** built with `oapro_example_corpus()`
- **Standard:** [STANDARD.md](https://github.com/openalexPro/openalexPro_Ecosystem/blob/main/STANDARD.md) 0.1 (checker openalexStandard 0.1.0)

🔴 MUST fails · 🟡 SHOULD fails or needs review · 🟢 passes · ⚪ n/a or not checked

## To fix

Nothing: every checked rule passes.

## To review

The code cannot check these; a person has to.

- 🟡 **Q2** (SHOULD): _query.json is enough to repeat the download. is `_query.json` enough to repeat the download? (review)

<details markdown="1">
<summary>All 51 rules</summary>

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
| D5 | MUST | 🟢 pass | sha256:e98e3371e17f5c3ad95088001ba755d380ab0e9b1bf39c3f72306d1348b31784 |  |
| Q1 | MUST | 🟢 pass |  |  |
| Q2 | SHOULD | 🟡 manual | is `_query.json` enough to repeat the download? (review) |  |
| Q3 | SHOULD | 🟢 pass |  |  |
| Q4 | MUST | 🟢 pass | present in the delivered corpus |  |
| I1 | MUST | 🟢 pass | 2 OpenAlex ids |  |
| I2 | MUST | ⚪ n/a | only OpenAlex ids |  |
| I3 | MUST | 🟢 pass | `https://openalex.org/<id>` |  |
| I4 | SHOULD | 🟢 pass |  |  |
| I5 | MUST | 🟢 pass | `oapro` |  |
| I6 | SHOULD | 🟢 pass |  |  |
| I7 | MUST | 🟢 pass |  |  |
| P1 | MUST | 🟢 pass | `openalexPro` |  |
| P2 | MUST | ⚪ n/a | does not use openalexPro |  |
| P2a | SHOULD | 🟢 pass | standard 0.1 |  |
| P3 | MUST | ⚪ n/a | applies to `openalexImport*` packages |  |
| P4 | MUST | 🟢 pass | test: testthat/test-031-ecosystem_standard.R:12 |  |
| P6 | MUST | 🟢 pass | MIT; listed |  |
| P6a | SHOULD | 🟢 pass | CITATION.cff; pkgdown (dev/main branches not checked) |  |
| P7 | MUST | 🟢 pass | `oapro_example_corpus()` |  |
| P7a | MUST | ⚪ n/a | applies to annotator |  |
| K1 | MUST | 🟢 pass | 1 link file(s) |  |
| K2 | MUST | 🟢 pass |  |  |
| K4 | MUST | 🟢 pass | 0 outside end(s), all DOI/URL/`<scheme>:` |  |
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
