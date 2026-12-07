# Changelog — drawio academic skills overlay

## 2.8.1 (2026-12-07)

- **Replication defect acceptance loop**: each discrepancy now has a source-region appearance criterion, same-scale final-export crop comparison, and recorded pass/fail result; formula defects include a dedicated layout checklist.

## 2.8.0 (2026-08-24)

### Raster audit gate

- `meta.profile: academic-paper` requires referenced local image assets to
  declare a non-empty `raster_reason`, `atomic_raster_unit: true`, and
  `contains_reconstructable_content: false`. Runtime stays in the sibling
  Draw.io Base Skill. Overlay docs: `publication-overlay.md`.

## Unreleased

### Playbook example index and slimmer entrypoint

- Named every paper example and compact template in the academic figure
  playbook with when-to-use notes.
- Slimmed the SKILL.md initial load by 31% (17.4KB -> 12.0KB) with all
  policy gates preserved; cleaned a stale `.gitignore` comment.

## 2.7.0 (2026-07-14)

### Venue-aware palettes

- Added venue-first palette recommendations backed by the sibling base catalog,
  including a single palette question after venue selection and direct mapping
  when the user already named a palette.
- Added colorblind/grayscale safety reporting and strict print-gate guidance for
  IEEE, thesis, and other publication targets; replication preserves source
  colors unless normalization or recoloring is requested.

## 2.6.0 (2026-07-14)

- Sync with base: flow connectors default to open heads (`endArrow=open;endSize=12`,
  unfilled "V") instead of filled block; `publication-overlay.md` § Text and Callout
  Styling updated. UML/ER semantic markers and explicit `block` requests are unchanged.
- Default final deliverable is now a 300dpi PNG (via draw.io Desktop; falls back to SVG when
  Desktop is absent) instead of SVG. Journal / IEEE vector submission still requires an explicit
  PDF (or SVG) export — `SKILL.md` Export Policy and `academic-export-checklist.md` flag this.

## 2.5.0 (2026-07-07)

Sync with base 2.5.0 (straight routing / transparent text / native connectors):

- `publication-overlay.md` § Text and Callout Styling now states the enforced
  transparency contract (converter forces `fillColor=none` on plain text and
  warns), the one-char-per-line vertical CJK label pattern, and a new
  "Native straight connectors" point (bound edges only, collinear orthogonal
  edges, `endSize=12` block heads, `--validate --strict` before export).
- `yolo-model-architecture-paper.yaml`: stale fixed label offsets removed in
  favor of the base content-aware defaults (previous `y: -16` sat on the line).
- `multi-module-system-compact.yaml`: legend bounds enlarged to fit content
  (350x100 → 376x112) per the new text-bounds lint.

## 2.4.0 (2026-07-07)

Consistency round driven by the 2026-07-06 audit: the playbook, templates, and
base validators no longer contradict each other.

- Density rules unified: the playbook's 41/61/100 node tiers are the single
  source of truth (enforced by the base `checkComplexity`); the conflicting
  18/12 academic warning was removed from the base validator.
- Compact templates cleaned of schema drift (`meta.canvasSize`/`gridSize`,
  `node.style.shape`/`rounded`, module `bounds`) and re-coordinated:
  `neural-network-architecture-compact` now uses uniform 32px flow gaps and a
  `type: text` legend; both templates validate with zero warnings and are
  guarded by `tests/academic-templates-strict.test.js` together with all
  academic examples.
- Playbook examples use supported keys only; new "Canvas and Print Sizing"
  section with the px→pt table (IEEE single column 252pt / double 516pt, 8pt
  floor). Export checklist and publication overlay note that IEEE vector
  submissions accept PS/EPS/PDF only (attach a Desktop-exported PDF; the
  default `.drawio` + `.svg` bundle contract is unchanged).
- Evals housekeeping: `evals.json` version now tracks `SKILL.md`, `_runner`
  note documents the manual/agent verification model, and `evals/README.md`
  marks the historical prompt/result snapshots.
