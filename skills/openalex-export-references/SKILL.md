---
name: openalex-export-references
description: Export a literature corpus (Parquet folder of OpenAlex works) to a reference manager or citation format with openalexConvert — straight into Zotero, to CSL-JSON, or via pandoc to BibTeX, BibLaTeX and others. Use when the user wants the corpus in Zotero, a .bib file, CSL-JSON, or "references for my manuscript".
metadata:
  type: problem
---

# Export a corpus as references

Details: package skill `openalex-convert`.

```r
library(openalexConvert)
corpus_to_csljson(corpus = "review_search/parquet", output = "csljson")  # folder of chunks
corpus_export_via_pandoc(corpus = "review_search/parquet", output = "refs.bib", to = "biblatex")
corpus_to_zotero(corpus = "review_search/parquet", collection = "Review 2026")
# Zotero must be running (local API)
```

- Zotero import uses Zotero's local API; the item's Extra field gets `OpenAlex: W…` so
  the item can be matched again.
- `existing =` (`"skip"`, `"update"`, `"overwrite"`) decides what happens to works
  already in Zotero; `tags =` adds tags per OpenAlex ID (a data.frame or Parquet path).
- pandoc must be installed for `corpus_export_via_pandoc()`.
