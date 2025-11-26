# Langflow AI Engineer Basic Challenge 2 — Image Generation Node

Design and implement a new **Image Generation** node in Langflow that lets users pick between multiple image models. The exercise assesses your ability to set up Langflow locally, extend the component system (backend and UI), and ship production-ready code. All models are consumed via hosted APIs—no self-hosted inference required.

---

## Table of Contents

- [What You Will Build](#what-you-will-build)
- [Environment Setup (Quick Start)](#environment-setup-quick-start)
- [Feature Requirements](#feature-requirements)
  - [Backend Component](#backend-component)
  - [Frontend / UX](#frontend--ux)
  - [Tests](#tests)
  - [Docs & Deliverables](#docs--deliverables)
- [Provider Registry Guidance](#provider-registry-guidance-you-can-adjust-but-keep-it-simple)
- [Common Pitfalls to Avoid](#common-pitfalls-to-avoid)
- [Submission Checklist](#submission-checklist)
- [Evaluation Rubric](#evaluation-rubric)
- [Tips](#tips)

---

## What You Will Build

- A new Image Generation node/component exposed in the Langflow canvas with a **model selector** supporting:
  - **OpenAI `gpt-image-1`** (sizes: `1024x1024`, `1792x1024`, `1024x1792`)
  - **FLUX** (e.g., Replicate `black-forest-labs/flux-schnell` or fal.ai equivalent) models.
- Provider-aware inputs (API keys, model options) and sensible defaults:
  - prompt, size/ratio, number of images
  - optional negative prompt / seed / guidance
- Outputs that return image data (URLs or base64) wrapped in Langflow’s `Data` type and render cleanly in the UI.
- Tests plus a short usage note so we can run and verify your work.
- Suggested effort: **4–6 hours** end-to-end, including tests and docs.

---

## Environment Setup (Quick Start)

1. **Prereqs:**  
   - Python **3.10–3.13**  
   - `uv` ≥ **0.4**  
   - **Node 22 + npm**  
   - `make`

2. **Install dependencies:**
   ```bash
   make init