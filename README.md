<div align="center">

# Ibrahim Abasiz

**BSc Computer Science & Informatics (AI) Graduate — University of Johannesburg**

*Building applied AI systems and offline-first software · Open to Graduate SWE & Junior AI/ML roles*

[![Location](https://img.shields.io/badge/Johannesburg-South%20Africa-111827?style=flat-square&logo=googlemaps&logoColor=38BDF8)](https://github.com/1brah1m-aba512)
[![Email](https://img.shields.io/badge/Email-ibrahimabasiz786%40gmail.com-111827?style=flat-square&logo=gmail&logoColor=EA4335)](mailto:ibrahimabasiz786@gmail.com)
[![Status](https://img.shields.io/badge/Status-Open%20to%20Graduate%20Roles-065F46?style=flat-square)](mailto:ibrahimabasiz786@gmail.com)

</div>

---

### About

Computer Science & Informatics graduate specializing in **Artificial Intelligence** at the University of Johannesburg (completed 2026). I enjoy turning math-heavy ideas and real everyday problems into working software — from gradient-free neural control systems built from scratch to production mobile apps.

---

### Featured Projects

#### [PatchAnvil](https://github.com/1brah1m-aba512/patchanvil) — Test-Driven Bug-Fixing CLI Agent
> *Public Repo · Pure Python 3.11+ (Zero Runtime Dependencies) · 141 Tests · CI Passing*

Built a pure-Python autonomous debugging CLI agent that runs `pytest` inside a guarded subprocess, investigates stack traces with read/search/edit tools, verifies patches via compile checks and test re-runs, and rolls back broken edits automatically.

| Benchmark *(15-Task Eval Suite)* | Single-Shot LLM | PatchAnvil Agent Loop | Hard-Tier Lift |
| :--- | :---: | :---: | :---: |
| **Nemotron 3 Ultra** *(OpenRouter)* | 9/15 (60.0%) | **15/15 (100.0%)** | **1/5 → 5/5** |
| **Gemini 3.5 Flash-Lite** *(Gemini API)* | 8/15 (53.3%) | **15/15 (100.0%)** | **1/5 → 5/5** |
| **Qwen3.5-4B Q4_K_M** *(Local RTX 2050 4 GB, offline)* | 5/15 (33.3%) | **13/15 (86.7%)** | **1/5 → 4/5** |

- Enforces workspace path confinement (including hardlink checks), test-file & config edit locks, secret isolation, bounded I/O, and JSON/Markdown execution traces across Gemini, OpenRouter, and local Ollama / llama.cpp.
- **Real-world OSS validation (SWE-bench style):** Replayed real historical bug commits in isolated checkouts — fixed [`pallets/click`](https://github.com/pallets/click) (`f67c2bb`, 38s, 5 steps, **2,091 full-suite tests passing** with 0 regressions) and [`pypa/packaging`](https://github.com/pypa/packaging) (`31b2d01`, PR #1492, 4 steps, **semantically identical** to the upstream maintainer's fix) using `Nemotron 3 Ultra`.

---

#### Autonomous Rocket Lander — PSO + Kolmogorov-Arnold Networks (KAN)
> *Final-Year AI Research Project · Python, NumPy, HTML5 Canvas*

Built a from-scratch **`[6 → 4 → 2]` Kolmogorov-Arnold Network** (384 parameters, cubic B-splines) trained with **parallel multi-core Particle Swarm Optimization** to autonomously land a SpaceX-style vertical rocket under nonlinear 2D physics and crosswinds up to 50 km/h.

| Metric *(50-Flight Monte Carlo)* | KAN `[6 → 4 → 2]` *(384 params)* | MLP Baseline *(418 params)* |
| :--- | :---: | :---: |
| **Safe Landing Rate** | **100.0% (50/50)** | 0.0% (0/50) |
| **Avg Impact Speed** | **0.20 m/s** | 36.15 m/s |
| **Avg Pad Accuracy** | **0.68 m** | 71.22 m |
| **Avg Terminal Tilt** | **1.11°** | 170.75° |

- Implemented Cox-de Boor B-spline evaluation, coarse-to-fine grid refinement (`5 → 12` control points), and a zero-dependency **60 FPS Web Mission Control** showing live spline activations.

---

#### IronTrack — Offline-First Workout Tracker & Physique Vault
> *Private Commercial Project · v1.2.1 · Submitted for Google Play Production*

Privacy-first fitness tracker designed to run completely offline with zero account lock-in.

- **Stack:** Kotlin, Jetpack Compose, Room DB (v6 migrations), Hilt DI (Android) · React, TypeScript, Capacitor & GitHub Actions iOS builds (Web/iOS)
- **Engineering highlights:** Multi-app CSV importer (Hevy, Strong, FitNotes), full `.irontrack` JSON v2 backup/restore, Epley/Brzycki estimated 1RM analytics, foreground rest-timer service, side-by-side physique comparison vault, 12 dynamic launcher icons, and JUnit/Vitest unit tests.

---

### Technical Toolkit

**Core Languages & Environment**

![Python](https://img.shields.io/badge/Python-111827?style=flat-square&logo=python&logoColor=3776AB)
![C++](https://img.shields.io/badge/C++-111827?style=flat-square&logo=cplusplus&logoColor=00599C)
![Java](https://img.shields.io/badge/Java-111827?style=flat-square&logo=openjdk&logoColor=ED8B00)
![Linux](https://img.shields.io/badge/Linux-111827?style=flat-square&logo=linux&logoColor=FCC624)
![Git](https://img.shields.io/badge/Git-111827?style=flat-square&logo=git&logoColor=F05032)

**Also Built & Shipped With**

![NumPy](https://img.shields.io/badge/NumPy-111827?style=flat-square&logo=numpy&logoColor=4DABCF)
![Kotlin](https://img.shields.io/badge/Kotlin-111827?style=flat-square&logo=kotlin&logoColor=7F52FF)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-111827?style=flat-square&logo=jetpackcompose&logoColor=4285F4)
![TypeScript](https://img.shields.io/badge/TypeScript-111827?style=flat-square&logo=typescript&logoColor=3178C6)
![React](https://img.shields.io/badge/React-111827?style=flat-square&logo=react&logoColor=61DAFB)
![SQLite / Room](https://img.shields.io/badge/SQLite%20%2F%20Room-111827?style=flat-square&logo=sqlite&logoColor=003B57)
![pytest](https://img.shields.io/badge/pytest-111827?style=flat-square&logo=pytest&logoColor=0A9EDC)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-111827?style=flat-square&logo=githubactions&logoColor=2088FF)

---

<div align="center">

*Always open to graduate software engineering, AI/ML, and collaboration opportunities — reach out at [ibrahimabasiz786@gmail.com](mailto:ibrahimabasiz786@gmail.com).*

</div>
