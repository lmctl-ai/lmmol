# AGENTS.md

lmmol is the user guide (an mdBook) for the lmmol.com biomedical knowledge graph: terms, data model, browsing the index, the search API and recipes. It does not cover how the data is produced.

## Relationships

```repo-map
repo: lmctl-ai/lmmol
docs_for: lmctlhq/lmmol
deploys: url:www.lmmol.com
```

## Start here

- `README.md`, then `src/introduction.md`; the book config is `book.toml`.

## Build and test

```sh
mdbook build     # needs mdBook; output in book/
mdbook serve
```

## Rules for agents

- Docs only; keep examples runnable with plain HTTP tools.
- Never print or commit secrets. Do not touch CI.
