# contracts-app

> **Status: Prototype / Reference**
> Active development has moved to the [DobieCore](https://github.com/sabrebluedobie/dobiecore-app) suite. This repo is preserved as a reference scaffold for building the DobieCore Contracts module.

---

## What This Is

An early-stage prototype for an AI-powered contract generator, built with Next.js and shadcn/ui. The goal was to allow users (primarily web design/dev freelancers) to fill out a simple form and generate a professional client contract ready to send.

This functionality is planned as a module inside DobieCore — the Bluedobie Developing content and business tools suite — alongside existing modules for captions, blog writing, prewriting, and image prompts.

## DobieCore Roadmap Context

The contracts module comes **after** the Shared Context Vault, which is the next major feature planned for DobieCore.

The **Shared Context Vault** sits on top of the existing Brand Voice system and acts as a persistent business brain for each user. Rather than the AI working only from brand voice settings, the vault stores richer context about the business — its goals, audience, services, tone, and history — so every module uses a shared, deep understanding of who the client is and what they're trying to accomplish. This makes onboarding faster and AI output more accurate and consistent across all modules.

**Planned build order:**
1. ✅ Brand Voice (complete)
2. 🔧 Shared Context Vault (next)
3. 📋 Contracts Module (this repo → future DobieCore module)

## Planned Features (for DobieCore Contracts Module)

- Form-based contract builder (client name, project scope, payment terms, deliverables, timeline)
- AI-generated contract copy based on user inputs and brand voice settings
- Downloadable/copyable output
- Credit-based generation consistent with the DobieCore credit system

## What's Here

The scaffolding is a fresh Next.js 14 (App Router) project with shadcn/ui components already installed. The form UI components (`button`, `card`, `input`, `select`, `textarea`) are in place and ready to wire up.

```
contracts-app/
├── src/
│   ├── app/
│   │   ├── page.tsx        # Entry point (default Next.js — not yet built out)
│   │   ├── layout.tsx
│   │   └── globals.css
│   └── components/
│       └── ui/             # shadcn/ui: button, card, input, select, textarea
├── next.config.ts
├── tailwind.config.ts
└── tsconfig.json
```

## Stack

- [Next.js 14](https://nextjs.org/) (App Router, TypeScript)
- [Tailwind CSS](https://tailwindcss.com/)
- [shadcn/ui](https://ui.shadcn.com/)

## Related: DobieCore

DobieCore is the parent suite this contracts module will live in. Key repos:

| Repo | Description |
|---|---|
| `dobiecore-app` | Main React + Vite frontend (captions, blog, prewriting, image prompts, brand settings) |
| `dobiecore-remix-worker` | Cloudflare Worker backend — AI generation, credit system, brand voice |

When building out the contracts module inside DobieCore, this repo serves as a reference for the intended UI structure and component choices.

## Local Dev (if needed)

```bash
npm install
npm run dev
```

Runs at `http://localhost:3000`.

## Author

[Bluedobie Developing](https://www.bluedobiedev.com) — Melanie Brown
