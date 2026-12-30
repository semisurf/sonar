<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/images/hero-dark.svg">
  <img src="public/images/hero-light.svg" width="100%" alt="Sonar. Agents for the physical world.">
</picture>
</p>

<p align="center">
<a href="https://github.com/semisurf/sonar/commits/main"><img src="https://img.shields.io/github/last-commit/semisurf/sonar?style=flat-square&labelColor=15191c&color=e8480c" alt="Last commit"></a>
<a href="https://nextjs.org"><img src="https://img.shields.io/badge/Next.js-16-e8480c?style=flat-square&labelColor=15191c" alt="Built with Next.js 16"></a>
</p>

**Sonar** is open-source Physical AI infrastructure enabling autonomous agents to perceive, reason, build, manage and act in the physical world.

> [!NOTE]
> Just getting started. This repository currently holds the web app scaffold. The sections below describe what is being built, not finished features.

## Quick start

Requires Node.js 20.9 or later.

```bash
git clone https://github.com/semisurf/sonar.git
cd sonar
npm install
npm run dev
```

Then open http://localhost:3000.

## What we're building

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/images/perceive-dark.svg">
  <img src="public/images/perceive-light.svg" width="410" alt="Perceive: Turn what sensors pick up into a picture of the space an agent is working in.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/images/reason-dark.svg">
  <img src="public/images/reason-light.svg" width="410" alt="Reason: Weigh the options and choose the next move before anything in the room moves.">
</picture>
</p>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/images/build-dark.svg">
  <img src="public/images/build-light.svg" width="410" alt="Build and manage: Put things together, keep track of them, and look after the work over time.">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/images/act-dark.svg">
  <img src="public/images/act-light.svg" width="410" alt="Act: Carry the plan out through machines, then sense again to see what changed.">
</picture>
</p>

## How it will work

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/images/flow-dark.svg">
  <img src="public/images/flow-light.svg" width="100%" alt="Planned loop: perceive the space, reason about it, build what's needed, manage the work, act in the world, then sense again.">
</picture>
</p>

## Development

| Command         | Description              |
| --------------- | ------------------------ |
| `npm run dev`   | Start the dev server     |
| `npm run build` | Build for production     |
| `npm start`     | Run the production build |
| `npm run lint`  | Run ESLint               |

Built with Next.js, React, TypeScript and Tailwind CSS. The app lives in `app/`.

---

More from semisurf: [Coral](https://github.com/semisurf/coral) · [Atlantis](https://github.com/semisurf/atlantis) · [Swash](https://github.com/semisurf/swash)
