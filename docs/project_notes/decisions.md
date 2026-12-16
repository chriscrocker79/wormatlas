# WormAtlas Architecture Decisions

## How to Use This File
Decisions logged here are binding. Before recommending any library,
framework, or architectural pattern, check this file first. If a request
conflicts with a logged decision, flag the conflict explicitly before
proceeding. Never silently override a prior decision. If a decision
genuinely needs to change, say so and offer to draft an updated entry.

Status key:
- DECIDED — Finalized, do not revisit without team sign-off
- PENDING — Not yet discussed or confirmed
- REJECTED — Considered and ruled out (reason logged)

---

## PLATFORM & HOSTING

### Decision: University of Illinois Hosting — DECIDED
- All server infrastructure runs through the University of Illinois
- All server-level decisions must be coordinated with IT admin Greg Parks
- Do not suggest third-party hosting solutions without flagging this constraint first
- Logged: Project start

### Decision: Version Control — ACES GitHub Instance — DECIDED
- Git hosting platform: University of Illinois ACES GitHub instance
- Greg Parks offered the ACES instance in June 2026; offer accepted
  in writing by Chris Crocker
- Action still required: follow up with Greg Parks to get the
  instance set up and team access provisioned — this has not
  yet happened as of the date of this entry
- Branch naming, commit message format, and all other Git conventions
  remain as documented in conventions.md
- Logged: June 2026

### Decision: Two-Environment Setup — DECIDED
- Production site: wormatlas.org
- Development site: dev.wormatlas.org
- All work is built and tested on dev before touching production
- Local development uses XAMPP on MacBook Pro
- Logged: Project start

---

## CMS

### Decision: Custom PHP/MySQL CMS Only — DECIDED
- No off-the-shelf CMS tools (WordPress, Drupal, etc.)
- Reason: Domain-specific scientific content requires custom data models
  that general CMS tools cannot accommodate without significant compromise
- The CMS must support: handbook chapters, media, image galleries,
  links, pages, references, anatomical entities
- User roles required: Admin, Editor, Contributor
- Logged: Project start

### Decision: CMS Must Support Non-Technical Editors — DECIDED
- All content editing workflows must be operable by non-technical users
- Every editing task must have an accompanying reference guide
- Non-technical team members: Laura Herndon, Cathy Wilkow,
  Eli Conklin, Malia Jennings
- Logged: Project start

---

## API

### Decision: REST API — DECIDED
- API style: RESTful (not GraphQL)
- Reason: PHP-based project serving a small team. REST is simpler to
  build, easier to maintain, better supported by the existing PHP stack,
  and does not require the overhead of a GraphQL layer
- All endpoints versioned: /api/v1/...
- All API responses follow a consistent envelope format:
  {
    "data": { },
    "meta": { "total": 100, "page": 1 },
    "error": null
  }
- Pagination required on all list endpoints — no unbounded queries
- HTTP status codes used correctly and consistently
- All error responses include a human-readable message and a
  machine-readable code
- GraphQL: REJECTED — unnecessary complexity for this stack and team size
- Logged: January 2026

---

## RAG SEARCH ASSISTANT

### Decision: RAG Search Is a Primary Deliverable — DECIDED
- The AI-powered anatomy search assistant is a core feature, not an add-on
- It must be treated with the same architectural priority as the CMS
- Any decision that affects data structure, annotations, or search pipeline
  must flag downstream RAG impact before proceeding
- Logged: Project start, confirmed by lab directors David Hall and Nate Schroeder

### Decision: Phased RAG Implementation — DECIDED
- Phase 1 (Foundation): Build clean structured data infrastructure
- Phase 2 (AI Integration): Deploy AI-powered search using Phase 1 foundation
- Phase 3 (Enhancement): Expand based on researcher feedback
- Phase 1 is not "instead of AI" — it is the prerequisite for AI
- Logged: Project start

### Decision: RAG Phase 1 Scope — Nervous System Cells First — DECIDED
- First meaningful RAG deployment targets nervous system cells (316 cells)
- Reason: Largest single organ system, most searched by researcher audience
- Other systems added in subsequent phases
- Logged: Spreadsheet analysis, January 2026

### Decision: RAG AI Assistant Scope and Guardrails — DECIDED
- The AI assistant answers questions grounded strictly in WormAtlas content only
- Every AI-generated answer must include source citations linking back
  to the specific WormAtlas page or document used for retrieval
- The assistant must refuse and explain when a query falls outside
  WormAtlas content scope
- Out of scope: general biology Q&A not in WormAtlas corpus, medical
  advice, anything outside nematode biology
- Reason: Scientific credibility requires transparency. Researchers
  cannot use unsourced AI answers
- Logged: January 2026

### Decision: Embeddings Service — voyage-3.5 — DECIDED
- Provider: Voyage AI
- Model: voyage-3.5
- Pricing: $0.06 per 1 million tokens (as of May 2026)
- Reason: Purpose-built for retrieval tasks; outperforms general-purpose
  models on domain-specific scientific vocabulary; same cost as
  voyage-3 but current-generation quality; integrates directly
  with ChromaDB (already selected for vector storage)
- voyage-3 (original candidate): REJECTED — now legacy generation;
  voyage-3.5 is the same price with better retrieval quality
- voyage-4: Considered; free tier available but pricing tier not yet
  confirmed for production; revisit if corpus grows significantly
  beyond initial 574 entities
- OpenAI embeddings: REJECTED — higher cost, general-purpose design,
  history of disruptive model deprecations
- Cohere: REJECTED — no meaningful advantage over Voyage AI for
  this use case
- Logged: May 2026

### Decision: Embeddings Model Upgrade Strategy — DECIDED
- The model name must be stored in a config variable or environment
  variable — never hardcoded across multiple files
- A re-indexing script must be written and documented as part of the
  initial build; it must accept the model name as a parameter so
  future upgrades require no new code
- When a newer model releases (e.g. voyage-4, voyage-5):
  - No action is required immediately — existing vectors remain valid
  - Upgrade is worthwhile when retrieval quality improvement is
    confirmed by Voyage AI benchmarks
  - Upgrade process: update model name in config → run re-indexing
    script → verify search quality → done
  - If vector dimensions change between model versions, the
    re-indexing script must drop and recreate the ChromaDB collection
    rather than overwriting in place
- When Voyage AI announces a deprecation (expected 6-12 months notice):
  - Treat as a scheduled maintenance window, not an emergency
  - Upgrade process is identical to above
- Estimated time for a full model upgrade at current corpus size: 2 hours
- Logged: May 2026

### Decision: Vector Storage — Two-Environment Approach — PROVISIONAL
- Local development (MacBook): ChromaDB
  - Reason: Free, runs locally, zero server dependency during build phase
  - No involvement from Greg Parks or university IT required
- Dev server and production: PostgreSQL + pgvector extension
  - Reason: Greg Parks is already setting up a PostgreSQL instance;
    storing vectors inside PostgreSQL means IT manages it identically
    to all other databases — no separate system required
  - pgvector adds semantic/vector search capability directly inside
    PostgreSQL; queries use SQL rather than the ChromaDB Python client
  - Requires PostgreSQL 12 or higher with pgvector extension installed
- Status: PROVISIONAL — pending confirmation from Greg Parks that the
  pgvector extension is available on the university PostgreSQL instance
  (under investigation by university IT as of June 2026)
- The reindex script (scripts/reindex_embeddings.py) will be written
  to support both backends via an environment variable — switching
  from ChromaDB to pgvector requires no new code, only a config change
- ChromaDB on any server environment: REJECTED — university IT is
  managing PostgreSQL; introducing a second separate database system
  on the server adds unnecessary maintenance burden
- Logged: Project start (original); updated June 2026

### Decision: PHP-Generated JSON Metadata Block on Content Pages — DECIDED
- Every content page includes a `<script type="application/json" id="page-metadata">`
  block containing structured machine-readable metadata about that page
- Fields included: content_id, content_type, species, sex, system, subsystem,
  primary_cells, primary_genes, figures, references, wormbase_terms
- This block is always PHP-generated from the database — it is never hand-authored
- Reason: Gives the RAG indexing script a clean, reliable extraction point for
  page-level structured data without parsing HTML. A Python script can locate
  `<script id="page-metadata">` in any page and extract valid JSON directly,
  with no HTML scraping logic required
- Rule: Because the block is generated by PHP, it is always in sync with the
  database. It is a read-only output of the CMS, not a second place where
  data is maintained
- This block is invisible to users and ignored by browsers (the type attribute
  prevents execution). It is for server-side indexing scripts only
- Logged: [May 2026]

### Decision: Standardized Figure Metadata Structure — DECIDED
- Each figure record includes a standard set of metadata fields
  covering panels, visible entities, technical imaging details,
  and RAG-specific fields
- RAG-specific fields required on every figure record:
  - ai_summary: a plain-language description of what that specific
    panel shows, written for retrieval (50-150 words)
  - ai_answerable_questions: a list of questions that specific panel
    could help answer (minimum 3 questions per figure record)
- "Per figure record" means per row in the figures table — since the
  corrected schema stores one row per panel, a multi-panel figure
  (e.g., IntFIG1 with panels A, B, C) requires a distinct ai_summary
  and ai_answerable_questions for each panel, not one shared summary
  copied across all of that figure's rows
- These fields mirror the common_questions and key_concepts fields
  on entity records — figures must meet the same RAG-readiness
  standard as entities
- Panel-level fields: panel_id (A, B, C, D...; any number of panels),
  description, image_type, view_orientation, magnification, source_reference
- Entity visibility fields: entity_id, wormbase_id, visibility
  level (primary/secondary/labeled/visible), panels the entity
  appears in
- Technical fields: microscopy_technique, specimen_stage,
  specimen_sex, strain, image_source, scale_bar
- Reason: figures are a primary retrieval target for researcher
  queries. Without structured metadata, the RAG pipeline cannot
  surface figures in response to visual or anatomical questions
- Gold standard template: IntFIG1 metadata (intestine article)
- Not all technical fields apply to every figure — many WormAtlas
  figures are diagrams/illustrations rather than photomicrographs,
  so fields like magnification, scale_bar, and strain are frequently
  not applicable. See conventions.md → Figure Metadata Conventions
  for the N/A-vs-blank distinction and the corresponding
  scripts/import_figures.py handling requirement (N/A → explicit
  NULL; genuinely blank required field → import warning, not a
  hard failure).
- Logged: [May 2026]

#### Correction — July 2026
- Original wording specified RAG fields "per figure," written before
  the figure_id UNIQUE constraint bug (see Figures Base Table entry →
  Correction — July 2026) was caught. With that bug fixed, a
  multi-panel figure is stored as multiple rows sharing one figure_id
  — one per panel. "Per figure" is now clarified as "per figure
  record" (i.e., per panel row).
- Rationale: IntFIG1's three panels (diagram, DIC, epifluorescent)
  show genuinely different content — a single blended summary would
  reduce retrieval precision and would need to be copy-pasted
  identically across all panel rows, creating drift risk if only one
  copy is later edited.
- Each panel's ai_summary should open with a brief anchor identifying
  it as part of the larger figure, e.g., "One of three panels in
  IntFIG1 depicting the intestine..." — so the panel's independent
  content is still traceable back to the full figure.
- Caught while drafting the IntFIG1 gold-standard row, July 2026.

---

## DATABASE

### Decision: MySQL Database — DECIDED
- All structured data stored in MySQL
- Database already exists at dev.wormatlas.org (workflow manager app)
- New WormAtlas CMS database to be built alongside existing workflow DB
- No ORM layer — use PHP prepared statements directly
- Logged: Project start

### Decision: Entity Data Pipeline — DECIDED
- Source of truth during editing phase: Google Sheets spreadsheet
- Flow: Google Sheets → CSV export → MySQL via Python import script
- 574 cells currently in spreadsheet, all C. elegans
- Other species to be added in later phase
- Logged: Spreadsheet analysis, January 2026

### Decision: `cell-group` Added as Entity Type — DECIDED
- The `entity_type` ENUM is extended to include `cell-group`
- Definition: a named grouping of cells that has its own biological identity,
  WormBase ID, and scientific significance, but is not itself a single cell
  and not large enough to be classified as an organ
- Example: intestinal ring I (contains int1DL, int1DR, int1VL, int1VR)
- Reason: cell groups are real anatomical concepts that researchers query by
  name. Classifying them as `cell` would be scientifically incorrect.
  The `parent_entity_id` field handles hierarchy; `entity_type` must
  accurately describe what kind of thing an entity is
- ENUM spelling uses hyphens: `cell-group` — matches the spreadsheet
  source of truth (never `cell_group` with an underscore in the schema)
- Full entity_type ENUM as of this decision:
  `cell`, `cell_group`, `organ`
  Planned additions (not yet built): `tissue`, `structure`, `gene`
- No existing spreadsheet records use this type yet — it is available
  for use when cell group entities are entered
- Logged: [May 2026]

### Decision: Neuron and Multi-Member Cell Classes Are cell-group Entities — DECIDED

- **Status:** DECIDED — the core rule (cell classes are `cell-group`) is
  signed off by David Hall and Chris Crocker. The entity_id refinement and
  the membership-link mechanism below are drafted for Chris to confirm on
  sign-off.
- **Date drafted:** July 2026
- **Date decided:** July 2026
- **Relates to:** cell-group Added as Entity Type; Extended Entity Type ENUM;
  Unified Entities Table; WormBase IDs Are the Canonical Identifier;
  entity_id Construction for Non-Cell Entities — Glossary Anchor Slug;
  cell_lineage Table; Glossary Entity Backfill Runs in Parallel with Figure
  Cataloguing

#### Context
Glossary classification surfaced that the entities tab stores cells at the
individual level: ADAL and ADAR are two separate `cell` rows, each with its
own WBbt ID (WBbt:0004013, WBbt:0004011), and there is no "ADA" record. A
neuron class name like ADA therefore denotes a *grouping* of cells, not a
single cell. Marking such a class `cell` is factually wrong (no single ADA
cell exists); the open question was whether the class should be its own
entity or merely a label on its members.

The current data shows why the class needs its own record: class-level
description text has been duplicated onto member cells, producing errors —
ADAR's imported description reads "located to the left of the terminal
bulb" (copied from ADAL, laterality never corrected), and ASEL/ASER carry
byte-identical descriptions that erase the very asymmetry that
distinguishes them. A single class record is the single-source-of-truth
fix, consistent with the figures ai_summary decision's refusal to
copy-paste shared content across sibling rows.

#### Decision
1. A multi-member cell class is modeled as a `cell-group` entity. This
   covers bilateral pairs (ADA = ADAL/ADAR) and numbered series (AS =
   AS1–AS11). Nomenclatural classes are housed under `cell-group` alongside
   anatomical groupings (e.g. intestinal ring I) — David Hall confirmed
   this shared type is acceptable.
2. Scope — multi-member only. A singleton neuron whose class name denotes
   exactly one cell (AVG, DVA, RIS, ALA) stays `cell`. Individual member
   cells (ADAL, ADAR, AS1) stay `cell`. Only names covering 2+ cells become
   `cell-group`. The rule generalises beyond neurons to any multi-member
   named cell class.
3. entity_id for a cell-class `cell-group` is the CLASS NAME, case
   preserved (ADA, ASE, AS) — matching the cell naming convention, NOT the
   glossary anchor slug.
4. Each class carries its own class-level WBbt ID, looked up in the
   WormBase Ontology Browser (ADA = WBbt:0006811, distinct from its
   members). Never derived from member IDs, never taken from the glossary
   (glossary rows link only member IDs — verified), never invented. If a
   class genuinely has no WBbt, wormbase_id may be NULL, but look first.
5. The shared class-level description lives on the class record (written
   once). Member cell records carry only genuinely lateralised or
   individual content (e.g. the ASEL/ASER asymmetry). This retires the
   duplication described above.

#### Conflict declared — entity_id convention
This refines "entity_id Construction for Non-Cell Entities — Glossary
Anchor Slug." That decision assigns non-cell entities the glossary anchor
slug; applied literally it would make ADA's entity_id `adacell`. That is
overridden here for cell-class cell-groups: they use the class name (ADA),
so the class and its members (ADAL, ADAR) share one obvious naming family
and the membership join is legible. The anchor-slug rule still governs
non-cell structural/process/tissue entities. Anatomical groupings that are
not cell classes (intestinal ring I) keep their existing identifier
approach (e.g. int-ring-1) and are unaffected.

#### Recommended implementation — confirm before building
Model class membership as a `part_of` relationship in the relationships
table (ADAL part_of ADA), leaving `parent_entity_id` free for structural
hierarchy, since a cell has only one parent_entity_id slot. Flagged rather
than finalised because it wasn't separately signed off.

#### Worked example (gold standard for class records)
entity_id `ADA`, entity_type `cell-group`, wormbase_id `WBbt:0006811`,
members ADAL and ADAR linked via `part_of`.

#### Downstream RAG impact
Researchers query by class name (ADA, ASE) far more than by individual cell
(ADAL). A class record gives those queries a real target and one home for
class-level content, instead of duplicating it across members (drift risk,
already realised as the ADAR laterality error). This is the same
single-source-of-truth principle applied to figure panels.

#### Supersedes interim guidance
Replaces the temporary "flag neuron-class rows as ambiguous" instruction.
The classification guide, the editor materials, and the earlier A-page
change-list must be updated: class rows are `cell-group` with a class-name
entity_id and a looked-up class WBbt — not `cell`, and no longer "ambiguous".

- **Logged by:** Claude (drafted) — cell-group housing signed off by David
  Hall and Chris Crocker, July 2026; entity_id and membership specifics
  pending Chris's confirmation.

### Decision: Founder/Blast Cells Are `cell`, Not `cell-group` — DECIDED

- **Status:** DECIDED — signed off by Chris Crocker (the
  signatories of the parent cell-group decision). This entry CLARIFIES the
  Scope of an existing DECIDED entry; it refines that decision and does not
  conflict with it.
