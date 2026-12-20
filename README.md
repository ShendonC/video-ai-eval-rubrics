<p align="center">
  <img src="docs/assets/video-ai-eval-rubrics_header.png" alt="Video AI Eval Rubrics" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JSON_Schema-Draft_2020--12-2BEEF6?style=flat-square&labelColor=0D0F1A" alt="JSON Schema Draft 2020-12" />
  <img src="https://img.shields.io/badge/Evaluation_Axes-6_Scored_(1--5)-34D399?style=flat-square&labelColor=0D0F1A" alt="6 Scored Axes" />
  <img src="https://img.shields.io/badge/Defect_Taxonomy-8_Enumerated_Codes-818CF8?style=flat-square&labelColor=0D0F1A" alt="8 Enumerated Defect Codes" />
  <img src="https://img.shields.io/badge/License-MIT-94A3B8?style=flat-square&labelColor=0D0F1A" alt="MIT License" />
</p>

<p align="center">
  Vendor-neutral evaluation taxonomy, timestamped defect classification, and strict JSON Schema v1 contract for technical auditing and preference alignment (RLHF) of generative video models (<code>text-to-video</code>, <code>image-to-video</code>, <code>video-to-video</code>).
</p>

> **Open methodology & schema templates only** — contains zero proprietary benchmarks, model outputs, or NDA material.

---

## Evaluation Architecture

<p align="center">
  <img src="docs/assets/rubric_matrix.png" alt="Structured Evaluation Schema & Scoring Matrix" width="100%" />
</p>

---

## 6 Core Evaluation Axes (`1–5` Scale)

| # | Axis | Schema Key | Type | What Is Audited | Mapped Failure Modes |
|---|---|---|---|---|---|
| **1** | **Temporal Continuity** | `temporal_continuity` | `integer` (`1..5`) | Frame-to-frame object permanence, facial and character identity stability, wardrobe & background coherence. | `identity_drift`, `morphing_artifact`, vanishing limbs/props |
| **2** | **Motion Physics** | `motion_physics` | `integer` (`1..5`) | Gravity, momentum, ground-contact shadows, fluid & cloth dynamics, anatomical plausibility. | `physics_violation`, sliding feet, impossible joint rotation |
| **3** | **Lighting & Color Consistency** | `lighting_color_consistency` | `integer` (`1..5`) | Key-light direction stability, specular response, exposure discipline, Rec.709-consistent color grading. | `lighting_flicker`, abrupt white-balance shifts, floating shadows |
| **4** | **Camera Grammar & Framing** | `camera_framing` | `integer` (`1..5`) | Shot scale, optical perspective, focal-plane consistency, intentional pan/dolly/rack-focus behavior. | `framing_error`, unintended warp/zoom, horizon drift |
| **5** | **Prompt Adherence** | `prompt_adherence` | `integer` (`1..5`) | Faithfulness to subject, action sequence, temporal beats, negative constraints, and style instructions. | `prompt_mismatch`, omitted secondary actions, `text_garbling` |
| **6** | **Audio-Visual Sync** | `audio_visual_sync` | `integer` (`1..5`) \| `null` | Dialogue lip-sync precision, foley/SFX impact timing, acoustic room match *(set `null` for silent clips)*. | `lip_sync_drift`, out-of-phase transient SFX |

---

## Defect Taxonomy & Contract Constraints

Every evaluation record enforces `additionalProperties: false` across top-level, `scores`, and `defects[]` objects in [`schemas/video_eval_v1.schema.json`](schemas/video_eval_v1.schema.json).

### Enumerated Defect Categories (`defects[].category`)

| Category Enum | Primary Axis | Typical Auditable Signal |
|---|---|---|
| `identity_drift` | Temporal Continuity | Facial geometry, hair, wardrobe, or character proportions change across frames |
| `morphing_artifact` | Temporal Continuity | Object melts, duplicates, splits, or disappears mid-shot |
| `physics_violation` | Motion Physics | Foot-sliding, gravity inversion, clipping limbs, or implausible cloth/fluid inertia |
| `lighting_flicker` | Lighting & Color | Unmotivated key-light shift, exposure pumping, or detached ground shadows |
| `framing_error` | Camera Grammar & Framing | Unintended focal warp, horizon roll, or subject cropped outside composition |
| `prompt_mismatch` | Prompt Adherence | Missing requested subject, broken beat ordering, or violated negative constraint |
| `text_garbling` | Prompt Adherence | Unreadable signage, warped captions, or hallucinated glyphs inside rendered video |
| `lip_sync_drift` | Audio-Visual Sync | Viseme lag/lead against spoken phonemes or misaligned foley impact transients |

### Required Record Contract

| Field | Rule |
|---|---|
| `clip_id` | Non-empty `string` (`minLength: 1`) identifying the evaluated asset |
| `modality` | `enum`: `"text-to-video"` \| `"image-to-video"` \| `"video-to-video"` |
| `defects[]` | Array of `{ timestamp_sec >= 0, category, severity, note (minLength: 5) }` |
| `defects[].severity` | `enum`: `"minor"` \| `"major"` \| `"critical"` |
| `overall_verdict` | `enum`: `"pass"` \| `"borderline"` \| `"fail"` |
| `technical_rationale` | Concise audit justification (`minLength: 20`) |

---

## JSON Schema Template

Machine-readable Draft `2020-12` validation schema: [`schemas/video_eval_v1.schema.json`](schemas/video_eval_v1.schema.json)

### Example Structured Evaluation Record

```json
{
  "clip_id": "sample_t2v_001",
  "modality": "text-to-video",
  "scores": {
    "temporal_continuity": 4,
    "motion_physics": 3,
    "lighting_color_consistency": 5,
    "camera_framing": 5,
    "prompt_adherence": 4,
    "audio_visual_sync": null
  },
  "defects": [
    {
      "timestamp_sec": 2.4,
      "category": "physics_violation",
      "severity": "minor",
      "note": "Brief foot-sliding during camera lateral dolly."
    }
  ],
  "overall_verdict": "borderline",
  "technical_rationale": "Strong lighting continuity and framing stability, but minor ground-contact drift at 2.4s breaks physical realism."
}
```

### Quick Validation (Python `jsonschema`)

```python
import json
from pathlib import Path
from jsonschema import Draft202012Validator

schema = json.loads(Path("schemas/video_eval_v1.schema.json").read_text(encoding="utf-8"))
record = json.loads(Path("record.json").read_text(encoding="utf-8"))

Draft202012Validator(schema).validate(record)
print("Valid evaluation record:", record["clip_id"], "->", record["overall_verdict"])
```

---

## Repository Layout

```text
video-ai-eval-rubrics/
├── schemas/
│   └── video_eval_v1.schema.json   # Strict JSON Schema Draft 2020-12 contract
├── docs/assets/
│   ├── video-ai-eval-rubrics_header.png
│   └── rubric_matrix.png
├── LICENSE
└── README.md
```

---

## License

MIT License. See [LICENSE](LICENSE).
