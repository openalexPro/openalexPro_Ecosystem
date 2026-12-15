# openalexPro Ecosystem

How this directory is organised, and how to work across the packages in it.

**Last updated:** 2026-12-01

---

## Decision: independent clones, not submodules

The package directories are **independent git clones**, coordinated by a manifest
(`repos.tsv`) and a `Makefile`. There is no superproject that tracks package commits.
The same manifest also carries two non-package **support** repositories — see
"The manifest" below.

Submodules were considered and rejected. They earn their keep when a superproject's
job is to record *known-good combinations* of pinned release tags. That is not what
this directory is for — it is a workspace for active, parallel development across
eight independently released packages (DOI-archived once public). In that setting
submodules cost more than they return:

* every package commit needs a second superproject commit to bump the pointer, or the
  superproject sits permanently dirty;
* `git submodule update` leaves submodules on a detached HEAD, which fights the
  `claude/<description>`-branched-off-`dev` workflow;
* it is easy to push a superproject pointing at a submodule commit that was never
  pushed, which is unresolvable for anyone else;
* a clone without `--recursive` silently yields empty directories.

If a reproducible "known-good set" is ever wanted, the right tool is the
`openalexverse` meta-package described in Part 5 of `compatibility_report.md` — an R
package whose `Imports:` pins tested minimums — not a git superproject.

---

## Layout

```
~/GitHub/openalexPro_Ecosystem/  (~/GitHub/openalexPro is a symlink to it)
├── .gitignore                  ignores every cloned repo directory, explicitly
├── repos.tsv                   the manifest
├── Makefile                    the verbs
├── ecosystem.md                this file
├── compatibility_report.md     cross-package audit and migration decisions
├── .git/                       tracks ONLY the files above, never the repos
├── .claude/                    Claude Code settings (see note below)
│
├── openalexPro/                ┐
├── openalexSnapshot/           │
├── openalexConvert/            ├─ R packages: independent clones, ignored here
├── openalexSnowball/           │
├── openalexVectorComp/         │
├── openalexAPI/                │  (beta; on r-universe since 0.1.6)
├── openalexEcosystemCore/      │  (shared base package and the standard's checks)
├── openalexImportPolicy/       │  (private; formerly cnp)
├── openalexImportZenodo/       │  (alpha at most; public, not on r-universe)
├── openalexQueryOpt/           ┘  (private; search-strategy development, counts only)
│
├── openalexImportIISD/         design only (APPROACH.md), no repository yet, ignored
├── openalexImportZotero/       design only (APPROACH.md), no repository yet, ignored
├── compliance/                 tracked here: published compliance reports
├── STANDARD.md                 tracked here: the corpus and package standard
│
├── dot-github/                 clone of the org's .github repo (support)
└── openalexpro.github.io/      clone of the Pages landing page (support)
```

The root is a thin git repository: it versions the tooling and the documentation, and
nothing else. Initialised, committed and published on 2026-08-17 to
<https://github.com/openalexPro/openalexPro_Ecosystem>.

**This repository has no `dev` branch, by design.** Development happens inside the
individual package repositories; this one only ever carries coordination files, so
commits land directly on `main`. The `claude/<description>`-off-`dev` convention
applies to the packages, not here.

**`.github/` is deliberately not used as a clone directory.** The organisation's
`.github` repository is cloned into `dot-github/` instead. Cloning it into `.github/`
would have taken the one directory name this repository may itself need for workflows
and issue templates, and a hidden directory is easy to miss — `ls` does not show it,
and a `for p in openalex*/` style loop skips it while still matching
`openalexpro.github.io/`. The local directory name and the repository name differ as
a result; `repos.tsv` maps between them and `make clone` handles it transparently.

`.claude/` currently holds only `settings.local.json`, which is covered by the global
ignore file `~/.config/git/ignore` — so the directory is ignored today, but a
non-local `.claude/settings.json` added later *would* be tracked. Decide then whether
that is wanted; it is a reasonable thing to commit deliberately.

---

## The manifest — `repos.tsv`

Four tab-separated columns: `name`, `url`, `branch`, `kind`.

`kind` is one of:

| `kind` | Meaning | Covered by |
|---|---|---|
| `r-package` | an R package | every target |
| `support` | infrastructure repository, not an R package | the git targets only — `status`, `audit`, `clone`, `fetch`, `pull` |

The `kind` column exists because `make install`, `make test` and `make check` run
`R CMD INSTALL` / testthat / `devtools::check` on every row they walk. A Jekyll site
or a profile-README repository is not something `R CMD INSTALL` can do anything with,
so those targets filter on `kind == r-package` rather than tripping over them.