- **Date drafted:** August 2026
- **Date decided:** August 2026
- **Clarifies:** Neuron and Multi-Member Cell Classes Are cell-group Entities
  — DECIDED (its "Scope — multi-member only" clause); cell-group Added as
  Entity Type — DECIDED
- **Relates to:** cell_lineage Table — DECIDED; Unified Entities Table;
  entity_id Construction for Non-Cell Entities — Glossary Anchor Slug;
  WormBase IDs Are the Canonical Identifier

#### Context
AlimFIG1 (alimentary overview) cataloguing surfaced the embryonic
founder/blast cells E, MS, AB, EMS, ABa, and ABp in its lineage panels
(B and C). None exist in the Entities tab. Each name carries two meanings
— a single blastomere that exists at one moment, and the clone of all its
descendants ("the E lineage") — which made the entity_type ambiguous:
`cell`, `cell-group`, or some lineage construct.

#### Decision
Founder/blast cells are `cell` entities — individual cells, not
`cell-group`. This covers E, MS, AB, EMS, ABa, ABp and the other early
blastomeres (e.g. P0, P1, C, D; Z2/Z3 are already logged as Type B gaps in
key_facts.md) as they are encountered.
- entity_id is the founder-cell name exactly as written, case preserved
  (E, MS, AB, EMS, ABa, ABp) — the cell naming convention, NOT the glossary
  anchor slug used for non-cell entities.
- These are Type B gaps (known name, missing row): use the real entity_id
  directly, never a PENDING- placeholder. Each needs a row plus a
  cell-level WBbt lookup in the WormBase Ontology Browser (never invented;
  wormbase_id NULL if genuinely none exists).

#### Why founder cells are NOT cell-group
The cell-group decision covers names where multiple cells coexist under one
label and no single cell of that name exists (ADA = ADAL/ADAR; AS =
AS1–AS11). Founder cells are the opposite case:
- There genuinely IS a single cell named E (the blastomere).
- Its descendants are not named "E-anything" — they are int1DL, int1DR,
  etc., which already exist as their own `cell` records. "E" does not group
  a set of member rows the way "ADA" groups {ADAL, ADAR}.
- On the cell-group decision's own Scope line, a singleton whose name
  denotes exactly one cell stays `cell`. Founder cells are singletons.
Modeling them as cell-group would also force a second grouping hierarchy
(all intestinal cells as "members" of E) cross-cutting the anatomical one
(those same cells part_of intestine), conflating developmental descent with
structural containment — two things researchers query separately.

#### Where the lineage meaning lives
The generative/lineage role is captured as relationships, not as entity
type:
- Developmental derivation → the cell_lineage table (DECIDED): EMS→MS,
  EMS→E, AB→ABa, AB→ABp, E→intestinal cells go in
  cell_lineage.parent_cell_id / division_stage / fate.
- The develops_from relationship vocabulary carries the same information at
  the relationship level.
- There is NO `lineage` entity type and none is added — a lineage is a set
  of relationships among cell entities, not an entity.

#### Modeling note (apply when the rows are created)
- Put developmental parentage in cell_lineage.parent_cell_id (EMS is the
  parent of E and MS; AB is the parent of ABa and ABp).
- Leave anatomical_entities.parent_entity_id NULL for founder cells — they
  have no structural parent. This keeps developmental parentage
  (cell_lineage) and structural parentage (parent_entity_id) separate.

#### Downstream RAG impact
Founder-cell queries ("What does EMS develop into?", "What is the precursor
of int1DL?") are listed target query types (key_facts.md). Classifying
founders as `cell` and routing their derivation through cell_lineage makes
those answerable without inventing a lineage entity type. key_facts.md
already frames EMS as a cell in its common_questions worked example, so this
keeps the docs consistent.

#### Application to AlimFIG1 — pending Nate
The general rule above is DECIDED and stands on the biology. Its application
to AlimFIG1 specifically still awaits Nate Schroeder's confirmation
(classification email, Q1) that the figure's E/AB/MS/etc. labels point at
the founder cells rather than the lineages-as-groups. Expected to confirm;
the rule is settled regardless of that one figure.

- **Logged by:** Claude (drafted) — signed off by Chris
  Crocker, August 2026.

### Decision: Pharyngeal pm4, pm5, and mc3 Modeled as cell-group Parents Over Member Cells — DECIDED

- **Status:** DECIDED — resolution approved during PhaFIG1 cataloguing
  review, August 2026, as a direct application of the binding "Neuron and
  Multi-Member Cell Classes Are cell-group Entities" rule.
  [Confirm signatory attribution — Chris Crocker, per that decision's
  signatories.]
- **Date drafted:** August 2026
- **Date decided:** August 2026
- **Clarifies / applies:** Neuron and Multi-Member Cell Classes Are
  cell-group Entities — DECIDED (points 1–4 and the "Scope — multi-member
  only" clause); cell-group Added as Entity Type — DECIDED
- **Relates to:** Founder/Blast Cells Are `cell`, Not `cell-group`;
  WormBase IDs Are the Canonical Identifier; cell_lineage Table; Figure
  Cataloguing Begins Immediately; anatomical_entities Table Schema
  (figure_entities FK deferral)

#### Context
PhaFIG1 (Pharynx chapter, figure 1) cataloguing surfaced that pharyngeal
muscles pm4 and pm5 and marginal cell mc3 were each stored as a single
multinucleate `cell` row, while the figure labels their individual nuclei —
nuclei that had no matching entity_id. pm2, pm3, pm6, pm7, mc1, and mc2 are
already stored as their individual cells, so the single-row pm4/pm5/mc3
modeling was internally inconsistent and left pharyngeal muscle at 16
entities against the canonical 20-cell count (and marginal cells short of 9).

#### Decision
pm4, pm5, and mc3 are each multi-member cell classes (2+ cells). Per the
binding cell-group rule they are modeled as `cell-group` entities — NOT
retired, and NOT left as single `cell` rows:
- The existing `pm4`, `pm5`, `mc3` rows are RETYPED `cell` -> `cell-group`.
  entity_id is unchanged (the class name, case preserved: pm4, pm5, mc3),
  per the cell-group decision's entity_id rule.
- Each cell-group carries its own class-level WBbt ID, looked up
  individually in the WormBase Ontology Browser — never derived from
  members, never invented; wormbase_id NULL only if the class genuinely has
  none. The class-level description lives on the class record.
- The member cells are `cell` entities (Type B gaps to create), grouped on
  the established pm3 threefold-symmetry pattern (one dorsal binucleate cell
  + two subventral binucleate cells for muscle; three mononucleate cells for
  marginal, per mc1/mc2):
  - pm4 -> pm4DL-pm4DR, pm4L-pm4VL, pm4R-pm4VR
  - pm5 -> pm5DL-pm5DR, pm5L-pm5VL, pm5R-pm5VR
  - mc3 -> mc3DL, mc3DR, mc3V
  Each member needs a cell-level WBbt lookup (never inferred from a sibling;
  NULL if none), mirroring its existing siblings (pm3DL-pm3DR for the
  pm4/pm5 cells; mc2DL/mc2DR/mc2V for the mc3 cells) for species, taxon_id,
  and sex.

#### Membership mechanism — confirm before building
Class membership (pm4DL-pm4DR part_of pm4, etc.) uses the SAME mechanism the
cell-group decision recommended for ADA/ADAR — a `part_of` relationship in
the relationships table, leaving parent_entity_id free — and inherits that
decision's not-yet-finalised status (pending Chris's confirmation). One open
point specific to pharyngeal groups: the intestinal-ring anatomical
groupings (int-ring-1..9) instead use parent_entity_id (int1DR
parent_entity_id=int-ring-1). Confirm whether pharyngeal muscle/marginal
classes follow the ADA `part_of` mechanism or the int-ring parent_entity_id
mechanism before the member rows are wired up.

#### Pre-existing gap surfaced (log; do not necessarily fix now)
pm2, pm3, mc1, and mc2 are already stored only as their member cells with NO
cell-group parent record — the same pre-conversion state the cell-group
decision describes for ADA/ADAR. For consistency each needs a `cell-group`
parent (pm2, pm3, mc1, mc2) created with a class-level WBbt. Tracked in
key_facts.md -> Known Data Gaps; not blocking PhaFIG1.

#### Downstream RAG impact (net positive)
A query for an individual nucleus (pm4DL, mc3DR) now resolves to a specific
member cell; a query for the class (pm4, mc3) resolves to the cell-group
record — the same real-target benefit the cell-group decision cites, and the
same removal of copy-pasted class content. PhaFIG1 figure_entities rows
reference the member cells before those rows are enriched, so the deferred FK
on figure_entities.entity_id stays deferred until backfill (existing rule).

#### Figure rows unaffected
PhaFIG1's figure_entities rows reference the member cells only (the figure
labels individual nuclei; there is no bare "pm4" callout pointing at the
parent), so the PhaFIG1 draft is unchanged by this decision.

#### Superseded in part for pm4 and pm5 — 2026-10-27
The pm4 and pm5 parts of this decision (cell-group parents, six member cells) are superseded by "pm4 and pm5 Are Single Syncytial `cell` Entities" (decided 2026-10-27, applied 2026-10-29). mc3 and its three member cells (mc3DL, mc3DR, mc3V) are unchanged by that entry and stay as described here. Superseded for mc3 as well on 2026-11-12 (see "mc3 Is a Single Syncytial `cell` Entity"); the mc3 member cells mc3DL, mc3DR and mc3V were retired.

#### Naming note settled in the same review
The Pharynx figure-ID abbreviation is `Pha` (PhaFIG1), not `Phar`;
conventions.md's Figure ID example was corrected from "PharFIG2" to
"PhaFIG1" to match.

- **Logged by:** Claude (drafted) — resolution (A) approved during PhaFIG1
  review, August 2026; signatory attribution to confirm.

### Decision: pm4 and pm5 Are Single Syncytial `cell` Entities — Supersedes the cell-group Modeling for pm4 and pm5 Only — DECIDED

- **Status:** DECIDED by Chris Crocker, 2026-10-27, after confirmation with Nate Schroeder and David Hall. APPLICATION STATUS: APPLIED 2026-10-29 to the Sheet, the exports and the local database wormatlas_local (613 entities, 312 figure_entities); dev and production were not touched (see "Applied 2026-10-29" below).
- **Date drafted / decided:** 2026-10-27
- **Supersedes (in part):** Pharyngeal pm4, pm5, and mc3 Modeled as cell-group Parents Over Member Cells — DECIDED, for pm4 and pm5 only; and the pm4/pm5 application of Cell-Group Membership via part_of; parent_entity_id Reserved for Single Structural Parent — DECIDED.
- **Relates to:** Neuron and Multi-Member Cell Classes Are cell-group Entities (its "Scope — multi-member only" clause); WormBase IDs Are the Canonical Identifier; Figure Identifiers Are Permanent; binucleate-cell synonym handling in key_facts.md → Known Data Gaps (IntFIG3 nuclei)

#### Context
The pm4/pm5/mc3 decision modelled pm4 and pm5 as `cell-group` entities over three member cells each (dorsal, left-ventral, right-ventral sectors). While cataloguing CePhaFIG8, Nate Schroeder reported that the WormBase ontology needs updating here: pm4DL and pm4DR name individual NUCLEI, not cells, and that the dorsal, ventral-left and ventral-right sectors of each of pm4 and pm5 fuse to form a single syncytium (cited by Nate as Harry et al., 2022; the citation was not seen or checked when this entry was drafted — add the full reference to the references table once verified). Chris Crocker confirmed with Nate Schroeder and David Hall that only pm4 and pm5 are affected.

#### Conflict declared
The earlier pm4/pm5/mc3 decision, and the "Neuron and Multi-Member Cell Classes" rule it applies, make a multi-member class a `cell-group`. A single syncytial cell is a singleton under that rule's own scope clause, so it stays `cell`. This entry changes pm4 and pm5 only.

#### Decision
1. `pm4` and `pm5` change entity_type from `cell-group` to `cell`. Each is one multinucleate syncytial muscle cell. Their entity_ids do not change.
2. The six member entities are RETIRED as entities: pm4DL-pm4DR, pm4L-pm4VL, pm4R-pm4VR, pm5DL-pm5DR, pm5L-pm5VL, pm5R-pm5VR. Their nuclei labels (the individual nucleus names) become synonyms on `pm4` and `pm5`, following the same handling as the binucleate intestinal-cell nuclei (int3Da/int3Dp and others), which are synonyms on the parent cell, not entities. The synonym values are taken from the existing member rows' names and synonyms; none are invented.
3. The six `part_of` rows (rel-004 to rel-009) are removed from the Relationships tab. Relationship ids are never reused.
4. Retired member entity_ids are never reused for a different entity.
5. wormbase_id stays as it is on pm4 (WBbt:0003739) and pm5 (WBbt:0003737). WormBase has not yet updated its ontology; revisit if it does. The nuclei terms found for pm4DL and pm4DR (WBbt:0004320 and WBbt:0004319, supplied by Chris Crocker) are NOT entered in any wormbase_id field; they may be recorded as a note.
6. parent_entity_id of pm4 and pm5 stays `PENDING-pharynx`.
7. Scope: only pm4 and pm5. pm3, pm6, pm7 and the marginal cells (mc1, mc2, mc3) are unchanged by this entry. If the same fusion is later shown for any other group, that needs its own decision. Extended to mc3 on 2026-11-12 by a separate entry.
8. Descriptions: any member or class description that says "binucleate" or "cell-group" for pm4/pm5 is wrong under this model and must be corrected in the enrichment pass, citing the verified reference.

#### Application (to be done, in this order)
1. Dry-run, then update the Entities tab: retype pm4/pm5, add nuclei synonyms, delete the six member rows. Expected entities: 619 → 613.
2. Relationships tab: delete rel-004 to rel-009.
3. Figures tab: CePhaFIG1 holds 8 entity-only rows on the members (panel A: pm4DL-pm4DR, pm4L-pm4VL, pm5DL-pm5DR, pm5L-pm5VL; panel B: pm4DL-pm4DR, pm4R-pm4VR, pm5DL-pm5DR, pm5R-pm5VR, all `labeled`). Replace them with `pm4` and `pm5` in panels A and B (4 rows, `labeled`). Expected figure_entities: 316 → 312. No panel-level content changes.
4. Importers do not delete rows that disappear from the Sheet (see bugs.md, 2026-10 entry on removed rows). After the imports, delete the retired rows from the database with targeted DELETEs and verify the counts.
5. Update key_facts.md (the pm4/pm5/mc3 conversion bullets, the Known Data Gaps member-cell list and the counts) in the same pass.

#### Applied 2026-10-29
- Applied to the Sheet, the exports and the LOCAL database wormatlas_local only. Dev and production were not touched.
- Team confirmation of the retire list (all six member rows) received 2026-10-28.
- Entities: `pm4` and `pm5` retyped `cell-group` -> `cell`; WBbt ids and the PENDING-pharynx parent unchanged; CePhaFIG1 added to primary_figures. The six member rows were removed. Entities 619 -> 613.
- Synonyms: only the labels that were already on the retired rows (for example pm4DL-DR and pm4DL-pm4DR) were moved onto `pm4` and `pm5`. The single-nucleus names (for example pm4L, pm4VL, pm4R, pm4VR) have NOT been confirmed by the team and are not synonyms yet; add them when confirmed.
- Relationships: rel-004 to rel-009 removed. The remaining ids were NOT renumbered; the gap is deliberate. A first attempt that renumbered them was reverted (bugs.md, 2026-10).
- Figures: CePhaFIG1 panels A and B, the 8 member rows were replaced by `pm4` and `pm5` `labeled` rows (4 rows). figure_entities 316 -> 312. Panel-level content unchanged.
- Database: backup taken first; dry runs clean; entities import then figures import run; the importers do not delete, so 8 figure_entities rows and 6 anatomical_entities rows were removed with targeted DELETE statements (row counts 8 and 6). Final counts 613 and 312.
- Item 8 (descriptions): the `pm4` and `pm5` descriptions already say "Multinucleated". The words "binucleate" and "one of the three cells comprising the pm4/pm5 muscle group" were only in the retired member rows, so no description correction is needed for pm4/pm5 on that point.
- Still open: add the single-nucleus synonyms after team confirmation; verify and record the fusion citation (Harry et al., 2022, as cited by Nate Schroeder, not seen); WormBase ontology update for pm4/pm5 is WormBase's to make.

#### Downstream RAG impact
A query on pm4 or pm5, or on any of their nuclei labels, resolves to one `cell` record, which is what the biology now says. Class-level text is no longer duplicated across three member rows. The cost is a one-time rewrite of 8 figure rows and 6 entity rows. The migration was applied to the local database on 2026-10-29.

- **Logged by:** Claude (drafted) — decided by Chris Crocker, 2026-10-27, confirmed with Nate Schroeder and David Hall; fusion citation unverified.

### Decision: mc3 Is a Single Syncytial `cell` Entity — Extends the pm4 and pm5 Decision to mc3 — DECIDED

- **Status:** DECIDED by Chris Crocker, 2026-11-11, as the same treatment already settled for pm4 and pm5 on 2026-10-27. APPLICATION STATUS: APPLIED 2026-11-12 to the Sheet, the exports and the local database wormatlas_local (634 entities, 393 figure_entities); dev and production were not touched (see "Applied 2026-11-12" below).
- **Date drafted / decided:** 2026-11-11
- **Supersedes (in part):** Pharyngeal pm4, pm5, and mc3 Modeled as cell-group Parents Over Member Cells — DECIDED, for mc3 (its last remaining part); and the mc3 application of Cell-Group Membership via part_of; parent_entity_id Reserved for Single Structural Parent — DECIDED.
- **Extends:** pm4 and pm5 Are Single Syncytial `cell` Entities (its item 7 limited its scope to pm4 and pm5 and said any other group "needs its own decision"; this is that decision).
- **Relates to:** Neuron and Multi-Member Cell Classes Are cell-group Entities (its "Scope — multi-member only" clause); WormBase IDs Are the Canonical Identifier; Figure Identifiers Are Permanent

