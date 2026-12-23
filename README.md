# Bangarigari Balaji — VLSI Design & Verification Portfolio

A responsive React + TypeScript portfolio with a dark semiconductor-inspired visual system.

## Run locally

Requirements: Node.js 18.18+ (Node 20 LTS recommended).

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Production build

```bash
npm run build
npm run preview
```

The production site is generated in `dist/`.

## Personalise before publishing

Edit `src/data.ts`:

- Add your real professional email to `profile.email`.
- Add real LinkedIn and GitHub profile URLs.
- Put your actual resume PDF at `public/resume.pdf`.
- Replace the certification placeholder only with verified credentials.
- Update project statuses only when work has genuinely started or been completed.

The contact form uses the visitor's email app (`mailto:`); it does not transmit or store form submissions. For a hosted backend form, connect a service such as Formspree or your own API.

## Project credibility

The project cards are explicitly marked **Planned**. Their descriptions explain intended scope and proposed verification only. Do not change a status to Completed until RTL, testbench, simulation evidence and documentation are available.

## Stack

- React 18 + TypeScript
- Vite
- Tailwind CSS
- Framer Motion
- Lucide React
