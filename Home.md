# Brainiac Developer Wiki

Welcome to the internal technical specifications and architectural documentation for the **Brainiac** cognitive intelligence platform.

---

## Technical Index

- [[Architecture-and-Data-Flow]]
- [[WebGL-3D-Rendering-Pipeline]]
- [[Psychometrics-Engine-and-Scoring]]
- [[Backend-LLM-Inference-Gateway]]

---

## Architectural Overview

Brainiac unifies client-side 3D WebGL anatomical rendering, empirical psychometrics, and LLM inference:

- **Frontend:** React 19 single-page application bundled with Vite.
- **Graphic Pipeline:** Three.js via `@react-three/fiber` and `@react-three/drei` with procedural GLSL shaders.
- **Audio Synthesis:** Web Audio API oscillator synthesis generating custom frequency soundscapes.
- **Backend Service:** Node.js / Express proxy providing multi-tier LLM fallbacks (Gemini 2.5 Flash primary).