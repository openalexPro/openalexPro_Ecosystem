---
name: openalex-add-other-sources
description: Add documents that are not (or not well) in OpenAlex to a literature corpus — Zenodo deposits (openalexImportZenodo), climate and nature policy documents (openalexImportPolicy) and Overton policy-document searches (openalexImportOverton) — each turned into a corpus in OpenAlex's schema so it can be combined with an OpenAlex corpus. Use when the user wants grey literature, policy documents, Zenodo records, Overton results or "documents beyond OpenAlex" in a review.
metadata:
  type: problem
---

# Add other sources to a corpus

Each importer fetches from its source and already writes a usable corpus (Zenodo and
Overton into `<project_folder>/corpus/` with `links/`; Policy into its own data folder).
`<source>_as_corpus(…, output =)` is optional: it writes chosen searches or parts to
another folder, which must not be inside the project folder. Works get IDs that cannot
clash with OpenAlex IDs (e.g. `overton:<id>`); how they connect to OpenAlex works (DOIs,
link tables) differs per source; there may be none (Policy). See the package skills.

| Source | Package (skill) | Steps |
|---|---|---|
| Zenodo | openalexImportZenodo (`openalex-importzenodo`) | `zenodo_fetch(community = …, project_folder = )`; `zenodo_update()` refreshes; optionally `zenodo_as_corpus(project_folder, output = )` |
| Policy documents | openalexImportPolicy (`openalex-importpolicy`) | `policy_update()` (fetch and build the local copy), `policy_search()` to look, then `policy_as_corpus(output = , country = , type = )` |
| Overton | openalexImportOverton (`openalex-importoverton`) | `overton_fetch(<filters or url =>, project_folder = )` (needs an Overton key) writes `corpus/` and `links/` in the project folder; `overton_as_corpus(project_folder, output = )` combines searches |

API keys are kept in the keyring (`openalex-ecosystemcore`): `API_zenodo`
(optional), `API_overton`.

The resulting corpora are separate folders. Combine them with the OpenAlex corpus when
reading (e.g. `openalexPro::read_corpus()` on each, then bind), or screen each
(`openalex-screen-relevance`) and export (`openalex-export-references`).
