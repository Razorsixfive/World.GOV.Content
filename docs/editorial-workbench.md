# Editorial workbench

Use this as a preparation and self-review aid. It does not create an approval stage or replace the schemas, evidence review, or automated validator. Start with the [coverage map](coverage-map.md), then inspect the exact records and contracts in the trusted `World.GOV` checkout when available.

## Batch planning checklist

- [ ] Search this repository and the selected engine catalog for the event, existing IDs, related records, standards, and sources.
- [ ] Pick a period and subject that improves coverage without duplicating an existing event.
- [ ] Identify the event's historical country or political entity at the time. Record country-specific consequences separately.
- [ ] Find credible sources and note the exact passage for every factual claim before writing prose.
- [ ] Resolve title, date precision, evidence status, uncertainty, source language, attribution, and reuse rights.
- [ ] Draft the English and natural Danish historical text together; keep names, dates, and uncertainty consistent.
- [ ] Add a relationship only when the evidence and existing contract support it. Do not infer causation from sequence.
- [ ] Add a distinct SAT memo and DEV interpretation only when each contributes something useful; keep them separate from facts.
- [ ] Check whether a standard or postmortem adds a distinct lesson. Avoid creating one just to increase counts.
- [ ] Validate the intended committed tree or working tree with the trusted engine and check the combined export.
- [ ] For incident interpretation changes, inspect both Public and Developer views in the local portal preview.

## Source-to-claim worksheet

Copy one row per factual claim. A source may support several claims, but record each passage separately. Keep this worksheet with the batch research note until every claim is checked. It is not a substitute for registered source records.

| Record ID | Claim in English | Source ID and original title | Exact page/section/passage | Danish wording checked? | Uncertainty or attribution | Rights checked? |
|---|---|---|---|---|---|---|
| `XX-1900-999` | Replace with one factual claim. | `SRC-XX-EXAMPLE` · Original source title | Page, section, table row, or paragraph | Yes / no / not applicable | What is uncertain or attributed? | Yes / unresolved |

Before adding the source to `sources-add.json`, verify the URL and title, publisher, language, publication/access dates where known, useful notes, and permitted reuse. Cite without copying the source's prose. Do not include an unsupported claim because a source is generally reputable.

## Record shapes and examples

Use the full existing example as the starting point; the abbreviated snippets below are orientation only and are not complete records unless stated otherwise.

| Record | Current example to inspect/copy | Contract |
|---|---|---|
| Incident v2 with translations and separate interpretations | [`DK-1857-001`](../countries/denmark/incidents/DK-1857-001.json) | [incident-v2.schema.json](https://github.com/Razorsixfive/World.GOV/blob/main/schemas/incident-v2.schema.json) |
| Source addition | [`countries/denmark/sources-add.json`](../countries/denmark/sources-add.json) | [source-registry-v1.schema.json](https://github.com/Razorsixfive/World.GOV/blob/main/schemas/source-registry-v1.schema.json) |
| Fictional, English-only standard | [`GOV-DK-113.md`](../countries/denmark/standards/GOV-DK-113.md) | Existing Markdown convention; standards have no Danish translation entry |
| Typed historical graph relationship | [historical-relationships.md](https://github.com/Razorsixfive/World.GOV/blob/main/docs/historical-relationships.md) | [historical-relationships-v1.schema.json](https://github.com/Razorsixfive/World.GOV/blob/main/schemas/historical-relationships-v1.schema.json) |
| Postmortem addition | [`countries/denmark/postmortems-add.json`](../countries/denmark/postmortems-add.json) | [historical-postmortems-v1.schema.json](https://github.com/Razorsixfive/World.GOV/blob/main/schemas/historical-postmortems-v1.schema.json) |

An incident's inline `relations` array and the graph sidecar `relationships.json` are different contracts. Do not substitute one for the other. The inline form currently looks like this:

```json
"relations": [
  {
    "incidentId": "DE-1900-999",
    "type": "Related",
    "label": "A short, sourced description of the connection"
  }
]
```

Check that the target exists in the combined selected catalog. Preserve supported type conventions, translate relation labels in the incident's Danish translation when required, and describe each side's consequences in its own record. A relation is not proof of cause.

For standalone graph relationships, use only the sidecar schema's supported node kinds, relationship types, evidence bases, and required review references. That contract currently belongs to the engine-owned history package; do not create a new sidecar or invent a type here when ownership or registration is unsupported.

## English-only standard starter

Copy this Markdown outline and fill every section in English. Replace examples with existing incident IDs and evidence-backed administrative lessons.

```markdown
# GOV-CC-NNN: Distinct Responsibility

Revision: 1.0
Status: Adopted for the fictional administration
Review: Maintainer review through a normal pull request

## Purpose

State the narrow fictional administrative problem this standard addresses.

## Requirements

State clear, testable fictional requirements. Do not present them as real law.

## Verification

List relevant existing incident IDs and explain what they illustrate.

## Satirical implementation note

Add a short, distinct joke about the institution or process.

## Interpretation

State the limits of the fictional lesson and distinguish it from historical fact.
```

Keep the identifier and filename aligned. Check all existing standards for overlap before adding a new one. Do not add a Danish title, copy, or translation entry.

## Denmark's two-repository handoff

The Danish manifest and reference catalog are engine-owned in `World.GOV`; Denmark records in this repository are an editorial extension. For a Danish addition:

1. Add the supported incident, standard, source, or postmortem files under `countries/denmark/` using existing conventions. Do not create or edit an engine-owned manifest here.
2. Record the required registration/handoff in the batch notes: new incident file/ID, new standard file/ID, new source IDs, changed relationship targets, and postmortem IDs.
3. In the trusted engine checkout, compare the selected Denmark manifest/reference catalog with the proposed extension. Update engine-owned registration only through a separately authorized World.GOV change; do not assume a Content-only file is automatically selected.
4. Validate the Content working tree and the combined catalog through the normal trusted pipeline. Confirm the preview reports the intended source and expected counts, then inspect the affected record pages.

If the engine contract cannot register the content without an engine change, stop at the documented handoff. Do not patch schema, manifest ownership, selection, or generated output in this repository.
