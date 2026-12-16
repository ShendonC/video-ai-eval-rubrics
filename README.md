# Video AI Evaluation Rubrics

Vendor-neutral evaluation taxonomy, defect classification, and JSON Schema templates for technical auditing and preference alignment (RLHF) of generative video models (`text-to-video`, `image-to-video`, `video-to-video`).

> Open methodology & schema templates only — contains zero proprietary benchmarks, model outputs, or NDA material.

---

## 6 Core Evaluation Axes (1–5 Scale)

| Axis | What Is Audited | Common Failure Modes |
|---|---|---|
| **1. Temporal Continuity** | Frame-to-frame object permanence, facial/character identity stability, wardrobe & background coherence. | `identity_drift`, `morphing_artifact`, vanishing limbs/props |
| **2. Motion Physics** | Gravity, momentum, contact shadows, fluid/cloth dynamics, anatomical plausibility. | `physics_violation`, sliding feet, impossible joint rotation |
| **3. Lighting & Color Consistency** | Key-light direction stability, specular response, exposure discipline, Rec.709-consistent color grading. | `lighting_flicker`, abrupt white-balance shifts, floating shadows |
| **4. Camera Grammar & Framing** | Shot scale, optical perspective, focal-plane consistency, intentional pan/dolly/rack-focus behavior. | `framing_error`, unintended warp/zoom, horizon drift |
| **5. Prompt Adherence** | Faithfulness to subject, action sequence, temporal beats, negative constraints, and style instructions. | `prompt_mismatch`, omitted secondary actions, `text_garbling` |
| **6. Audio-Visual Sync** *(when audio present)* | Dialogue lip-sync precision, foley/SFX impact timing, acoustic room match. | `lip_sync_drift`, out-of-phase transient SFX |

---

## JSON Schema Template

Machine-readable validation schema: [`schemas/video_eval_v1.schema.json`](schemas/video_eval_v1.schema.json)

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

---

## License

MIT License. See [LICENSE](LICENSE).