**Order is dependency order** for the `r-package` rows. `make install`, `make test`
and `make check` walk the file top to bottom, so `openalexPro` is first and its
dependents follow. Keep the ordering meaningful; do not sort alphabetically. Keep the
`support` rows at the end, where they are out of the dependency chain.

### The support repositories

| Directory | Repository | What it is |
|---|---|---|
| `dot-github/` | `openalexPro/.github` | Org-wide defaults rendered **inside** GitHub: `profile/README.md` is the banner on <https://github.com/openalexPro>. Can also hold fallback `CONTRIBUTING.md`, `SECURITY.md`, issue/PR templates and workflow templates inherited by every repo in the org that lacks its own. Currently holds only the profile README and a LICENSE. |
| `openalexpro.github.io/` | `openalexPro/openalexpro.github.io` | The org's GitHub Pages site, served at the bare domain <https://openalexpro.github.io/> because of the `<org>.github.io` name. Jekyll (`_config.yml` + `index.md`), built from `main`, root path. |

Two audiences, two surfaces, no overlap: the `.github` repository shapes the org page
on GitHub, `openalexpro.github.io` is the public landing page off it.

### Repositories deliberately absent

| Repository | Why | To include it |
|---|---|---|
| `openalexStemCheck` | **Not a git repository at all** — no history, no remote. Its contents exist only on disk. | `git init`, publish, then add a manifest row. |
| `openalexASReview` | **No remote**, local-only `main`, uncommitted work. Slated for retirement. | Same, if it is kept. |
| `openalex-snapshot` | In the org, but a **Rust CLI**, not part of the R build chain. Lives at `~/GitHub/openalex-snapshot`. | Clone here and add a `support` row, if it is wanted in `make status`. |
| `openalexpro.r-universe.dev` | In the org; r-universe build configuration, rarely edited. | Same. |

**openalexAPI** is in beta since 0.1.6 (2026-12-01) and on the r-universe from then on,
built from `main` like the others (alpha from 0.1.0, 2026-11-24, to 0.1.5: GitHub only).
Marked Beta on the landing page and the org profile.

**openalexImportPolicy is private.** Formerly `cnp` (`rkrug/cnp`, `~/GitHub/Climate_Nature_Policy`),
moved into the org and renamed on 2026-11-25. It downloads climate and nature policy documents (CPR,
CBD, InforMEA, FAOLEX) and exports them as an OpenAlex works corpus for openalexAPI; the first of a
planned `openalexImport<Source>` family. While it is private, `make clone` needs a GitHub account with
access to it (others get a clone error for this row only), its DOI is a placeholder, its pkgdown site is
built but not deployed, and it is not on the landing page, the org profile or r-universe.

**openalexImportZenodo is alpha at most.** Created 2026-11-26 as the second `openalexImport<Source>`
package: it downloads Zenodo communities, searches and record lists, updates them incrementally, and
writes a Zenodo-only OpenAlex works corpus (`zenodo:<conceptrecid>` IDs) plus a link table shaped like
OpenAlex's `/links`. Design in its `APPROACH.md`; download code copied (not moved) from
`~/GitHub/zenodo-openalex-collection`, which stays independent. Public, but no release yet: `main`
holds only the design document, the code is on `dev` (`pak::pak("openalexPro/openalexImportZenodo@dev")`).
No DOI, no pkgdown site, not on r-universe, the landing page or the org profile.

**openalexQueryOpt is in early development, private.** Created 2026-12-15: develops, checks and
documents OpenAlex search strategies using counts only (term contributions, key-paper recall, term
suggestions, a precision sample, a PRISMA-S report for supplementary material). It writes no corpus,
so it is a consumer without a prefix (D11 in its `APPROACH.md`). So far `qopt_query()` and
`qopt_count()`; not on r-universe, the landing page or the org profile while private.

`openalexStemCheck` and `openalexASReview` are still listed in `.gitignore` so they
are never accidentally committed into the root repository. `make clone` is the
bootstrap verb — it clones whatever is missing and leaves whatever is present
untouched, so it is safe to re-run at any time.

### Remote URLs

The manifest uses **SSH** throughout, so pushes do not prompt. Some existing local
clones still use HTTPS remotes — `openalexPro`, `openalexAPI`, `openalexImportPolicy`
and `openalexImportZenodo` are SSH; `openalexSnapshot`, `openalexConvert`,
`openalexSnowball`, `openalexVectorComp` and both support repositories are HTTPS. Only `make clone` reads the `url` column, so the
mismatch is harmless day to day.

To normalise an existing clone (a change inside that package, so do it deliberately):

```bash
git -C openalexConvert remote set-url origin git@github.com:openalexPro/openalexConvert.git
```

---

## The Makefile

