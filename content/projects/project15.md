---
title: "Live Sync Pipeline: Revit to an IFC Knowledge Graph"
subtitle: "Version control for Revit models, stored as an IFC knowledge graph in Neo4j"
date: 2026-09-15
unit: "Chair of Computing in Civil and Building Engineering, TUM"
supervised: "[Prof. Dr. Sebastian Esser](https://www.professoren.tum.de/e/esser-sebastian) ([GitHub](https://github.com/seb-esser))"
Contributors: "Personal Work"
tags:
  [
    "Project",
    "BIM",
    "IFC",
    "Knowledge Graph",
    "Revit API",
    "Neo4j",
    "Version Control",
    "Munich, Germany",
  ]
image: "/images/pj15-2.webp"
description: "Version control for BIM through a C# Revit add-in. Every committed Revit change becomes a graph rule in an IFC knowledge graph, so any version can be checked out and exported as IFC."
---

![Live Sync pipeline: baseline and increment](/images/pj15-1.png)

<p style="color: gray; font-style: italic; font-size: 0.875rem; margin-top: -0.5rem; text-align: center;">
Figure 1. Live Sync pipeline. The baseline writes the whole model once; each committed Revit transaction becomes one graph rule.
</p>

## Overview

This project brings the idea of Git to BIM. Every edit in Revit is recorded as a change in a knowledge graph. Any earlier version of the model can be checked out again, like a Git commit.

The add-in is written in C#. It converts the open Revit model to IFC and stores it in Neo4j as a property graph. The graph follows the [ConMan2](https://github.com/seb-esser/ConMan2/) schema. Changes are stored as graph transformation rules, following graph-based version control for BIM by [Esser et al. (2022)](https://doi.org/10.1016/j.aei.2022.101664).

| Git            | Live Sync                                                       |
| -------------- | --------------------------------------------------------------- |
| Repository     | IFC knowledge graph of the current model in Neo4j                |
| Commit         | One graph rule for each changed Revit element                     |
| Diff           | Comparison of the element's subgraph before and after the change |
| Log            | Rule chain, linked in the order of the edits                     |
| Checkout       | Replay or undo the rules up to any version                       |

![A wall in Revit and its IFC graph in Neo4j](/images/pj15-2.webp)

<p style="color: gray; font-style: italic; font-size: 0.875rem; margin-top: -0.5rem; text-align: center;">
Figure 2. The wall drawn in Revit (left) appears in Neo4j as an IFC subgraph (right). The baseline and the first rule are stored beside it.
</p>

## Live Sync Pipeline

| Stage         | Trigger                          | Result                                                                                       |
| ------------- | -------------------------------- | -------------------------------------------------------------------------------------------- |
| **Setup**     | Revit starts                     | The add-in subscribes to `DocumentChanged` and `DocumentClosing`.                             |
| **Baseline**  | Live Sync is switched on         | The full model is written to Neo4j once. The IFC model stays in memory as a mirror of Revit. |
| **Increment** | Revit transaction is committed   | Only the changed elements are converted again. Each one becomes a graph rule.                |

Revit reports each committed transaction as added, deleted and modified element ids. The event router then keeps only the synced document and the supported categories. Each changed element then becomes one rule.

New IFC entities receive increasing STEP ids. The add-in reads the last id before and after converting an element. Every entity between the two ids belongs to that element. Only this part of the model is walked and compared.

Each rule is applied in one Neo4j transaction. Either the whole change is written, or nothing is.

### Change Scenarios

| Scenario                 | Revit change                      | Graph update                                                                                   |
| ------------------------ | --------------------------------- | ---------------------------------------------------------------------------------------------- |
| **Wall change**          | Wall edited, no openings          | One rule for the wall. The storey containment is refreshed.                                    |
| **Wall with windows**    | Wall edited, windows in the wall  | The wall is updated first. Each window is then re-attached to it through its opening.          |
| **Window change**        | Window moved or resized           | Window, opening, void and fill are rebuilt as the window's own subgraph. The host wall stays.  |
| **Level change**         | Level added, renamed or deleted   | The building storey is inserted, updated in place or removed.                                  |
| **Undo, redo, rollback** | Revit reverts a transaction       | Every tracked element is checked again. Elements that did not change store nothing.            |

## Every Change Is a Version

Each rule follows the double-pushout (DPO) model of graph transformation. **L** is the element's subgraph before the change. **R** is the subgraph after it. **I** is the part that both share. Only L \ I is deleted, and only R \ I is inserted.

| Part      | Meaning           | Example: placing a window in a wall    |
| --------- | ----------------- | -------------------------------------- |
| **L**     | Before            | Wall subgraph, 25 nodes                |
| **R**     | After             | Wall with the opening cut, 45 nodes    |
| **I**     | Kept              | The same 25 nodes                      |
| **L \ I** | Deleted           | Nothing                                |
| **R \ I** | Inserted          | 20 new geometry faces                  |

