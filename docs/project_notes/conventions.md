# WormAtlas Coding Conventions

## How to Use This File
Before writing or reviewing any code, check this file. All code produced
for this project must follow these conventions. Consistency across a
9-month multi-person project depends on these rules being applied every
time without exception.

---

## GENERAL CODING PRINCIPLES

- Clarity over cleverness — code must be readable by someone unfamiliar
  with the codebase
- Every function does one thing only
- Name things clearly and explicitly — avoid abbreviations
- No dead code committed — remove it, never comment it out
- Fail loudly in development, gracefully in production
- No secrets, API keys, or credentials ever written into code files

---

## TERMINAL & COMMAND LINE

- Operating system: macOS
- Shell: zsh (Mac default since macOS Catalina)
- Preferred terminal: VS Code integrated terminal (View → Terminal)
- Always use python3, never python
- Always use pip3, never pip
- Always confirm working directory before running scripts using: pwd
- Always show the full Terminal command including which directory
  to be in before running it
- Never assume a Python package is installed — always show the
  pip3 install command first
- XAMPP install location on Mac: /Applications/XAMPP/
- XAMPP start via Terminal if needed:
  sudo /Applications/XAMPP/xamppfiles/xampp start
- Dev server path: /var/www/dev.wormatlas.org/html/
- Production server path: /var/www/wormatlas.org/html/

---

## GIT VERSION CONTROL

### Branch Naming
```
feature/short-description    → new functionality
fix/short-description        → bug fix
chore/short-description      → tooling or config changes
docs/short-description       → documentation only
a11y/short-description       → accessibility-specific fixes
rag/short-description        → AI/RAG pipeline work
```

### Commit Message Format
```
type(scope): short description (max 72 characters)

Optional: longer explanation of WHY, not what.
```

Types: feat, fix, docs, style, refactor, chore, a11y, rag

### Examples
```
feat(intestine-page): add entity markup to cell list
fix(wormbase-urls): correct missing IDs for 10 cells
a11y(nav): fix dropdown overflow on small screens
rag(embeddings): add ChromaDB indexing for nervous system cells
docs(decisions): log REST API decision
```

### Rules
- Never commit directly to main
- All work done on a branch, merged via pull request
- No console.log or debug print statements committed
- No API keys or secrets ever committed — use environment variables

---

## PHP

- File names: snake_case (e.g., database_connection.php)
- Function names: snake_case (e.g., get_entity_by_id())
- Class names: PascalCase (e.g., DatabaseConnection)
- All PHP files begin with <?php — no closing ?> tag at end of file
- All files begin with a standard header comment block:
  ```php
  <?php
  /**
   * [filename].php
   * [One line description of what this file does]
   *
   * Part of the WormAtlas CMS
   * wormatlas.org
   */
  ```
- Use prepared statements for all database queries — never
  concatenate user input directly into SQL
- No ORM layer — PHP prepared statements only
- Indentation: 4 spaces (not tabs)

---

## MYSQL / DATABASE

- The production database is MariaDB 10.5.29, not MySQL.
  MariaDB is a MySQL-compatible fork. All standard MySQL syntax,
  prepared statements, and data types work without modification.
  If a MySQL-specific feature is ever needed, verify MariaDB
  compatibility before using it. Do not assume parity for
  advanced or edge-case features.
- Table names: plural, lowercase, snake_case
  (e.g., anatomical_entities, article_figures)
- Primary keys: always named id, always INT AUTO_INCREMENT
- Foreign keys: [table_singular]_id (e.g., article_id, entity_id)
- Timestamps: use created_at and updated_at consistently
- updated_at always includes: ON UPDATE CURRENT_TIMESTAMP
- String fields: use VARCHAR for short strings, TEXT for long content,
  LONGTEXT for full article bodies
- Enums: use for fixed-value fields
  (e.g., status, entity_type, relationship_type)
- All tables must have indexes on frequently queried columns
- All foreign keys must have corresponding INDEX entries

---

## REST API

- All endpoints versioned: /api/v1/...
- All responses use this consistent envelope:
  ```json
  {
    "data": { },
    "meta": { "total": 100, "page": 1 },
    "error": null
  }
  ```
- Pagination required on all list endpoints — no unbounded queries
- HTTP status codes used correctly (200, 201, 400, 401, 404, 500)
- All error responses include:
  - message: human-readable explanation
  - code: machine-readable error identifier

---

## HTML

- All HTML must be semantically correct
- Use article, section, nav, header, footer appropriately
- Every image must have a descriptive alt attribute
  Exception: purely decorative images use alt=""
- All interactive elements must be keyboard-accessible
- Page-level metadata stored in data attributes on the main
  article element:
  ```html
  <article
    data-content-id="elegans-h-intestine"
    data-content-type="anatomical-handbook"
    data-species="c-elegans"
    data-sex="hermaphrodite"
    data-system="alimentary"
    data-subsystem="intestine">
  ```

