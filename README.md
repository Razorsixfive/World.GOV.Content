# World.GOV.Content

Independent editorial candidate 1.0.0. This local review copy preserves eleven files from World.GOV 8bc98e8f74fb6c8d588cc58b27562b0c5f4204b8 under countries/germany, including inline incident translations and the two descriptive standards. The engine retains the fallback and controls admission. No installed dependencies, scripts, workflows, government configuration or laboratory runtime belong here.

## Offline development and recovery

Use a reviewed World.GOV Revision 6.2 build with country, incident, source registry, periods and postmortem schemas v1. From the engine checkout with SDK 10 and cached packages run the following after building Release.

```sh
dotnet run --project src/World.GOV.Cli -c Release --no-build -- validate --content-root ../World.GOV.Content --content-sha256 f19b46497ef6797d231ebc701946ad8cabba1bd410a70987a848d87666e384e4
```

The engine ADR 032 describes the digest and comparison procedure. Paths can be absolute. Keep an independent reviewed digest and immutable copy of each version. For recovery deselect both options and validate the original engine. Restore the selected version into a fresh directory, verify its digest and compare local exports before reselecting it. Never overwrite the only copy.

VERSION uses independent major.minor.patch numbers. Increment major for a new compatibility contract, minor for editorial additions and patch for corrections. A new version needs new review even when the schema stays unchanged. Preserve exact bytes across checkout. No release or remote has been approved.
