---
name: openalex-build-corpus
description: Build a literature corpus from OpenAlex with the openalexPro ecosystem — turn a search (keywords, filters, OQL, a list of DOIs or IDs) into a Parquet corpus with openalexPro::pro_query() and pro_fetch(), count first with pro_count(), use OpenAlex collections for large queries, or extract works from a local OpenAlex snapshot with openalexSnapshot. Use when the user wants to search OpenAlex, download search results, get works for a list of DOIs, or build the corpus for a review.
metadata:
  type: problem
---

# Build a corpus from OpenAlex

Details of each function are in the package skills `openalex-pro` and
`openalex-snapshot`.

## From the API (openalexPro)

```r
library(openalexPro)
url <- pro_query(entity = "works", search = "ecosystem services valuation",
                 publication_year = "2015-2024", type = c("article", "review"))
pro_count(url)                                  # check the size first
pro_fetch(url, project_folder = "review_search") # downloads, converts to Parquet
works <- read_corpus("review_search/parquet", return_data = TRUE)
```

- Filters are named arguments of `pro_query()`; a vector means OR. `options =` takes
  other parameters (`sort`, `sample`, `seed`).
- `pro_query()` also takes `doi =` or `id =` (a list of works), `oql =` (OpenAlex Query
  Language) and `select =` to keep fewer fields.
- `pro_fetch()` resumes an interrupted download (`resume = TRUE`); `overwrite = TRUE`
  starts again.
- Very large result sets: an OpenAlex collection with `pro_collection()` (needs the
  collections key, see `openalex-ecosystemcore`).
- Keep the query in the corpus: `_query.json` is written next to the data; cite it in
  the methods.

## From a local snapshot (openalexSnapshot)

When the user has the OpenAlex snapshot on disk (hundreds of GB), build the indexes
once with `build_corpus_index()` and extract works with `lookup_by_id()` (IDs) or
`lookup_by_doi()`. No API key or rate limit, but the snapshot is only as current as
its download. The works extract has a `_dataset.json` naming the snapshot release, but no `query=`
partitions or link table.

## Next

Snowball (`openalex-snowball-search`), add other sources (`openalex-add-other-sources`),
screen (`openalex-screen-relevance`) or export (`openalex-export-references`).