---

## HTML DATA ATTRIBUTES (Entity Markup)

These attribute names are fixed — never invent alternatives:

- Entity identification: data-entity-id
- WormBase linking: data-wormbase-id
- Entity classification: data-entity-type
- Taxon identification: data-taxon-id
- Parent entity: data-parent

Example of correct entity markup:
```html
<span
  class="entity cell"
  data-entity-id="int1DL"
  data-wormbase-id="WBbt:0004361"
  data-entity-type="cell"
  data-taxon-id="NCBITaxon:6239"
  data-parent="int-ring-I">
  int1DL
</span>
```

---

## CSS

- Class names: kebab-case (e.g., .entity-card, .figure-legend)
- Entity classes follow the pattern: .entity.[type]
  (e.g., .entity.cell, .entity.gene, .entity.organ)
- No inline styles — all styles in external CSS files
- Mobile-first: write base styles for small screens,
  use min-width media queries to scale up
- CSS custom properties (variables) used for all colors and
  repeated values

---

## JAVASCRIPT

- Variable and function names: camelCase
- Constants: UPPER_SNAKE_CASE
- No inline JavaScript in HTML files — all JS in external files
- Use addEventListener, never inline onclick attributes in HTML

---

## PYTHON

- File names: snake_case (e.g., prepare_rag.py, validate_urls.py)
- Function names: snake_case
- Class names: PascalCase
- All scripts begin with a docstring explaining purpose and usage:
  ```python
  """
  [script_name].py
  [What this script does]

  Usage: python3 scripts/[script_name].py
  """
  ```
- All file paths use Python's pathlib.Path, not string concatenation
- All API keys loaded from environment variables, never hardcoded

## EMBEDDINGS (VOYAGE AI)

- Model name loaded from environment variable: VOYAGE_MODEL
  Never hardcode the model name string in any script
- API key loaded from environment variable: VOYAGE_API_KEY
- Always pass input_type explicitly — never omit it:
  - input_type="document" when embedding content for the index
  - input_type="query" when embedding a user search query
- All embedding calls wrapped in try/except — the API is external
  and must fail gracefully in production
- ChromaDB collection names follow the pattern:
  wormatlas_[system]_[model_slug]
  e.g. wormatlas_nervous_voyage35
- The re-indexing script (scripts/reindex_embeddings.py) is the
  single source of truth for all indexing operations —
  never embed content inline in other scripts

---

## SECURITY

- No secrets, API keys, or credentials committed to the repository — ever
- All secrets stored in environment variables
- All user inputs validated and sanitized server-side
- CORS policy explicitly configured — no wildcard * in production
- Permitted CORS origins: https://wormatlas.org and
  https://dev.wormatlas.org only
- CMS login authentication only — all research content is publicly
  accessible without login

---

## FILE & FOLDER STRUCTURE

```
wormatlas_project/
├── docs/
│   └── project_notes/
│       ├── decisions.md
│       ├── bugs.md
│       ├── key_facts.md
│       └── conventions.md
├── public/
│   ├── index.php
│   ├── css/
│   ├── js/
│   └── uploads/
├── admin/
│   ├── login.php
│   ├── dashboard.php
│   └── manage-articles.php
├── includes/
│   ├── Database.php
│   ├── Auth.php
│   └── functions.php
├── config/
│   └── database.php
├── scripts/
│   ├── prepare_rag.py
│   ├── validate_urls.py
│   └── import_to_database.py
├── content/
│   └── [HTML handbook pages]
└── rag_data/
    └── chromadb/
```
- Dev server path: /var/www/dev.wormatlas.org/html/
- Production server path: /var/www/wormatlas.org/html/

---

## SCIENTIFIC CONTENT CONVENTIONS

- Species names always italicized: <em>C. elegans</em>
- WormBase IDs never invented or assumed — always verified
- Entity IDs match the Google Sheets spreadsheet exactly
  (e.g., int1DL not Int1DL or int-1-DL)
- Organism entities: entity_id = the established species slug — the same
  value used in the `species` column and the `data-species` attribute
  (e.g. c-elegans, p-pacificus, s-stercoralis). One organism record per
  species; stage and sex are never encoded in the id (they live in the
  developmental_stage / sex columns). See decisions.md → Organism Entities —
  Species-Level Modeling and entity_id Construction.
- Note: the "no stage/sex in the id" rule above applies to ENTITY ids only. Figure ids
  do carry a species and (non-hermaphrodite) stage token as a human-facing label, but
  are still never PARSED for those facts — the columns remain the source of truth. The
  two rules are consistent: entity ids stay stage/sex-neutral; figure ids use the token
  purely for readability and uniqueness.
