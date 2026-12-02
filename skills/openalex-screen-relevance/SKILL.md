---
name: openalex-screen-relevance
description: Rank or screen the works of a literature corpus for relevance with openalexVectorComp — embed titles and abstracts, compare them with reference (known relevant) works by cosine distance or a ridge model, and pick a threshold from labelled works. Use when the user wants to prioritise screening, find the most relevant papers in a large corpus, do semantic similarity against seed papers, or reduce a corpus before manual screening.
metadata:
  type: problem
---

# Screen a corpus for relevance

Details: package skill `openalex-vectorcomp`.

The workflow:

1. **Embed** the corpus: `embed_corpus(project_folder, backend = backend_config(...))`;
   the corpus is the folder `project_folder/<corpus_name>`.
   Backends include OpenAI and local or hosted models; the key is kept in the keyring
   (`API_embedding`, see `openalex-ecosystemcore`).
2. **Distance** to reference works (known relevant papers):
   `distance_reference_cosine()`, or fit a model on labels with `fit_ridge()` and
   `distance_ridge()`.
3. **Score**: `score_reference_cosine(distance_parquet, output = )` or
   `score_ridge(…, output = )`.
4. **Threshold**: `calibrate_threshold()` with labelled works and a minimum recall.

`run_demo_openalex()` shows the whole pipeline on a small example.

Scores rank works; they do not replace screening. Report the model, the reference set
and the recall target in the methods.
