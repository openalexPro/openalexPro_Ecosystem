---
name: openalex-screen-relevance
description: Rank or screen the works of a literature corpus for relevance with openalexVectorComp — embed titles and abstracts, compare them with reference (known relevant) works by cosine distance or a ridge model, and pick a threshold from labelled works. Use when the user wants to prioritise screening, find the most relevant papers in a large corpus, do semantic similarity against seed papers, or reduce a corpus before manual screening.
metadata:
  type: problem
---

# Screen a corpus for relevance

Details: package skill `openalex-vectorcomp`.

The workflow:

1. **Embed** the corpus and the reference works (known relevant papers), each with
   `embed_corpus(project_folder, backend = backend_config(...), corpus_name = , label = )`:
   the corpus with `label = "corpus"`, the reference works with `label = "reference"`.
   Each is a folder `project_folder/<corpus_name>`. Backends include OpenAI and local or
   hosted models; the key is kept in the keyring (see `openalex-ecosystemcore`).
2. **Distance** to the reference works: `distance_reference_cosine()`, or
   `distance_ridge()`, which fits a ridge model on the reference embeddings itself
   (`fit_ridge()` is only needed to fit separately).
3. **Score**: `score_reference_cosine(distance_parquet, output = )` or
   `score_ridge(…, output = )`.
4. **Threshold**: `calibrate_threshold()` with labelled works; the default metric is
   F1, `metric = "precision_at_recall"` with `recall_min =` sets a minimum recall.

`run_demo_openalex()` shows the whole pipeline on a small example.

Scores rank works; they do not replace screening. Report the model, the reference set
and the recall target in the methods.