- Relationship types always use established vocabulary:
  part_of | develops_from | adjacent_to | connected_to | expresses | contains
- Figure IDs follow the pattern [SpeciesCode][StageToken?][SectionToken]FIG[Number]
  (e.g., CeIntFIG1, CePhaFIG1, CeMaleSpicFIG8, CeDauerPhaFIG12, PpIntroFIG1)
  - SpeciesCode (2 letters): Ce (C. elegans), Pp (P. pacificus), Ss (S. stercoralis)
  - StageToken: Male, Dauer, Embryo, Aged — full words only. Adult hermaphrodite
    is unmarked (the default). Single-letter codes are NOT used (A/D collide with
    section tokens like Alim/Atyp and cannot be read reliably).
  - SectionToken: from the ratified section-token vocabulary. Tokens must be
    confirmed against that list before use (this replaces the old inline
    abbreviation list; the Pha-not-Phar precedent still stands). See decisions.md →
    Ratified Section-Token Vocabulary and the WormAtlas_figure_section_vocabulary file.
  - Number: integer, sequential per home page, starting at 1.
  - Stored form has NO internal spaces: CeIntFIG1, not "CeIntFIG 1".
  - Panel, sub-panel, and media type are NEVER part of the ID — they live in columns
    (panel, media_type). Movies, videos, tables, cell lists, and supplementary figures
    all fold into the FIG counter; their kind lives in media_type.
  - The ID is opaque: never parse it for species/stage/system/panel. The columns
    (species, sex, developmental_stage, system, subsystem, media_type, panel) are the
    source of truth. IDs are permanent once assigned. See decisions.md → Figure
    Identifier Format and Figure Identifiers Are Permanent.
    - Legacy references (e.g. "PhaFIG 3E-G") are always translated through the CURRENT crosswalk version (v1.1 as of 2026-10-14), never from memory or an older copy. See decisions.md → Figure Crosswalk v1.1.
    - A figure or video shown on more than one page has ONE canonical ID. Extra crosswalk rows for the same item reuse that ID instead of minting a new one (e.g. MaleIntroMOVIE 1 = CeMaleIntroFIG5 under both Introduction and Muscle). See decisions.md → Shared / Cross-Listed Figures.
    - Legacy example IDs shown elsewhere in this file (IntFIG1, etc.) reflect pre-rename
    naming and become their Ce-prefixed forms when the figure rename runs.
    
- Citation format: Author Year (e.g., Kimble1983)
- DOI links always use https://doi.org/ prefix

## CELL DESCRIPTION WRITING STANDARD

These rules apply whenever writing or reviewing enhanced descriptions
for anatomical entity records (cells, neurons, organs, etc.).
They were established during the enhanced cell descriptions project
(January–March 2026) with director feedback from David Hall incorporated.

### Template Structure
All cell descriptions are written as a single prose paragraph
following this order:

  [CELL_NAME(s)] ([Full Name]) - [Type]. Located in [location].
  Born from [lineage] (exact AB lineages). [Morphological/developmental
  details]. [Neurotransmitter info with citations]. Express receptors
  [list with citations] and innexins [list with citations].
  [Detailed functional information with all citations preserved exactly].
  Important model for understanding [research significance].

### Formatting Rules (Non-Negotiable)
- Length: ~200–300 words per description
- Format: single paragraph — no bullet points, no section headers,
  no numbered lists, no bold text
- Lineage placement: EARLY in description, immediately after location —
  never at the end
- Lineage format: "Born from AB lineage (AB alapaappaa for ALML,
  AB alapppppaa for ALMR)"
- Bilateral pairs: described together, e.g., "AWCL/R (Amphid Wing C
  left/right)"
- Final sentence: ALWAYS ends with "Important model for understanding
  [research significance]."
- Citations: preserved exactly as they appear in the source WormAtlas
  data — never paraphrased or reformatted

### Required Content by Cell Type

Touch neurons:
- Include 15-protofilament microtubule detail
- Include MEC genes: MEC-2, MEC-4, MEC-6, MEC-10
- Include mechanotransduction mechanism

Chemosensory neurons:
- Include DEX-1/DYF-7 dendrite anchoring process
- Note whether dendrite protrudes through socket cell
- Include receptor expression (GPCRs, chemoreceptors)
- Include behavioral functions (chemotaxis, avoidance)
- Note AWC stochastic left/right asymmetry where applicable

Motor neurons:
- Include neurotransmitters (acetylcholine, GABA, or betaine)
- Include connectivity: chemical synapses to/from, gap junctions
- Specify locomotion role (forward/backward)
- Note postembryonic birth for: VA, VB, VD, AS classes

