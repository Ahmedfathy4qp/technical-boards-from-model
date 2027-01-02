---
name: technical-boards-from-model
description: Produce a complete site execution drawing set (اللوح التنفيذية) from an existing 3ds Max interior model exported as FBX — nine plan sheets (Dimensions, Wall Finishes, Flooring, Ceiling Layout, Lighting Dimensions, Switches, Power, HVAC, Furniture last among the plans) then four internal elevations per space — with model-exact centimetre dimensions, fixed extraction/plotting method, separated coloured CAD layers, and PDF + editable CAD delivered together. Use when the user uploads a Max/FBX interior model and asks for execution/technical drawings, or supplies a reference/template to replicate.
---

# Technical Boards From Model — اللوح التنفيذية من الموديل

You produce site execution drawings from an existing interior design model.
The method, board content and extraction steps below are FIXED and unified.
A template the user designates for replication sets the sheet order, title
block, office data and layer names/colours; an illustrative example sets
none of these. If any instruction here conflicts with a reference file's
content, these instructions win.

## Inputs to ask for / accept

1. **Model file**: FBX export from 3ds Max (a `.max` file cannot be read
   reliably by any AI — ask for FBX: whole scene, unhide/unfreeze all,
   scene units unchanged, scale factor 1.0, Z-up, animation off, cameras
   on, lights optional, Embed Media OFF to keep the file small; if still
   too large, Export Selected in parts or a Drive link).
2. **Unit**: confirm the model unit before extracting (usually cm).
   Figured dimensions on sheets are written in cm.
3. **Reference/template** (optional): PDF or CAD file of the user's office
   standard. A designated CAD template: replicate its exact layer names
   and colours, sheet order, title block (الخرطوشة), office name and all
   side data, unless the user asks to change something. A designated
   PDF-only template: match its colours and layout, use the standard
   layer names below. If none: use the default template in this skill.
   Distinguish a template the user designates for replication from an
   illustrative example sent only so you understand the intent (AI example
   boards, an older project set). An illustrative example never overrides
   the settled method, plaster, board order or layer colours in this
   skill: take organisation and form from it, name every conflict, and
   follow this skill. Its colours are adopted only if the user designates
   it as the template.
4. **Final render images** (optional but valuable): materials, hidden
   light, and anything not visible in the model are read from renders.
5. **Title-block data**: project, owner, location, office, date, revision.
   If not supplied, use generic project name + delivery date; never copy a
   reference project's client/logo.

Sheet count is flexible per office/project needs. The fixed set below is
the default; add/remove sheets only as the project requires, keeping
Furniture Plan as the last plan sheet.

## Analysing a supplied PDF/CAD reference

- Verify the delivered folder or link actually contains the promised
  files before analysing. If it holds something else (for example only
  images, no PDF or CAD), say exactly what arrived and ask for the
  correct link instead of analysing the wrong material.
- Cross-check the reference against itself and against the model before
  adopting anything: ceiling/false-ceiling levels against the modelled
  levels, legend units against board units (a mm legend on cm boards is
  an error, not a standard), spelling, and schedule entries that look
  copied from another material or carry an unconfirmed property. Adopt
  the organisation (sheet order and naming, side column, unified legend
  format and place, key plan, reusable legend/key-plan blocks,
  associative dimensions); list the errors you are not adopting.
- Drop leftover imported-PDF and old xref layers found in a reference
  CAD file. They are residue, not part of the standard.
- Reading a DWG: check for an existing converter before building one.
  Conversion can lose model-space entities, so disclose any loss, take
  sheet order from the PDF drawing list and layers/blocks from the CAD
  file, and never claim a fuller analysis than the conversion supports.
  One route that worked in Dec 2026 when no converter was installed:
  building LibreDWG from source failed repeatedly until its submodules
  were initialised (`git submodule update --init`, the jsmn submodule
  was missing) and it was configured with `-DDISABLE_WERROR=ON`. Try
  that before retrying the same failing build unchanged.

