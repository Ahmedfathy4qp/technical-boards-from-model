# Technical Boards From Model — اللوح التنفيذية من الموديل

An AI skill for producing a complete site execution drawing set
(اللوح التنفيذية) from a 3D interior model, without re-teaching the
standard on every project.

اسكيل لأي مودل ذكاء اصطناعي لإنتاج لوح تنفيذية كاملة من موديل
ثلاثي الأبعاد، بنفس المعيار الثابت كل مرة من غير إعادة شرح.

## What it produces

Nine plan sheets in a fixed order, then internal elevations:

1. Dimensions Plan — wall-fixed cladding only, internal dimensions
2. Wall Finishes Plan — material-code tags + wall legend
3. Flooring Plan — real tile grid, start point, least-waste layout
4. Ceiling Layout Plan — ceiling as modelled, 1.5 cm shadow gap
5. Lighting Dimensions Plan — spots as modelled, centre-to-centre
6. Switches Plan — entry switches, wiring per light type
7. Power Plan — points by need and furniture distribution
8. HVAC Plan — AC locations and distances from walls
9. Furniture Plan — last of the plans, clean simplified top view

Then four internal elevations per space, one per wall, carrying the
same material codes as the Wall Finishes Plan.

Dimensions come from the model geometry in centimetres. Systems that
are not in the model (switches, power, HVAC) are placed by researched
standards and marked ASSUMED/PROPOSED for the designer's review —
never presented as model facts. Delivery is a print-ready PDF plus an
editable CAD file (DXF) with separated, distinctly coloured layers,
together.

## Sheet standard

With no office reference, a fixed default template applies: A3
landscape, double border frame, drawing on the left, and a right
column in this order — Notes, Legend, Drawn By, Key Plan, Project
Data, Discipline, Sheet Title — each element in its own bordered box
filling the full column, set in a small font scale with breathing
space around the text.

If you supply your office reference/template (PDF or CAD), that
template is replicated exactly — sheet order, title block, office
name and side data — while the board content and extraction method
stay fixed.

## How to use

- **Tools with Skills support** (e.g. Claude Code): put the
  `technical-boards-from-model/` folder in your skills folder; it
  activates when you ask for execution boards from a model.
- **Ordinary chat** (claude.ai, ChatGPT): upload
  `technical-boards-from-model/SKILL.md` and
  `technical-boards-from-model/CHECKLIST.md` with your model file and
  paste the ready prompt from `PROMPT.txt`.

Prepare the model in 3ds Max by exporting FBX: whole scene,
unhide/unfreeze everything, units unchanged, Scale Factor 1.0, Z-up,
animation off, Embed Media off (keeps the file small). State the
model unit (usually cm). Final renders and an office reference, when
available, improve materials and hidden-light detection.

## Honest limits

- No model reads `.max` reliably — FBX is the input.
- A skill is instructions, not capability: in ordinary chat the
  result depends on the model's tools. Without code execution and
  file generation you get a plan, not real PDF/CAD files.
- Dimensions, assumptions and model ambiguities must be reviewed by
  the designer before execution.

## Files

- `technical-boards-from-model/SKILL.md` — the skill itself
- `technical-boards-from-model/CHECKLIST.md` — pre-delivery QA checklist
- `PROMPT.txt` — ready-to-paste prompt, Arabic and English

## License

No license has been added yet, so all rights are reserved by the
author, Ahmed Fathy Abdel Khalek. A license will be stated here if
and when the author chooses one.