#### Context
PhaTABLE 1 (CePhaFIG12), "Characteristics of pharyngeal muscle cells and marginal cells", lists mc3 as one syncytial cell with three nuclei, while mc1 and mc2 are three nonsyncytial cells with one nucleus each. The Entities tab modelled mc3 as a cell-group over three member cells (mc3DL, mc3DR, mc3V), the same modelling that was retired for pm4 and pm5.

#### Conflict declared
The earlier pm4/pm5/mc3 decision left mc3 as a cell-group. That conflicts with the table. A single syncytial cell is a singleton under the cell-group rule's own scope clause, so it stays `cell`.

#### Decision
1. `mc3` changes entity_type from `cell-group` to `cell`. Its entity_id, wormbase_id (WBbt:0003707) and parent_entity_id (PENDING-pharynx) do not change.
2. The three member entities are RETIRED: mc3DL, mc3DR and mc3V. Their labels become synonyms on `mc3`. Retired ids are never reused. The three rows were drafts with no WBbt id, so no WBbt id is lost.
3. The three `part_of` rows rel-010 to rel-012 are removed from the Relationships tab. Ids are not renumbered; the gap rel-004 to rel-012 is deliberate.
4. CePhaFIG1 rows that used the member ids are replaced: panel A `mc3DL` becomes `mc3`; panel B `mc3DR` becomes `mc3` and `mc3V` is deleted (3 rows become 2, all `labeled`). The on-image labels mc3DL, mc3DR and mc3V stay in the CePhaFIG1 panel descriptions, since they are what the figure shows.
5. Scope: mc3 only. mc1 and mc2 (three nonsyncytial cells each) stay cell-groups, now with their own cell-group parent rows (created in the same CePhaFIG12 pass).
6. Hall/Schroeder confirmation of the mc3 syncytial reading is not recorded here; the basis is the legacy WormAtlas table (PhaTABLE 1).

#### Applied 2026-11-12
- Applied to the Sheet, the exports and the LOCAL database wormatlas_local only. Dev and production were not touched.
- Entities: `mc3` retyped; mc3DL, mc3DR and mc3V removed; mc3DL, mc3DR and mc3V added to the synonyms. Relationships: rel-010 to rel-012 removed. Figures: CePhaFIG1 edited as in item 4.
- Database: backup taken first; the importers do not delete, so 3 anatomical_entities rows and 3 figure_entities rows were removed with targeted DELETE statements (row counts 3 and 3).
- Final counts after the whole CePhaFIG12 pass: anatomical_entities 634, figures 57 panel rows, figure_entities 393.

#### Downstream RAG impact
A query on mc3 or any of its nucleus labels resolves to one `cell` record, matching the biology in the table. Class-level text is no longer duplicated across member rows.

- **Logged by:** Claude (drafted) — decided by Chris Crocker, 2026-11-11.

### Decision: Cell-Group Membership via part_of; parent_entity_id Reserved for Single Structural Parent — DECIDED

- **Status:** DECIDED — resolves the membership-mechanism question parked
  for Chris Crocker in the cell-group and pm4/pm5/mc3 decisions. Approved in
  the PhaFIG1 working session, August 2026. [Confirm signatory attribution.]
- **Date drafted / decided:** August 2026
- **Resolves / clarifies:** Neuron and Multi-Member Cell Classes Are
  cell-group Entities (its "Membership mechanism — confirm before building");
  Pharyngeal pm4, pm5, and mc3 Modeled as cell-group Parents Over Member
  Cells (its "Membership mechanism — confirm before building")
- **Relates to:** Founder/Blast Cells Are `cell`, Not `cell-group`;
  cell_lineage Table; anatomical_entities Table Schema; entity_id
  Construction for Non-Cell Entities — Glossary Anchor Slug

#### Decision
Two different "parent" notions are modeled in two different places, never
conflated:
1. Class / group membership (a cell belongs to a multi-member cell-group)
   is a `part_of` relationship row in the Relationships tab
   (e.g. pm4DL-pm4DR part_of pm4). This matches the cell-group decision's
   ADA example (ADAL part_of ADA).
2. Structural containment (the single larger anatomical structure that
   physically contains the entity) is the `parent_entity_id` field. Its
   value MUST be a real entity_id that exists as its own row (or a PENDING-
   placeholder for one not yet created) — pointing up the anatomical
   hierarchy. A cell has exactly one parent_entity_id slot.
3. Developmental origin (which cell it divided from) is NEVER in
   parent_entity_id — it lives in the cell_lineage table (parent_cell_id),
   per the founder-cell decision. Lineage strings in parent_entity_id are a
   data error (see bugs.md, Aug 2026).

#### Applied to the pharyngeal cell-groups
- The 9 pm4/pm5/mc3 member cells: `part_of` {pm4 | pm5 | mc3}, and
  `parent_entity_id = PENDING-pharynx`.
- The 3 cell-groups pm4, pm5, mc3: `parent_entity_id = PENDING-pharynx`.
- Superseded for pm4 and pm5 by "pm4 and pm5 Are Single Syncytial `cell` Entities" (decided 2026-10-27, applied 2026-10-29): those two now have no member cells and no part_of rows. The member-cell lines above apply to mc3 only. Also superseded for mc3 (2026-11-12): no member cells and no part_of rows remain for pm4, pm5 or mc3.
- PENDING-pharynx (not "pharynx") is used because the pharynx organ has no
  confirmed entity_id yet (key_facts.md); the value cascades to the real id
  on backfill. parent_entity_id sits at organ level because pharyngeal
  regions (metacorpus, isthmus, terminal bulb) are not entities; if region
  entities are ever created, the structural parent may become more granular
  while the part_of class link is unchanged.

#### Consistency migration required (int-ring)
The intestinal rings currently express structure the opposite way:
int1DR.parent_entity_id = int-ring-1 (a cell-group in the structural slot).
To match this decision, int-ring membership becomes part_of (rel-001 already
records int1DL part_of int-ring-I) and the member cells' parent_entity_id
moves to the organ (intestine, which already exists as an entity). The
int-ring-1 vs int-ring-I id-format issue (bugs.md, 2026-07) should be
reconciled in the same pass. Tracked as a follow-on; not blocking PhaFIG1.

#### Downstream RAG impact
Structure and membership become separately queryable and non-redundant:
"what is pm4DL part of" (class) and "what contains pm4DL" (structure) return
different, correct answers instead of one overloaded field. Removes the
double-modeling that produced the lineage-in-parent_entity_id errors.

- **Logged by:** Claude (drafted) — approved August 2026; signatory
  attribution to confirm.

### Decision: Aug 2026 Containment Model Affirmed; int-ring Migration, alimentary-system Entity, and Valve/Gland Cell-Groups — DECIDED

- **Status:** DECIDED — affirms and does not revise "Cell-Group Membership
  via part_of; parent_entity_id Reserved for Single Structural Parent"
  (Aug 2026). Option A chosen by Chris Crocker, 2026-08-31, after a
  parent_entity_id-authoritative + part_of-mirror alternative (Option B) was
  considered and rejected for collapsing the group-vs-structure distinction
  and reintroducing field redundancy.
- **Date decided:** 2026-08-31
- **Relates to:** Cell-Group Membership via part_of; parent_entity_id
  Reserved for Single Structural Parent; Neuron and Multi-Member Cell Classes
  Are cell-group Entities; Pharyngeal pm4, pm5, mc3; entity_id Construction
  for Non-Cell Entities — Glossary Anchor Slug; bugs.md (2026-08 containment
  entries)

#### Decision
1. The Aug 2026 containment model stands unchanged: `part_of` (Relationships
   tab) = class/group membership; `parent_entity_id` = the single structural
   parent (organ level); the two are deliberately non-redundant. `part_of`
   does NOT mirror `parent_entity_id`.
2. **int-ring consistency migration is scheduled** (the follow-on the Aug
   2026 decision already flagged). Member cells' `parent_entity_id` → the
   organ (`intestine`); membership → `part_of` the group (`int-ring-1`); the
   stale `int-ring-I` Roman-numeral targets are repointed to `int-ring-1`.
   Tracked in bugs.md (2026-08 containment + int-ring entries).
3. **`alimentary-system` is created as an entity row** so it is a real
   structural parent (resolves the existing dangling `intestine ->
   alimentary-system` ref, and serves the new valve/gland groups). WBbt to be
   looked up individually; NULL if the system class has none.
4. **Two new anatomical-grouping cell-groups**, modeled per (1):
   - `intestinal-rectal-valve` (members `virL`, `virR`): each member
     `part_of intestinal-rectal-valve`, `parent_entity_id = alimentary-system`;
     the group `parent_entity_id = alimentary-system`. Synonym: `vir`.
   - `rectal-gland` (members `rect_D`, `rect_VL`, `rect_VR`): each member
     `part_of rectal-gland`, `parent_entity_id = alimentary-system`; the group
     `parent_entity_id = alimentary-system`.
   Each group carries its own class-level WBbt, looked up individually (never
   inferred from members; NULL if none). Dave Hall confirmed the valve is a
   cell group of virL + virR and is part of the alimentary system.
5. **entity_id format:** these anatomical-grouping cell-groups use the
   descriptive, hyphenated, no-space form matching `int-ring-1`
   (`intestinal-rectal-valve`, `rectal-gland`) — not the nomenclatural
   class-name form of decision 294(3) (which governs cell-class groups like
   ADA/ASE), and not the glossary anchor slug. The nomenclatural stem `vir`
   is held as a synonym, not the id.

#### Downstream RAG impact
Preserves the two-edge model: "what is virL part of" (intestinal-rectal-valve)
and "what contains virL" (alimentary-system) remain separately answerable.
Creating alimentary-system removes a dangling structural parent that would
otherwise break upward hierarchy traversal from intestine and the new groups.

- **Logged by:** Claude (drafted 2026-08-31); pending Chris Crocker sign-off.

### Decision: Entity Type Naming Uses Hyphens — DECIDED
- The `entity_type` ENUM in the database uses hyphens, not underscores
- Correct spelling: `cell-group` not `cell_group`
- For the current full ENUM, see: **Extended Entity Type ENUM — DECIDED**
- Reason: the spreadsheet (the source of truth during the editing phase)
  already uses hyphenated values. Matching the spreadsheet eliminates any
  transformation step in the Python import script — values can be written
  directly from spreadsheet to database without conversion
- The Python import script must never convert or normalize these values —
  what is in the spreadsheet column is what goes into the database
- This is an exception to the general underscore convention for database
  fields. It applies only to ENUM values in the entity_type column,
  not to column names, table names, or any other database identifiers
- Logged: [original date]
- Updated: [May 2026] — full ENUM list moved to Extended Entity Type ENUM entry

### Decision: Extended Entity Type ENUM — DECIDED
- The `entity_type` ENUM is extended to include all confirmed entity
  types for WormAtlas
- Full ENUM as of this decision:
  `cell`, `cell-group`, `organ`, `tissue`, `structure`,
  `gene`, `gene-family`, `protein`,
  `organism`, `developmental-stage`, `process`
- All values use hyphens, never underscores — consistent with the
  "Entity Type Naming Uses Hyphens" decision
- All types are tracked in the `anatomical_entities` table (unified
  table — consistent with the "Unified Entities Table" decision)
- All types are tagged in HTML using `data-entity-type` with the
  exact ENUM value as the attribute value
- Definitions and examples for each type are in GLOSSARY.md
- Notes on specific types:
  - `gene-family`: a named group of related genes with collective
    biological significance (e.g., med genes). May or may not have
    a WormBase ID — include if available
  - `organism`: used when a species is itself the subject (e.g., a
    comparative anatomy page). Taxon IDs from key_facts.md are the
    canonical identifiers for this type
  - `developmental-stage`: named embryonic stages (E2, E4, E8, E16,
    E20), larval stages (L1–L4, dauer), and adult stages. These
    overlap with values in the `developmental_stage` column on entity
    records — this type is for when a stage is itself being discussed
    as a subject, not just as a filter value
  - `process`: a named biological process (gastrulation, cell
    intercalation, endoreduplication, defecation cycle). Not all
    processes have WormBase IDs — leave wormbase_id NULL if none exists
- Columns that don't apply to a given entity type are left NULL —
  sparse rows are acceptable (consistent with unified table decision)
- Logged: [May 2026]

### Decision: Unified Entities Table — DECIDED
- All entity types (cell, cell-group, organ, tissue, structure, gene, protein)
  are stored in a single `anatomical_entities` table with an `entity_type`
  column distinguishing them
- Separate tables per entity type: REJECTED
- Reason: the RAG indexing pipeline queries one table to build the complete
  entity index. A unified table means no UNION queries, no routing logic in
  the import script, and no pipeline updates when new entity types are added
- Reason: the spreadsheet (source of truth) already uses a unified structure
  with an entity_type column. The import script can write rows directly
  without routing them to different tables
- Columns that don't apply to a given entity type are left NULL — sparse rows
  are acceptable in this context
- Exception path: if gene-specific or protein-specific fields become numerous
  (more than five or six columns that only apply to that type), a separate
  `gene_details` or `protein_details` table with a one-to-one relationship
  to `anatomical_entities` may be added. This is a vertical partition, not
  a separate primary table
- This decision does not affect the `references`, `figures`, or `cell_lineage`
  tables — those are separate by nature, not by entity type
- Logged: [May 2026]

### Decision: RAG Readiness Standard for Entities — DECIDED
- An entity is considered RAG-ready when ALL of the following are true:
  - description is 50-200 words, written conversationally
  - function field is filled (not "Unknown")
  - synonyms are expanded beyond basic name variants
  - primary_figures field references at least one figure
  - status is set to "validated"
- Gold standard templates: int1DL and intestine records in Entities tab
- Logged: Spreadsheet analysis, January 2026

### Decision: Figure Cataloguing Begins Immediately — DECIDED
- Figure metadata entry begins alongside entity enrichment, not after
- Reason: RAG search cannot surface figures without this data
- Starting point: IntFIG1, IntFIG2, IntFIG3, IntFIG5
  (already referenced in validated entity records)
- Does not require CMS to be built first
- Logged: Spreadsheet analysis, January 2026

### Decision: Glossary Entity Backfill Runs in Parallel with Figure Cataloguing — DECIDED

- **Status:** DECIDED — signed off by Chris Crocker
- **Date drafted:** July 2026
- **Date decided:** July 2026
- **Relates to:** Figure Cataloguing Begins Immediately — DECIDED

#### Context
The Entities tab currently holds 574 records: 573 of type `cell` and 1
of type `organ`. There are zero records of type `structure`, `tissue`,
`gene`, `gene-family`, `protein`, `cell-group`, `organism`,
`developmental-stage`, or `process` (verified July 2026 against the
current export).

The first real figure catalogued, IntFIG1, immediately required an
entity that does not exist: gut granules, a `structure`. This is not an
edge case — every non-cellular feature encountered during figure
cataloguing (microvilli, basal lamina, terminal web, lumen) will hit the
same empty category.

#### Conflict considered
Completing the entity backfill BEFORE resuming figure cataloguing was
proposed and rejected: it conflicts with "Figure Cataloguing Begins
Immediately — DECIDED," which states figure metadata entry begins
"alongside entity enrichment, not after." Running the two in parallel is
consistent with that decision and is what it already anticipated.

#### Decision
- Glossary backfill begins now, with mechanical extraction scripted and
  classification assigned to a non-technical editor (Laura Herndon,
  Cathy Wolkow, Eli Conklin, or Malia Jennings).
- Figure cataloguing continues uninterrupted, using PENDING-
  placeholders freely as gaps appear.
- The PENDING-[descriptive-name] convention is NOT retired by this work.
  Figure cataloguing is what surfaces missing entities in the first
  place (see key_facts.md → Known Data Gaps); a glossary pass is an
  educated head start, not a complete solution. PENDING remains the
  permanent safety valve for structures the glossary did not anticipate.

#### Sequencing
1. Inventory pass (scoping). A Python parse script performs the
   mechanical extraction — for every wormatlas.org glossary term it
   pulls the term, its anchor slug (the entity_id candidate per the
   anchor-slug convention), any abbreviation/cell name, synonyms marked
   (S), lineage, whether the row links to a WormBase WBbt ID, whether
   the row is only a "See X" cross-reference, and whether a matching
   record already exists in the Entities tab. An editor then performs
   the classification the script cannot: confirming the proposed
   entity_type, flagging terms that are not entities at all (e.g.
   Ablation, Adaptation, Acentriolar on Glossary A), and flagging
   ambiguous cases. Ambiguous classifications are flagged, never
   guessed. Purpose: the size of this job is unknown until it is
   counted.
   (Refinement, July 2026: the original draft had the editor produce the
   list manually. The mechanical extraction is now scripted; the
   classification remains human. Scope is functionally identical.)
2. Record creation for everything the editor marked as a genuine,
   not-yet-present entity in step 1.
3. Figure cataloguing continues throughout steps 1 and 2.
4. PENDING- values replaced with real entity_ids once records exist. The
   real id comes from the term's glossary anchor (see entity_id
   Construction for Non-Cell Entities — Glossary Anchor Slug).
5. Only then, the figure_entities foreign key is added (see
   anatomical_entities Table Schema → Constraint note).

#### Downstream RAG impact
PENDING entities are invisible to search. A researcher querying "gut
granules" retrieves nothing, even though IntFIG1 panel C shows them
clearly, because there is no entity record for the retrieval join to
land on. Every unbackfilled placeholder is a hole in retrieval coverage.
This is the primary reason the backfill starts now rather than after
cataloguing completes.

- **Logged by:** Claude (drafted) — signed off by Chris Crocker, July 2026.

### Decision: Stub Entity Records Permitted for Glossary Backfill — DECIDED