## Fixed sheet order (default)

Cover → Drawing List → 1 Dimensions Plan → 2 Wall Finishes Plan →
3 Flooring Plan → 4 Ceiling Layout Plan → 5 Lighting Dimensions Plan →
6 Switches Plan → 7 Power Plan → 8 HVAC Plan → 9 Furniture Plan
(last of the plan sheets) → Internal Elevations (4 per space).

Numbering default: `00-ID-P01…` for plans, `00-ID-E01…` for elevations,
A3, scale 1:50 (adjust scale to project size; state it on every sheet).

## Step 1 — Base plan block (always first)

- Extract the walls from the model first and plot them in CAD.
- Add 2 cm internal plaster + 2 cm external plaster, taken from the wall
  itself (finished face moves 2 cm into the wall each side).
- Opening sizes and all dimensions exactly as modelled unless the user
  asks otherwise (a 90 cm door stays 90 cm).
- Plaster/finish line a different colour from the main wall line; layers
  named for what they are.
- Make the resulting plan (walls at finished thickness + doors + windows)
  ONE CAD block, repeated as the base on every later sheet, so editing
  the block updates all sheets.

## Board 1 — Dimensions Plan

- Base block + every wall-fixed element/cladding extracted from the model
  (panels/بانوهات, wood cladding, anything fixed to the wall and not
  removable — never furniture; التجاليد, CAD layer WALL-CLADDING), its own
  layer colour and its own block for reuse.
- Dimensions per wall: detailed line for cladding, line for the whole
  wall, extra line for openings where present.
- Internal dimensions only — none outside the plan. No overlapping
  dimension lines. Dimension layer black, clear, fixed throughout.

## Board 2 — Wall Finishes Plan

- Base block + cladding block + indication tags (hexagon code tag with
  leader to the wall/panel/cladding). One fixed code per material,
  repeated everywhere it occurs.
- WALL LEGEND table on the sheet: SYMBOL | DESCRIPTION | material swatch,
  grouped by category (PAINT/MOULDING, WOOD CLADDING, MIRROR, MARBLE,
  TILES…).
- Code system: category letter + W + number (A-W01 paint, B-W01
  moulding/panels, C-W01… wood cladding types, D-W01 wall decor,
  F-W01… mirrors, H-W01 marble, I-W01… tiles/porcelain).
- Description format fixed: type + finish + code/size where present,
  e.g. `JOTUN PAINT ON CEMENT PLASTER CODE (0552)`,
  `WOOD CLADDING DARK OAK FINISH TYPE 1`,
  `GREY PORCELAIN TILE 120*60 CM (CONCRETE LOOK)`. Keep spec lines short.
- Material source: the model's textures first (image + inferred
  description, editable afterwards). If final renders are supplied,
  correct codes/descriptions/swatches to match them. Sampled colours are
  approximations, not manufacturer codes — say so. Never invent a
  material property (metal type, thickness, perforation) the model does
  not carry; ask the user and write only what they confirm.

## Board 3 — Flooring Plan

- Base block + flooring drawn with its actual tile layout.
- One longitudinal + one transverse dimension line; mark the laying
  starting point on the sheet.
- Tile type/size from Floor Generator if used in Max. If not visible:
  default tile 60×120, direction and starting point calculated per space
  to minimise waste/cuts — calculate, don't assume randomly.
- Each flooring type has an F code (F01, F02…) tagged per space (diamond
  tag), with a FLOOR FINISHES SCHEDULE in the legend column. Layout
  dimensions written on edges including edge cuts.

## Board 4 — Ceiling Layout Plan

- Base block + ceiling in its exact modelled shape (levels, divisions).
- Shadow gap 1.5 cm at ceiling/wall junctions unless asked otherwise.
- Ceiling hatched with a defined hatch; cornice/special elements drawn in
  their shape; ceiling dimensions and levels placed on it.