| Target | What it does | Rows |
|---|---|---|
| `make help` | list targets (default goal) | — |
| `make status` | one line per repo: branch, dirty count, stash count, ahead/behind | all |
| `make audit` | **everything that exists only on this machine** | all |
| `make versions` | each package's `Version:` beside its declared `openalexPro` floor | `r-package` |
| `make clone` | clone anything missing — bootstrap a new machine | all |
| `make fetch` | parallel `fetch --all --prune`; always safe | all |
| `make pull` | **fast-forward only**, skips dirty repositories | all |
| `make install` | `R CMD INSTALL` in manifest (dependency) order | `r-package` |
| `make test` | `testthat::test_local` in manifest order | `r-package` |
| `make check` | `devtools::check` in manifest order | `r-package` |

### Design notes

**`make audit` is the target that earns its keep.** A plain directory listing hides
unpushed commits, never-pushed branches, stashes and broken worktrees. Running it on
2026-08-17 surfaced all of the following, none of which was otherwise visible:

```
  openalexPro: UNPUSHED           claude/decouple-from-rust [ahead 1]
  openalexPro: LOCAL-ONLY branch   claude/drop-prepare-snapshot
  openalexPro: LOCAL-ONLY branch   claude/infer-api-schema-in-rust
  openalexPro: LOCAL-ONLY branch   v0.8.x
  openalexConvert: LOCAL-ONLY branch   claude/fix-and-align
  openalexConvert: UNCOMMITTED        1 file(s)
  openalexSnowball: UNPUSHED           claude/split-tests [ahead 6]
  openalexSnowball: LOCAL-ONLY branch   openalexProLegacy
  openalexSnowball: BROKEN WORKTREE    (git -C openalexSnowball worktree repair|prune)
  openalexVectorComp: STASH              1 entr(y|ies)
```

Run it before any restructuring, and periodically otherwise.

As of 2026-12-01 only two entries remain: `v0.8.x` in openalexPro (kept on purpose)
and the stash in openalexVectorComp. openalexSnowball's `openalexProLegacy` branch was
replaced by the tag `v0.6.2` (a legacy snapshot with only `R/` and `man/`). Merged
`claude/*` branches are deleted locally and on GitHub once their PR is merged.

**`make pull` is `--ff-only` and skips dirty repositories.** With unpushed commits and
`claude/*` branches in play, a blanket `git pull` would create merge commits or stop
half-way in a confusing state. Fast-forward-or-report is the only safe default.

**There is no `push` target, by design.** Pushing every repository from one command
is how something gets pushed that was not meant to be. Keep pushes manual and
per-repository.

**`make versions` makes the versioning discipline visible.** Part 5 of
`compatibility_report.md` argues for independent semver plus actively maintained
`Imports:` floors. This target is how you check the floors are actually maintained —
it currently (2026-12-01) reports openalexAPI as `!! declared, NO FLOOR`.

---

## Bootstrapping a new machine

Now that the root repository is published, the whole workspace comes up in two steps:

```bash
git clone https://github.com/openalexPro/openalexPro_Ecosystem.git
cd openalexPro_Ecosystem
make clone          # every repo in repos.tsv, on its default branch
```

The root repository is **not** listed in `repos.tsv` — it is the thing that carries
the manifest, so it cannot be an entry in it. `openalexStemCheck` and
`openalexASReview` are not in the manifest either and will not appear; see
"Repositories deliberately absent".

---

## Daily workflow

```bash
make fetch          # cheap, parallel, safe
make status         # where is everything
make audit          # anything at risk of being lost
```

All three cover the support repositories as well as the packages.

Branching convention is unchanged and per package: work on
`claude/<description>` branched from `dev`; never commit directly to `main`. This
applies to the package repositories. The root repository is the exception — see
"Layout": it has no `dev`, and coordination changes commit straight to `main`.

---

## The rename to `openalexPro_Ecosystem` — done 2026-08-17

The directory was renamed on 2026-08-17. `make status`, `make clone` and `make audit`
all report correctly afterwards, and every clone kept its branch, remote and history.

`~/GitHub/openalexPro` now exists as a **symlink to `openalexPro_Ecosystem`**, so it
resolves to the *ecosystem directory*, not to the `openalexPro` package. An old
absolute path such as `~/GitHub/openalexPro/DESCRIPTION` therefore no longer resolves;
the package is at `~/GitHub/openalexPro/openalexPro/DESCRIPTION`. If the symlink was
meant as a compatibility shim for old package paths rather than a short alias for the
workspace, repoint it at `openalexPro_Ecosystem/openalexPro`.

### Outstanding

Nothing. The root repository was initialised, committed and published, and
openalexSnowball's dead pre-move worktree was pruned, all on 2026-08-17.

What remains per package is what `make audit` reports (see "The Makefile" above). The
18 GB `openalexSnapshot/src/rust/target` is gone.

### What broke on the rename, regardless of tooling

