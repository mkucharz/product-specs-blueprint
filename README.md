# memory-coding-blueprint

The knowledge-graph model behind the `memory_coding` project, as one
[Emergent](https://emergent.company) blueprint: **eight schema packs** plus the
`product-specs` authoring skill.

The goal: keep the product's model — its specs, its code patterns, its UI
recipes, its screens and flows, its walkthroughs, and the wiki that ties them
together — in the graph, where it is queryable, versioned and cross-linked,
instead of scattered across repository documents that drift.

```bash
memory blueprints validate .                 # offline, no API calls
memory blueprints install . --project <slug>
memory blueprints install . --upgrade        # after editing any pack

# or straight from GitHub
memory blueprints install https://github.com/mkucharz/product-specs-blueprint --project <slug>
```

Install the **bundle**, not an individual `schemas/*.yaml`. The packs are
designed to coexist and their relationship types cross between them — a wiki
page links a pattern, a flow and a capability; a flow steps through screens. The
offline validator resolves a relationship endpoint against every pack in the
bundle, so a pack installed on its own fails validation on the edges whose
other end it does not declare (`product-wiki` alone: 9 such errors).

One permission note: the `product-specs` skill is installed at **global** scope
in the projects that use it, and a project-scoped API token cannot modify a
global skill. With such a token the packs all apply and the run ends on

```
error    skill "product-specs": update skill: [403] forbidden: Access denied
```

— one reported error, no pack affected. The skill is global because it is shared
with sessions that never touch this bundle, so updating it needs a token that
can write global scope (`superadmin_full`); a project token, or the app's
Blueprints page, is enough for everything else.

---

## What it installs

| Pack | Version | Types | Answers |
|---|---|---|---|
| [`product-specs`](schemas/product-specs.yaml) | 0.6.0 | `Capability`, `Requirement`, `Flow`, `Change`, `Artifact`, `TaskGroup`, `Task`, `Release`, `TestSuite` | what the product must do — and did it ship, and is it verified |
| [`dev-patterns`](schemas/dev-patterns.yaml) | 1.1.0 | `DevPattern`, `DevRule` | how the server-side code is written |
| [`ui-patterns`](schemas/ui-patterns.yaml) | 2.0.0 | `UIPattern`, `UIComponentPattern`, `UIRule` | how the web UI is built, including the gateway component pattern inventory, the brand/theme token layer and the FigCraft component reference |
| [`ui-components`](schemas/ui-components.yaml) | 0.1.0 | `UIComponent`, `UIVariant` | which design-level components the product screens are built from, and their variant axes |
| [`app-flows`](schemas/app-flows.yaml) | 0.7.0 | `App`, `Domain`, `Actor`, `Context`, `Action`, `FlowStep`, `ContextComment`, `ContextRequirement` | what the apps look like, screen by screen |
| [`eng-guide`](schemas/eng-guide.yaml) | 0.1.0 | `GuidePattern`, `GuideRule`, `GuideGate` | how work is done across every surface — workflow phases, tech recipes, cross-cutting rules and the shared gates, keyed to `App` |
| [`tutorials`](schemas/tutorials.yaml) | 1.0.13 | `Tutorial`, `TutorialStep` | how a reader is walked through it |
| [`product-wiki`](schemas/product-wiki.yaml) | 0.1.1 | `WikiPage` | where to start reading |

Plus the [`product-specs` skill](skills/product-specs/SKILL.md), which describes
the author → implement → deliver → verify → archive loop.

No agents, no seed data. Catalogues live in the graph, not in this repository: a
seed would create a second copy of every pattern, which is the duplication the
graph exists to remove.

Each pack keeps its own name and version, so `--upgrade` replaces that pack's
types in place while existing entities — keyed by **type name** — survive
untouched.

---

## How the packs fit together

```
                        product-wiki
                              │
        ┌─────────┬───────────┼────────────┬─────────────┐
        ▼         ▼           ▼            ▼             ▼
   DevPattern  UIPattern    Flow      Capability     Tutorial
        │         │           │            │             │
        ▼         ▼           ▼            ▼             ▼
    DevRule    UIRule     FlowStep    Requirement   TutorialStep
```

A capability owns requirements; a requirement is demonstrated by flows of kind
`acceptance`; a flow of kind `journey` has steps through screens.

- **`product-wiki` links, it does not restate.** A `WikiPage` carries a summary
  and a markdown body, and its navigation is a set of relationships to the
  objects it describes (`wiki_links_pattern`, `wiki_links_flow`,
  `wiki_links_capability`, …). The canonical text stays in the object it links,
  so a page cannot drift from the graph it describes.
- **`app-flows` says what the apps are**, `dev-patterns` says how they are
  built, `ui-patterns` says how the interface is assembled, `eng-guide` is the
  cross-surface guide (workflow phases and per-surface recipes, process rules
  and shared gates linked many-to-many to `App`), and `ui-components`
  says which design-level UI components a screen is built from (one
  `UIComponent` per platform element; `UIVariant` axes are shared with
  `ui-patterns`' `UIComponentPattern`). A wiki page can
  carry all of them, which is why they are one bundle.
- **`tutorials` ties a published page to the script that captured its
  screenshots** (`capture_plan`), so a step cannot be reordered on the page while
  the capture still films the old flow.
- **There is one narrative type.** `Flow` lives in `product-specs` and carries
  three roles through `kind`: an OpenSpec acceptance scenario (`acceptance`), a
  path through screens (`journey`), and a path through a non-UI surface
  (`system` — HTTP API, MCP tool, CLI command, agent run, pipeline or job).
  `app-flows` supplies the screens, steps and actions a journey walks through,
  and declares only the edges that point at `Flow`. A reader never has to ask
  which vocabulary a path belongs to.

---

## The product-specs model

Product-spec artifacts map onto graph objects like this:

| OpenSpec artifact | Graph object | Lifecycle |
|---|---|---|
| a capability spec | `Capability` (durable, cumulative) | `active` / `deprecated` |
| a requirement line | `Requirement` (owned by a capability) | `proposed → active → deprecated` |
| a `#### Scenario` | `Flow` (kind: `acceptance`, owned by a requirement) | — |
| a non-UI path (API, MCP, CLI, agent, job) | `Flow` (kind: `system`, owned by a capability via `belongs_to_capability`, with `entrypoint_kind` / `entrypoint`) | — |
| a change directory | `Change` + its `Artifact`s | `draft → active → implemented → archived` |
| `tasks.md` checklist | `TaskGroup` → `Task` | `done` flag |
| "shipped" | `Release` | timeline spine |
| the tests that prove it | `TestSuite` | verification |

```
Change ──has_artifact──► Artifact (proposal / design markdown)
  │
  ├──proposes_change (added | modified | removed)──► Capability
  │                                                     │
  │ has_task_group                                      │ has_requirement
  ▼                                                     ▼
TaskGroup ──contains_task──► Task ──addresses──► Requirement ──demonstrated_by──► Flow
                                                     │                          │
                              delivered_in ──────────┼──────────► Release        │ has_step
                              verified_by ───────────┴──────────► TestSuite      ▼
                                                                              FlowStep
```

A flow is one type with three roles (`kind`): `acceptance` is the OpenSpec
scenario above, `journey` is a path through product screens, whose `FlowStep`s,
`Context`s and `Action`s come from `app-flows`, and `system` is a path through a
non-UI surface (API, MCP, CLI, agent, pipeline or job) that hangs off its
capability via `belongs_to_capability` and names its trigger with
`entrypoint_kind` and `entrypoint`. The graph does not carry two types for the
same idea, and a requirement's demonstration is read the same way whether it is
prose or a screen path.

**The loop: author → implement → deliver → verify → archive.**

1. **Open a change** — a `Change` (`status: draft`).
2. **Attach artifacts** — proposal / design markdown in `Artifact.body`.
3. **Declare impact** — `proposes_change` to each affected `Capability` with
   `operation: added|modified|removed`.
4. **Write the delta** — `Requirement` (`status: proposed`) + its `Flow`s of
   kind `acceptance`.
5. **Plan the work** — `TaskGroup`s and `Task`s; `addresses` each task to a
   requirement.
6. **Implement** — code branch / PR.
7. **Tick tasks** — `Task.done: true`.
8. **Deliver** — `delivered_in` → `Release` (this is what builds the product
   timeline).
9. **Verify** — `verified_by` → `TestSuite`.
10. **Archive** — `Change.status: archived`; reconcile the delta (`added` /
    `modified` → `active`, `removed` → `deprecated`).

A capability is **cumulative**: many changes deposit requirements into it, and
each requirement's `created_at`, `origin` and object `version` record how and
when the behaviour was defined.

**Delivery and verification are deliberately separate.** `delivered_in` answers
*when/where it shipped*; `verified_by` answers *does it work*. A merged pull
request is evidence toward delivery, not proof of it, and not proof of working.
"Delivered but unverified" and "verified but unreleased" are both valid,
queryable states.

---

## The wiki

`WikiPage` pages are read at the object wiki surface — `/objects/<id>/wiki` —
which the object browser already opens from a card or a search hit. The page's
lead comes from `summary`, its body from the `body` property the pack declares
`format: markdown`, and its sections from the pack's `ui.view` block: child
pages, the parent page, and one section per linked catalogue family.

Two things worth knowing before authoring pages:

- **Page order is name order.** Relationship rows sort by the neighbour's display
  name, so pages carry plain names ("Architecture", not "02 · Architecture") and
  reading order lives in the root page's prose. A number in a name has to be
  renumbered on every insertion.
- **Pages live in the graph, not here.** There is no `seed/` directory: a wiki is
  authored content, and seeding it would make a second copy that drifts from the
  catalogue it describes.

---

## Versioning

A pack's version is a property of that pack, not of the bundle. When you change
a pack file:

1. Bump `version:` in that file.
2. `memory blueprints validate .` — offline, catches endpoints and enum typos.
3. `memory blueprints install . --upgrade` — updates the pack in place and
   re-assigns it.
4. Refresh the blueprint document in the project's registry if it was imported
   as a copy (`memory blueprints check-updates` / `update` for a GitHub import).

Keep every pre-existing property declared. A version bump that drops one
silently stops declaring it, and the graph keeps the value while the UI stops
showing the field.

**A type that changes pack needs one `--merge-types`.** Moving a type from one
pack to another — `Flow` from `app-flows` to `product-specs` — is a cross-pack
collision at upgrade time even though nothing changed shape, so the non-interactive
`install . --upgrade` aborts with `require --merge-types: Flow (pack
product-specs)` and an interactive run asks first. Pass the flag once:

```bash
memory blueprints install . --upgrade --merge-types
```

That re-points the type's `schema_id` at the incoming pack and merges the
definitions additively (existing property definitions win, new properties are
added). After the move, later bumps of that pack are an ordinary replace and the
flag is not needed.

**Upgrading from `ui-patterns` 1.x to 2.0.0 (`UIComponent` split).** The
`ui-patterns` 2.0.0 rename of `UIComponent` to `UIComponentPattern` and the
reuse of the `UIComponent` type name for the design catalogue in `ui-components`
0.1.0 needs one migration step before design components are seeded. Entities are
keyed by type name, so existing gateway `UIComponent` objects are still typed
`UIComponent` after the packs upgrade. Install with `--merge-types` (both
`UIComponent` and `UIVariant` move pack), then rename the existing gateway
objects before any design catalogue is written:

```bash
memory blueprints install . --upgrade --merge-types
memory schemas migrate --dry-run --rename-type UIComponent:UIComponentPattern
memory schemas migrate --rename-type UIComponent:UIComponentPattern
```

The 22 existing `UIVariant` entities and their `component_has_variant` edges
survive the ownership move to `ui-components`; new design variants are linked by
`ui_component_has_variant` instead.

---

## Provenance

Before this bundle existed, the same definitions lived in up to three places:
`emergent.memory.infra/docs/*-schema.yaml`, project-private blueprint documents
in the `memory_coding` registry, and two sibling GitHub repos
(`coding-blueprint`, `coding-standards-blueprint`). The copies drifted — the
graph ran `product-specs` 0.2.0 while this repository still described 0.1.1 —
which is the failure mode the bundle removes. Those infra YAMLs and the two
sibling repositories are now superseded by this repository.

The repository name predates the bundle: it began as the `product-specs` pack
alone, and the pack kept its name so an existing installation upgrades in place.

Pack-specific operating notes stay in `emergent.memory.infra` (`docs/*-graph.md`),
because they describe how *we* maintain the catalogues: the exporters, the
snapshots and the anchor checks read the graph, not these files.

## License

MIT