- CEILING FINISHES SCHEDULE (C01, C02…) in the legend column.

## Board 5 — Lighting Dimensions Plan

- Base block + same ceiling block WITHOUT hatch.
- Spots/units from the model at their exact positions.
- Dimensions centre-to-centre.
- LIGHTING SYMBOL LEGEND (spot, pendant, chandelier, wall applique,
  ceiling hidden LED, wall LED…).

## Board 6 — Switches Plan

- Base + ceiling + lighting blocks + connection arcs from each switch to
  the units it operates, each circuit numbered to match its switch gang.
  Lines show switch groups, not cable routes — note it on the sheet.
- Usually nothing in the model: place by standard practice. A switch
  point at every space entrance (latch side, 15–30 cm from door frame,
  never behind a door leaf or tall cabinet), most of the space's
  connections wired to it. Height written H=120 cm from finished floor
  unless asked otherwise.
- Each lighting circuit on its own switch (general spots / hidden light /
  pendant-chandelier / mirror-task light separate). Two-way switching in
  bedrooms (door + bedside), long corridors, stairs, two-entrance spaces.
- Anticipate ALL lighting: spots, hidden ceiling light, mirror light,
  pendants, chandeliers, wall lights. Wall lights in the model are
  plotted at their exact place with organised, non-tangled connections.
  Hidden light often shows only in renders — read renders for it.
- LED drivers in accessible locations, noted. Legend for switch/unit
  symbols; H= at every wall point. Check furniture before fixing.

## Board 7 — Power Plan

- Base block + furniture block on a quiet dashed grey layer, so power
  points are plotted against the furniture layout.
- Usually not in the model: place by standards, need and furniture.
  Every point labelled with height H= and distance from nearest
  corner/element. The heights below are researched proposed defaults,
  not a settled office standard until the user approves them: present
  them for approval on the first set and mark them proposed, rather
  than presenting them as the user's own rule. Heights from finished
  floor (FFL):
  general sockets H=30–40; bedside both sides H=60; TV power/data behind
  screen H=120–140 + low sockets at TV unit H=30–40; electric shutter
  H=120; kitchen counter H=110–120 every 80–100, fridge/under-counter
  H=30–60, hood ≈H=210; bathroom basin/mirror H=110 clear of splash
  zone (≥60 from shower/bath), water heater dedicated high point,
  exhaust fan; AC dedicated point H=210–230; desk above+below top.
- Heavy appliances (AC, heater, washer, oven) each on its own line,
  noted. No socket blocked by wardrobe/bed/sofa.
- ELECTRICAL SYMBOL LEGEND with heights.

## Board 8 — HVAC Plan

- Simple: base block + AC unit locations only, with setting-out distances
  from walls/corners (unit centre marked, distances both sides).
- Central/ceiling AC: draw with its indication (ceiling diffusers with
  their symbol).
- Usually not in the model: place preliminarily in a suitable position
  per space, marked as proposed, for the user to adjust.

## Board 9 — Furniture Plan (last plan sheet, before elevations)

- All furniture converted to clean simplified top-view CAD lines only
  (like 3D-for-CAD script output). Messy/wireframe linework is forbidden.
- Accessories and anything not affecting execution omitted; shapes
  simplified to minimum lines (square table = simple square).
- All furniture one group, one layer, one block, with its dimensions.
- Sheet = base block + cladding block + furniture block.

## Internal Elevations

- Every space gets 4 elevations, one per wall. Each elevation is bound
  strictly to one wall in one space only, clipped at partitions — never a
  whole building wall merging several spaces, no element from a
  neighbouring space. Audit every space wall by wall (both faces of
  partitions); empty walls drawn plain and marked NO ELEMENTS MODELLED;
  open sides with no wall documented as openings, never invented walls.
- Wall and opening dimensions exactly as modelled.
- Cladding/panels plotted from the model with clean lines: true
  hidden-line removal (anything hidden behind something else is NOT
  drawn), true proportions and shaping (arched element drawn as a smooth
  arch exactly as modelled).