* **Git worktrees.** They store absolute paths. `openalexSnowball` carried a worktree
  pointing at `../openalexSnowball/.claude/worktrees/…` — a sibling of this directory,
  from *before* the packages were gathered into it — dead ever since, and
  surfaced by `make audit`. **Pruned on 2026-08-17.** Only the 32 KB of bookkeeping in
  `.git/worktrees/` went; branch `claude/nervous-noether-cb132b` (`e2c5322`, already
  on the remote) was untouched and is now checkoutable again, which it was not while
  git believed it was checked out at the missing path. Use `prune` when the working
  directory is gone; use `git worktree repair` when it merely moved.
* **The Claude project directory.** It lives under `~/.claude/projects/` and is keyed
  by a slug of this directory's absolute path, so renaming the directory changes the
  key: the `…-openalexPro` slug became `…-openalexPro-Ecosystem`. **This carried
  over**: the new key holds the memory files and the earlier transcript. The old one
  is still on disk and can be removed once nothing needs it.
* `.Rproj.user`, IDE state, `.claude/launch.json`, and any absolute paths in local
  configuration. `/Volumes/openalex` is an external mount and unaffected. No stale
  paths to the old location remain in the `Makefile`, `repos.tsv` or the markdown.

Paths in this document are relative to the workspace root, or `~`-prefixed where they
genuinely sit outside it. `/Volumes/openalex` is the one exception: it is an external
volume mount point, so it has no relative form.

---

## Compliance with STANDARD.md

`STANDARD.md` says what packages and corpora must do to be part of the ecosystem
(issues #3, #4, #5). It is checked by code, not by hand:

| Piece | Where | What |
|---|---|---|
| `openalexEcosystemCore` | <https://github.com/openalexPro/openalexEcosystemCore> (clone: `openalexEcosystemCore/`) | R package: checks (`check_corpus()`, `check_annotation()`, `check_package()`, `compliance_report()`, `expect_compliant_corpus()`) and fix helpers (`use_compliance()`, `write_dataset_json()`, `write_links()`; skill `openalex-compliance-fix`). Install: `install.packages("openalexEcosystemCore", repos = c("https://openalexpro.r-universe.dev", getOption("repos")))` or `pak::pak("openalexPro/openalexEcosystemCore")`. Its rule data must match STANDARD.md; its tests compare them. |
| Daily reports | `.github/workflows/compliance.yml` | 00:00 UTC and on demand. Checks `main` and `dev` of every watched repository, **only** when the branch head, `STANDARD.md` or `openalexEcosystemCore@main` changed (`compliance/state.json`). Commits `compliance/<owner>/<repo>/<branch>.md|json` to `main` and deploys the site. |
| Report site | `compliance/` → <https://openalexpro.github.io/openalexPro_Ecosystem/> | Index of all reports. Private repositories show the status per rule only, also in the run's artifacts; their full report is only available locally (`make compliance`). |
| PR check | `.github/workflows/compliance-check.yml` | Reusable workflow (`workflow_call`) for any package repository, org or third party: report in the job summary, fails on MUST rules. |
| Local | `make compliance` | Reports for the local clones into `scratch/compliance/`, no commit. |

Dependencies follow the branch checked: `main` (and one-off refs) installs openalexPro
from <https://openalexpro.r-universe.dev> and openalexAPI from its `main`; `dev`
installs openalexPro and openalexAPI from their `dev` branches. The package itself is
always checked at the exact commit.

Watched repositories are the `r-package` rows of `repos.tsv` plus
`compliance/external.tsv` (third-party packages, one `owner/name<TAB>branches` line
each). On demand, any repository can be checked:

```bash
gh workflow run compliance.yml -R openalexPro/openalexPro_Ecosystem -f repo=openalexPro/openalexImportZenodo -f force=true
```

One-time setup: the secret `COMPLIANCE_READ_TOKEN` (fine-grained token, read-only
contents + metadata on the org's repositories, for private ones such as
openalexImportPolicy), and Settings → Pages → Source: **GitHub Actions**.

This repository is no longer only coordination files: `STANDARD.md`, `compliance/` and
`.github/` (the compliance workflows) live here too. The checker, openalexEcosystemCore,
is its own repository (an independent clone like the other packages); its tests compare
its rule data with this repository's STANDARD.md when run in a clone here.

---

## Related documents

* `compatibility_report.md` — dependency-breakage verification, schema comparison
  against the official OpenAlex parquet, the decision to drop the Rust backend in
  favour of pure R with enrich-on-extract, cross-package defects, and the version
  numbering scheme.
* `STANDARD.md` — what a package and its corpora must look like to be part of the
  ecosystem; checked by the `openalex-ecosystem-standard` skill in `.claude/skills/`.