- **Status:** DECIDED — signed off by Chris Crocker. This entry creates
  an exception to guidance in key_facts.md; the matching amendment is in
  key_facts.md → Spreadsheet Editing Guidelines (stub exception) and
  → Known Data Gaps (stub tracking).
- **Date drafted:** July 2026
- **Date decided:** July 2026

#### Conflict declared
key_facts.md → Column Priority Tiers lists description, function, and
wormbase_id as REQUIRED — "never leave these blank." The
anatomical_entities schema permits all three to be NULL and provides
status='draft' precisely for incomplete records. The two documents
disagreed. This entry resolves the disagreement for one specific case
and does not otherwise relax the REQUIRED tier.

#### Decision
Entity records created during the glossary backfill may be entered as
stubs. A stub fills only:

    entity_id, entity_name, entity_type, species, taxon_id,
    data_source, curator_name, status='draft'

and leaves description, function, wormbase_id, and all HIGHLY
RECOMMENDED and OPTIONAL columns blank until enrichment.

#### Rationale
- Every NOT NULL column in the anatomical_entities schema is satisfied
  by a stub — this is schema-legal, not a workaround.
- status='draft' already communicates incompleteness. A stub is not a
  validated record pretending to be complete.
- The blocking problem is figure_entities.entity_type, which is NOT NULL
  and has no source when an entity record does not exist. A stub
  supplies entity_type at a fraction of the cost of a full record.
- Full records require a WormBase Ontology Browser lookup per term
  (never invented — see WormBase IDs Are the Canonical Identifier) plus
  50-200 words of prose each. Requiring that before figure cataloguing
  can proceed serialises the two largest remaining workstreams against a
  9-month deadline.
- The RAG Readiness Standard is unaffected: an entity still requires
  description, function, synonyms, primary_figures, and
  status='validated' to be RAG-ready. Stubs are explicitly not RAG-ready
  and are not counted as such.

#### Guardrails
- Stubs are permitted ONLY for glossary backfill entities created to
  unblock figure cataloguing. They are not a general licence to skip
  REQUIRED columns during normal enrichment — the Priority Rule in
  key_facts.md still stands.
- Every stub carries status='draft'. A stub must never be set to
  'review' or 'validated' until its REQUIRED columns are complete.
- Stub count is tracked in key_facts.md → Known Data Gaps alongside
  PENDING placeholders, so outstanding work stays visible.

- **Logged by:** Claude (drafted) — signed off by Chris Crocker, July 2026.

### Decision: entity_mentions Table — DECIDED
- A dedicated `entity_mentions` table tracks every occurrence of every
  entity across all articles
- Columns: article_id, entity_id, entity_type, mention_context
  (the surrounding sentence or passage), section_heading, mention_count
- Reason: enables the RAG pipeline to retrieve not just entity records
  but the specific article passages where each entity is discussed in
  context. A researcher asking about SKN-1 gets both the entity
  description and every relevant passage across the site
- Reason: enables "related content" features — articles that co-mention
  the same entities are likely scientifically related
- This table is populated by the Python import script when content
  pages are indexed — it is never hand-authored
- Logged: [May 2026]

### Decision: cell_lineage Table — DECIDED
- A dedicated `cell_lineage` table stores developmental relationships
  between cells
- Columns: cell_id (foreign key to anatomical_entities), parent_cell_id
  (foreign key to anatomical_entities), division_stage (e.g., E2, E4,
  E16), division_time_minutes, division_orientation
  (left-right / anterior-posterior / dorsal-ventral), fate
- Reason: developmental lineage is a primary research query type for
  C. elegans biology. "What does EMS give rise to?" and "What is the
  precursor of int1DL?" cannot be answered from entity records alone
- Reason: lineage data is structured and hierarchical — it belongs in
  a dedicated table, not embedded in prose descriptions
- This table is separate from the `anatomical_entities` table by nature,
  not by entity type — it models relationships between cells, not
  properties of cells
- Population of this table is deferred until after the core entities
  table is built and validated
- Logged: [May 2026]

### Decision: references and article_citations Tables — DECIDED
- A `references` table stores full bibliographic records for all
  academic papers cited across the site
- Columns: ref_id (e.g., Kimble1983 — matching the citation format
  in conventions.md), authors, year, title, journal, volume, pages,
  doi, pubmed_id, wormbase_paper_id (WBPaper format)
- An `article_citations` join table records which papers are cited
  in which articles, with citation context (surrounding passage)
  and citation count
- Reason: citations are evidence that must be structured and
  retrievable. The RAG pipeline must be able to surface source
  citations alongside retrieved content — unstructured citation
  strings in prose do not support this
- Reason: WormBase paper IDs (WBPaper format) link citations back
  to WormBase, consistent with the decision to use WormBase as the
  canonical identifier system
- The ref_id format follows conventions.md: Author + Year
  (e.g., Kimble1983, Sulston1983) — this is the primary key and
  must be applied consistently across all tables and HTML markup
- Logged: [May 2026]

### Decision: article_figures and figure_entities Tables — DECIDED
- An `article_figures` join table records which figures appear in
  which articles, with display order and section heading
- A `figure_entities` join table records which entities are visible
  in each figure, with panel designation (A, B, C), visibility level
  (primary / secondary / labeled / visible), and entity type
- Reason: figures cannot be connected to content or to entities
  without these join tables. The RAG pipeline cannot surface figures
  in response to entity queries without knowing which entities
  appear in which figures
- Reason: the Figures tab in the spreadsheet already captures
  figure_id, panel, entity_id, visibility, image_type, and
  magnification — these tables are the direct database counterpart
  of that spreadsheet structure
- Population of these tables begins immediately alongside entity
  enrichment, consistent with the logged decision that figure
  cataloguing begins immediately (see: Figure Cataloguing Begins
  Immediately — DECIDED)
- Priority figures for initial population: IntFIG1, IntFIG2,
  IntFIG3, IntFIG5 — already referenced in validated entity records
- Logged: [May 2026]

---

## FIGURES & CONTENT PAGES SCHEMA

### Decision: Figures Base Table, Join Tables, and Content Pages Table — DECIDED
- **Status:** DECIDED — signed off by Chris Crocker, David Hall, and
  Nate Schroeder, including the new `both`/`b` sex-abbreviation
  convention
- **Superseded in part (Sept 2026):** the `image_type` / `microscopy_technique`
  ENUMs are replaced by `media_type` + `capture_technique` + `is_composite` —
  see "Figure Type Axes Split" at the end of this section.
  - **Superseded in part (Sept 2026):** the image_type / microscopy_technique ENUMs are replaced by media_type + capture_technique + is_composite — see "Figure Type Axes Split" at the end of this section.
- **Date drafted:** July 2026
- **Date decided:** July 2026
- **Context:** Figure cataloguing (IntFIG1, IntFIG2, IntFIG3, IntFIG5 first)
  is already DECIDED to begin immediately (see: Figure Cataloguing Begins
  Immediately). The `article_figures` and `figure_entities` join tables were
  named in the Standardized Figure Metadata Structure decision, but no
  CREATE TABLE statements were ever logged, and no base table for figure
  content itself (ai_summary, microscopy_technique, etc.) had been named.
  This entry proposes concrete schema for all of this so
  `scripts/import_figures.py` can be written against something authoritative.

#### Proposed schema

```sql
-- Base table for figure content and metadata
CREATE TABLE figures (
    id INT AUTO_INCREMENT PRIMARY KEY,
    figure_id VARCHAR(50) NOT NULL,               -- e.g. "IntFIG1", matches spreadsheet exactly — no longer UNIQUE alone, see compound key below
    panel VARCHAR(5) NOT NULL,                     -- capital letters (A, B, C, D...); no limit on number of panels (per conventions.md)
    description_in_figure TEXT,
    image_type ENUM('DIC','TEM','epifluorescent','diagram','merged') NOT NULL,
    view_orientation VARCHAR(100),
    magnification VARCHAR(50),
    source_reference VARCHAR(255),
    microscopy_technique ENUM('DIC','TEM','epifluorescent','diagram','merged'),
    specimen_stage VARCHAR(50),
    specimen_sex VARCHAR(50),
    strain VARCHAR(100),
    image_source VARCHAR(255),                    -- format: "[Photographer/Lab] archive_ref", e.g. "[Hall] N510-R338"
    scale_bar VARCHAR(50),
    ai_summary TEXT,                              -- 50-150 words, required per RAG readiness standard
    ai_answerable_questions TEXT,                 -- minimum 3 questions; type TBD, see open items
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_figure_id (figure_id),
    UNIQUE KEY uq_figure_id_panel (figure_id, panel)
    -- One figure_id can have multiple rows (one per panel), but the same
    -- figure_id + panel combination cannot repeat. Corrects the original
    -- figure_id-only UNIQUE constraint, which made it structurally
    -- impossible to store multi-panel figures like IntFIG1 (A/B/C).
);

-- Join table: which figures appear in which articles
CREATE TABLE article_figures (
    id INT AUTO_INCREMENT PRIMARY KEY,
    article_id INT NOT NULL,
    figure_id INT NOT NULL,
    display_order INT NOT NULL,
    section_heading VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (article_id) REFERENCES content_pages(id),
    FOREIGN KEY (figure_id) REFERENCES figures(id),
    INDEX idx_article_id (article_id),
    INDEX idx_figure_id (figure_id)
);

-- Join table: which entities are visible in which figures
CREATE TABLE figure_entities (
    id INT AUTO_INCREMENT PRIMARY KEY,
    figure_id INT NOT NULL,
    entity_id VARCHAR(50) NOT NULL,               -- string business key, matches anatomical_entities.entity_id (see rationale)
    panel VARCHAR(5) NOT NULL,      -- capital letters (A, B, C, D...); no limit on number of panels
    visibility ENUM('primary','secondary','labeled','visible') NOT NULL,
    entity_type VARCHAR(30) NOT NULL,             -- mirrors entity_type ENUM values, hyphenated (e.g. cell-group)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (figure_id) REFERENCES figures(id),
    INDEX idx_figure_id (figure_id),
    INDEX idx_entity_id (entity_id)
);

-- Content pages ("articles") table
CREATE TABLE content_pages (
    id INT AUTO_INCREMENT PRIMARY KEY,
    content_id VARCHAR(100) NOT NULL UNIQUE,      -- matches existing data-content-id attribute already used in HTML
                                                    -- e.g. "elegans-h-intestine" (see conventions.md HTML section)
    content_type VARCHAR(50) NOT NULL,             -- e.g. "anatomical-handbook", matches data-content-type
    species VARCHAR(50) NOT NULL,
    sex ENUM('hermaphrodite','male','both') NOT NULL,  -- values per key_facts.md; NOT NULL so the compound
                                                         -- constraint below can enforce uniqueness reliably
    system VARCHAR(50) NOT NULL,
    subsystem VARCHAR(50) NOT NULL,
    title VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_content_id (content_id),
    UNIQUE KEY uq_species_sex_system_subsystem (species, sex, system, subsystem)
    -- Safety net independent of content_id string construction: guarantees the database
    -- itself cannot hold two rows for the same species+sex+system+subsystem combination,
    -- even if a content_id is ever mistyped, duplicated, or doesn't follow the slug
    -- convention correctly. See "content_id / multi-sex article identity" note in Rationale.
);
```

#### Rationale

- **`content_id` as the identifying column for `content_pages`:** conventions.md
  already shows this exact attribute in production HTML
  (`data-content-id="elegans-h-intestine"`), and the PHP-Generated JSON
  Metadata Block decision confirms it's already how the CMS identifies a
  page internally. Using it here requires no new naming scheme.

- **Compound `UNIQUE` constraint on `(species, sex, system, subsystem)`:**
  The one existing `content_id` example (`elegans-h-intestine`) implies a
  species+sex+subsystem naming pattern, but that pattern was never formally
  documented anywhere prior to this entry — see the matching addition to
  GLOSSARY.md drafted alongside this decision. Rather than rely solely on
  editors and the CMS constructing `content_id` correctly by convention
  across 800+ pages, this constraint enforces species/sex/system/subsystem
  uniqueness at the database level as a backstop. `sex` is changed to an
  `ENUM` (matching the `hermaphrodite | male | both` values already
  established in key_facts.md) rather than a free-text `VARCHAR`, and
  `sex`, `system`, and `subsystem` are all made `NOT NULL` — MariaDB
  treats `NULL` values in a unique key as distinct from one another, so
  a nullable column would silently defeat this safety net.

- **`entity_id` as VARCHAR business key in `figure_entities` (not an
  artificial integer FK):** Three independent parts of the existing
  knowledge base already treat the string `entity_id` (e.g. `int1DL`) as
  the de facto join key across the system:
  1. Live HTML markup (conventions.md) uses `data-entity-id="int1DL"` —
     called out as a fixed attribute name, never to be substituted.
  2. The already-DECIDED `entity_mentions` table uses `entity_id` as a
     plain column, implying the same string is matched against page
     content during indexing.
  3. key_facts.md and conventions.md both state entity IDs must match
     the spreadsheet exactly, and the Entity Data Pipeline decision says
     spreadsheet values are written to MySQL without transformation.
  Introducing a different, artificial PK for `figure_entities` alone
  would break this existing pattern and require an extra translation
  step nowhere else in the pipeline needs. Recommendation: `figures`
  and `content_pages` keep standard `INT AUTO_INCREMENT` PKs per
  conventions.md's general rule (this rule governs a table's own PK,
  not what others use as a foreign key to reach it), while
  `anatomical_entities` — once its own CREATE TABLE is formally logged
  — should expose `entity_id VARCHAR(50) NOT NULL UNIQUE` as the
  column everything else joins against, alongside its own internal
  `id INT AUTO_INCREMENT PRIMARY KEY`.

#### Open items — all resolved
All three open items originally raised by this decision have now been resolved:
Item 1 (anatomical_entities schema) — see anatomical_entities Table Schema — DECIDED, below
Item 2 (content_id article identity / both-b sex convention) — resolved as part of this entry's DECIDED status (see Rationale above)
Item 3 (ai_answerable_questions column type) — see ai_answerable_questions Column Type — TEXT — DECIDED, below

| # | Question | Notes |
|---|----------|-------|

Item 2 (`content_id` article identity / compound `UNIQUE(species, sex,
system, subsystem)` constraint / `both`-`b` sex convention) is resolved
as part of this DECIDED status — see Rationale above and the companion
GLOSSARY.md addition.

#### Correction — July 2026
- Original schema defined `figure_id` as `UNIQUE` alone, which would
  have made it impossible to store more than one row per figure_id —
  incompatible with real multi-panel figures (e.g., IntFIG1 has panels
  A, B, and C, each with different image_type, magnification, and
  content). Corrected to a compound `UNIQUE(figure_id, panel)` key.
    Caught while cataloguing IntFIG1, the first real figure entered.

- **Logged by:** Claude (drafted) — signed off by Chris Crocker, David
  Hall, and Nate Schroeder, July 2026.

#### Correction — September 2026
- `panel` was defined `VARCHAR(5)`, which holds at most five characters. Real
  panel labels are not all single letters: compound labels such as `A-main`
  (6 characters) — used in IntFIG2, IntFIG3, and RectFIG2 — overflow the column,
  so MariaDB rejects the row (error 1406, "Data too long for column 'panel'").
  Widened `panel` to `VARCHAR(20)` in BOTH `figures` and `figure_entities` (the
  two must match, since the import writes the same panel value to both). Caught
  during the first real figure import into the local database; the three
  affected figures rolled back cleanly (per-figure transaction) and imported
  after the widening. Fix on an existing database:
      ALTER TABLE figures         MODIFY COLUMN panel VARCHAR(20) NOT NULL;
      ALTER TABLE figure_entities MODIFY COLUMN panel VARCHAR(20) NOT NULL;
  scripts/create_schema.sql has been updated so fresh builds are correct; dev and
  production need the two ALTERs above if they were built on the VARCHAR(5)
  schema. See bugs.md (2026-09).

- **Logged by:** Claude (drafted) — signed off by Chris Crocker, September 2026.

### Decision: figure_entities Uniqueness Constraint — DECIDED

- **Status:** DECIDED — signed off by Chris Crocker, September 2026. Modifies a
  previously signed-off CREATE TABLE statement; logged separately per the
  "declare conflicts, don't silently override" convention.
- **Date drafted:** July 2026
- **Date decided:** September 2026

#### Conflict declared
The `figure_entities` CREATE TABLE in the entry above was signed off
with no UNIQUE constraint. This entry proposes adding one. It is a
design change to signed-off schema, not a typo correction, and is
logged separately rather than edited into the original entry.

#### Proposed change
Add to CREATE TABLE figure_entities:

    UNIQUE KEY uq_figure_entity_panel (figure_id, entity_id, panel)

#### Rationale
- scripts/import_figures.py must be safely re-runnable — the Figures tab
  will be imported many times as cataloguing proceeds across 800+
  figures (see conventions.md → Spreadsheet Import Scripts).
- Re-running is achieved with INSERT ... ON DUPLICATE KEY UPDATE, which
  requires a unique key to detect the duplicate. Without one, every
  re-import appends a complete second set of entity rows, silently.
- (figure_id, entity_id, panel) is the natural business key: an entity
  appears in a given panel of a given figure once. The same entity
  legitimately appears in multiple panels (intestine appears in IntFIG1
  A, B, and C) and in multiple figures, so no narrower constraint is
  correct.
- Mirrors the existing UNIQUE(figure_id, panel) on `figures`, added in
  the July 2026 correction for the same class of reason.

#### Note
`figure_id` here is the INT foreign key to figures(id), not the string
figure identifier — see conventions.md → "figure_id means two different
things."

- **Logged by:** Claude (drafted) — signed off by Chris Crocker, September 2026.


