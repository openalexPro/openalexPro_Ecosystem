---
name: openalex-snowball-search
description: Snowball search (citation chasing) from key papers with openalexSnowball — find the works that cite the key papers (forward) and that they cite (backward), as a corpus of nodes and edges, through the OpenAlex API or a local snapshot. Use when the user wants backward or forward citation searching, citation chasing, a citation network, or to widen a review from seed papers.
metadata:
  type: problem
---

# Snowball search from key papers

Details: package skill `openalex-snowball`.

```r
library(openalexSnowball)
pro_snowball(doi = c("10.1038/nature12373", "10.1126/science.1259855"),
             output = "snowball")
sb <- read_snowball("snowball", return_data = TRUE)
sb$nodes   # the works; flags is_keypaper, is_citing, is_cited
sb$edges   # citations; edge_type = "core" (default: all three), "extended", "outside"
```

- Seeds are given as OpenAlex IDs (`identifier =`) or DOIs (`doi =`), not both.
- With a local OpenAlex snapshot, `snapshot =` uses it instead of the API; it needs the
  indexes from `openalexSnapshot::build_corpus_index()` and `build_citation_index()`,
  plus `build_doi_index()` for DOI seeds (see `openalex-snapshot`).
- The output holds `nodes/` (the works, partitioned by `relation=`), `edges/` and run
  metadata; it has no `_dataset.json` yet. Read it with `read_snowball()`, then screen it (`openalex-screen-relevance`),
  merge it with the search corpus, or export it (`openalex-export-references`).
- One round of snowballing is the usual method; for more rounds use the new works as
  seeds and record each round's folder.
