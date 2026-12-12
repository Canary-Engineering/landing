# landing — agent guide

The public marketing site. See `README.md` for what it is and how to run it.
Company facts (name, contact email, site URL) live in `lib/site.ts`. Product
claims on the site must match the specs in the `docs` repo (`hardware/`,
`architecture/overview.md`). Brand tokens and components come from the
`design` repo.

## graphify (this repo's code graph)

`graphify-out/` holds a knowledge graph of this repo's code, committed so a
fresh clone has it. It's code-only (built from the syntax tree, no LLM, a few
seconds), one graph per repo; specs live in the `docs` repo's own graph.
In that graph this repo is one node (`repos_landing`); `docs/REPOS.md` lists
every Canary-Engineering repo. For a question that spans repos, merge the
graphs: `graphify merge-graphs ../docs/graphify-out/graph.json graphify-out/graph.json`.

- Architecture or "what calls X" questions: read `graphify-out/GRAPH_REPORT.md`,
  or run `graphify query "<question>"` before grepping widely.
- After changing code, run `graphify update .` and commit `graphify-out/`
  with the change. Use `../docs/venv/bin/graphify` if it isn't on your PATH.