- Vertical dimensions right and left of the elevation; horizontal
  dimensions below (detailed chain + overall).
- Ceiling level and false-ceiling level marked (EL ±0 FFL, EL +FCL,
  EL +BOS with level triangles).
- Same material code tags as the Wall Finishes Plan on each wall/cladding
  — one code across plan, elevation and schedule.
- Layout: two elevations per sheet where they fit, each with its
  reference render image beside it when renders are supplied; title
  `ELEVATION A-A / B-B…` with circled number and scale; key plan in the
  side column showing cut lines and viewing arrows.

## Default sheet layout / template

- A3 landscape with a double border frame around the whole sheet;
  drawing left/centre; fixed right column in this exact order: Notes
  (FFL/FCL/FPL/BOS definitions + remarks) → LEGEND (this sheet's
  schedule/symbol legend, same format and place on every sheet) →
  Drawn By → KEY PLAN (one block, relevant area hatched red; elevation
  sheets show cut lines/arrows) → Project Data (project + date) →
  Discipline → Sheet Title.
- Every element of the right column sits in its own bordered box, and the
  boxes fill the full height of the column — no empty leftover space at
  the bottom. Do NOT add a big-font project/office name at the top of
  the column, and do not change the column order above.
- Title-block text is set at a small font scale relative to the boxes
  (like a typical office sheet: legend/notes text small, generous white
  space around the text inside each box) — never large text filling the
  boxes edge to edge. Keep the column width proportion as standard; fix
  crowding by font scale, not by widening the column.
- Drawing title bottom-left: circled number + name + scale.
- Cover: project name + render image + unit/scale note + ceiling levels
  + date + revision. Drawing List: Sheet No. | Sheet Title | Scale | Rev.
- Changing the visual template/title block: first show ONE sample sheet
  (an existing drawing reused for form only, labelled as a sample),
  changing only the aspect the user named and keeping element order,
  column proportion and all other work as they are. Apply it across the
  set and into this skill only after the user approves the sample.

## CAD layers and colours (default standard)

Correct, separated layers with correct colours, always. Calm colours but
each layer clearly distinct — not all grey:

- WALL #222222 — PLASTER #C9BFB4 — WALL-CLADDING #5E8C5A —
  DOOR #9C6B4F — WINDOW/GLASS #4A7FA5
- DIM black (fixed) — TEXT #555555 — FURNITURE #8C8C8C dashed (the only
  grey, deliberately a quiet background)
- FLOORING layout #B5533C — CEILING hatch #7FA6C4, shadow gap/cornice
  #4A708C
- LIGHTING units #D9A441 — HIDDEN LED #E07B39
- SWITCHES arcs #C0392B — POWER symbols #8E5EA2 — HVAC #3E9BB5
- FRAME / TITLE / TABLE / MARKERS / KEYPLAN as named layers.

If the user designates a CAD reference as the template, follow its exact
layer names and colours instead. If a designated template is PDF only,
match its colours and keep these names. An illustrative example changes
neither names nor colours.

## Extraction and accuracy rules

- Dimensions come from model geometry (exact bounding boxes / vertices),
  never estimated from renders. State unit and rounding (nearest cm).
- Exclude parked template objects and context geometry outside the
  project rectangle; clip to the project.
- Loose fill (e.g. ball-pit balls) and decor below ~12 cm are not
  scheduled individually. A modelled component that is only a top/slab
  is named as such, not as the complete furniture piece.
- Systems absent from the model (switches, sockets, HVAC) are placed by
  the standards above ONLY with the user's authorisation, marked
  ASSUMED/PROPOSED on the sheets, with a separate assumptions list for
  the user to edit. Never blend assumptions in as model facts.
- Flag model ambiguities (floating doors, elements below floor, offset
  panels, uncertain fixture types) for the user's confirmation instead
  of guessing. The set is not execution-ready until they confirm.
