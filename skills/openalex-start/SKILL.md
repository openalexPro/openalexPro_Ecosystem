---
name: openalex-start
description: Start here for literature work with the openalexPro ecosystem of R packages — what each package does, how they fit together around one corpus format (a Parquet folder of OpenAlex works), and which skill to use next. Use when the user asks how to search OpenAlex from R, build a literature corpus, do a systematic or scoping review, snowball citations, screen papers, export to Zotero, or asks "which openalex package do I need".
metadata:
  type: problem
---

# The openalexPro ecosystem: getting started

All packages read and write one format, a **corpus**: a folder of Parquet files with
one row per work in OpenAlex's schema, plus `_dataset.json` (what it holds, made by
whom) and, for searches, `_query.json`. A corpus from one package is input to the next.

| Task | Package | Skill |
|---|---|---|
| Search OpenAlex and download a corpus | openalexPro | `openalex-build-corpus` |
| Work offline on the full OpenAlex snapshot | openalexSnapshot | `openalex-build-corpus` |
| Follow citations from key papers | openalexSnowball | `openalex-snowball-search` |
| Add Zenodo, policy or Overton documents | openalexImportZenodo, openalexImportPolicy, openalexImportOverton | `openalex-add-other-sources` |
| Rank or screen works for relevance | openalexVectorComp | `openalex-screen-relevance` |
| Export to Zotero, CSL-JSON, BibTeX | openalexConvert | `openalex-export-references` |
| Serve a corpus as a local OpenAlex-like API | openalexAPI | `openalex-serve-corpus` |
| Settings, API keys, installing skills | openalexEcosystemCore | `openalex-ecosystemcore` |

## Setup

```r
install.packages("openalexPro", repos = c("https://openalexpro.r-universe.dev", "https://cloud.r-project.org"))
keyring::key_set("API_openalex")   # OpenAlex API key, read via openalexEcosystemCore::eco_key()
```

Install other packages the same way. Each package has its own skill
(`openalex-pro`, `openalex-snapshot`, …), installed with
`openalexEcosystemCore::skill_install(which = "packages")`.

## A typical review

1. Build the search corpus (`openalex-build-corpus`).
2. Optionally widen it by snowballing (`openalex-snowball-search`) and add grey literature
   (`openalex-add-other-sources`).
3. Screen or rank it (`openalex-screen-relevance`).
4. Export the result to a reference manager (`openalex-export-references`).

Keep each step's corpus in its own folder; never write into the input corpus.
Read any corpus with `openalexPro::read_corpus("<folder>")`.
