# World.GOV.Content

## Historical candidate 2.0.0 · Revision 6.24

Develop new Danish and German historical records here. The engine retains the standalone reference and Denmark.NET. The eleven German base files from 0afc8ec14d5bb986e897b873a3519a2cbf30cdab remain byte-identical. The combined pack extends their virtual manifest and the engine's Danish manifest. No Danish manifest or executable travels with this pack. VERSION and countries contain 46 pinned files. The engine stores the detached descriptor, plan and platform locks under scripts/candidate624.

From the trusted 6.24 engine root run

~~~sh
dotnet build World.GOV.sln -c Release
dotnet run --project src/World.GOV.Cli -c Release --no-build -- validate --content-root ../World.GOV.Content --content-sha256 2314fa67e6476b3ec78ebe706768b2f7dd24dea128d66ea76657c8a0937fcb65
python -B scripts/rehearse_ecosystem.py ../World.GOV.Content ../World.GOV.Experiments/research/council-1.0.0.json --expanded
~~~

Expect two countries, 42 incidents and 51 sources. Use --lf on the Git LF engine. See CONTRIBUTING.md for the evidence index. Decision withheld for independent review. The workflow checks only VERSION and countries against World.GOV 580a9af603e27126b0be1404643a2b6e8e70ac50. The 6.23 reader rejected the 2.0.0 layout in [run 50253104202](https://github.com/Razorsixfive/World.GOV.Content/actions/runs/50253104202). Preserve the earlier pins for recovery and require a fresh hosted check of the corrected workflow.

## Archived instructions for 1.0.0 · Revision 6.23

[World.GOV](https://github.com/Razorsixfive/World.GOV) owns the .NET runtime, CLI, schemas, MCP, validation and static portal. [World.GOV.Content](https://github.com/Razorsixfive/World.GOV.Content) owns editorial releases and inline historical translations. [World.GOV.Experiments](https://github.com/Razorsixfive/World.GOV.Experiments) owns optional Python studies and compact research candidates. Each versions independently. The engine includes a standalone catalog and requires neither sibling.

Run the offline command below against a trusted engine. The read-only workflow checks the v1 German inventory with a pinned engine using only VERSION and countries. A new approved version needs a reviewed pin update. Preserve original source titles, factual uncertainty, record IDs, historical language fields and attribution. Follow [editorial review](CONTRIBUTING.md). A Studio proposal does not authorize edits or release.

For interface text use only [World.GOV/locales](https://github.com/Razorsixfive/World.GOV/tree/main/locales) and its English keys. Submit proposals privately to the appropriate reviewer under the [contribution guide](CONTRIBUTING.md). Hosting enables neither public intake nor publication. The engine owner must review repository, commit, version, SHA-256, compatibility and rights, then authorize selection and delivery separately. See [release and withdrawal](https://github.com/Razorsixfive/World.GOV/blob/main/docs/ecosystem-release.md). Withdraw this slot alone, rebuild a fresh candidate and verify the prior bundle before any authorized restore. Preserve the other slot and government state.

Independent editorial candidate 1.0.0. This repository preserves eleven files from World.GOV 8bc98e8f74fb6c8d588cc58b27562b0c5f4204b8 under countries/germany, including inline incident translations and the two descriptive standards. The engine retains the fallback and controls admission. Only the reviewed validation workflow may accompany the data. Keep installed dependencies, executable content, government configuration and Laboratory code outside the pack.

## Offline development and recovery

Use a separately reviewed World.GOV engine supporting editorial-v1 and this candidate's v1 records. Revision 6.16 retains the direct selection below alongside offline packs and locked profiles. From the engine checkout with .NET 10 and cached packages, build Release and run the following.

```sh
dotnet run --project src/World.GOV.Cli -c Release --no-build -- validate --content-root ../World.GOV.Content --content-sha256 f19b46497ef6797d231ebc701946ad8cabba1bd410a70987a848d87666e384e4
```
 
 
The engine ADR 032 describes the digest and comparison procedure. Paths can be absolute. For pack installation and dependency resolution follow the engine's `docs/development.md`. A proposal from Content Studio or MCP remains a draft until independent review. This repository supplies data only.

Revision 6.19 runs fictional council studies in World.GOV.Experiments. Keep extra ministries in disposable simulation copies outside this checkout. Ballots, reward scores, model fingerprints and audit results have no historical or contributor authority. A matching editorial digest establishes input compatibility only. Keep the pending German proposals separate.

Keep an independent reviewed digest and immutable copy of each version. For recovery deselect both options and validate the original engine. Restore the selected version into a fresh directory, verify its digest and compare local exports before reselecting it. Never overwrite the only copy. Historical rehearsals pin the entire original tree including this README. Use the specified commit for those checks.

VERSION uses independent major.minor.patch numbers. Increment major for a new compatibility contract, minor for editorial additions and patch for corrections. A new version needs new review even when the schema stays unchanged. Preserve exact bytes across checkout. Hosting grants no editorial, submission or release approval.

Revision 6.20 keeps research packs in World.GOV.Experiments. They cannot enter this editorial tree, source registry, evidence review or historical pack selection. Select a compatible static research preview separately in the engine. A fictional audit or vote has no authority over historical claims.

## Revision 6.21 interoperability

The reviewed engine can select this v1 candidate through its development plan and old.lock without installing the Laboratory. Use the engine guide under docs/development.md, section Ecosystem rehearsal. Validate the original eleven files and descriptor before resolving. Reject a changed lock. Keep the candidate version independent of engine and study versions. A documentation edit still changes the whole checkout identity.

Studio exports for worldgov.de must be inspected against the same publication, profile and lock. Check for duplicate sources, original titles, precise passages and reuse rights. Review history, translation, satire and developer changes independently. Preserve the prior pack and issue a new version only after editorial review. Keep journals, account IDs, award records and experimental results outside this tree.

## Revision 6.22 review

This is the optional editorial input for World.GOV, independent of the fictional ledger and Laboratory. Use Community → Content Studio on the local portal to draft a change. The suggested ID grants no reservation. Check the submitted publication, lock, owner, original source, rights and uncertainty before incorporating any change. Never apply a proposal directly from the browser.

The engine guide in docs/development.md lists the explicit development plan and descriptor. Use the retained reviewed tree for migration rehearsal. Removing the selection restores the reference catalog. No production cutover or new German relationships have been approved.
