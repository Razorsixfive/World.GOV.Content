# Historical coverage map

This map is an editorial planning aid, not a significance ranking or a complete inventory of the combined World.GOV catalog. Counts below cover the 66 incident JSON files currently under `countries/` in this repository: 29 Denmark files and 37 Germany files. Some files extend or correspond to engine-owned records, so these numbers are **not** the combined export's unique incident count. Check the trusted engine selection before reporting export totals.

Update this map when a batch changes period coverage, subject balance, or cross-country links. Before drafting a candidate listed below, search the country folders and engine-owned catalog for an existing record with the same event.

## Period coverage

| Country files | Before 1800 | 1800–1847 | 1848–1913 | 1914–1945 | 1946–1989 | 1990–present | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| Denmark | 1 | 0 | 5 | 6 | 6 | 11 | 29 |
| Germany | 0 | 0 | 5 | 9 | 8 | 15 | 37 |
| **Total** | **1** | **0** | **10** | **15** | **14** | **26** | **66** |

The Germany column starts in 1848 because the modern German state did not exist for earlier periods. Earlier German history would need precise historical entities and ownership supported by the current country contract; do not backdate modern Germany.

## Subject balance

Counts use the current incident `category` field. They show catalog shape only, not the importance of an event.

| Category | Denmark | Germany | Total |
|---|---:|---:|---:|
| Political | 23 | 29 | 52 |
| Economic | 1 | 1 | 2 |
| Infrastructure | 3 | 3 | 6 |
| War | 2 | 4 | 6 |
| **Total** | **29** | **37** | **66** |

Political records dominate. Economic history is thin, and categories such as technology, social change, public administration, and natural disasters have no records in these 66 files. Those are research leads, not quotas: add a record only where the event is significant, sourceable, and distinct from existing coverage.

## Cross-country links in these files

The current incident files link these six Denmark/Germany pairs. Their records describe each country's perspective separately.

| Event cluster | Denmark record | Germany record |
|---|---|---|
| Schleswig-Holstein and the 1848 uprising | `DK-1848-001` | `DE-1848-001` |
| The 1864 settlement and duchies | `DK-1864-001` | `DE-1864-001` |
| Bonn-Copenhagen minority declarations | `DK-1955-001` | `DE-1955-001` |
| Schengen border changes | `DK-2001-001` | `DE-1995-001` |
| Fehmarnbelt treaty | `DK-2008-001` | `DE-2008-001` |
| Fehmarnbelt approval and planning | `DK-2015-002` | `DE-2019-001` |

Other historically connected material exists in engine-owned records, including Schleswig voting in 1920 and the occupation/liberation period. Check both this repository and the selected engine catalog before treating a topic as uncovered. Existing relation labels provide navigation and context; they do not establish causality by themselves.

## Research leads to assess

- **Denmark before 1848:** more institutional, economic, and territorial developments beyond the 1665 Kongelov record.
- **Denmark 1867–1914:** constitutional and administrative changes, social reform, and economic development.
- **Denmark 1945–1990:** reconstruction, welfare-state institutions, economic change, and the development of home rule beyond the currently represented milestones.
- **Germany 1871–1914:** institutional development, industrial and scientific change, and social policy beyond the current 1883 insurance milestone.
- **Germany 1949–1989:** distinct FRG and GDR institutions, social and economic change, and cross-border consequences. Keep state attribution explicit.
- **Both countries after 1990:** European integration, energy and Baltic cooperation, administrative change, and cross-border infrastructure consequences beyond the existing Schengen and Fehmarnbelt records.
- **Technical and administrative history:** well-documented government systems, public infrastructure, scientific work, and failures or successes not already captured by the heavily political timeline.

These are prompts for research, not approved incidents. For each lead, check existing IDs, periods, sources, country-specific effects, and relation support before drafting. If the event cannot be expressed with current ownership or relationship contracts, record the gap rather than extending a schema in this repository.