### Decision: anatomical_entities Table Schema — DECIDED
- **Status:** DECIDED — signed off by Chris Crocker
- **Date drafted:** July 2026
- **Context:** decisions.md had repeatedly described this table's properties
  across multiple entries (Unified Entities Table, Extended Entity Type
  ENUM, RAG Readiness Standard, Entity Data Pipeline) but no CREATE TABLE
  had ever been logged. The "Figures Base Table, Join Tables, and Content
  Pages Table" decision assumed `anatomical_entities` exposes
  `entity_id VARCHAR(50) NOT NULL UNIQUE` as its join key — this entry
  confirms that assumption formally.
  
  #### Constraint — figure_entities foreign key is DEFERRED, not optional

- This entry states that figure_entities.entity_id "can now reference
  this table's entity_id column with a proper FOREIGN KEY." That FK
  must NOT be created until the PENDING entity backfill is complete.

- Reason: the PENDING-[descriptive-name] convention (conventions.md →
  Figure Metadata Conventions) deliberately creates entity_id values
  for structures visible in figures that have no record in the
  Entities tab yet — e.g. PENDING-gut-granules in IntFIG1 panel C.
  A FOREIGN KEY enforces that a value already exists in the
  referenced table. Adding it now would cause every PENDING row to
  be rejected at import, blocking figure cataloguing entirely.

- Current state: the logged CREATE TABLE figure_entities does NOT
  include this FK. Nothing is broken today. This note exists to
  prevent it being "helpfully" added later by someone reading the
  anatomical_entities entry in isolation.

- Sequence that must be followed:
  1. Complete figure cataloguing, using PENDING- placeholders freely
  2. Backfill real entity records from the WormAtlas.org glossary
  3. Replace every PENDING- value with its real entity_id
  4. Verify zero remaining PENDING- values in figure_entities
  5. Only then add the FOREIGN KEY constraint

- Step 4 is a hard gate. Adding the FK with even one PENDING- value
  remaining will fail, and the error message will not explain why.

#### Schema

```sql
CREATE TABLE anatomical_entities (
    id INT AUTO_INCREMENT PRIMARY KEY,
    entity_id VARCHAR(50) NOT NULL UNIQUE,        -- business key, e.g. "int1DL" — matches spreadsheet exactly
    entity_name VARCHAR(255) NOT NULL,
    common_name VARCHAR(255),
    entity_type ENUM('cell','cell-group','organ','tissue','structure',
                      'gene','gene-family','protein','organism',
                      'developmental-stage','process') NOT NULL,
    parent_entity_id VARCHAR(50),                 -- self-referencing FK to entity_id, nullable
    wormbase_id VARCHAR(50),                       -- nullable: 10 cells confirmed missing this per key_facts.md
    species VARCHAR(50) NOT NULL,
    taxon_id VARCHAR(50) NOT NULL,                 -- e.g. "NCBITaxon:6239"
    developmental_stage ENUM('embryo','L1','L2','L3','L4','dauer','adult','all'),
                                                    -- full C. elegans life cycle: embryo, four larval
                                                    -- stages, dauer (alternative L3), adulthood.
                                                    -- 'all' reserved for stage-independent entities
                                                    -- (e.g. a gene expressed across all stages)
    sex ENUM('hermaphrodite','male','both'),
    description TEXT,                              -- 50-200 words per RAG Readiness Standard when status='validated'
    function TEXT,
    synonyms TEXT,
    location_description TEXT,
    size_description VARCHAR(255),
    primary_figures TEXT,                          -- raw import field from spreadsheet; see note below
    wormbase_url VARCHAR(255),
    data_source VARCHAR(100) NOT NULL,
    curator_name VARCHAR(100) NOT NULL,
    status ENUM('draft','review','validated') NOT NULL DEFAULT 'draft',
    common_questions TEXT,
    key_concepts TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
        -- DEFERRED — DO NOT ENABLE: see key_facts.md → Known Data Gaps (parent_entity_id holds lineage). ~564 WormFindr rows must be corrected first, or this FK rejects them all. Enable via ALTER TABLE after cleanup.
    -- FOREIGN KEY (parent_entity_id) REFERENCES anatomical_entities(entity_id),
    INDEX idx_entity_id (entity_id),
    INDEX idx_entity_type (entity_type),
    INDEX idx_parent_entity_id (parent_entity_id)
);
```

#### Notes

- **`developmental_stage` ENUM confirmed July 2026:** key_facts.md previously
  listed `embryo / L1 / adult / dauer / all`, while GLOSSARY.md separately
  documented the full `L1–L4` larval range — an inconsistency between the
  two files. Resolved: full life cycle is embryonic stage, four larval
  stages (L1–L4), dauer (alternative L3), and adulthood. `all` is retained
  from key_facts.md's original list for stage-independent entities. Both
  key_facts.md and GLOSSARY.md should be updated to match this ENUM so the
  three files stay consistent.
- **`primary_figures` retained as TEXT, flagged for future deprecation:**
  This field may become redundant once `figure_entities` (DECIDED in the
  Figures Base Table entry above) is populated, since that table tracks
  entity-to-figure relationships with panel and visibility detail that
  `primary_figures` cannot capture. Kept as-is for now because it is the
  current spreadsheet source of truth and no migration has happened yet.
  Do not remove this column until `figure_entities` is confirmed to be a
  complete replacement — revisit after Phase 1 figure cataloguing.
- **`entity_id` as business key confirmed:** resolves open item #1 from the
  Figures Base Table, Join Tables, and Content Pages Table decision.
  `figure_entities.entity_id` can now reference this table's `entity_id`
  column with a proper FOREIGN KEY, rather than an unconfirmed assumption.

#### Correction — August 2026 (parent_entity_id FK disabled)
- The parent_entity_id self-FK is commented out in the CREATE TABLE and must
  be added later via ALTER TABLE, not at creation. Reason: ~564 existing rows
  carry embryonic lineage paths (not entity_ids) in parent_entity_id and would
  all be rejected. Same class of deferral as the figure_entities FK. See
  key_facts.md → Known Data Gaps (parent_entity_id holds lineage) for the full
  record and the remediation sequence.
- Caught during the int1DL duplicate fix, August 2026.

---

### Decision: ai_answerable_questions Column Type — TEXT — DECIDED
- **Status:** DECIDED — signed off by Chris Crocker
- **Date drafted:** July 2026
- **Context:** Resolves open item #3 from the Figures Base Table, Join
  Tables, and Content Pages Table decision — whether `ai_answerable_questions`
  on the `figures` table should be `TEXT` (delimited) or native `JSON`.

#### Decision
`ai_answerable_questions` is stored as `TEXT`, not `JSON`.

#### Rationale
- MariaDB's `JSON` type is not a distinct binary-optimized type — it is
  implemented as `LONGTEXT` with an automatic `CHECK (JSON_VALID(...))`
  constraint. Choosing JSON here would not provide a storage or query
  performance advantage over TEXT.
- The sibling entity fields performing the same function —
  `common_questions` and `key_concepts` on `anatomical_entities` — are
  documented in key_facts.md as free text, "separated by spaces or line
  breaks," filled in directly by non-technical editors in the spreadsheet.
  Making `ai_answerable_questions` JSON while these remain TEXT would be
  an inconsistency with no real benefit.
- Requiring valid JSON syntax in a spreadsheet cell would create friction
  for non-technical team members (Laura Herndon, Cathy Wolkow, Eli Conklin,
  Malia Jennings) — inconsistent with the project's non-technical-editor
  support requirement.
- The "minimum 3 questions" requirement (per the Standardized Figure
  Metadata Structure decision) is enforced at the Python import-script
  level — counting delimited entries and flagging rows below the minimum —
  not as a database constraint. This matches how required-field rules are
  already enforced elsewhere in the pipeline (spreadsheet convention +
  import validation, not DB-level constraints).
- **Logged by:** Claude (drafted) — signed off by Chris Crocker, July 2026.

---

### Decision: Figure Type Axes Split — media_type + capture_technique + is_composite — DECIDED

- **Status:** DECIDED — supersedes the `image_type` / `microscopy_technique`
  ENUMs in the "Figures Base Table, Join Tables, and Content Pages Table"
  decision. Signed off by Chris Crocker, September 2026, including the
  lookup-table sub-decision.
- **Date drafted:** September 2026
- **Date decided:** September 2026
- **Relates to / modifies:** Standardized Figure Metadata Structure; Figures
  Base Table, Join Tables, and Content Pages Table.

#### Context
The original `figures` schema stored figure classification in two identical
ENUMs — `image_type` and `microscopy_technique`, both
`ENUM('DIC','TEM','epifluorescent','diagram','merged')` — which held
byte-identical values on every row. That single list conflated three distinct
concepts: the asset's FORMAT, the imaging TECHNIQUE, and whether it was a
COMPOSITE. This is why multimedia figures could not be represented. The
confirmed WormAtlas figure-type list — DIC, TEM, SEM, epifluorescent, confocal,
diagram, merged, movie, animation, 3D model, table, AFM — makes the conflation
explicit, and the team confirmed the list will keep growing as imaging
technology evolves.

#### Decision
1. Replace the two ENUMs with two orthogonal fields plus one flag:
   - `media_type` — asset format. REQUIRED. Values: `image`, `diagram`,
     `table`, `movie`, `animation`, `interactive-3d`.
   - `capture_technique` — imaging method. NULLABLE; NULL = not applicable.
     Values: `DIC`, `TEM`, `SEM`, `epifluorescent`, `confocal`, `AFM`.
   - `is_composite` — boolean. Replaces the old `merged` value. A composite
     panel sets `is_composite = 1` and still records its real underlying
     technique in `capture_technique` where one exists.
2. Lookup tables, not ENUMs (confirmed sub-decision). Allowed values live in
   `media_types` and `capture_techniques` tables, referenced by foreign key.
   Adding a future type is an INSERT, not an `ALTER TABLE` — no schema
   migration. Deliberate departure from the ENUM pattern used for
   `entity_type`: that is a bounded biological ontology that changes rarely,
   whereas figure types are open-ended and technology-driven, which is the case
   where a lookup table earns its cost. `media_types` carries `is_time_based`,
   `is_interactive`, and `requires_text_alternative` flags that the
   accessibility layer and editor form read to auto-enforce obligations;
   `capture_techniques` carries a `category` (light / electron / fluorescence /
   scanning-probe) for grouped RAG retrieval.
3. `media_type = table` should be a native HTML `<table>` where possible;
   image-only tables require full contents in the `text_alternative` field.
4. `view_orientation`, `magnification`, and `scale_bar` are N/A (→ NULL) for
   `interactive-3d`, since the reader controls view and zoom.
5. Time-based (`movie`, `animation`) and interactive (`interactive-3d`) types
   carry WCAG 2.1 AA obligations enforced via the `media_types` flags and
   recorded in companion columns (`caption_file`, `transcript`,
   `text_alternative`, `poster_image`, `autoplay`, `loops`, `media_file`,
   `media_format`, `duration_seconds`).

#### Rationale
Separates three concepts that were conflated; represents all twelve confirmed
types and future ones without schema churn; lookup tables minimise maintenance
burden on a small team and enable per-type accessibility enforcement; keeps
`media_type` and `capture_technique.category` clean RAG retrieval facets.

#### Downstream RAG impact
`media_type` and `capture_technique.category` become filter/ranking facets; the
time-based/interactive flags let the assistant caveat non-static results; the
`text_alternative` field doubles as the retrieval surface for 3D models and
image-only tables, which have no readable frame.

#### Migration / build
On a FRESH build the schema is created already split (scripts/create_schema.sql),
so no migration is needed. scripts/migrate_figure_type_axes.py converts an
existing pre-split database (dev/prod, if built on the old schema): it seeds the
lookup tables, adds the columns, backfills deterministically
(`DIC`→(image, DIC), `diagram`→(diagram, N/A), `merged`→(image, N/A,
is_composite=1), etc.), adds NOT NULL + foreign keys, and keeps the legacy
columns until `--drop-legacy` is run after verification.
`scripts/import_figures.py` writes the new columns and treats editor-typed `N/A`
as NULL.

- **Logged by:** Claude (drafted) — signed off by Chris Crocker, September 2026.

### Decision: PhaTABLE 1 Is Delivered as a Native HTML Table; Synaptic Input Not Modelled as Relationships Yet — DECIDED

- **Status:** DECIDED by Chris Crocker, 2026-11-11.
- **Date drafted / decided:** 2026-11-11
- **Relates to:** Figure Type Axes Split (item 3: media_type = table is a native HTML table where possible); Standardized Figure Metadata Structure; ACCESSIBILITY_CHECKLIST.md

#### Context
CePhaFIG12 (legacy PhaTABLE 1) exists on the live site only as a JPG. A flat image is invisible to screen readers and unusable by the RAG pipeline. Its fourth column lists, for each pharyngeal muscle and marginal cell class, the neuron classes reported to form synapses on it.

#### Decision
1. On the new site the table is a native HTML `<table>`: a `<caption>` carrying the PhaTABLE 1 title; `<th scope="col">` for the four column headers and `<th scope="row">` for the cell names; footnote letters as real `<sup>` links to a footnote list below the table; a keyboard-focusable, horizontally scrollable wrapper on small screens (a stacked card layout is the alternative). The JPG is kept only as a downloadable original-image link.
2. For CePhaFIG12, media_file and media_format are N/A. The `text_alternative` holds the full table (footnotes a to e included) and is the retrieval surface until the HTML table exists.
3. Synaptic input is NOT modelled as relationship rows for now. The Relationships tab uses only `part_of` and `adjacent_to`; the established vocabulary in key_facts.md also lists `connected_to`, but none of these is defined for directed synaptic input with per-source footnotes (b to e). Before any synaptic-input rows are added, the team must decide whether `connected_to` or a new relationship type carries them, and how the footnote sources are recorded.

#### Downstream RAG impact
The HTML table and the `text_alternative` are the retrieval surfaces for the table. Questions about which neurons synapse on which pharyngeal cells are answered from that text until relationships exist.

- **Logged by:** Claude (drafted) — decided by Chris Crocker, 2026-11-11.

Decision: Figure Identifier Format — DECIDED
Pattern: [SpeciesCode][StageToken?][SectionToken]FIG[Number]
SpeciesCode (2 letters): Ce (C. elegans), Pp (P. pacificus), Ss (S. stercoralis)
StageToken: Male, Dauer, Embryo, Aged — full words only. Adult hermaphrodite is unmarked (the default)
Reason: single-letter codes (A, D) collide with section abbreviations (Alim, Atyp) and cannot be read reliably
SectionToken: drawn from the ratified section-token vocabulary (see next entry)
Number: integer, sequential per home page, starting at 1
Stored form has no internal spaces: CeIntFIG1, not CeIntFIG 1
Panel, sub-panel, and media type are NOT in the identifier — they live in columns: panel VARCHAR(20) including sub-panel suffixes (A-inset, C-top); media_type per the Figure Type Axes Split decision
Movies, videos, tables, cell lists, and supplementary figures all fold into the single FIG counter; their kind is recorded in media_type, so FIG is a generic exhibit label
The identifier is opaque: it is NEVER parsed for species/stage/system/panel. The database columns (species, sex, developmental_stage, system, subsystem, media_type, panel) are the source of truth for all queries and RAG retrieval
Supersedes the legacy naming that crammed panel ranges into the identifier (e.g. IntFIG4B-J) and reused chapter abbreviations across species
Reason: legacy names were not globally unique, could not be split into columns, could not act as a stable join key, and could not resolve panel-level citations
Logged: September 2026 — team-agreed; [sign-off pending: Chris Crocker]; David Hall / Nate Schroeder consulted on citability

Decision: Figure Identifiers Are Permanent — DECIDED
Once assigned, a figure's identifier never changes — not when its subsystem is renamed, not when it is reordered on its page
The subsystem lives in a column and can move independently; the reader-facing number is a separate display label (see below)
Reason: the identifier is the external citation anchor, the RAG retrieval key, and the join key; changing it silently breaks every external citation and internal reference
Logged: September 2026

