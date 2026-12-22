# Contributing

1. Research the claim using the [editorial policy](https://github.com/Razorsixfive/World.GOV/blob/main/docs/editorial-policy.md). Preserve source titles, identifiers and supporting passages. Describe uncertainty, attribution, authorship and permissions. Cite third-party works without copying them. The MIT grant covers eligible original contributions only. Withhold material with unresolved rights issues.
2. Keep the German base and Denmark.NET intact. Add independent schema 2 records as `countries/denmark/incidents/DK-YYYY-NNN.json` or `countries/germany/incidents/DE-YYYY-NNN.json`. Match the filename, ID and owner. Preserve inline language keys and formatting slots. Put sources and postmortems in the corresponding `sources-add.json` and `postmortems-add.json` arrays. Use `standards/GOV-CC-NNN.md` for fictional standards. Keep satire and Developer interpretations distinct from history. New country ownership needs engine support.
3. [Validate the exact commit](README.md#validate-a-git-snapshot-offline). Provide a focused diff and evidence. Keep VERSION within 2.0.x. The engine generates the inventory and lock automatically.
4. The maintainer checks the evidence, language and reuse terms. Merge or push to main to request automated publication. Check Content CI and the engine Pages run. Fix rejected changes in a new commit. No routine signature or second reviewer is needed.

## Evidence index for 2.0.0

Historical preparation note from 18 December 2026. The former decision was withheld. New AI-assisted draft prose and translations. Maintainer attribution, contributor terms, historical, language, satire and rights decisions were open at preparation. No photographs, third-party narrative extracts or attributed quotations are included. See the engine's Revision 6.24 report for the inventory hashes and reproduction commands.

Each date identifies the supporting row in [Folkeafstemninger](https://www.ft.dk/-/media/sites/ft/pdf/folkestyret/valg-og-afstemninger/folkeafstemninger.pdf), the entry on printed pages 88–90 of [Der Weg zur Deutschen Einheit](https://webarchiv.bundestag.de/archive/2015/1223/blob/388614/8b191cc25d95b20295ff3055bc69ebbd/dossier_deutsche_einheit-data.pdf), or the opening paragraphs on the election and first sitting in [Die freie Volkskammer 1990](https://www.bundestag.de/parlament/geschichte/75jahre/ddr/freie-volkskammer-934446). These institutional accounts were accessible through the research reader on 18 December 2026. Reopen them at review. Check both versions against the named passage. For DE-1990-008 also check 20 September. For DK-1978-001 subtract 1,049,832 from 1,224,448 and for DK-1992-001 subtract 1,606,442 from 1,653,289. For DK-1939-001 the 44.5% denominator is the electorate.

| ID | English | Dansk | Source | Entry | Fiction |
|---|---|---|---|---|---|
| DK-1939-001 | A majority without a constitutional change | Et flertal uden grundlovsændring | SRC-DK-100 | 1939-05-23 | GOV-DK-101 |
| DK-1969-001 | Voting at eighteen rejected | Nej til valgret som 18-årig | SRC-DK-100 | 1969-06-24 | GOV-DK-102 |
| DK-1978-001 | Eighteen becomes the voting age | Valgretsalderen sænkes til 18 år | SRC-DK-100 | 1978-09-19 | GOV-DK-102 |
| DK-1986-001 | An advisory vote on the Single European Act | Vejledende afstemning om EF-pakken | SRC-DK-100 | 1986-02-27 | GOV-DK-101 |
| DK-1992-001 | Maastricht falls short | Nej til Maastrichttraktaten | SRC-DK-100 | 1992-06-02 | GOV-DK-103 |
| DK-1993-001 | Maastricht with the Edinburgh decision | Maastricht med Edinburghafgørelsen | SRC-DK-100 | 1993-05-18 | GOV-DK-103 |
| DK-2009-001 | Firstborn regardless of sex | Den førstefødte uanset køn | SRC-DK-100 | 2009-06-07 | GOV-DK-104 |
| DK-2014-001 | A common patent court | En fælles patentdomstol | SRC-DK-100 | 2014-05-25 | GOV-DK-104 |
| DK-2015-001 | The justice opt-out stays | Retsforbeholdet består | SRC-DK-100 | 2015-12-03 | GOV-DK-105 |
| DK-2022-001 | Voters remove the defence opt-out | Vælgerne afskaffer forsvarsforbeholdet | SRC-DK-100 | 2022-06-01 | GOV-DK-105 |
| DE-1990-002 | A free election for the Volkskammer | Frit valg til Folkekammeret | SRC-DE-101 | 1990-03-18 | GOV-DE-101 |
| DE-1990-003 | The new chamber elects its president | Det nye kammer vælger sin formand | SRC-DE-101 | 1990-04-05 | GOV-DE-101 |
| DE-1990-004 | A treaty for monetary union | En traktat om valutaunion | SRC-DE-100 | 1990-05-18 | GOV-DE-102 |
| DE-1990-005 | The D-Mark enters circulation in the GDR | D-marken bliver betalingsmiddel i DDR | SRC-DE-100 | 1990-07-01 | GOV-DE-102 |
| DE-1990-006 | Five states on the drawing board | Fem delstater på tegnebrættet | SRC-DE-100 | 1990-07-22 | GOV-DE-103 |
| DE-1990-007 | Parliament sets the accession date | Parlamentet fastsætter datoen for tiltrædelse | SRC-DE-100 | 1990-08-23 | GOV-DE-103 |
| DE-1990-008 | The Unification Treaty is signed | Genforeningstraktaten underskrives | SRC-DE-100 | 1990-08-31 | GOV-DE-104 |
| DE-1990-009 | Two parliaments approve one treaty | To parlamenter godkender én traktat | SRC-DE-100 | 1990-09-20 | GOV-DE-104 |
| DE-1990-010 | The Bundestag meets after unity | Forbundsdagen mødes efter genforeningen | SRC-DE-100 | 1990-10-04 | GOV-DE-105 |
| DE-1990-011 | The first all-German federal election after unity | Det første fællestyske forbundsdagsvalg efter genforeningen | SRC-DE-100 | 1990-12-02 | GOV-DE-105 |

Each SAT entry is a separate fictional memo. The bilingual procedures in GOV-DK-101 through 105 and GOV-DE-101 through 105 have no legal or executable effect. Related links are navigational comparisons. They assert no cause. The two bilingual postmortems compare the 1992 and 1993 ballot packages and the May and July 1990 monetary milestones. Successful change describes adoption or commencement only. The reported outcomes do not establish motives or welfare effects. Interpretive lessons and evidence gaps are explicit. No pending relationship proposal was accepted.

Preserve the 1.0.0 inventory f19b46497ef6797d231ebc701946ad8cabba1bd410a70987a848d87666e384e4. Review the exact candidate diff against 0afc8ec14d5bb986e897b873a3519a2cbf30cdab. A correction creates a new Git identity and must pass validation again.
