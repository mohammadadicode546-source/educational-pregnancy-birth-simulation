# Educational Pregnancy & Birth Simulation

An interactive, browser-based 3D educational simulation of late pregnancy, fetal positioning, External Cephalic Version (ECV), and labor/birth. Built as a single-file HTML experience using Three.js.

> **Educational use only.** This is a visual learning/demo tool, not medical advice, diagnosis, or a substitute for professional clinical training or care.

## Live Demo
Once GitHub Pages is enabled for this repository, the simulation will be available at:
`https://mohammadadicode546-source.github.io/educational-pregnancy-birth-simulation/`

## Features
- **Full-body 3D model** with adjustable skin tone and maternity top
- **Gestational progression** (Week 12–40) with realistic belly growth/shape changes
- **Soft-tissue belly physics** (deformable bump, movement/breathing response)
- **Fetal positioning & X-ray view** (cephalic, breech, transverse/shoulder presentations)
- **Interactive ECV workflow** (exam-bed mode, step-by-step ECV controls, rotation progress/tone/FHR indicators)
- **Live exam monitor** (procedural B-mode-style ultrasound view, Doppler/FHR display)
- **Interactive labor & birth mode** (contraction waves, dilation/station/stamina, pushing, crowning, delivery stages)
- **Camera & UI controls** (1st/3rd person, exam views, hide/show UI, sound toggle)

## Controls (quick reference)
- **V** — Toggle 1P / 3P camera
- **W / A / S / D** — Walk (3P mode)
- **K** — Hand on belly
- **L** — Lift top
- **H** — Hide/show UI
- **C** — Cycle exam/birth camera views
- **B** — Breathe (during labor)
- **Space** — Push (during labor contractions)
- **F** — Fundal pressure (during pushing stage, educational simulation only)

UI buttons also provide access to exam mode, X-ray, labor/birth, sound, and ECV/labor panels.

## Run Locally
No build step required.

1. Download/clone this repository.
2. Open `index.html` (or `expecting_v5_full_body_realistic_belly_physics_ecv_interactive_birth.html`) in a modern desktop browser.

For best results, use a recent version of Chrome, Edge, or Firefox.

## Host on GitHub Pages
1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `(root)`
4. Save. Your site will be published at the GitHub Pages URL for this repo.

## Project Files
- `index.html` — Main entry file for hosting (GitHub Pages friendly)
- `expecting_v5_full_body_realistic_belly_physics_ecv_interactive_birth.html` — Original simulation filename/version

## Disclaimer
This simulation is for **educational and demonstration purposes only**. It simplifies complex anatomy and clinical procedures and should **not** be used for medical decision-making, diagnosis, or treatment guidance. In real clinical situations, consult qualified healthcare professionals.
