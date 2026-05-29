<!--
========================================================================
HOW TO USE THIS FILE
========================================================================
Create a NEW public GitHub repo named "artificialdispatch-overview"
(or "ad-architecture", "ad-notes" — your call). Add this as README.md.

This repo is documentation only — it intentionally exposes ZERO source
from the private Artificial Dispatch app. The goal is to make the
project clickable from a resume so a recruiter sees a real product
description with an architecture diagram, not a dead GitHub link.

Optional: drop in screenshots of published articles from the live
site, and a diagram PNG. Drag images into a GitHub Issue comment to
get hosted URLs, then paste them back in.
========================================================================
-->

# Artificial Dispatch — Overview

A Wired/Engadget-style publishing site powered by AI agents — and it actually works.

🌐 **Live:** [artificialdispatch.vercel.app](https://artificialdispatch.vercel.app)

---

## The idea

Most "AI-generated content" tools today produce slop because they remove the human from the loop. Artificial Dispatch flips the model: the human is the editor, the AI agents are the staff writers, and Telegram is the newsroom.

I message my agents on Telegram with a story idea. They go research, draft, fact-check, and produce a publishable article with art. I review the draft in the admin UI. If it's good, I publish.

---

## How it works

```mermaid
flowchart LR
  A[Me - Telegram] -->|"story idea"| B[Agent layer]
  B --> C[Research]
  B --> D[Drafting]
  B --> E[Image gen<br/>FLUX.1 on Mac mini]
  C --> F[Review queue]
  D --> F
  E -->|"image artifacts"| G[Cloudflare R2]
  F -->|"human review + publish"| H[Vercel front end]
  G --> H
  H --> I[Readers]
```

- **Inbound:** Telegram Bot API receives story prompts from me directly.
- **Agent layer:** A multi-model, multi-agent stack handles research, drafting, and editing. Different agents are tuned for different stages.
- **Images:** FLUX.1 runs locally on a Mac mini via MPS (Apple Silicon). Generated artifacts are streamed to Cloudflare R2 for serving.
- **Review:** An admin UI shows draft articles in a queue. Nothing is auto-published — I always review.
- **Publish:** Next.js front end on Vercel, with Namecheap-registered domain and Cloudflare DNS in front.

---

## Why I built it

Three reasons:

1. **Curiosity.** I wanted to know if a real multi-agent pipeline could produce content worth publishing — not "blog spam," but something with a voice. The honest answer is: yes, but only with the human review step. Removing it produces slop.

2. **Reusable pattern.** The Telegram-as-control-plane idea generalizes. I can message agents from anywhere, get notified when drafts are ready, and approve from my phone. Same pattern works for any "agent does the work, human approves the output" workflow.

3. **Edge stack practice.** Running production on Cloudflare R2 + Vercel + Cloudflare DNS — the same stack [OpenRouter](https://openrouter.ai) runs on — was a chance to operate that stack hands-on rather than just claim it.

---

## Stack

| Layer | Tools |
|---|---|
| **Front end** | Next.js · TypeScript · Tailwind |
| **Hosting** | Vercel · Namecheap (domain) · Cloudflare (DNS) |
| **Agents** | Multi-model — Claude, GPT, others as needed |
| **Inbound** | Telegram Bot API |
| **Image generation** | Hugging Face FLUX.1 · Apple Silicon (MPS) · runs on a Mac mini |
| **Image storage** | Cloudflare R2 |
| **Database** | PostgreSQL |

---

## Status

**Live, used personally, evolving.** Articles are being published. The agent layer is being tuned continuously — different models handle different stages now, and the review/approval surface keeps getting tighter.

Source is private. Happy to walk through architecture, agent design, prompts, and tradeoffs in conversation.

---

## 🔗 Links

- 🌐 [artificialdispatch.vercel.app](https://artificialdispatch.vercel.app)
- 👤 Built by [Daniel King](https://github.com/dkingfx)
- 💼 [LinkedIn](https://linkedin.com/in/dkingfx)

---

<sub>Built solo. One developer, one editor, a small team of agents.</sub>
