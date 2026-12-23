# World.GOV.Content

**The Ministry of Territorial Expansion accepts evidence in place of conquest.**

This is the editorial repository behind [World.GOV](https://razorsixfive.github.io/World.GOV/). Start with a single event and a source a reader can check. The record should still make sense if somebody removes every joke.

## Follow one claim

Take DK-1939-001. A majority of votes cast and a majority of eligible voters answer different questions. The [evidence index](CONTRIBUTING.md#evidence-index-for-200) identifies the referendum table, denominator and translation to check. Keep that distinction in both languages. Put the fictional administrative response in its own interpretation.

| Contribution | Where it belongs |
| --- | --- |
| New sources, historical incidents and inline translations | This repository, with stable IDs and original source titles |
| Administrative standards, relationships and postmortems | This repository, with a record of what is sourced, interpreted or fictional |
| Navigation, website languages and schemas | [World.GOV](https://github.com/Razorsixfive/World.GOV) |
| Trial data and policy comparisons | [Laboratory](https://github.com/Razorsixfive/World.GOV.Experiments) |

## From a first source to a pull request

1. Check existing IDs and [editorial policy](https://github.com/Razorsixfive/World.GOV/blob/main/docs/editorial-policy.md). Record the source title, URL, relevant passage, uncertainty and reuse terms.
2. Use [Content Studio](https://github.com/Razorsixfive/World.GOV/blob/main/docs/content-studio.md). Create a data-only country or add only the new material for a bundled country. Keep the downloaded draft outside the pinned inventory.
3. Validate the candidate commit with a trusted engine. Submit a focused pull request with evidence, uncertainty, authorship and reuse terms. Follow the [contribution guide](CONTRIBUTING.md) and [security guidance](SECURITY.md). A maintainer can merge or push to main after checking the changes.

For larger batches, start with the [historical coverage map](docs/coverage-map.md) and use the [editorial workbench](docs/editorial-workbench.md) to track claim evidence, record shapes, translations, and the Denmark handoff to the engine-owned manifest. Keep dated research evidence in `research/` and keep this guide focused on reusable contribution steps.

## Validate a Git snapshot offline

Package 2.0.0 preserves the original German overlay and extends the German and Danish manifests in memory. The [engine](https://github.com/Razorsixfive/World.GOV) retains Denmark.NET and the bundled references. From a trusted engine checkout run the following against the adjacent Content checkout.

~~~sh
dotnet build World.GOV.sln -c Release
dotnet run --project src/World.GOV.Cli -c Release --no-build -- ecosystem validate ../World.GOV.Content
~~~

This reads committed HEAD. Uncommitted files are excluded. The initial combined catalog has two countries, 42 incidents and 51 sources. The validator checks structure and references. The maintainer checks historical accuracy, translation and rights.

## Publication and recovery

Content CI checks pull requests and main. World.GOV checks main every six hours and on engine publication runs. A maintainer push or merge authorizes automatic publication after engine validation. The engine generates file hashes, a descriptor, dependency plan and lock from one immutable commit. Keep compatible changes within 2.0.x. Historical 1.0.0 remains available at `0afc8ec14d5bb986e897b873a3519a2cbf30cdab`.

Inspect [Pages runs](https://github.com/Razorsixfive/World.GOV/actions/workflows/deploy-pages.yml) and Engineering for the selected identity. Failed builds leave the previous site in place. See [refresh, withdrawal and rollback](https://github.com/Razorsixfive/World.GOV/blob/main/docs/ecosystem-release.md).
