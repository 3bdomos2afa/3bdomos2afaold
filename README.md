# Old Portfolio

> [Illustrated case study](https://github.com/3bdomos2afa/3bdomos2afa/blob/main/work/first-portfolio.md): what the project does, implementation choices and links into the source.

![Next.js](https://img.shields.io/badge/Next.js-111111?style=flat) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

The first version of my personal portfolio, built with Next.js. Kept here for reference. My current portfolio lives at [3bdomos2afa.github.io](https://3bdomos2afa.github.io).

## Preview

![Local production build preview](docs/preview.svg)

## Tech stack

- Next.js, React, TypeScript
- Tailwind CSS
- Three.js (react-three-fiber + drei) for 3D scenes
- GSAP animations

## What this version explores

- **3D on the web:** Three.js with React Three Fiber and Drei.
- **Motion:** GSAP and Framer Motion are part of this version’s toolset.
- **Structure:** The [Next.js page](app/page.tsx) is the entry point, with TypeScript for the application and Tailwind CSS for styling.

This is the first version, kept for reference. The current portfolio uses a different stack and is maintained [in its own repository](https://github.com/3bdomos2afa/3bdomos2afa.github.io).

## Run locally

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Build check

```bash
npm ci --ignore-scripts
npm run build
```

A GitHub Actions build workflow is included. The production build was checked locally with Node.js 22.