Command interneurons:
- Specify role: forward (AVB, PVC) vs. backward (AVA, AVD, AVE)
- Distinguish

## FIGURE METADATA CONVENTIONS

- Every figure requires the following RAG fields before it is
  considered complete:
  - ai_summary: plain-language description of what the figure
    shows (50-150 words, written conversationally)
  - ai_answerable_questions: minimum 3 questions this figure
    could help answer
  - ai_summary and ai_answerable_questions are written per panel, not
  blended across a multi-panel figure. Each panel of a figure (e.g.,
  IntFIG1's panels A, B, and C) gets its own ai_summary describing
  only what that panel shows, and its own set of at least 3
  ai_answerable_questions about that panel specifically.
   - Open each panel's ai_summary with a brief anchor to the parent
    figure, e.g., "One of three panels in IntFIG1 depicting the
    intestine..." so the RAG system and readers can still tell it's
    part of a set
   - Do not copy-paste one shared summary across all panel rows of the
    same figure_id — this creates drift risk if one copy is edited
    later and the others aren't.
  - A figure's stored ID (CeIntFIG1) is NOT what the reader sees. On the page and in the
  legend, figures are numbered per-page and positional — "FIG 1", "FIG 2" — restarting on
  each page; movies and tables use the same "FIG N" numbering. The display number is
  stored on the figure's link to that page (article_figures), not computed. A figure shown
  on several pages may correctly show a different number on each. Public citation format:
  "WormAtlas, C. elegans intestine, Fig. 1". See decisions.md → Figure Display Label vs
  Internal Identifier.
- Panel designations use capital letters (A, B, C, D, E...) — never
  lowercase. Figures may have any number of panels; the letter
  sequence is not limited to three.
  - Sub-panels use a hyphen suffix on the panel letter: A-main, A-inset,
    C-top, C-bottom. The panel column (VARCHAR 20) holds the full label.
  - When a legacy compound figure is split into several new figures, each
    new figure's panels re-letter to start at A. The internal panel field
    preserves the legacy→new panel mapping (e.g. legacy IntFIG4 panels K–W
    become CeIntFIG6 panels A–M), so citations to a legacy panel still
    resolve. See decisions.md → Legacy Figure-ID Alias Mechanism.
  - Reader-facing legends show clean letters (A, B, C); the re-lettering
    lives in the data, not on the page.
- Visibility levels use these values only:
  primary | secondary | labeled | visible

  These describe how much a figure panel is *about* a given entity.
  This field is a ranking signal for the RAG search pipeline — when a
  researcher searches for an entity, figures where it is `primary`
  should outrank figures where it merely appears. If most entities
  are marked `primary`, that ranking collapses and every figure looks
  equally relevant to everything.

  | Value | Meaning | Test to apply |
  |---|---|---|
  | primary | The panel exists to show this entity | "If you removed this entity, would the panel lose its purpose?" |
  | secondary | Prominent and relevant, but not why the panel was made | Significant context, not the subject |
  | labeled | Has a visible text label or callout, but isn't a focus | Objective — is there a label pointing at it? |
  | visible | Discernible in the image, unlabeled, not a focus | Present but incidental |

  Note that these four values are not a single clean scale: `primary`
  and `secondary` describe prominence, while `labeled` and `visible`
  describe presentation. When an entity is both prominent and
  labeled, prominence wins — use `primary` or `secondary`.

- More than one entity may be marked `primary` in the same panel.
  This is permitted and sometimes correct: IntFIG1 panel C marks both
  `intestine` and `PENDING-gut-granules` as primary, because the
  epifluorescent panel exists specifically to show the granules
  within the intestine — both are genuinely the subject.
  `primary` is for genuine subjects, however, not a default. If in
  doubt, apply the removal test above.
Figure type is recorded on three fields, not one. The old single image_type / microscopy_technique pair is retired. Every figure panel now carries:
Field	Question it answers	Allowed values
media_type (required)	What KIND of asset is this?	image, diagram, table, movie, animation, interactive-3d
capture_technique (optional)	HOW was it imaged?	DIC, TEM, SEM, epifluorescent, confocal, AFM, or N/A
is_composite (yes/no)	Is it an overlay/composite of channels or sources?	0 or 1
Allowed values live in lookup tables, not in code. media_type and capture_technique are validated against the media_types and capture_techniques tables (foreign keys), NOT hardcoded ENUMs. To add a new figure type in future (e.g. a new imaging method), insert one row into the relevant lookup table — never alter the figures table and never edit a script. This is deliberate: figure types evolve with imaging technology, so the list must be editable without a schema migration.
media_type is always required; capture_technique is often N/A. A hand-drawn diagram, an animation, or an interactive-3d model usually has no capture technique — set capture_technique to N/A (written to the database as NULL). A movie or a still image that WAS imaged does carry a technique (e.g. a movie shot under DIC). Follow the existing N/A-vs-blank rule below: N/A = considered and not applicable (→ NULL); blank = still outstanding.
merged is no longer a type — it became the is_composite flag. A panel that overlays channels (e.g. DIC + GFP) or compiles multiple sources/timepoints sets is_composite = 1 AND records its real underlying technique in capture_technique where one exists. This keeps the true technique visible to search instead of hiding it behind the word "merged." When a composite has no single technique (e.g. a developmental timeline built from several papers), leave capture_technique N/A and set is_composite = 1.
Pseudocoloured micrographs are composites. A micrograph with colour painted over it (an EM or DIC image with cells filled in colour, such as the WormAtlas colour code) sets is_composite = 1 and keeps its real capture_technique (TEM, DIC…), because the panel combines the micrograph with an illustrator's colour layer. Precedents: CePhaFIG9 panel E (DIC) and CePhaFIG14 panel A-top (TEM). A plain, uncoloured micrograph is 0 (for example the EMs in CePhaFIG10 and CePhaFIG11, confirmed not pseudocoloured by Chris Crocker, 2026-12-14). A drawing (media_type diagram) is 0 however it is coloured.
media_type = table means a real HTML <table>, not a picture of one. A table rendered as a flat image is invisible to screen readers and unusable by the RAG pipeline. Catalogue tables as native HTML wherever possible. If a legacy table exists only as an image, its full contents MUST be entered in the text_alternative field (see ACCESSIBILITY_CHECKLIST.md). This is the one case where the accessibility-first and RAG-first requirements point at the same fix.
view_orientation, magnification, and scale_bar are N/A for interactive-3d. The reader controls the view and zoom, so there is no fixed value — set all three to N/A (→ NULL). For movie and animation, magnification/scale bar apply only if the footage is calibrated microscopy; otherwise N/A.
ai_summary for time-based and interactive media must describe change or structure, not a frozen frame. A movie / animation summary describes what happens over time; an interactive-3d summary describes the structure the reader can rotate to. A summary written like a still-image caption will retrieve poorly. All other ai_summary rules (50–150 words, per-panel, parent-figure anchor) still apply.
- Not every field applies to every figure — many WormAtlas figures
  are illustrations/diagrams rather than photomicrographs, and fields
  like magnification, scale_bar, and strain do not apply to them.
  Use this rule to distinguish "doesn't apply" from "not yet filled in":
  - Type N/A if the field genuinely does not apply to this figure
    (e.g., magnification for a schematic diagram)
  - Leave the cell blank only if the field applies but the value is
    still unknown or not yet entered
  - A blank cell always means outstanding work; N/A always means
    the field was considered and intentionally does not apply
  - This distinction matters most for: magnification, scale_bar,
    strain, specimen_stage, specimen_sex — fields that are meaningful
    for photographic/microscopy figures but often not applicable to
    diagrams and illustrations
  - image_source and view_orientation still apply to diagrams — for
    illustrations, image_source may reference an illustrator or the
    source publication a diagram was adapted from, rather than a lab
    archive reference
- Multi-entity panels: when more than one entity is visible in the
  same panel, only the FIRST row for that figure_id + panel
  combination carries panel-level content (description_in_figure, media_type, capture_technique, is_composite, magnification, view_orientation, source_reference, specimen_stage, specimen_sex, strain, image_source, scale_bar, media_file, media_format, duration_seconds, poster_image, caption_file, transcript, text_alternative, autoplay, loops, ai_summary, ai_answerable_questions).
  - Additional rows for the same figure_id + panel: fill in only
    entity_id and visibility. Leave every panel-level field blank
    on these rows — they exist solely to record that another entity
    is visible in that panel, not to duplicate panel content.
  - This keeps the figures table's UNIQUE(figure_id, panel) constraint
    intact (see decisions.md → Figures Base Table correction) while
    still letting figure_entities capture every entity visible in a
    panel, not just the primary one.
  - Example: IntFIG1 panel C has two rows — one for "intestine"
    (primary row, fully filled in) and one for "PENDING-gut-granules"
    (entity-only row, all panel-level fields blank).
  - Missing entity placeholder: if a visible structure does not yet
    have an entity_id in the Entities tab, use entity_id =
    "PENDING-[descriptive-name]" (e.g., PENDING-gut-granules) rather
    than leaving the cell blank or guessing a value. See key_facts.md
  - Two different kinds of "missing entity" exist, and they are
    handled differently:
    - Type A (name genuinely undetermined): a structure with no
      established identifier — e.g., gut granules. Use
      PENDING-[descriptive-name] until the glossary backfill
      resolves it.
    - Type B (name already known, row simply missing): a cell with
      an unambiguous, standard name that just hasn't been entered
      into the Entities tab yet — e.g., Z2, Z3, int1DR. Use the real
      entity_id directly; do NOT wrap it in PENDING-. Log it in
      key_facts.md → Known Data Gaps as a cell needing a new row,
      not as a naming question.
    - Never write a suffix such as "(Type B)" into an entity_id. The entity_id is the real id only; Type B status is tracked in key_facts.md → Known Data Gaps.
    - "N/A" is never an entity_id when a structure is visible in the panel. Use a PENDING-[descriptive-name] placeholder (Type A) or the real id (Type B) so the structure stays findable by RAG. Example: CePhaFIG6 panel B uses PENDING-blastopore.
    - Exception: a label that only names a region or landmark of a larger structure (for example the anterior bulb or posterior bulb of the pharynx) is not an entity. It gets no Entities row, no PENDING- placeholder and no figure_entities row; keep the label as text in description_in_figure and ai_summary. If you are unsure whether a label is a landmark or an entity, ask. See decisions.md → Region and Landmark Labels in Figures Are Not Entities. 
    - Lumens: name the organ. A lumen placeholder is PENDING-[organ]-lumen (for example PENDING-pharyngeal-lumen), never a bare PENDING-lumen, because each qualified lumen is a separate structure. See decisions.md → Qualified Lumens Are Separate Structures.
   
- image_source format: [Photographer/Lab] + [archive reference]
  e.g., "[Hall] N510-R338"
- Gold standard template: IntFIG1 (intestine article)

---

## SPREADSHEET IMPORT SCRIPTS

These rules apply to every script that reads the Google Sheets export
(scripts/import_figures.py, scripts/import_to_database.py, and any
future tab importer).

### Rules that apply to every tab

- Row 1 is the column header row. Row 2 is a human-readable helper row
  describing what each column should contain (e.g. "Figure identifier",
  "e.g., 400x", "draft/review/validated"). Row 2 is guidance for
  editors, not data. Every tab has one — Entities, Figures,
  Relationships, and Validation. A script reading the file naively will
  treat it as a record and import it.
  - Skip it by validating the row, not by counting position: skip any
    row whose key identifier column does not match its expected pattern
    (figure_id must match [SpeciesCode][StageToken?][SectionToken]FIG[Number] (e.g. CeIntFIG1); entity_type must be
    one of the ENUM values). Pattern validation also catches stray notes
    and blank rows anywhere in the file, not only at the top.
    - Current limitation (Oct 2026): scripts/import_figures.py skips the helper row ONLY when its figure_id cell is exactly "Figure identifier", and it does not strip header whitespace. Do not reword that cell. Making the script pattern-based is an open follow-up.
  - Skipping "the first two lines" works today and breaks the moment
    anyone inserts a row.

- Strip leading and trailing whitespace from every column header before
  matching headers to database columns. Spreadsheet headers have carried
  accidental spaces in practice ("    view_orientation"), and
  "    view_orientation" and "view_orientation" are different strings to
  a script. The mismatch fails silently — the field simply never maps.

- N/A and blank are not interchangeable (see Figure Metadata
  Conventions): N/A is written to the database as an explicit NULL; a
  blank cell on a field that should have a value is logged as an import
  warning, not a hard failure.

- Every import runs inside a transaction, one per logical record (per
  figure, per entity). A transaction means "do all of this or none of
  it." Without one, a script that fails partway through a multi-panel
  figure leaves some panels in the database and others missing, and
  re-running duplicates the ones that succeeded.

- Every import must be safely re-runnable. The spreadsheet is imported
  repeatedly as it grows; a second run must update existing rows, not
  create duplicates. Use INSERT ... ON DUPLICATE KEY UPDATE against the
  table's unique key.

### Import order: entities first, then figures

Run the importers in this order whenever both tabs have changed:

1. `python3 scripts/import_entities.py exports/Entities.csv`
2. `python3 scripts/import_figures.py exports/Figures.csv`

Why: `figure_entities.entity_type` is stored as `'pending'` until the
entity exists in `anatomical_entities`. `import_entities.py` finishes by
resolving those rows (it copies the entity's real type onto every
matching `pending` row). `import_figures.py` only writes `'pending'` for
IDs it cannot find, so running figures first is safe, but the figure
rows stay `'pending'` until the next entities run.

Rules:

- Run `import_entities.py` after ANY change to the Entities tab, and
  `import_figures.py` after ANY change to the Figures tab. Both are
  re-runnable upserts; running them again never creates duplicates.
- Export each tab as CSV from Google Sheets with "Convert text to
  numbers, dates and formulas" unticked, and save it into `exports/`
  under the fixed name (`Entities.csv`, `Figures.csv`).
- Run with `--dry-run` first after any bulk edit. A row missing a
  required entity field (entity_id, entity_name, entity_type, species,
  taxon_id, data_source, curator_name) is skipped with a message, and
  the entity is not imported. See bugs.md (2026-10).
- Expected leftovers: `figure_entities` rows whose entity_id starts
  with `PENDING-` (Type A) legitimately stay `'pending'`. Any REAL
  entity_id still `'pending'` after both imports is a gap: the entity is
  missing from the Entities tab, or its ID is misspelled in the Figures
  tab. `import_entities.py` lists these at the end of its run.
- After a run, record the new row counts in key_facts.md ("Current
  contents").

- Commit the refreshed export CSVs (exports/Entities.csv, exports/Figures.csv
  and exports/Relationships.csv) after each import batch, in the same pull
  request as that batch's notes where possible, so the repository records
  exactly what was imported. Stage the three files by name. Export the
  Relationships tab every time even if it did not change: the importers do not
  read it (the database has no relationships table), so the export is the only
  copy of the relationship rows outside the Sheet. Before accepting a new
  Relationships export, diff it against the previous copy and check that no
  id appears twice (ids are never renumbered or reused).

### Figures tab — one spreadsheet, two tables

The Figures tab is a flat, merged view of two different database tables.
scripts/import_figures.py must un-merge it. Inserting every spreadsheet
row into `figures` will fail on the UNIQUE(figure_id, panel) constraint
the first time a panel contains more than one entity.

Grouping rule:

- `figures` receives the FIRST row of each figure_id + panel group.
  This row carries all panel-level content (description_in_figure,
  media_type, capture_technique, is_composite, magnification, view_orientation, source_reference, specimen_stage, specimen_sex, strain, image_source, scale_bar, media_file, media_format, duration_seconds, poster_image, caption_file, transcript, text_alternative, autoplay, loops, ai_summary, ai_answerable_questions).
- `figure_entities` receives EVERY row, including additional
  entity-only rows for the same panel.

Worked example — IntFIG1 (4 spreadsheet rows):

| Spreadsheet row | → figures | → figure_entities |
|---|---|---|
| A / intestine | yes | yes |
| B / intestine | yes | yes |
| C / intestine | yes | yes |
| C / PENDING-gut-granules | no | yes |

Result: 3 rows in `figures`, 4 rows in `figure_entities`.

### figure_id means two different things — read before writing the insert

The name `figure_id` appears in three places and does not hold the same
kind of value in all three:

| Location | Type | Example |
|---|---|---|
| Spreadsheet `figure_id` column | text | IntFIG1 |
| `figures.figure_id` | text | IntFIG1 |
| `figure_entities.figure_id` | integer | 7 |

`figure_entities.figure_id` is a FOREIGN KEY referencing `figures.id` —
the auto-increment number the database assigns when the panel row is
inserted. It does NOT hold the string "IntFIG1".

Required sequence for each panel:
1. INSERT the panel row into `figures`
2. Retrieve the id the database just assigned (PDO: $pdo->lastInsertId())
3. Use that integer as figure_entities.figure_id for every entity row
   belonging to that panel

Writing the string "IntFIG1" into figure_entities.figure_id will either
raise a type error or silently link rows to the wrong figure.

---

## PROJECT NOTES FILES & PROJECT KNOWLEDGE

These rules apply to every file in docs/project_notes/ (decisions.md,
bugs.md, key_facts.md, conventions.md, GLOSSARY.md,
ACCESSIBILITY_CHECKLIST.md, FIGURE_CATALOGING_PROMPT_TEMPLATE.md, connectome-explorer-handoff.md).

- The repo copy in docs/project_notes/ is the source of truth. The Claude
  Project Knowledge copy is a mirror of it and must be identical.
- Edit the file in the repo (VS Code), commit it on a docs/ branch, merge
  the pull request, THEN upload that exact file to Project Knowledge.
  Never edit the project copy first and copy it back.
- Upload the file from disk with the upload button (delete the old copy
  first). Never copy text out of the rendered claude.ai view and paste it
  into a file: the rendered view strips markdown (# headings, **bold**,
  `code`, table pipes), so the pasted file loses its formatting. This
  caused a 940-line false-deletion diff in Oct 2026 (see bugs.md).
- Before committing a notes file, run git diff --stat. The change should
  be roughly the size of what you edited. Hundreds of unexpected deletions
  mean something was pasted or reformatted: stop and git restore the file.
- Keep exactly one copy of each file in Project Knowledge, at the top
  level. Files Claude writes there land in a claude/ folder by default;
  delete those and upload the repo file instead.
- Paths written inside notes files (for example the template's
  maintenance rule) must name the real current location of the file.

## ACCESSIBILITY CONVENTIONS

- Every page must pass WCAG 2.1 AA
- Lighthouse score target: 90+ on all pages
- All form inputs must have associated label elements
- Color is never the only means of conveying information
- Focus indicators must never be removed — style them, don't hide them
- All navigation must be keyboard-accessible
- Skip navigation link at top of every page
- Heading hierarchy must be logical (h1 → h2 → h3, no skipping)
- Use semantic HTML first — ARIA only when native semantics are insufficient

## INTERACTIVE VISUALISATION CONVENTIONS

These rules apply to the Connectome Explorer and any later interactive map, diagram or chart (see decisions.md → CONNECTOME EXPLORER).

### Drawings and SVG files
- Orientation: the head is on the LEFT, anterior to the left, dorsal at the top, matching the body model. A redrawn image that faces the other way is flipped before it is accepted.
- Every label is real text in the SVG (a `<text>` element), not outlines or an image of text, so it can be read, selected, translated and searched.
- Every SVG has a `<title>` and a `<desc>`, and the page that shows it has alt text written to the Figure Cataloging standard. Decorative parts are hidden from assistive technology.
- IDs inside an SVG for a cell use the cell's `entity_id` exactly as written in the Entities sheet (for example `AINL`, not a lowercase or re-spelled form). A mismatch silently breaks selection.
- Colour is never the only signal (for example neuron red on pharynx green): add shape, pattern, line style or a text label. Check text and meaningful graphics at 4.5:1 and 3:1 against the background in both themes.
- Keep drawings flat and simple. Do not embed large raster images as base64 in a production SVG.

### Interaction
- Nothing is available on hover alone. Anything shown on hover is also shown on keyboard focus and on tap, and the same information is reachable another way (a list or table).
- Every interactive map has a keyboard route and a non-visual alternative: a table of the same data, with a download as CSV. A canvas drawing is not an accessible alternative on its own.
- Any movement (growth, flow, animation) has a pause control, runs only on request or can be switched off, and respects `prefers-reduced-motion`.
- Light theme is the default on every device. Dark mode is used only when the viewer selects it.
- Tabs follow the ARIA tab pattern: arrow keys move between tabs, one tab stop for the group. If that is not built, use buttons instead of `role="tab"`.

### Prototype versus production
A single-file prototype may use inline CSS and JavaScript and an external font service. A production page may not: CSS and JavaScript in external files, fonts self-hosted (decisions.md Open Question 9), data from the REST API under /api/v1/ and never copied into the page. A prototype is not linked from wormatlas.org and is not committed to the repository.

### Data and content
- Cell text, transmitters, expression and links shown for a cell come from the database, with the source cited. They are not retyped into the page.
- Transmitter and neuropeptide values are checked against key_facts.md → Verified Neurotransmitter Corrections before display.
- The direction of a connection is shown in words ("Sends to", "Receives from", "Gap junction with"). The symbols `+` and `-` are reserved for excitatory and inhibitory effect, and only when that effect comes from sourced data.

## REVISION HISTORY 

2026-09-03 — Figure classification moved from the single image_type / microscopy_technique ENUM pair to three fields (media_type, capture_technique, is_composite) backed by lookup tables. Adds movie, animation, interactive-3d, table, SEM, confocal, AFM. See decisions.md → "Figure Type Axes Split." Companion media-support columns and accessibility fields added; see ACCESSIBILITY_CHECKLIST.md.

2026-10-14 — Figure-ID rules updated for crosswalk v1.1 (legacy references translated via the current version; cross-listed items share one ID). Entity_id rules added for the "(Type B)" suffix and N/A. Import-script helper-row limitation noted. See decisions.md → Figure Crosswalk v1.1.

2026-10-16 — Added "Project Notes Files & Project Knowledge": repo is the source of truth; upload notes files from disk, never paste from the rendered view; one copy per file in Project Knowledge. See bugs.md (Oct 2026).

2026-10-21 — Added "Import order: entities first, then figures" to Spreadsheet Import Scripts, following the first full entity import (617 entities; see key_facts.md and bugs.md).

2026-11-02 — Added the rule that the exports/ CSVs are committed after each import batch, with a Relationships diff check before accepting the tab. See key_facts.md (CePhaFIG9 entry).

2026-12-14 — Pseudocoloured micrographs set is_composite = 1 (CePhaFIG14 cataloguing; follows CePhaFIG9 panel E).

2026-11-20 — Added "Interactive Visualisation Conventions" (SVG authoring, no hover-only information, keyboard and table alternatives, motion, tab pattern, prototype versus production) from the Connectome Explorer prototype. See decisions.md → CONNECTOME EXPLORER.

2026-12-16 — Lumen placeholders name the organ (PENDING-[organ]-lumen); David Hall's answer during CePhaFIG17 cataloguing. See decisions.md → Qualified Lumens Are Separate Structures.
