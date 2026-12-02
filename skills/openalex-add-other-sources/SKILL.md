---
name: openalex-add-other-sources
description: Add documents that are not (or not well) in OpenAlex to a literature corpus — Zenodo deposits (openalexImportZenodo), climate and nature policy documents (openalexImportPolicy) and Overton policy-document searches (openalexImportOverton) — each turned into a corpus in OpenAlex's schema so it can be combined with an OpenAlex corpus. Use when the user wants grey literature, policy documents, Zenodo records, Overton results or "documents beyond OpenAlex" in a review.
metadata:
  type: problem
---

# Add other sources to a corpus

Each importer fetches from its source into a project folder, then writes a corpus with
`<source>_as_corpus(…, output =)`. Works get IDs that cannot clash with OpenAlex IDs and
keep a link to the OpenAlex work where one exists.

| Source | Package (skill) | Steps |
|---|---|---|
| Zenodo | openalexImportZenodo (`openalex-importzenodo`) | `zenodo_fetch(community = …, project_folder = )`, then `zenodo_as_corpus(project_folder, output = )`; `zenodo_update()` refreshes |
| Policy documents | openalexImportPolicy (`openalex-importpolicy`) | `policy_build()` once, `policy_search()` to look, then `policy_as_corpus(output = , country = , type = )` |
| Overton | openalexImportOverton (`openalex-importoverton`) | `overton_fetch(<search>, project_folder = )` (needs an Overton key), then `overton_as_corpus(project_folder, output = )` |

API keys are kept in the keyring (`openalex-ecosystemcore`): `API_zenodo`
(optional), `API_overton`.

The resulting corpora are separate folders. Combine them with the OpenAlex corpus when
reading (e.g. `openalexPro::read_corpus()` on each, then bind), or screen each
(`openalex-screen-relevance`) and export (`openalex-export-references`).
