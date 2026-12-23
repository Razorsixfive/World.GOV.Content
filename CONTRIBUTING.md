# Contributing

1. Research the claim using the [editorial policy](https://github.com/Razorsixfive/World.GOV/blob/main/docs/editorial-policy.md). Preserve source titles, identifiers and supporting passages. Describe uncertainty, attribution, authorship and permissions. Cite third-party works without copying them. The MIT grant covers eligible original contributions only. Withhold material with unresolved rights issues.
2. Keep the German base and Denmark.NET intact. Add independent schema 2 records as `countries/denmark/incidents/DK-YYYY-NNN.json` or `countries/germany/incidents/DE-YYYY-NNN.json`. Match the filename, ID and owner. Preserve inline language keys and formatting slots. Put sources and postmortems in the corresponding `sources-add.json` and `postmortems-add.json` arrays. Use `standards/GOV-CC-NNN.md` for fictional standards. Keep satire and Developer interpretations distinct from history. New country ownership needs engine support. Danish extensions require a registration handoff to the engine-owned Denmark manifest; follow the [editorial workbench](docs/editorial-workbench.md#denmarks-two-repository-handoff), and do not create or edit that manifest here.
3. [Validate the exact commit](README.md#validate-a-git-snapshot-offline). Provide a focused diff and evidence. Keep VERSION within 2.0.x. The engine generates the inventory and lock automatically.
4. The maintainer checks the evidence, language and reuse terms. Merge or push to main to request automated publication. Check Content CI and the engine Pages run. Fix rejected changes in a new commit. No routine signature or second reviewer is needed.

## Historical batch notes

Batch-specific evidence and preparation notes live in [`research/`](research/). Keep the main contribution steps evergreen; add a dated note for each substantial research batch with exact source passages, evidence calculations, open editorial decisions, rights/provenance status, and the IDs covered. Do not treat a historical batch note as an approval or as proof that a source still supports a claim; reopen the source during review.

For new work, use the [editorial workbench](docs/editorial-workbench.md) and [coverage map](docs/coverage-map.md).