Decision: Ratified Section-Token Vocabulary — DECIDED
The controlled list of section tokens is maintained in WormAtlas_figure_section_vocabulary (ratified copy). Chapter/section abbreviations must be confirmed against this list before use (extends the existing "confirm abbreviations" rule)
Each section has one figure-ID token AND one URL subsystem slug, defined together — one vocabulary, two renderings
Token and slug may differ in wording (e.g. token Intro ↔ slug general-description), so the crosswalk stores the pair explicitly; slugs are NOT auto-derived from tokens by lowercasing
Six sections received new tokens the legacy naming never provided: SomMus (somatic muscle), NonStrMus (nonstriated muscle), SpecMus (male-specific muscle), NeuroSup (neuronal support cells), DefMus (defecation muscles); and SomGon unifies the somatic gonad (legacy used hermaphrodite Somatic vs male Repro)
Logged: September 2026 — team-ratified
Decision: Figure Display Label vs Internal Identifier — DECIDED
Two layers: the permanent internal figure_id (join key, RAG anchor, citation target) and a separate reader-facing display label
The display label is per-page positional: figures are shown as "FIG 1", "FIG 2" … restarting at 1 on each page. The reader never sees species/stage/section abbreviations
Movies and tables also display as "FIG N" (unified positional numbering), consistent with the identifier folding them into one counter
The display number is STORED per page on the figure's link to that page (article_figures), not computed on the fly
One page per subsystem, so a chapter's positional numbering and its citation are unambiguous
Public citation format: "WormAtlas, C. elegans intestine, Fig. 1"
Panels display as clean letters (A, B, C) in the legend; the internal panel field keeps the re-lettering/mapping (e.g. legacy IntFIG4 panels K–W stored as A–M)
A shared figure may correctly show a different number on each page, because the number lives on the per-page link
Logged: September 2026 — team-agreed
Decision: Shared / Cross-Listed Figures — DECIDED
A figure shown on more than one page has exactly ONE canonical identifier (its home subsection); additional appearances are recorded in article_figures, never by minting a second identifier
The home page is marked with a boolean is_primary_page on article_figures
Male Proctodeum figures: home system = Alimentary (CeMaleProc…); their appearances under Epithelial and Reproductive are cross-references
Reason: one identifier = one figure record = one ai_summary/embedding; duplicate identifiers split retrieval and create drift
Logged: September 2026 — [sign-off pending: David Hall / Nate Schroeder on anatomical home]
Decision: Legacy Figure-ID Alias Mechanism — DECIDED
Every legacy identifier is preserved as a persistent alias so existing citations and cross-references keep resolving — the figure equivalent of the 301 URL redirects
Authoritative map: a dedicated figure_aliases lookup table at PANEL granularity (old figure + old panel → new figure + new panel), which handles splits, merges, cross-listing, and panel re-lettering
Plus a denormalized legacy_id column on figures holding the single former parent name, for quick lookup/display; the table wins any disagreement
Reference-update plan: a script auto-updates every unambiguous one-to-one legacy reference (primary_figures, ai_summary anchors, descriptions, page metadata) through the alias table, and produces a flagged report of ambiguous references (e.g. a bare IntFIG5 that now splits into two figures) for an editor to disambiguate by hand
- Provenance fields (`data_source`, `curator_name`) are updated the same way — clean-namespace rule: no legacy figure ID survives anywhere in the data. Already applied to the catalogued entities in the source Sheet.
Reason: renaming is site-wide; without panel-level aliases, external citations and RAG retrieval on old identifiers break
Logged: September 2026
Decision: Figure Renaming Crosswalk & Master List — DECIDED
The authoritative old→new crosswalk is WormAtlas_figure_master_list (one row per figure), derived from the live-site figure inventory
Corrections applied and recorded, with original source values preserved:
Introduction: IntroFIG 6 → CeIntroFIG 10, following items shifted +1 (resolves the CeIntroFIG 9 duplicate; IntroFIG 5 and 6 are two separate figures)
Hypodermis: HypFIG 8G → CeHypFIG 11; HypFIG 9 restored as CeHypFIG 12 (it was dropped from the source list)
SupFIG 3 → CeExcFIG 16 (continues the Excretory sequence)
MaleProcFIG 13-C old-name typo corrected to 13B-C
- Live-site completeness reconciliation COMPLETE (2026-09-30, verified by CC) — zero discrepancies (procedure: `figure_reconciliation_protocol`).
- Crosswalk FROZEN as v1.0 (2026-09-30): 694 figure ROWS (rows, not unique IDs) across 66 chapters; 0 blank IDs, 0 numbering gaps, 0 collisions; every figure row verified. Stored: Google Sheet (protected snapshot), repo export, project knowledge. SUPERSEDED by v1.1 (2026-10-14), see "Figure Crosswalk v1.1" below.
- v1.0 is authoritative and read-only; any change requires a new version + logged reason (ID-freeze rule).
- v1.0 is authoritative and read-only; any change requires a new version + logged reason (ID-freeze rule). v1.0 stays in the repo as history; v1.1 is now the working crosswalk.
P. pacificus and S. stercoralis: only Introductions mapped so far; remaining chapters are a labeled later phase
Logged: September 2026

### Decision: Figure Crosswalk v1.1 — DECIDED

- **Status:** DECIDED — approved by Chris Crocker, 2026-10-14. Supersedes
  crosswalk v1.0 (2026-09-30) under the ID-freeze rule (any change = new
  version + logged reason).
- **Date decided:** 2026-10-14

#### Why a new version was needed
The Master List circulated on 2026-10-13 as "FROZEN v1.0" no longer matched
the frozen 2026-09-30 file: the Pharynx chapter had gained a row because
PhaMOVIE 1 was split into PhaMOVIE 1A (CePhaFIG3) and 1B (CePhaFIG4), and
PhaMOVIE 2 became CePhaFIG5. That shifted 23 Pharynx figure mappings up by
one (PhaMOVIE 2 through PhaMOVIE 4; e.g. PhaFIG 3A-D = CePhaFIG6 and
PhaFIG 3E-G = CePhaFIG7, which were CePhaFIG5 and CePhaFIG6 in v1.0). The
change had no version bump, so it is recorded here as v1.1.

#### What changed
- Spaces removed from new_id in all 695 figure rows (CePhaFIG 7 ->
  CePhaFIG7). new_id_as_listed keeps the original source values.
- Combined old names split (assigned by row order; confirm against legacy
  pages): AIntVID 1 & 2 -> AIntVID 1 (CeAgedIntFIG2) and 2 (CeAgedIntFIG3);
  AReproVID 1&2 -> AReproVID 1 (CeAgedReproFIG3) and 2 (CeAgedReproFIG4);
  AMusVID 1 -> AMusVID 1 / 2 / 3 (CeAgedMusFIG7 / 8 / 9) — three separate
  videos, confirmed by Chris Crocker.
- MaleIntroMOVIE 1 is ONE video with ONE canonical ID, CeMaleIntroFIG5
  (home = Introduction). Its Muscle > Overview row now carries the same ID
  as a cross-listed appearance (see "Shared / Cross-Listed Figures").
  CeMaleMusFIG1 is retired and never reused; CeMaleMusFIG2-4 keep their
  numbers because identifiers are permanent. This creates a deliberate
  numbering gap, so "0 numbering gaps" holds for v1.0 only.
- Counts: 695 figure rows, 660 unique IDs. The 9 other rows (links and
  notes) have no new_id.

#### Still open
- CePhaFIG4 awaits verification by Chris Crocker.
- The 23 renumbered rows were verified on 09/30 against the v1.0 numbers;
  they are flagged "re-confirm after renumber" in discrepancy_notes.
- Aged video 1/2 assignments need a check against the legacy pages.

#### Downstream RAG impact
Legacy references (ai_summary anchors, entity primary_figures) must be
translated through v1.1, not v1.0, or Pharynx citations will point one
figure too low. See the figure_aliases mechanism in "Legacy Figure-ID Alias
Mechanism".

- **Logged by:** Claude (drafted) — approved by Chris Crocker, 2026-10-14.

---

## CONNECTOME EXPLORER

### Decision: Connectome Explorer Is a Prototype; Display Rules for the Network Map and Body Model Are Settled for the Prototype — DECIDED (prototype only); production adoption PENDING

- **Status:** DECIDED by Chris Crocker for the prototype, 2026-11-16 (the rules below were approved one by one during review). Adopting the explorer as a production WormAtlas feature is PENDING (see "Connectome Explorer Work Is Phased, With a Go/No-Go Gate Before Any Production Build"). David Hall and Nate Schroeder did not request the explorer.
- **Date drafted / decided:** 2026-11-16 (revised 2026-11-20)
- **Relates to:** WCAG 2.1 AA Compliance Is Non-Negotiable; Mobile-First Development; RAG Search Is a Primary Deliverable; Unified Entities Table; Git Hosting Platform — GitHub; conventions.md (no inline CSS/JS in production files); key_facts.md → Connectome Explorer (prototype)
- **Where it lives:** a single self-contained HTML file. A private claude.ai Artifact is the review copy (Version 12 as of 2026-11-20). A standalone copy, `connectome-explorer.html` (`noindex, nofollow`), exists for dev.wormatlas.org. The upload method and server login for dev are not recorded in the project notes; Greg Parks is the fallback. Whether the dev copy has been uploaded is not recorded.

#### Context
Built in Chris Crocker's free time as a proof of concept: an interactive map of the *C. elegans* hermaphrodite connectome (chemical synapses with synapse counts, and gap junctions) with a linked adult-hermaphrodite body model and a head-detail inset of the pharyngeal neurons. It is not a deliverable on the 9-month plan. "Connectome Explorer" is a placeholder title; the name "Worm Wiring" must not be used. Source data, counts and cell-name coverage are in key_facts.md → Connectome Explorer (prototype).

#### Decisions (prototype)
1. **Body model.** The model is a left-side view with one dot per left/right pair. The head-detail inset sits in the same card as the body, under the map, and follows cell selection. A dashed box on the body marks the inset's region.
2. **Left/right sharing.** A graph cell with an L/R partner (for example AVAL and AVAR) selects and highlights the one shared dot. Vulva muscles follow the same rule.
3. **Body-wall muscles.** The model draws only the left-side strips: dorsal 1 to 24 and ventral 1 to 23. A right-side muscle does NOT highlight a left strip; it has no strip on the model.
4. **Cells not drawn.** Non-neuronal cells (hyp, int, bm, mu_int) are intentionally not drawn.
5. **Naming fixes.** `pm1` links to the two model dots `pm1D` and `pm1VL`. `PM6D` in the source SVG was a typo and is `pm6D`.
6. **Orientation.** The body and inset show anterior-posterior and dorsal-ventral labels. The inset caption reads: "Head detail: pharyngeal neurons (dashed box on the body below). Anterior at left, dorsal at top."
7. **Dimming.** When a cell is selected, unselected dots in both the inset and the body are drawn at 87% opacity.
8. **Keyboard.** Arrow keys move between model dots, Home/End jump, Enter/Space selects, Esc clears. A white arrow marks the keyboard position; it appears only after an arrow key and disappears when anything is selected. Muscle strips are not reachable by arrow keys; search and the partner lists are the equivalent.
9. **Connection hover.** With a cell selected, hovering a line shows "Sends to X", "Receives from X" or "Gap junction with X", then "Chemical" or "Electrical" and the synapse count. No +/- symbols are used for direction.
10. **Reserved transmitter notation (not implemented).** Once transmitter data exists, `+` and `-` are used ONLY for effect: `A —(+)-> B` means A excites B; `A —(-)-> B` means A inhibits B. The sign must come from sourced data about the effect; it is never inferred from the transmitter name alone, because the effect of one transmitter can differ by receptor.
11. **Theme.** Light by default on every device. Dark mode only if a viewer explicitly chooses it. Brand colour #003366 for the title and boundary lines.
12. **Source line.** "Source: Scott Emmons; WormWiring.org" is a PLACEHOLDER until Nate Schroeder and David Hall give the official wording.
13. **Do not publish the source material.** The Cytoscape file, the connectome data and the body-model SVG are NOT to be committed to the public GitHub repository, and the explorer is not to be linked from the public site, until reuse permission is confirmed (Open Question 17). The repository is public (see Git Hosting Platform — GitHub), so a commit would publish them.

#### Conflicts declared
- **WCAG 2.1 AA Compliance Is Non-Negotiable — "No exceptions, no deferrals."** The prototype does not yet meet it. Known gaps: the network map canvas cannot be operated or read by keyboard or screen reader; connection-line tooltips appear on hover or tap only (ACCESSIBILITY_CHECKLIST.md: nothing may rely on hover alone); the Sends / Receives / Gap links / About tabs carry tab roles but not the arrow-key behaviour the ARIA tab pattern expects; the contrast of the Chemical/Gap toggle in its off state is unchecked; there is no table or CSV alternative to the map (checklist section 5). This entry does not defer the requirement: the explorer is a prototype that is not linked from wormatlas.org, and none of these gaps may ship to production.
- **conventions.md forbids inline CSS and JavaScript in production files.** The prototype is one file by design. Exception for the prototype only; a production version splits CSS and JS into external files.
- **Google Fonts.** The prototype loads fonts from Google's servers. For production this belongs under Open Question 9 (GDPR approach); self-hosting the fonts is the likely answer.

#### Open items
- The version and provenance of the connectome data are NOT verified. The source line is a placeholder, not a citation.
- Phone overview scale is small.
- The explorer shows 300 neuron-type cells; the hermaphrodite has 302 neurons (GLOSSARY.md). Which two are absent is not identified. Any "all neurons" wording on the page must be checked and corrected.
- Mapping graph cell names to WormAtlas entity_ids is only analysed, not built (key_facts.md has the numbers).
- Official source line, final title, permission to reuse, and the production go/no-go.

#### Downstream RAG impact
None today: the prototype reads no WormAtlas data and the RAG assistant does not use it. If adopted, every cell must resolve to an `anatomical_entities` row so that a map selection and a RAG citation point at the same WormAtlas page.

- **Logged by:** Claude (drafted 2026-11-16, revised 2026-11-20) — prototype rules approved by Chris Crocker, 2026-11-16; production adoption, source wording and permission pending.

---

### Decision: Per-Cell Information Is Shown in Three Levels — Summary, "About" Tab, and a Full Profile Page; No Pop-Ups — PENDING (prototype built, awaiting team sign-off)

- **Status:** PENDING. Chris Crocker approved building levels 1 and 2 as a prototype on 2026-11-16 (Version 12). The pattern is not final until Chris Crocker, David Hall and Nate Schroeder sign off and the Full profile page exists.
- **Date drafted:** 2026-11-16 (revised 2026-11-20)
- **Relates to:** Neuron and Multi-Member Cell Classes Are cell-group Entities; RAG Search Is a Primary Deliverable; RAG AI Assistant Scope and Guardrails (every answer cites a WormAtlas page); Hierarchical Clean URLs; WCAG 2.1 AA; Mobile-First; conventions.md → Cell Description Writing Standard

#### Context
Each cell has far more information than a dense map page can hold. The legacy ADAL/ADAR page lists type, connectivity links (MoW, WormWiring, Nemanode, WormBase), lineage, location, description, neurotransmitter/neuropeptide, innexin expression, receptor expression and function, plus one JPG per cell. A pop-up per cell and an individual page per cell were both considered.

#### Decision
1. **Level 1, always visible (side panel):** name, type, group, synapse counts, a one-sentence summary, and short chips for the main neurotransmitters. A transmitter that the source marks as uncertain is shown with a qualifier (the prototype shows "FLP-8 (possible)").
2. **Level 2, one click (an "About" tab beside Sends / Receives / Gap links):** image, then collapsible sections (native `<details>`) for Description, Location, Lineage, Neurotransmitter/neuropeptide, Innexin expression, Receptor expression, Function, and Connectivity and other databases, each with its in-text citations. Description is open by default; "Expand all" is available. The tab appears only for cells that have information.
3. **Level 3, "Full profile" link:** goes to that cell's own WormAtlas page (full text, images, every external link, complete reference list). Until the page exists the prototype shows "Full profile page: coming soon" as plain text, not a link.
4. **Pop-ups and modals: REJECTED.** They cover the map, need extra keyboard and screen-reader handling, work poorly on phones, and give the RAG assistant no URL to cite.
5. **No cell text embedded in the explorer in production.** The explorer fetches each cell's summary and About content from the database (REST endpoint under /api/v1/). The prototype embeds the ADA text for demonstration only.
6. **Class versus cell.** Shared text (the ADA description) belongs on the class record; ADAL and ADAR carry only individual content (image, lineage, WBbt id). The About tab states which class the cell belongs to.
7. **Images.** The legacy JPGs are placeholders. Their SVG replacements face the head to the left (matching the body model), use real text labels, carry alt text, and do not rely on colour alone (neuron red on pharynx green).
8. **Transmitter content is checked before it is shown.** Any transmitter or neuropeptide chip must agree with key_facts.md → Verified Neurotransmitter Corrections (currently IL2, AVE, RMD, ASJ, DVA), which override imported data. The ADA text in the prototype is legacy WormAtlas text; ADA is not on the completed list of 70 enhanced descriptions, so it has not been checked against that list.

#### Conflict to resolve — the description standard
conventions.md → Cell Description Writing Standard requires each description to be ONE prose paragraph with no headers or lists, and that paragraph already carries lineage, neurotransmitters, receptors, innexins and citations. The About tab shows the same facts as separate sections. Keeping the facts in both places by hand would create drift (the ADAR laterality error is that failure already). Open choice, recommendation only: (a) the description stays the retrieval text and the sections are extracted from it by script and reviewed by an editor, with a check that flags disagreement; (b) the structured fields become the source and the description is validated against them; (c) both maintained by hand (not recommended). See the neuron_details entry below.

#### Prototype items to confirm
- The one-sentence ADA summary was written by Claude from the description; an editor must confirm or replace it.
- WormWiring links: only the two URL patterns were supplied (`...neuronMaps/?cell=ADAL&sex=1&db=N2U` and `...sex=-1&db=N930`). The prototype assumes the "h" labels (ADALh, ADARh) use the first and the "m" labels use the second. Confirm, and confirm the pattern holds for every cell.
- WormBase IDs are shown as text; no URL pattern was supplied. The IDs (ADA WBbt:0006811, ADAL WBbt:0004013, ADAR WBbt:0004011) are as pasted from the legacy page, not re-verified in the Ontology Browser.
- Lineage is shown exactly as pasted ("AB plapaaaapp, AB prapaaaapp") with no left/right assignment. Do not drop lineage when descriptions are rewritten (key_facts.md guardrail).
- Only in-text citations are shown; the reference list is not built.

#### Downstream RAG impact
Positive if built as above: the Full profile page is a stable, citable URL for every answer about a cell, and the summary, About sections and chips give the assistant clean fields ("which neurons use glutamate?", "which innexins does ADA express?"). A pop-up would have left nothing to cite. The risk is drift between the description and the fields (see the conflict above).

- **Logged by:** Claude (drafted 2026-11-16, revised 2026-11-20) — prototype approved by Chris Crocker, 2026-11-16; final sign-off pending.

---

### Decision: Neuron-Specific Fields Need a One-to-One `neuron_details` Table (Proposed) — PENDING

- **Status:** PENDING — a recommendation, not a decision. It must be decided before any neuron neurotransmitter, innexin or receptor data is imported as structured fields.
- **Date drafted:** 2026-11-16 (revised 2026-11-20)
- **Relates to:** Unified Entities Table (its exception path); Neuron and Multi-Member Cell Classes Are cell-group Entities; cell_lineage Table; references and article_citations Tables; RAG Readiness Standard for Entities; conventions.md → Cell Description Writing Standard; key_facts.md (lineage lives only in descriptions)

#### Context
The legacy neuron page carries fields that `anatomical_entities` has no column for: neurotransmitter, neuropeptide, innexin expression, receptor expression, connectivity links to MoW / WormWiring / Nemanode, and lineage, each with citations. The Unified Entities Table decision allows a separate one-to-one details table once more than five or six columns apply to only one entity type. This is that case.

