---
name: openalex-export-references
description: Export a literature corpus (Parquet folder of OpenAlex works) to a reference manager or citation format with openalexConvert — straight into Zotero, to CSL-JSON, or via pandoc to BibTeX, BibLaTeX, Word, HTML and others. Use when the user wants the corpus in Zotero, a .bib file, CSL-JSON, or "references for my manuscript".
metadata:
  type: problem
---

# Export a corpus as references

Details: package skill `openalex-convert`.

```r
library(openalexConvert)
corpus_to_csljson(corpus = "review_search/parquet", output = "csljson")  # folder of chunks
corpus_export_via_pandoc(corpus = "review_search/parquet", output = "refs.bib", to = "biblatex")
corpus_to_zotero(corpus = "review_search/parquet")   # Zotero must be running
```

- `corpus_export_via_pandoc()` writes BibTeX or BibLaTeX only; for other formats
  (`docx`, `html`, `markdown`, …) use `corpus_to_csljson()` then `csljson_convert_pandoc()`.
  pandoc and the rmarkdown package must be installed.
- A plain Zotero import needs no key; the item's Extra field gets `OpenAlex: W…` so the
  item can be matched again. `existing = "update"`/`"overwrite"`, `tags` and
  `collection` use Zotero's local API (Zotero 10, key in keyring entry `API_zotero_local`).
- `existing =` (`"skip"`, `"update"`, `"overwrite"`) decides what happens to works
  already in Zotero; `tags =` adds tags per OpenAlex ID (a data.frame or Parquet path).
