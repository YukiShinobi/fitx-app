<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=220&text=FITX&fontAlignY=38&desc=LEGACY%20FITNESS%20PROTOTYPE&descAlignY=58&color=0:050505,55:202020,100:5a1616&fontColor=f5f5f5&descColor=d4d4d4" width="100%" />

![Status](https://img.shields.io/badge/status-runnable%20legacy%20prototype-7a1f1f?style=for-the-badge)
![React](https://img.shields.io/badge/React-19-111111?style=for-the-badge&logo=react)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-2b2b2b?style=for-the-badge&logo=javascript)
![Recharts](https://img.shields.io/badge/data-Recharts-4b5563?style=for-the-badge)

**An early fitness-product experiment that helped shape the thinking behind Project Creation.**

</div>

---

## What is implemented

- daily fitness habit checklist
- interactive completion state
- simple progress-point scoring
- animated daily progress bar
- Recharts momentum graph
- daily log action
- streak and weekly-score cards
- adjustable target score
- responsive dark UI

The prototype is intentionally compact. It demonstrates the product ideas FITX was exploring without pretending the old experiment is production-ready.

## Run locally

```bash
npm install
npm start
```

Production build:

```bash
npm run build
```

## Why this repo exists

FITX was one of my earlier attempts at building a fitness experience that felt more motivating than a standard tracker.

It explored:

- workout and progress tracking
- visual analytics
- consistency feedback
- personal goals
- gamified progression
- mobile-first UX
- motivating feedback loops

Some ideas worked. Some did not. That experimentation exposed weaknesses in scope, architecture, persistence and UX before those lessons were carried forward.

## Product lineage

```txt
Early fitness experiments
        ↓
FITX
        ↓
Gamified Fitness App
        ↓
lessons from failed / incomplete approaches
        ↓
Project Creation
```

## Stack

```txt
Frontend      React 19
Charts        Recharts
Testing       Testing Library
Build         React Scripts
Runtime       JavaScript / Web
```

## What this experiment taught me

```txt
• a strong idea still needs durable architecture
• progression systems need persistent data
• dashboards need clear information hierarchy
• mobile-first design should be intentional from the start
• gamification works best when tied to real behaviour
• product identity should be defined before features multiply
```

## Current status

Preserved as a **runnable legacy learning project**. It shows part of the path from an early interactive concept toward the more serious product thinking I use now.

---

<div align="center"><b>EXPERIMENT → LEARN → REBUILD BETTER</b></div>


## Scope and maintenance — October 2026

Early fitness proof of concept. The maintained product direction is [Project Creation](https://github.com/YukiShinobi/project-creation); this repository is preserved for experiments and lessons learned.

These repositories document individual experiments or products. A README describes the codebase but is not a claim of independently verified production availability. For current flagship work see [Project Creation](https://github.com/YukiShinobi/project-creation), [Veyra](https://github.com/YukiShinobi/YukiShinobi-veyra), and [Simply Management](https://github.com/YukiShinobi/SIMPLYMANAGEMENT-WEBSITE).

## Explore the legacy prototype

Install the declared React dependencies and use `npm start` for the development UI or `npm run build` for a static build. [src/App.js](src/App.js) contains the application view and [src/styles.css](src/styles.css) its styling. Inspect the screen and compare its state/persistence boundary with [Project Creation](https://github.com/YukiShinobi/project-creation); this remains a legacy experiment rather than the active product. Build and browser checks were not rerun for this documentation-only update.