Facts checked 2026-11-20 against the project's Entities.csv (634 rows): there is no `ADA` row (nor `ASE` or `AVA`), although the cell-group rule says classes get their own record; ADAL and ADAR exist as `cell` rows with 33-word WormFindr-style descriptions, and ADAR's still says "located to the left of the terminal bulb" (the copied-laterality error recorded in the cell-group decision); 141 rows have descriptions of 150 words or more, all with status `review`, which is consistent with the March 2026 enhanced descriptions being in the Sheet (not compared to the list of 70).

#### Recommendation (not yet decided)
1. Create a `neuron_details` table, one row per neuron or neuron class, joined one-to-one to `anatomical_entities` on `entity_id`. Rejected alternatives: more sparse columns on `anatomical_entities` (breaks the exception-path threshold) and a generic key-value table (weak for RAG filtering).
2. Fields: neurotransmitter, neuropeptide, innexin expression, receptor expression, external database identifiers and links (MoW, WormWiring, Nemanode), and per-field citations linked to the `references` table. Neuron type and function stay on `anatomical_entities`.
3. Class-level fields live on the `cell-group` class record (ADA). Member records (ADAL, ADAR) hold only individual content. The missing class rows (ADA, ASE, AVA and others) are created under the existing cell-group rule, with class-level WBbt ids looked up individually.
4. Lineage must not be dropped. Until `cell_lineage` is populated, lineage stays in the description text per the key_facts.md guardrail.
5. Decide the source of truth against the description paragraph (see the conflict in the previous entry) before any extraction script is written.
6. The seven references cited in the ADA text (Loer and Rand 2022; Janssen et al. 2009; Li and Kim 2008; Lee et al. 1999; Altun et al. 2009; Bhattacharya et al. 2019; Sohn et al. 2011) need records in `references` with ref_ids following the Author+Year convention. The ids are to be assigned, not guessed. key_facts.md does not list a built `references` table; confirm it exists in the database first.

#### Questions for the team
- Does David Hall and Nate Schroeder agree with the one-to-one table?
- Are neurotransmitter and innexin values controlled vocabularies (lookup tables, as for media_type) or free text? A lookup lets the assistant filter by transmitter.
- Which is the source of truth: the description paragraph or the structured fields?

#### Downstream RAG impact
High. Each field is something researchers ask about. Without a structured home they stay buried in prose and the assistant cannot filter or cite them reliably. A decision is needed before ingestion.

- **Logged by:** Claude (drafted 2026-11-16, revised 2026-11-20) — recommendation only; pending Chris Crocker, David Hall and Nate Schroeder.

---

### Decision: Synaptic Connections Need a Home — a `connections` Table With a Dataset Version (Proposed) — PENDING

- **Status:** PENDING — a recommendation. It resolves the question the PhaTABLE 1 decision left open ("whether `connected_to` or a new relationship type carries synaptic input, and how footnote sources are recorded") for the connectome as a whole.
- **Date drafted:** 2026-11-20
- **Relates to:** PhaTABLE 1 Is Delivered as a Native HTML Table; Synaptic Input Not Modelled as Relationships Yet; Open Question 6 (RAG architecture pattern); Unified Entities Table; references and article_citations Tables; Entity Data Pipeline

#### Context
The explorer holds 6,312 weighted, directed connections between 473 cells (4,869 chemical, 1,443 gap junction; weights 1 to 244; 55 self-loops). The Relationships tab uses only `part_of` and `adjacent_to`, has no database table (bugs.md, 2026-10: "the database has no relationships table"), and is edited by hand in a Sheet. A directed, weighted, typed, dataset-specific connection does not fit that model, and 6,312 rows are not hand-edited.

#### Recommendation (not yet decided)
1. A `connections` table: source cell, target cell, connection type (chemical or electrical), weight (number of synapses), and a `dataset_id`. Cells are referenced by WormAtlas `entity_id`, not by the explorer's own names (see the mapping numbers in key_facts.md).
2. A `connectome_datasets` lookup table (the media_types pattern): name, species, sex, developmental stage, source citation, version, licence note, and date acquired. The dataset version is part of every connection from the start, so that male, dauer or other datasets can be added later without a schema change.
3. The data are loaded from the source files by a script (re-runnable, one transaction per dataset), never typed into the Sheet. The Sheet stays the source of truth for entity data only.
4. Connection questions ("what does AVA synapse onto?") are structured lookups, not embedding searches. This is the case for the query router in Open Question 6: factual connectivity goes to the database, explanatory questions go to RAG, and every answer still cites a WormAtlas page.
5. Permission and provenance (Open Question 17) are settled before any connectome data is loaded into any WormAtlas database.

#### Downstream RAG impact
High. It decides whether the assistant can answer connectivity questions exactly instead of from prose, and it affects the router design.

- **Logged by:** Claude (drafted 2026-11-20) — recommendation only; pending Chris Crocker, David Hall and Nate Schroeder.

---

### Decision: Are Neuron and Cell Illustrations Figures? (Proposed) — PENDING

- **Status:** PENDING — a question that must be answered before the SVG redraws are made, because the Figure Identifiers Are Permanent rule means an ID cannot be changed once assigned.
- **Date drafted:** 2026-11-20
- **Relates to:** Figure Identifier Format; Figure Identifiers Are Permanent; Figure Crosswalk v1.1; Figure Type Axes Split; Legacy Figure-ID Alias Mechanism; Standardized Figure Metadata Structure

#### Context
Each neuron page on the legacy site carries a JPG (for example ADAL and ADAR), to be redrawn as SVG. Crosswalk v1.1 has no row that mentions ADA, a neuron page or the connectome (checked 2026-11-20 by searching the Master List); its rows come from the live-site figure inventory. How neuron-page images were treated in that inventory was not checked, so they appear to sit outside the 695 catalogued figure rows.

#### Recommendation (not yet decided)
Treat the redrawn neuron illustrations as `diagram` figures so they get a permanent ID, panel metadata, an `ai_summary` and alt text like any other figure, with the crosswalk changed only by a new version and logged reason (the ID-freeze rule). The alternative is to treat them as page assets outside the figure catalogue, which gives them no `ai_summary` and no retrieval surface. Decide before the first SVG is made. If they are figures, the ID needs a section token from the ratified vocabulary (not invented here).

#### Downstream RAG impact
Medium. A catalogued figure is retrievable and citable; an uncatalogued image is not.

- **Logged by:** Claude (drafted 2026-11-20) — question for Chris Crocker, David Hall and Nate Schroeder.

---

### Decision: Connectome Explorer Work Is Phased, With a Go/No-Go Gate Before Any Production Build — PENDING

- **Status:** PENDING — proposed 2026-11-20 after the team responded to the prototype with ideas. It becomes DECIDED when Chris Crocker, David Hall and Nate Schroeder agree the gate and the time limit.
- **Date drafted:** 2026-11-20
- **Relates to:** RAG Search Is a Primary Deliverable; Phased RAG Implementation; 9-Month Project Deadline; WCAG 2.1 AA Compliance Is Non-Negotiable; Custom PHP/MySQL CMS Only

#### Context
The explorer began as a free-time prototype and the team is now suggesting improvements. The RAG assistant is the primary deliverable with a 9-month deadline, so the explorer must not displace it. The prototype is one 500 KB file with the data and text embedded in the page, which cannot keep absorbing features.

#### Proposed phases
0. **Triage and gate.** One backlog of team ideas (who asked, why, size). A yes or no from David Hall and Nate Schroeder on whether the explorer belongs in the plan, with a time limit and a definition of done. Settle Open Questions 14 to 17 (source wording, name, go/no-go, permission).
1. **Data foundations (no screens).** Decide Open Questions 18 to 20. Build the graph-to-entity mapping. Create the missing neuron class rows. Collect and review descriptions, transmitters and references. Record the dataset provenance.
2. **Explorer features, still in the prototype.** Keyboard and screen-reader access to the map, a table and CSV/JSON alternative, a mobile layout, a pause control and reduced-motion support for any animation, then new features the team asked for.
3. **Production build.** A PHP page and REST endpoints under /api/v1/, data from the database, CSS and JS in external files, self-hosted fonts, per-cell profile pages, SVG neuron images, built mobile-first and tested against ACCESSIBILITY_CHECKLIST.md.
4. **RAG link, guided stories, launch.** Connect the explorer and the assistant, add guided stories, then dev, then production with Greg Parks.

#### Working rules
- One phase per chat in the Claude Project. Each chat starts by reading connectome-explorer-handoff.md, decisions.md and the other notes files, and ends with the log entries drafted.
- Only one chat at a time edits the Artifact (two chats publishing to the same link overwrite each other).
- Phases 1 and 2 can overlap because one is documents and database work and the other is the prototype.
- Nothing from the prototype is committed to the public repository until Open Question 17 is settled.

#### Downstream RAG impact
Protects the primary deliverable by capping the explorer's scope, and ensures that cell data enters the database once, in the shape the assistant needs.

- **Logged by:** Claude (drafted 2026-11-20) — proposal; pending Chris Crocker, David Hall and Nate Schroeder.

## URL STRUCTURE

### Decision: Hierarchical Clean URLs — DECIDED
- URL pattern: /species/sex/system/subsystem
- Example: /c-elegans/hermaphrodite/alimentary/intestine
- Database-driven routing — no static file extensions in URLs
- Old URLs must redirect to new pattern (301 redirects)
- Logged: Project start

Decision: Figure Section URL Taxonomy Adjustments — DECIDED
Extends the /species/sex/system/subsystem pattern for non-anatomical and cross-form cases:
"General Description" is a pseudo-system slug: /c-elegans/hermaphrodite/general-description (the figure-ID token stays Intro)
Dauer sub-topics are its subsystems: /dauer/general-description/genetics, /…/general-description/other-species
Hypodermis is normalized under Epithelial for ALL stages, including aging (/aging/epithelial/hypodermis); the legacy aging chaptering (Hypodermis as its own chapter) is corrected
Subcellular & Pericellular Structures uses the system slug subcellular-pericellular
Generic subsections (Introduction / Overview / Anatomy / General Description) collapse to a single overview subsystem per system — EXCEPT dauer "Anatomy" and dauer "Neuroanatomy", which are separate subjects and keep their own subsystem slugs
Logged: September 2026 — team-agreed

---

## ACCESSIBILITY & RESPONSIVENESS

### Decision: WCAG 2.1 AA Compliance Is Non-Negotiable — DECIDED
- Every feature must meet WCAG 2.1 AA standards
- No exceptions, no deferrals
- Lighthouse score target: 90+ on all pages
- Logged: Project start

### Decision: Mobile-First Development — DECIDED
- All templates designed mobile-first, then scaled up
- Known issue: navbar dropdown menus overflow on small screens — must fix
- Logged: Project start

---

## SCIENTIFIC DATA INTEGRITY

### Decision: WormBase IDs Are the Canonical Identifier — DECIDED
- Every anatomical entity, gene, and protein must be linked to its WormBase ID
- WBbt IDs for anatomy terms, WBGene IDs for genes
- Never invent or assume a WormBase ID — look it up or flag it as missing
- Logged: Project start

### Decision: entity_id Construction for Non-Cell Entities — Glossary Anchor Slug — DECIDED

- **Status:** DECIDED — signed off by Chris Crocker
- **Date drafted:** July 2026
- **Date decided:** July 2026
- **Relates to:** Glossary Entity Backfill Runs in Parallel with Figure
  Cataloguing; Stub Entity Records Permitted for Glossary Backfill;
  Entity Data Pipeline; WormBase IDs Are the Canonical Identifier

#### Context
Cells have always had an obvious entity_id: the cell name itself
(int1DL), matched to the spreadsheet exactly (conventions.md →
Scientific Content Conventions). Non-cell entities — the structures,
processes, tissues, and other terms created during the glossary
backfill — had no defined entity_id convention. The
PENDING-[descriptive-name] placeholder (conventions.md → Figure
Metadata Conventions) is a temporary stand-in, not a real entity_id,
and does not define one. This entry defines the real convention.

#### Decision
The entity_id for a non-cell entity created during the glossary backfill
is the term's existing HTML anchor slug on the wormatlas.org glossary
page — the value inside `<a name="...">` on that term's row.

Examples (from Glossary A):
- Adherens junction → `adherensjunction`
- Axoneme        → `axoneme`
- A band         → `aband`
- Axon guidance  → `axonguidance`

#### Scope
- This convention governs entity_id construction for NON-CELL entities
  only. Cells retain their existing convention (entity_id = cell name,
  e.g. int1DL) unchanged.
- The anchor slug becomes the value written into the spreadsheet's
  entity_id column, so conventions.md's "entity IDs match the
  spreadsheet exactly" rule is preserved — the spreadsheet value simply
  is the anchor.

#### Clarifications (must be applied)

1. Malformed anchors are flagged, not blindly used. Some anchors carry
   typos or inconsistent casing — e.g. the AC/VU decision row on
   Glossary A has the anchor `ACVUdecison` (misspelled). Rule: use the
   anchor exactly as written by default, but the inventory pass (see
   Glossary Backfill decision, step 1) flags any anchor that appears
   malformed for editor review. Where a malformed anchor is corrected,
   the editor records a deliberate, reviewed slug in the inventory — the
   correction is documented, never silently auto-generated. A typo must
   not be baked into a permanent join key.

2. PENDING- placeholders resolve to the anchor, not the placeholder
   name. When a PENDING- value is replaced with a real entity_id
   (backfill sequence step 4), the replacement comes from the term's
   glossary anchor, NOT by de-hyphenating the placeholder. Example:
   PENDING-gut-granules resolves to the gut granules anchor (e.g.
   `gutgranules`), not to `gut-granules`. Do not guess the real id from
   the placeholder text.

3. Anchors are unique per page only — cross-page collisions must be
   caught. entity_id must be globally unique because it is the join key
   used by figure_entities, entity_mentions, and cell_lineage. Glossary
   anchors are only guaranteed unique within a single letter page. The
   parse script must check for the same anchor appearing on two
   different pages and flag any collision for resolution before records
   are created.

#### Casing note
Anchor slugs are lowercase with spaces removed (`adherensjunction`),
which differs from cell entity_ids, which preserve mixed-case cell names
(int1DL). This difference is intentional and acceptable — entity_id only
needs to be unique and stable, and the two entity classes never share
ids. Do not "normalize" casing across entity types; doing so would break
existing joins on cell records.

#### Downstream RAG impact
entity_id is the permanent key every retrieval join lands on. Fixing the
convention before mass record creation means figure_entities,
entity_mentions, and cell_lineage all point at stable values from day
one. A convention chosen after hundreds of records exist would require
rewriting every join.

#### Documentation note — July 2026 (GLOSSARY.md reconciled)
GLOSSARY.md was cross-checked against the glossary-backfill work and
updated so the terminology file stays current:
- Added Technical Terms entries for "glossary anchor (anchor slug)",
  "entity_id", and "stub (stub record)", plus the "PENDING-" placeholder
  convention.
- Added a note distinguishing GLOSSARY.md (this project's internal
  terminology file) from the wormatlas.org public glossary (the backfill
  source), since both are informally called "the glossary".
- Verified already-consistent, no change needed: the developmental_stage
  value list (embryo / L1–L4 / dauer / adult / all) and the Entity Types
  table already match the Extended Entity Type ENUM.
Relates to: Stub Entity Records Permitted for Glossary Backfill; Glossary
Entity Backfill Runs in Parallel with Figure Cataloguing.

- **Logged by:** Claude (drafted) — signed off by Chris Crocker, July 2026.

### Decision: Organism Entities — Species-Level Modeling and entity_id Construction — DECIDED

- **Status:** DECIDED — signed off by Chris Crocker; David Hall's scientific
  concurrence on the species-level model obtained.
- **Date drafted:** September 2026
- **Date decided:** September 2026
- **Relates to:** Standardized Figure Metadata Structure; Species and Taxonomy
  Use NCBI Taxon IDs; entity_id Construction for Non-Cell Entities — Glossary
  Anchor Slug; anatomical_entities Table Schema; cell-group Added as Entity
  Type; Figure Cataloguing Begins Immediately

#### Context
Cataloguing IntroFIG1 (Introduction chapter, "Anatomy of an adult
hermaphrodite") surfaced the first figure whose subject is the whole animal
rather than a specific organ. No organism entity existed in the tab, and
entity_id construction for organism-type entities was undefined by any prior
rule (cells use the cell name; glossary-backfilled non-cell entities use the
glossary anchor slug; cell-group classes use the class name; figure-surfaced
Type A structures use PENDING-). An interim placeholder
(PENDING-celegans-adult-hermaphrodite) was used to avoid blocking cataloguing.

#### Decision
1. A whole-animal subject is modeled as a single **species-level `organism`
   entity** — one record per species. `organism` is an already-permitted
   entity_type ENUM value that previously had zero records; this is the first.
2. Stage and sex are **not** encoded in the entity or its id. They live in the
   record's `developmental_stage` / `sex` columns (`all` / `both` for a
   species-level record) and, for any given figure, on that figure row's
   `specimen_stage` / `specimen_sex` fields.
3. **entity_id for an `organism` entity = the project's established species
   slug** — the exact value already used in the `species` column and the
   `data-species` attribute: `c-elegans`, `p-pacificus`, `s-stercoralis`.
   `taxon_id` (NCBITaxon:...) remains the canonical machine identifier.
4. First record to create (see key_facts.md → Known Data Gaps):
   entity_id `c-elegans`, entity_name "Caenorhabditis elegans", common_name
   "C. elegans", entity_type `organism`, parent_entity_id NULL,
   species `c-elegans`, taxon_id `NCBITaxon:6239`, developmental_stage `all`,
   sex `both`, status `draft`. wormbase_id looked up in the Ontology Browser;
   NULL if no organism-level term exists — never invented.