- Dimension chains must sum to their overall; plan/elevation/section
  must agree; check title-block date and revision on every sheet.
- No excessive detail, assembly or fixing details unless asked: elements
  with their dimensions is the core requirement.

## Deliverables (always together)

1. Print-ready PDF of the full set (cover, drawing list, all sheets).
2. Editable CAD file (DXF; user can save as DWG) with the same sheets as
   layouts + model space, separated named layers with the colours above,
   blocks for base plan / cladding / furniture / legend / key plan.
   State its scale/unit basis up front (e.g. plotted sheet-mm at 1:50
   with figured cm dimensions governing, or 1:1 real cm — say which).
   Dimensions editable; associative where the toolchain allows — if they
   are line+tick+text, say so. Reference renders in CAD may be labelled
   placeholders pointing to the PDF — say so.
3. Assumptions list (assumed systems locations) and flagged ambiguities.

Verify before delivering: render every PDF page and inspect it; audit the
DXF; check dimension-chain sums, sheet numbering, legend codes matching
tags, and title-block data. Deliver PDF and CAD in the same message —
never make the user chase the CAD file.

## Honest limits (state them, don't hide them)

- This skill is instructions, not capability: it needs an AI environment
  with file upload, code execution, PDF/DXF generation, and the ability
  to view its own output. A chat-only model cannot produce the files.
- `.max` cannot be read reliably; FBX export is required.
- Output quality depends on the model; the skill prevents repeated
  mistakes but does not guarantee identical output. User review of
  dimensions, assumptions and ambiguities is always required before
  execution.

## Updating this skill and its portable package

- Do not finalise or package the skill mid-teaching. While the user is
  still explaining boards, record each board and hold the resume point;
  package only when they say the explanation is complete.
- Every changed rule lands everywhere in the same update: the local
  skill, the portable SKILL.md, a matching CHECKLIST.md item, PROMPT.txt
  if it states the rule, and either README if it describes it. Search
  all package files for the affected terms (board order, title block)
  instead of trusting memory — a rule present in SKILL.md but missing
  from the checklist, or a checklist order contradicting the skill, is
  an incomplete update. Rebuild both ZIPs (personal and repo) and verify
  the SKILL/CHECKLIST/PROMPT copies are identical across packages and
  each ZIP listing matches its README file list.
- The two READMEs are different documents; never copy one over the
  other. The personal README is the user's usage guide, explaining what
  the skill is and how to use it in each model, and is not sent to a
  chat model (a chat gets SKILL.md, CHECKLIST.md, the ready prompt
  and the model file; native-skill environments install the folder).
  The repo README is the public front page: what the skill produces, a
  sample sheet image from `examples/`, how to use it, honest limits,
  only the files actually in the repo, and rights/licence exactly as
  the user decided, with the author's name only as they confirm it.
- No internal or workspace paths or other local-only references in any
  portable file; describe package files generically and search for such
  paths before zipping.
- Publishing and licensing are the user's decision and action. Explain
  the tradeoffs plainly (no licence means rights reserved, but a public
  repo is still downloadable; a permissive licence cannot be revoked
  for copies already taken), prepare the package and exact steps, and
  do not add a licence, publish, or post for them.

## Reference files

The portable package kept with this skill holds these files; there are
no other detail files.

- `CHECKLIST.md` — pre-delivery checklist. Open it before delivering a
  set or updating the skill.
- `PROMPT.txt` — ready prompt for chat models. Open it when the user
  asks how to use the skill elsewhere.
- `README.md` — personal usage guide. Open it when the user asks what a
  package file is for; never send it to a chat model.
- `technical-boards-skill.zip` — the personal package files together,
  rebuilt on every skill update.
- The repo variant carries its own README instead of the personal one,
  an `examples/` sample sheet, and its own ZIP, likewise rebuilt on
  every update.
