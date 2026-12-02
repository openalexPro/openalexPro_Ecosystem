---
name: openalex-serve-corpus
description: Serve a local literature corpus (Parquet folder of OpenAlex works) as an OpenAlex-compatible web API with openalexAPI, so tools that speak the OpenAlex API (including openalexPro, scripts and web apps) can query the local corpus. Use when the user wants to query a corpus over HTTP, share a corpus with others on a network, run the OpenAlex API offline, or run the openalexAPI Docker image.
metadata:
  type: problem
---

# Serve a corpus as a local OpenAlex API

Details: package skill `openalex-api`.

```r
library(openalexAPI)
prepare_corpus("review_search/parquet")          # optional: prepares and caches once
serve_corpus("review_search/parquet", port = 8000)
# then e.g. http://localhost:8000/works?search=pollination&per_page=10
```

- Filters, search, `select`, paging and `group_by` follow the OpenAlex API; answers
  carry full OpenAlex URLs as IDs, like the real API.
- The default `host = "127.0.0.1"` serves only this computer; another host (e.g.
  `"0.0.0.0"`) opens the corpus to the network, with no access control.
- Classic URLs and OQL are translated by OpenAlex's free `/query` endpoint (needs the
  network); OQO queries run fully offline. `GET /corpus` describes what is served, and
  `/app` is a web page for running queries.
- A Docker image is published for running it as a service.
