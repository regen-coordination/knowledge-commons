# Regen Coordination - Project Map and Research Lineage

This page helps people and AI agents navigate the related projects, knowledge spaces, source material, and enabling frameworks. It is a project map, not an ontology, an exhaustive ecosystem directory, or a decision on the final technical architecture.

[Knowledge Commons home](../README.md) | [About the Regen Knowledge Garden](regen-knowledge-garden.md)

## Working group and organizational context

The [Knowledge Commoning & Gardening Working Group](working-group.md) formed under Regen Coordination and operated as a sovereign cell. In December 2026, the group set out to preserve its research as its coordinated work came to a close. Contributors can continue independently or form new collaborations. Each project below has its own stewards.

Read the [working-group overview](working-group.md) for the group's origins and practices. Use this map to trace the research behind the projects and the [README](../README.md#development-status---30-october-2026) to check what the ingestion pilot could do in October.

A community could also use these practices in a wiki, a research collection or a local knowledge commons. See [examples and related projects](working-group.md#3-explore-the-existing-work).

## Main projects and knowledge spaces

| Name | Role | Start here |
| --- | --- | --- |
| Regen Knowledge Commons | Commoning methods, research, Geo tools and a pilot for extracting and reviewing knowledge. | [This repository](../README.md) |
| Knowledge Commons on Geo | A shared space intended for knowledge about commoning and reusable types, properties, and semantic practices. Check current content and access with its stewards. | [Shared Geo space](https://www.geobrowser.io/space/bd727a6ad6ec4a058f681ea9002a1fbf), [Geo documentation](geo/README.md) |
| Regen Knowledge Garden | The group explored how to connect Regen sources. Its GeoBrowser space remained at the planning stage. | [Garden introduction](regen-knowledge-garden.md), [Garden on Geo](https://www.geobrowser.io/space/b818ec4b89d949d88342249e3c649cd0) |
| Regen Toolkit | Public guides and learning paths for regenerative communities. The Toolkit maintains its own collection. | [Toolkit repository](https://github.com/regen-coordination/regen-toolkit) |
| Regen Coordination OS | Network records, shared skills and coordination workflows. | [Coordination OS repository](https://github.com/regen-coordination/regen-coordination-os) |

The [Org OS framework](https://github.com/regen-coordination/org-os-template) provides reusable tools for organizational records and knowledge management. Its [KMS guide](https://github.com/regen-coordination/org-os-template/blob/main/docs/KMS.md) describes the optional integration, which is still in development.

## Two spaces, different scope

Knowledge Commons on Geo focuses on practices and structures that many communities can use. The Garden exploration asked how people might connect Regen-specific sources, from research archives to community repositories. GeoBrowser was one possible way to browse them. The exploration leaves open how to keep those sources in sync.

The name Regen Commons refers to a separate initiative. Do not use it interchangeably with this repository's Regen Knowledge Commons workstream.

## What belongs where

- Knowledge aggregated for discovery and learning: Source Systems, people, projects, organizations, tools, concepts, cases, movement and place-based knowledge, and conceptual lineages. Knowledge remains stewarded in its source systems. The Garden exploration records one possible approach to discovering and connecting those resources; it is not an active aggregation service.

- Knowledge about commoning itself: methods, peer commons, governance patterns, ontology practice, provenance, review, and interoperability. This is particularly relevant to the shared Knowledge Commons space.

- Frameworks and tools used to build or steward the work: Geo agent tools, Org OS, CSIS, assessment methods, and other relevant infrastructure. Link them here when they explain an actual dependency or practice; do not treat them merely as entries in a resource directory.

The flow between projects is a potential knowledge relationship, not a claim that content is already synchronized or that one project owns another's records.

## July 2026 research and implementation lineage

The original July 2026 handoff preserved extensive research, architecture, source-system leads, conceptual lineages, cases, cautions, and implementation guidance. It remains valuable reference material, but its proposed models are not automatically the adopted architecture today.

The [July 2026 research source index](research/july-2026/README.md) links the master-only historical edition (sections 0–26) and explains its scope, provenance and reuse terms. Use the index to compare the original research with its technical distillations in the Toolkit Framework and Org OS. The original export, including the supplementary working notes, is preserved separately. The July packet also includes an entry guide, three specifications, the Technical Handoff Guide, Canonical Database, Discovery Pool and twelve thematic workbooks. Its stewards maintain the packet separately; this edition does not make the wider packet public. The records below document how developers used the research.

| Material | Why it matters | Location |
| --- | --- | --- |
| July handoff integration plan | Records how source material was crosswalked to framework and implementation work; contains dated decisions and unfinished items. | [Handoff integration](https://github.com/regen-coordination/regen-toolkit/blob/regen-toolkit-os/docs/plans/handoff-integration.md) |
| Framework-to-master crosswalk | Documents agreements, gaps, and differences between the research specifications and framework models. Section 40 refers to the proposed structure in `Master_Spec`. The preserved July draft covers sections 0–26. The comparison records proposals at the time. | [Crosswalk report](https://github.com/regen-coordination/regen-toolkit/blob/regen-toolkit-os/docs/reports/2026-07-15-framework-masterdoc-crosswalk.md) |
| Canonical database migration manifest | Records the structured migration, provenance, safeguards, and review needs. | [Migration manifest](https://github.com/regen-coordination/regen-toolkit/blob/regen-toolkit-os/docs/reports/2026-07-21-canonical-migration-manifest.md) |
| kb-handoff corpus | 3,058 migration objects: 2,787 raw primary records plus 271 public-use-boundary records. Raw objects were not automatically reviewed or published. | [Corpus index](https://github.com/regen-coordination/regen-toolkit/blob/regen-toolkit-os/kb-handoff/index.json) |
| toolkit-framework | Reusable methods and schemas based on earlier research and selected July specifications. The framework can be used independently of Org OS. | [Integration-branch framework](https://github.com/regen-coordination/regen-toolkit/tree/regen-toolkit-os/packages/toolkit-framework), [Org OS framework package](https://github.com/regen-coordination/org-os-template/tree/main/packages/toolkit-framework) |
| org-os-kms | Integration that connects toolkit-framework to Org OS; distinct from the framework and the original research packet. | [Org OS KMS package](https://github.com/regen-coordination/org-os-template/tree/main/packages/org-os-kms) |
| regen-toolkit-os | A long-lived Toolkit integration branch with July lineage and later experimentation. It is not simply an archive or a replacement for the Toolkit's public main branch. | [Integration branch](https://github.com/regen-coordination/regen-toolkit/tree/regen-toolkit-os), [September handoff](https://github.com/regen-coordination/regen-toolkit/blob/regen-toolkit-os/docs/plans/2026-09-18-org-os-kms-atproto-plane-closeout-handoff.md) |

Framework development and processing of Regen Toolkit content were already underway before the July 14, 2026 research handoff arrived. The [June 15 master iteration](https://github.com/regen-coordination/regen-toolkit/blob/ff77d6ae26c30ef97bc2f27dd6d04589cfb8ffc4/docs/MASTER.md) and [June 17 framework build plan](https://github.com/regen-coordination/regen-toolkit/blob/ff77d6ae26c30ef97bc2f27dd6d04589cfb8ffc4/docs/plans/framework-build/README.md) preserve the earlier research lineage. The [July intake map](https://github.com/regen-coordination/regen-toolkit/blob/ff77d6ae26c30ef97bc2f27dd6d04589cfb8ffc4/docs/HANDOFF-CHANGES-2026-07.md) and crosswalk show which parts the developers took up later. The original Toolkit content produced [722 derived objects](https://github.com/regen-coordination/regen-toolkit/blob/ff77d6ae26c30ef97bc2f27dd6d04589cfb8ffc4/docs/reports/2026-07-21-canonical-migration-manifest.md), while the subsequent July research migration produced a separate corpus of 3,058 review-gated objects. These are distinct technical outputs, not one fully reviewed or published knowledge registry. Later V1 ingestion, Geo tooling, and Org OS/KMS work developed along partly separate paths. These approaches can be compared and linked without prematurely choosing one canonical model.

## Current implementation and review status - 30 October 2026

The [October 30 checkpoint](../README.md#development-status---30-october-2026) records what merged and what remained open. The team verified the ingestion pilot locally. Hosted access was unconfirmed, human knowledge approval was pending and the pilot could not submit or publish to Geo. The [Commons KMS proposal](https://github.com/regen-coordination/knowledge-commons/blob/proposal/org-os-kms-instance/kms/README.md) remained separate and unmerged.

The [review index](../reports/ingestion/INDEX.md) links the original reports and discussions. For topic 356, read the [corrected claim](../reports/ingestion/corrections/2026-10-29-topic-356-classification-correction.md) alongside the original. The correction covers one claim and still needs human review.

## A few relevant frameworks and peer commons

These are selective orientation links, not a complete Source Systems catalog.

| Relationship | Reference | Why it is linked |
| --- | --- | --- |
| Enabling organizational framework | [Org OS framework](https://github.com/regen-coordination/org-os-template) | Related reusable framework and knowledge-management tooling. |
| Structural-integrity review lens | [Coordination Structural Integrity Suite](https://github.com/coordination-structural-integrity-suite/suite) | A source of methods and tools that can inform review; use does not imply formal assessment or conformance. |
| Geo tooling lineage | [Upstream adaptations](../.agents/UPSTREAM.md) | Exact source projects and adaptation record for the tools in this repository. |
| Review methods used in discussion | [Human review on PR #5](https://github.com/regen-coordination/knowledge-commons/pull/5) | Context for ORE/STRUCK-informed review of pilot material; comments do not equal acceptance. |
| Peer commons | [SuperBenefit Knowledge Base](https://github.com/superbenefit/knowledge-base) and [Knowledge Garden](https://knowledge.superbenefit.org/) | Examples of related knowledge stewardship and open documentation practices. |

Link selectively to independently stewarded source systems and peer projects; use the earlier Garden exploration as a reference, not an active destination.

## How to use this map

- To learn or teach practical material, start with [Regen Toolkit](https://github.com/regen-coordination/regen-toolkit).

- To read the earlier Regen-specific source-system and gardening exploration, see the [Garden history](regen-knowledge-garden.md).

- To inspect Geo skills, queries, and publishing rules, start with [Geo documentation](geo/README.md).

- To understand organizational coordination and memory, start with [Regen Coordination OS](https://github.com/regen-coordination/regen-coordination-os).

- To review the ingestion pilot, start with its [runbooks](runbooks/first-deployment.md) and [review index](../reports/ingestion/INDEX.md) on main. Follow the separate KMS proposal branch for that experiment; their relationship remains an open design question.

- To trace how the July research was used, start with the [July master and source index](research/july-2026/README.md), then compare the earlier research, dated integration records and Framework and Org OS implementations. Ask the packet's stewards about other July materials.

Keep this map small. Add a link when it materially helps readers find, understand or build the work; broader ecosystem discovery can be pursued by independent stewards.