Matching starts from GlobalIds on both sides. It then follows edges whose relation type and list index are unique, as in ConMan2. The result decides how a change is stored.

| Revit event | Diff result  | Stored rule        | Stored content                     |
| ----------- | ------------ | ------------------ | ---------------------------------- |
| Added       | –            | `Insert`           | The whole new subgraph             |
| Deleted     | –            | `Remove`           | The whole old subgraph             |
| Modified    | NoChange     | nothing            | –                                  |
| Modified    | PropertyOnly | `Modify`           | Changed values only                |
| Modified    | Partial      | `Replace`, aligned | Only the nodes that changed        |
| Modified    | Structural   | `Replace`          | Both subgraphs in full             |

Changing a wall from exterior to interior flips one value, `IsExternal`. Stored as a full replacement, this edit would copy about 50 nodes. Stored as `Modify`, it is one row with the old and the new value.

Rules also refer to nodes they do not own, such as the storey or the host wall of a window. These references use the GlobalId of an anchor plus a path from it. They therefore stay valid after other elements change.

![A window added in Revit and the rule chain in Neo4j](/images/pj15-3.webp)

<p style="color: gray; font-style: italic; font-size: 0.875rem; margin-top: -0.5rem; text-align: center;">
Figure 3. Each edit in Revit adds one rule to the chain (right). The selected Modify rule records one changed value and no deleted or inserted nodes.
</p>

## Restoring a Version

`checkout.ps1` walks the rule chain forwards or backwards, one rule per transaction. Forwards, it replays each rule. Backwards, it inverts each rule. The graph can stop at any recorded version. ConMan2 then exports that version as an IFC file.

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 0.75rem; align-items: center; margin-top: 2rem; margin-bottom: 1rem;">
<img src="/images/pj15-4.png" alt="Rule chain with 25 members" style="width: 100%; margin: 0;">
<img src="/images/pj15-5.png" alt="Checkout to version 25 and 8 with IFC export" style="width: 100%; margin: 0;">
</div>

<p style="color: gray; font-style: italic; font-size: 0.875rem; margin-top: -0.5rem; text-align: center;">
Figure 4. Left: a session recorded as 25 versions. Right: the graph is moved to version 25 and then back to version 8. Both are exported as IFC and pass validation.
</p>

Exported files open in any IFC viewer. The same wall keeps the same GlobalId in both versions.

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 0.75rem; align-items: center; margin-top: 2rem; margin-bottom: 1rem;">
<img src="/images/pj15-6.webp" alt="Version 8 in BIMvision" style="width: 100%; margin: 0;">
<img src="/images/pj15-7.webp" alt="Version 25 in BIMvision" style="width: 100%; margin: 0;">
</div>

<p style="color: gray; font-style: italic; font-size: 0.875rem; margin-top: -0.5rem; text-align: center;">
Figure 5. Version 8 (left) and version 25 (right) in BIMvision. The selected wall has the same GlobalId. In version 25 it has two windows and IsExternal is Yes.
</p>

## Scope and Validation

The add-in supports levels, walls, floors, columns, beams, ceilings, roofs, doors and windows. Doors and windows include their openings in the host wall.

GlobalIds are taken from Revit's own IFC export, so the same element has the same id in both. `compare_psets.py` checks property sets and storey containment against Revit's native export. Unit and integration tests cover the converters, the graph diff and round trips through the version chain.

## Tech Stack

| Area          | Tools                                     |
| ------------- | ----------------------------------------- |
| Revit add-in  | C#, .NET 8, Revit API 2025 / 2026         |
| IFC model     | GeometryGym IFC                           |
| Graph         | Neo4j, Cypher, ConMan2 schema             |
| Checks        | xUnit, Python, IfcOpenShell               |

## Source Code

The code is available on [GitHub](https://github.com/Peilingll/RevitGraphPlugin).

This work builds on [ConMan2](https://github.com/seb-esser/ConMan2/) and SpaceTracker by [Prof. Dr. Sebastian Esser](https://www.professoren.tum.de/e/esser-sebastian), and on IfcInfraToolKit from TUM.

## References

- Esser, S., Vilgertshofer, S., & Borrmann, A. (2022). Graph-based version control for asynchronous BIM collaboration. _Advanced Engineering Informatics_, 53, 101664. [doi:10.1016/j.aei.2022.101664](https://doi.org/10.1016/j.aei.2022.101664)
- Esser, S., Vilgertshofer, S., & Borrmann, A. (2023). Version control for asynchronous BIM collaboration: Model merging through graph analysis and transformation. _Automation in Construction_, 155.
- [ConMan2](https://github.com/seb-esser/ConMan2/), [SpaceTracker](https://github.com/seb-esser/SpaceTracker), [IfcInfraToolKit](https://github.com/tumcms/IfcInfraToolKit)
