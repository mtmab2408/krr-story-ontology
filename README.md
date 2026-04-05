# KRR Story Plot Ontology Submission

## 1. Project Overview

This project provides a modular OWL knowledge model for story plots, with a concrete instance dataset based on the _Children of Hurin_ narrative context.  
The model supports characterization of:

- characters and kinship relations,
- social relations,
- places and spatial constraints,
- temporal ordering of events,
- event/action structure,
- narrative/plot structure.

The ontology is designed to answer competency questions through reasoning in Protégé (HermiT).

## 2. Deliverables in This Folder

- Ontology modules:
  - `fo.ttl` (family base ontology)
  - `meo.ttl` (Middle-earth base ontology)
  - `rcc.ttl` (RCC8 base ontology)
  - `family.ttl` (family alignment and shortcut relations)
  - `social.ttl` (non-familial social relations)
  - `space.ttl` (spatial alignment module)
  - `place.ttl` (place hierarchy and place relations)
  - `time.ttl` (temporal entities and Allen-style relations)
  - `event.ttl` (central event model)
  - `action.ttl` (intentional action layer)
  - `plot.ttl` (narrative structure layer)
- Instance data:
  - `instances.ttl`
- Local import resolution catalog:
  - `catalog-v001.xml`
- Documentation:
  - `README.md`

## 3. Ontology Architecture

Import structure:

- `fo.ttl` is foundational for kinship relations.
- `meo.ttl` imports `fo.ttl`.
- `family.ttl` imports `fo.ttl`.
- `social.ttl` imports `family.ttl` and `meo.ttl`.
- `space.ttl` imports `rcc.ttl`.
- `place.ttl` imports `space.ttl`.
- `event.ttl` imports `social.ttl`, `place.ttl`, and `time.ttl`.
- `action.ttl` imports `event.ttl`.
- `plot.ttl` imports `event.ttl`.
- `instances.ttl` imports all relevant modules.

This organization keeps concerns separated while allowing cross-module reasoning through shared properties and class constraints.

## 4. Modeling Notes and Design Choices

- **Modularity**: each concern (time, place, social, event, plot, action) is in a separate file to improve readability and reuse.
- **Event-centric integration**: events connect actors, locations, times, items, and story context.
- **Action specialization**: actions are represented as intentional event structures with goal and instrument.
- **Narrative vs world separation**: `plot.ttl` models narrative structure (beginning/climax/ending) distinct from world events.
- **Reasoner compatibility**: OWL constructs were adjusted to remain valid for HermiT (OWL 2 DL compliance).
- **Import portability**: `catalog-v001.xml` maps ontology IRIs to local files for consistent loading in Protégé.

## 5. Competency Questions and DL Queries

All checks are intended for Protégé `DL Query` with:

- mode: `Inferred`
- query target: `Instances`

Questions and corresponding queries:

- Who is parent of Turin?
  - `'is a parent of' value Turin`
- Who is married to Hurin?
  - `'is married to' value Hurin`
- Who is relative of Turin?
  - `'has relative' value Turin`
- Where did Turin go during the story?
  - `inverse 'has destination place' some ('movement event' and ('has participant' value Turin))`
- Who was involved in Fall of Nargothrond?
  - `'participates in' value 'Fall of Nargothrond'`
- Did Birth of Turin happen before Fall of Nargothrond?
  - `{'Birth of Turin'} and ('before event' value 'Fall of Nargothrond')`
  - If `Birth of Turin` is returned, the answer is yes.
- Where did Death of Glaurung occur?
  - `inverse 'occurs at' value 'Death of Glaurung'`
- Is it possible to be in Angband and Doriath at the same time?
  - `('participates in' some (('occurs at' value Angband) and ('has temporal extent' value 'Artificial overlap check interval'))) and ('participates in' some (('occurs at' value Doriath) and ('has temporal extent' value 'Artificial overlap check interval')))`
- What event ends story S?
  - `inverse 'has ending event' value 'Children of Hurin (compact model)'`
- What item was used in event Fall of Nargothrond?
  - `inverse 'involves item' value 'Fall of Nargothrond'`
- What item was used in action "Action of slaying Glaurung"?
  - `inverse 'has instrument' value 'Action of slaying Glaurung'`
- Custom CQ: Which events have a dragon as patient?
  - `'has patient' some Dragon`
- Custom CQ: Narrative ordering links between units
  - `'narratively precedes' some 'narrative unit'`

## 6. How to Reproduce Results in Protégé

1. Open `instances.ttl`.
2. Keep `catalog-v001.xml` in the same folder.
3. In `Ontology imports`, verify imports resolve to local files.
4. Start reasoner:
   - `Reasoner -> HermiT 1.4.3.456`
   - `Reasoner -> Start reasoner`
5. Open `DL Query` tab.
6. Set `Inferred` mode and select `Instances` on the right.
7. Execute the queries from Section 5.

## 7. Mapping to Assignment Requirements

- **Modular ontology files**: provided (`place`, `space`, `time`, `event`, `family`, `plot`, plus `social` and `action`).
- **Documentation with labels/comments and design explanation**: provided in ontology annotations and this README.
- **Instance file illustrating all modules**: provided (`instances.ttl`).
- **Competency question coverage**: provided with explicit DL queries and reasoner-based verification process.

## 8. AI Usage Statement

AI assistance was used to:

- improve module decomposition,
- suggest and refine axioms,
- generate and clean instance assertions,
- formulate competency test queries,
- diagnose and fix reasoner/import compatibility issues.

## 9. Validation Summary

- Import resolution is handled by `catalog-v001.xml`.
- HermiT reasoner runs successfully on the integrated ontology.
