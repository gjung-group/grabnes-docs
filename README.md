# grabnes-docs

<p align="center">
  <img src="assets/static/logo1.png" alt="GRABNES logo" width="480">
</p>

Source of the documentation website for **GRABNES**, published with GitHub
Pages at <https://gjung-group.github.io/grabnes-docs/>. The Fortran code itself
lives in the separate [code repository](https://github.com/gjung-group/grabnes).

## About GRABNES

GRABNES (**GRA**phene/**B**N **E**lectronic **S**tructure) is a Fortran
tight-binding package from the
[gjung-group](https://github.com/gjung-group) for layered 2D materials:
graphene, hBN, twisted bilayer and multilayer graphene, graphene on hBN, and
related heterostructures.

- **Moiré supercells:** builds commensurate cells with controllable twist
  angle and layer sliding, and interfaces with LAMMPS for structural
  relaxation.
- **Observables:** band structures, density of states (Lanczos recursion and
  exact diagonalization), unfolded spectral functions for comparison with
  ARPES, LDOS, probability densities, Kubo–Greenwood conductivity, and
  magnetic-field (Landau-level) DOS with disorder.
- **Tight-binding models:** F2G2 intralayer models from maximally localized
  Wannier functions, reparametrized two-center (TC) interlayer models, hybrid
  F2G2+TC models, and the SHE model.
- **Performance:** OpenMP parallelization.

## What the website covers

- Installation: compiling the code, or running it in the browser via Colab.
- Theory of the implemented models and observables.
- Worked examples (the supported examples 01–11 of the code repository) and
  step-by-step tutorials.
- A user guide: the input file, writing it in YAML or JSON, stacking
  displacements, TAPW + SOC input, and the complete input-key reference with
  a description of every key.
- Benchmark studies (some still marked "coming soon").
- A development guide and a generated Fortran API reference: one page per
  unit with signatures, arguments, descriptions from the source comments,
  dependencies, source links, and the input keys each routine reads.

## Current state

The site is a [MyST-MD](https://mystmd.org) (Jupyter Book 2) project whose
**source directory is the repository root**: `myst.yml` holds the configuration
and the table of contents, the pages are MyST Markdown and Jupyter notebooks
(rendered natively with their saved outputs, not executed), and the look is
MyST's `book-theme` as it ships (single-page navigation, hover previews of
cross-references, search, light and dark mode). It is deployed to GitHub Pages
by a GitHub Actions workflow.
Content comes from two sources: the old (2022) Sphinx docs and notebooks
(kept locally under the gitignored `grabnes/` tree as read-only migration
input, to be removed once the migration is verified), and `main` of the
[GRABNES code repository](https://github.com/gjung-group/grabnes)
(`docs/` and `examples/`; last synced at upstream commit `1e390c6`).

Sections:

| Folder | Content |
| --- | --- |
| `myst.yml` | MyST-MD configuration: project, table of contents (the API part is written by `gen_api_reference.py`), theme options |
| `index.md`, `installation.md` | landing page; requirements, build, run and tests (quoted from the code repository README) and the 2023 Colab notebook |
| `status.md`, `citing.md` | supported functionality and known limitations; citation, authors and license (quoted from the README and `CITATION.cff`) |
| `theory/` | tight-binding models, moiré supercells, observables, TAPW procedure |
| `examples/` | the supported examples of the code repository (01–11: getting started, moiré, ARPES) with figures and downloadable inputs |
| `tutorials/` | the cells of the original Jupyter notebooks, shown unchanged with their saved outputs (not executed, rendered by MyST-MD): Twistronics 2023 workshop (introduction, graphene, bilayer/graphite, twisted bilayer, graphene on hBN) and the moiré-course notebooks (input files, tBG input files, plotting); `notebooks/` holds the original `.ipynb` files (Colab and download links) |
| `user-guide/` | input-file format, YAML/JSON input converter, input-key reference (generated upstream, with descriptions), stacking displacements, TAPW + SOC input |
| `benchmarks/` | benchmark studies; empty illustration stubs are marked "coming soon" |
| `development/` | code structure, functionality status, validation, coding conventions, `job.out` output style, known issues, SOC/TAPW notes, release readiness, licensing |
| `reference/` | API reference entry page + generated Fortran unit reference (overview `units.md`, one page per unit in `api/`) |
| `assets/` | images, downloadable inputs and scripts, logo |
| `tools/` | sync script for the code repository (`sync_from_code_repo.py`, state in `sync-state.json`) and the API-reference generator (`gen_api_reference.py`), and `notebook_pages.py`, which cuts the tutorial pages out of the original notebooks |
| `.github/workflows/` | `docs.yml` (build and deploy) |

## Syncing with the code repository

Part of the content is mirrored from `main` of the code repository
(`docs/development`, `docs/user-guide`, example inputs and figures), and
`reference/units.md` and `reference/api/` are generated from its sources with
Ford (one page per unit and one per public procedure), plus the Doxygen
(`@brief`, `@param`, ...) blocks or plain comments above each definition and the
`!!` input-key comments of the sources, quoted verbatim. Never hand-edit mirrored files or the generated
reference.

```bash
uv run python tools/sync_from_code_repo.py [--check]   # --check only reports drift (exit 1)
uv run python tools/gen_api_reference.py               # regenerate reference/units.md + reference/api/
```

Hand-written pages derived from upstream are tracked in
`tools/sync-state.json`; the script prints `MANUAL` when their source changed.

The sync is run by hand; there is no automatic sync workflow. Commit the
result and push to `main` to deploy it.

## Building locally

```bash
uv sync                                        # creates .venv from pyproject/uv.lock (needs Node.js >= 22)
uv run myst start                              # live preview at http://localhost:3000/
uv run myst build --html                       # static site in _build/html/
```

The tutorial pages `tutorials/*.ipynb` are copied from the original notebooks
in `tutorials/notebooks/`, with a generated front matter cell in front (title,
source cells, Colab and download links) and whitespace-only render fixes
(listed in the tool); never edit them by hand. After changing a notebook
or the page split (`PAGES` in `tools/notebook_pages.py`), run
`uv run python tools/notebook_pages.py`; CI runs it with `--check` and fails
if a page differs from its notebook cells.

The CI build treats warnings as errors; check with
`uv run myst build --html --strict` before committing.

## Deployment

The live site is at <https://gjung-group.github.io/grabnes-docs/>.
`.github/workflows/docs.yml` builds the site to `_build/html/` (with `BASE_URL=/grabnes-docs`) on every push to
`main` (or when run by hand from the Actions tab) and deploys it to GitHub
Pages (Settings → Pages → "GitHub Actions"). Pull requests are built too
(with `--strict`) but not deployed. Page URLs have no `.html` suffix
(e.g. `reference/api/sys/syskill`).