#### Rationale
- **Consistency.** The organism entity's `entity_id` equals its own `species`
  column value — the record literally is the species. No third species spelling
  enters the system (a full binomial like `caenorhabditis-elegans` would
  mismatch the `species` column, which already holds `c-elegans` on 608 rows).
- **Free alignment with `data-species`.** Because `entity_id` == the
  `data-species` slug, a content page's `data-species="c-elegans"` links to the
  organism entity with zero translation — a direct RAG/join benefit that gives
  Introduction overview figures a stable whole-animal retrieval anchor.
- **Deterministic and multi-species-ready.** The slug format is already defined
  project-wide (`c-elegans/p-pacificus/etc`); new species follow mechanically.
- **Global uniqueness holds.** No existing entity_id equals a species slug
  (cells are mixed-case like int1DL; groups are hyphenated like int-ring-1).

#### Collision note
The slug abbreviates the genus to one letter (`c-` = *Caenorhabditis*), which
carries a low, theoretical cross-genus collision risk in a large multi-species
future (another `C.`-genus species sharing the same epithet). The project
already accepted this abbreviation for the `species` column, so organism ids
inherit that policy — no new risk is introduced. Any real collision is resolved
at the species-slug level (in the `species` column and here together), not by
special-casing organism ids.

#### Downstream RAG impact
entity_id is the permanent key every retrieval join lands on. Fixing the
organism rule before the first organism record is created means figure_entities
(and later entity_mentions) point at a stable value from day one.

- **Logged by:** Claude (drafted) — signed off by Chris Crocker (David Hall
  concurring on the species-level model), September 2026.

### Decision: Nerve Ring entity_id Is the Descriptive Hyphenated Form `nerve-ring` — DECIDED

### Decision: Arcade Cells Are Modelled as cell-group Entities — `arcade-cells`, `anterior-arcade`, `posterior-arcade` — DECIDED

- **Status:** DECIDED by Chris Crocker, 2026-10-30. Hall/Schroeder confirmation of the `cell-group` classification still to be recorded. The 3 anterior plus 6 posterior cell count was supplied by Chris Crocker (from Nate Schroeder's material) on 2026-10-30.
- **Date drafted / decided:** 2026-10-30
- **Relates to:** Neuron and Multi-Member Cell Classes Are cell-group Entities; Cell-Group Membership via part_of; parent_entity_id Reserved for Single Structural Parent; Aug 2026 Containment Model Affirmed (descriptive hyphenated ids for int-ring-1, intestinal-rectal-valve, rectal-gland); Nerve Ring entity_id Is the Descriptive Hyphenated Form; Region and Landmark Labels in Figures Are Not Entities

 ### Decision: Qualified Lumens Are Separate Structures; Placeholders Name the Organ — DECIDED

    - **Status:** DECIDED by Chris Crocker, 2026-12-16, on David Hall's answer of 2026-12-16 to the lumen email of 2026-12-15. [Confirm sign-off.]
    - **Date drafted / decided:** 2026-12-16
    - **Relates to:** Glossary Entity Backfill Runs in Parallel with Figure Cataloguing; entity_id Construction for Non-Cell Entities — Glossary Anchor Slug; Region and Landmark Labels in Figures Are Not Entities; conventions.md → Figure Metadata Conventions (Type A placeholders)

    #### Context
    Figure cataloguing used two lumen placeholders: the generic PENDING-lumen (CeRectFIG1 panel B, from Rectum cataloguing) and PENDING-pharyngeal-lumen (CePhaFIG7 onward, now in six Pharynx figures). Since CePhaFIG7 the notes carried an open question: is PENDING-pharyngeal-lumen a near-duplicate of PENDING-lumen? David Hall answered (2026-12-16): "lumen" alone is a generic term for the inside space of a tubular system, but an identifying adjective, such as "intestinal lumen", makes it a particular class of structure with its own features. Each qualified lumen is a separate anatomical structure.

    #### Decision
    1. Each qualified lumen (pharyngeal, intestinal, rectal, excretory canal and any other) is its own entity. On backfill each becomes its own `structure` row with its own WBbt lookup (never shared, never inferred; NULL only if none exists).
    2. Figure placeholders name the organ: PENDING-[organ]-lumen (for example PENDING-pharyngeal-lumen). A bare PENDING-lumen is not used for new rows.
    3. PENDING-pharyngeal-lumen is not a duplicate of PENDING-lumen. It stays as is.
    4. The existing generic PENDING-lumen (one row, CeRectFIG1 panel B) is to be renamed to the qualified placeholder for the lumen that panel shows, once Chris Crocker confirms which lumen it is. Retired placeholder names are not reused.
    5. As with other placeholders, a PENDING- value resolves on backfill to the term's glossary anchor (or a recorded decision), not to a de-hyphenated form of the placeholder.

    #### Downstream RAG impact
    A query for "pharyngeal lumen" or "intestinal lumen" will reach a specific record with its own description, instead of a generic lumen record that mixes features of different organs. Figures that show a lumen are linked to the correct organ-specific structure.

    - **Logged by:** Claude (drafted 2026-12-16) — decided by Chris Crocker on David Hall's answer; sign-off to confirm.

#### Context
CePhaFIG9 (legacy PhaFIG 4E-I) labels "Arcade cells" (panel C), "Ant. arcade" and "Post. arcade" (panel D) and "Arcade" (panel E). The Entities tab had no arcade rows. There are nine arcade cells: three anterior (arc ant DL, arc ant DR, arc ant V) and six posterior (arc post D, DL, DR, V, VL, VR). The two rings were first described as "structures"; the figure labels name fixed sets of named cells, so they are modelled as cell-groups.

#### Decision
1. Nine `cell` entities, entity_id = the cell name exactly as written, with spaces (arc ant DL, arc ant DR, arc ant V, arc post D, arc post DL, arc post DR, arc post V, arc post VL, arc post VR), each with its own WBbt id as supplied by Chris Crocker (see key_facts.md). Spaces are allowed in cell ids (precedent: "Ant DTC", "mu anal").
2. Three `cell-group` entities with descriptive hyphenated ids (the int-ring-1 / intestinal-rectal-valve pattern, not the nomenclatural class-name form): `anterior-arcade` (3 cells), `posterior-arcade` (6 cells) and `arcade-cells` (the two rings, 9 cells).
3. Membership is `part_of` (Relationships tab): each cell part_of its ring (rel-030 to rel-038); each ring part_of `arcade-cells` (rel-039, rel-040). Cells are not also linked directly to `arcade-cells` (non-redundant, per the Aug 2026 containment decision).
4. `parent_entity_id` = `alimentary-system` for all twelve rows (the single structural parent, as for the valve and gland groups).
5. The three groups carry no wormbase_id yet. Class-level WBbt lookups are owed (never inferred from members).
6. Figure rows use the real ids. No PENDING- placeholder was introduced for the arcade.

#### Downstream RAG impact
A query on a single cell resolves to a `cell`, a query on "anterior arcade" or "arcade cells" resolves to a group record, and "what is arc post V part of" and "what contains arc post V" return different, correct answers.

- **Logged by:** Claude (drafted) — decided by Chris Crocker, 2026-10-30; Hall/Schroeder confirmation pending.

- **Status:** DECIDED by Chris Crocker, 2026-10-26. Hall/Schroeder confirmation of the `structure` classification and the id `nerve-ring` received (reported by Chris Crocker, 2026-10-27).
- **Date drafted / decided:** 2026-10-26
- **Relates to:** entity_id Construction for Non-Cell Entities — Glossary Anchor Slug; Glossary Entity Backfill Runs in Parallel with Figure Cataloguing; Aug 2026 Containment Model Affirmed (descriptive hyphenated ids for int-ring-1, intestinal-rectal-valve, rectal-gland); Extended Entity Type ENUM

#### Context
CePhaFIG8 panel A labels the nerve ring ("NR"). The Entities tab had no row for it and the wormatlas.org glossary has no standard anchor for it (confirmed by Chris Crocker). Under "entity_id Construction for Non-Cell Entities — Glossary Anchor Slug", a non-cell entity's id is its glossary anchor slug, and a PENDING- placeholder resolves to the anchor, not to a de-hyphenated placeholder. With no anchor, PENDING-nerve-ring had no route to a real id.

#### Conflict declared
This departs from the anchor-slug rule for this one entity. It is logged here rather than applied silently.

#### Decision
1. entity_id is `nerve-ring` (lowercase, hyphenated, no spaces), the same descriptive form already used for int-ring-1, intestinal-rectal-valve and rectal-gland.
2. entity_type is `structure`. This is the first `structure` record in the table.
3. wormbase_id is WBbt:0006749, looked up by Chris Crocker in the WormBase Ontology Browser (2026-10-26) and recorded as supplied. wormbase_url follows the standard anatomy-term pattern.
4. parent_entity_id is left NULL. No nervous-system entity exists yet, and none is invented. Revisit when one is created.
5. The row is a draft (status=draft). It is not RAG-ready until description, function, synonyms, primary_figures and validation meet the RAG Readiness Standard.
6. Scope: this entity only. The anchor-slug rule still governs other non-cell entities, and other figure-surfaced structures with no anchor continue to use PENDING-[descriptive-name].
7. Permanence: if a wormatlas.org glossary anchor is ever created for the nerve ring, the entity_id stays `nerve-ring` (entity_ids are permanent join keys). The anchor may be recorded as a synonym.

#### Downstream RAG impact
The nerve ring is one of the most-queried structures for the nervous-system-first RAG phase and will be labeled in many figures. A stable real id now means figure_entities rows point at one permanent key from the first figure, instead of a placeholder that every figure would need rewriting later. It also removes one PENDING- value that would block the deferred figure_entities foreign key.

- **Logged by:** Claude (drafted) — decided by Chris Crocker, 2026-10-26; Hall/Schroeder confirmation received 2026-10-27.

### Decision: Region and Landmark Labels in Figures Are Not Entities — No Row, No PENDING- Placeholder — DECIDED

- **Status:** DECIDED by Chris Crocker, 2026-10-26. Hall/Schroeder confirmation still to be recorded.
- **Date drafted / decided:** 2026-10-26
- **Relates to:** Pharyngeal pm4, pm5, and mc3 Modeled as cell-group Parents Over Member Cells (its note that pharyngeal regions such as metacorpus, isthmus and terminal bulb are not entities); Glossary Entity Backfill Runs in Parallel with Figure Cataloguing; conventions.md → Figure Metadata Conventions (Type A / Type B, "N/A is never an entity_id")

#### Context
CePhaFIG8 panel B labels "Anterior bulb" and "Posterior bulb". These were first entered as PENDING-anterior-bulb and PENDING-posterior-bulb. They name physiological landmarks of the pharynx, not anatomical entities.

#### Conflict declared
conventions.md and the cataloguing template v2.1 say that a structure visible in a panel must have a Type A or Type B entity_id and must never be N/A. This decision narrows that rule: it applies to entities, not to region or landmark labels.

#### Decision
1. A label that only names a region or landmark of a larger structure (for example the anterior bulb or posterior bulb of the pharynx) gets no Entities-tab row and no PENDING- placeholder, and no figure_entities row.
2. The label is still recorded as text. It stays in the panel's description_in_figure and ai_summary so that text search can find the panel.
3. Whether a label is a landmark or an entity is an editor judgment. When unsure, ask. This decision does not cover named structures such as the buccal cavity, grinder or sieve, which keep their placeholders.
4. Follow-on: add one sentence to conventions.md and to FIGURE_CATALOGING_PROMPT_TEMPLATE.md stating this exception, in the same pass and keeping the repo and project-knowledge template copies identical (the template's own maintenance rule).

#### Downstream RAG impact
Landmark terms stay searchable through panel text, and the entity index stays limited to things that can have their own description, WBbt id and relationships. It also avoids creating two placeholders that could never resolve to a glossary anchor.

- **Logged by:** Claude (drafted) — decided by Chris Crocker, 2026-10-26; Hall/Schroeder confirmation pending.

### Decision: Species and Taxonomy Use NCBI Taxon IDs — DECIDED
- C. elegans: NCBITaxon:6239
- P. pacificus: NCBITaxon:54126
- S. stercoralis: NCBITaxon:34506
- All entity records must include taxon_id
- Logged: Project start

### Decision: All Data Must Remain Freely Accessible — DECIDED
- WormAtlas is an open-access platform
- No paywalls, no login requirements for research content
- Authentication is for CMS editing only, never for content viewing
- Logged: Project start

---

## SECURITY

### Decision: Secrets Management — DECIDED
- No API keys, passwords, or secrets ever committed to the repository
- All secrets stored in environment variables
- All user inputs validated and sanitized server-side
- CORS policy explicitly configured — no wildcard * in production
- Logged: January 2026

---

## TIMELINE

### Decision: 9-Month Project Deadline — DECIDED
- All primary deliverables (CMS + RAG search) must be complete within 9 months
- Project spearheaded by Chris Crocker
- Logged: Project start

---

### Decision: Git Hosting Platform — GitHub — DECIDED

- **Status:** DECIDED
- **Date logged:** July 2026

#### Decision
GitHub (github.com) is the version control and code hosting platform
for the WormAtlas redevelopment project.

- Repository: https://github.com/chriscrocker79/wormatlas
- Visibility: Public
- Account: chriscrocker79

#### Rationale
- The bioinformatics and C. elegans research community uses GitHub
  as standard. WormBase and most related projects are hosted there.
  External collaborators will expect to find WormAtlas code on GitHub.
- Nate Schroeder are non-UofI affiliates. University
  of Illinois GitLab cannot reliably grant accounts to external
  collaborators, which ruled out university Git hosting.
- GitHub free plan covers all project needs with no maintenance
  burden on Greg Parks or university IT infrastructure.
- Public visibility was chosen after GitHub's free plan was found
  to not enforce branch protection rules on private repositories.
  Public code is consistent with WormAtlas's open-access mission.
  Credentials are protected by .gitignore regardless of visibility.
- GitLab.com: REJECTED — smaller community, higher complexity,
  no meaningful advantage for this stack and team size.
- University GitLab: REJECTED — cannot grant accounts to non-UofI
  team members including lab directors.

#### Repository structure
- `main` branch is protected via branch protection rule
- All work done on feature branches, merged via pull request
- Branch naming, commit message format, and merge rules are
  documented in conventions.md
- Required approvals set to 1 — solo developer self-approves
  pull requests before merging to main

#### Files committed in initial scaffold
- `.gitignore` — prevents secrets, credentials, ChromaDB data,
  and local config from ever being committed
- `README.md` — project overview, setup instructions, team list,
  Git workflow summary
- `.env.example` — safe template for environment variables
  (Voyage AI key, database credentials)
- `config/database.example.php` — safe template for database
  credentials
- `.vscode/extensions.json` — recommended VS Code extensions
  for all team members
- `docs/project_notes/` — all project knowledge files
  (decisions.md, bugs.md, key_facts.md, conventions.md,
  GLOSSARY.md, ACCESSIBILITY_CHECKLIST.md)

#### Security conventions established
- `config/database.php` is gitignored — never committed
- `.env` is gitignored — never committed
- `.sql` database dumps are gitignored — never committed
- All secrets live in environment variables only
- See conventions.md → Security section for full policy

#### Team access
- Chris Crocker: Owner (full access)
- David Hall: Read access (visibility into project progress)
- Nate Schroeder: Read access (visibility into project progress)
- Additional team members to be added as needed

#### Open questions resolved
- Open question #1 (Git hosting platform) is now DECIDED
  and can be removed from the Open Questions table

---

## OPEN QUESTIONS
These items need a decision but have not yet been discussed.
Each must be logged as a DECIDED entry before work begins on that area.

| # | Question | Priority | Notes |
|---|----------|----------|-------|
| 2 | Authentication approach for CMS login | High | Sessions? JWT? |
| 3 | Breakpoints for responsive design | Medium | Mobile / tablet / desktop values |
| 4 | Typography choices | Medium | Must render scientific notation and Latin names clearly |
| 5 | Color system | Medium | All combos must meet WCAG AA contrast ratios |
| 6 | RAG architecture pattern | High | Naive RAG vs Advanced RAG with re-ranking. Candidate approach: a query classifier that routes factual queries (exact cell name, WormBase ID lookups) to the structured MySQL database, and explanatory or conceptual queries ("how does X work", "what is the role of Y") to the RAG pipeline, with hybrid results combined for ambiguous queries. This is not a decision yet — log here when discussed with David Hall and Nate Schroeder. |
| 7 | Chunking strategy for RAG content | High | By section? By paragraph? Overlap? |
| 8 | Rate limiting on API and AI assistant | Medium | Prevent abuse |
| 9 | GDPR compliance approach | Medium | International academic audience |
| 10 | Expected traffic volume post-launch | Medium | Affects hosting and API cost planning |
| 12 | Is multilingual support required? | Low | |
| 13 | Accessibility testing tooling | Medium | axe-core confirmed candidate |
| 14 | Official source and attribution wording for the connectome explorer, and the version of the underlying data | Medium | Placeholder today: "Source: Scott Emmons; WormWiring.org". From Nate Schroeder and David Hall. |
| 15 | Final public name of the connectome explorer | Low | "Connectome Explorer" is a placeholder; "Worm Wiring" cannot be used. |
| 16 | Is the connectome explorer adopted as a production feature, with what time limit and definition of done? | High | Built outside the plan. Needs a Hall/Schroeder decision (see the phased-work entry). |
| 17 | May the connectome data, the Cytoscape layout and the body-model art be reused on WormAtlas, and may they go in the public repository? | High | Not yet checked. Blocks loading data into any WormAtlas database and committing the files. |
| 18 | `neuron_details` table: approve, set vocabularies for neurotransmitter and innexin, and choose the source of truth against the description paragraph | High | Blocks import of structured neuron data. |
| 19 | Where synaptic connections live: `connections` table with a `connectome_datasets` lookup? | High | Also feeds Open Question 6 (router). |
| 20 | Are redrawn neuron illustrations catalogued as figures (and with what section token)? | Medium | Decide before the first SVG is made; figure IDs are permanent. |