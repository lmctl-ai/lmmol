# lmmol

**[lmmol.com](https://lmmol.com)** is a cross-referenced biomedical knowledge graph
built from open public data — proteins, clinical trials, diseases, genes, and Gene
Ontology terms — that you can both **search** (semantically) and **browse** (as a
complete, navigable index). This repository is the **user guide** (book) for that data.

**Documentation:** [Quick reference](https://www.lmctl.com/tools/lmmol/) · [LLM skill](https://www.lmctl.com/tools/lmmol/skill.html) · [Guide](https://www.lmctl.com/tools/lmmol/guide.html) · [Reference](https://www.lmctl.com/tools/lmmol/reference.html)

> This repo documents how to *use* lmmol.com's data. It does not cover how the data
> is produced.

## What's here

- **The book** (`src/`, built with [mdBook](https://rust-lang.github.io/mdBook/)) —
  terms, the data model, how to browse the index, how to query the search API, and
  worked recipes. Start at [`src/introduction.md`](src/introduction.md).

Command-line tooling (an `lmmol` search/browse client, and a separate effort to port
open-source bioinformatics / macromolecular utilities into one Rust CLI) lives in its
own project(s); this repo stays focused on the documentation. The data needs no
special client — any HTTP tool in any language works, as the recipes show.

## Quick taste

```sh
# Browse: the corpus index (link-free JSON, no auth)
curl https://lmmol.com/index.json

# A single entry
curl https://lmmol.com/nodes/protein/P38398.json        # BRCA1

# Everything connected to a disease
curl https://lmmol.com/index/disease/MONDO_0016419.json  # -> its proteins + trials

# Machine guide for LLM agents
curl https://lmmol.com/llms.txt
```

## Build the book

```sh
cargo install mdbook   # once
mdbook serve           # http://localhost:3000
```

## Data sources & license

lmmol reorganizes data from UniProt/Swiss-Prot, ClinicalTrials.gov, Mondo, and
ClinVar. See [`src/sources.md`](src/sources.md) for attribution and licensing — you
are responsible for complying with each upstream source's terms.
