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
3. Validate with a separately trusted engine. Open a focused pull request for review with the proposed data, previous version, validation result and evidence. Keep unreviewed packages outside VERSION and countries. Request language and historical review separately. Follow [contribution and rights guidance](CONTRIBUTING.md) and [security guidance](SECURITY.md).

## Inspect the candidate offline

Package 2.0.0 preserves the eleven original German files and extends the German and Danish manifests in memory. The [engine](https://github.com/Razorsixfive/World.GOV) retains Denmark.NET and the offline references. VERSION and countries form the 46-file inventory. The trusted engine holds the detached descriptor, plan and platform locks.

Run the first two commands from the trusted engine root. The optional third command also needs the compact research projection from the Experiments checkout. Add `--lf` for the Git LF engine.

~~~sh
dotnet build World.GOV.sln -c Release
dotnet run --project src/World.GOV.Cli -c Release --no-build -- validate --content-root ../World.GOV.Content --content-sha256 2314fa67e6476b3ec78ebe706768b2f7dd24dea128d66ea76657c8a0937fcb65
python -B scripts/rehearse_ecosystem.py ../World.GOV.Content ../World.GOV.Experiments/research/council-1.0.0.json --expanded
~~~

Expect two countries, 42 incidents and 51 sources. The validator checks identity and consistency. Independent review of authorship, rights, translations and source support remains open.

## Versions and recovery

Use major versions for compatibility changes, minor versions for additions and patches for corrections. A new inventory needs new review. The previous 1.0.0 German tree at `0afc8ec14d5bb986e897b873a3519a2cbf30cdab` uses digest `f19b46497ef6797d231ebc701946ad8cabba1bd410a70987a848d87666e384e4`. Historical rehearsals can include the original README. Restore the exact tree in isolation and use the matching plan and lock.

Deselect the pack to return to the standalone catalog. Compare fresh exports before reselecting a version. Preserve the prior bundle, the independent research selection and current government state. See [release and withdrawal](https://github.com/Razorsixfive/World.GOV/blob/main/docs/ecosystem-release.md).
