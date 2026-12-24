# 🧠 Prompt Master

### _The AI that asks the questions you forgot to ask._

**[▶ Live demo: promptmaster2.ai.studio](https://promptmaster2.ai.studio/)**

Most people know what they want AI to do — they just struggle to explain it.
Prompt Master reverses the process: instead of asking you to write a prompt,
it interviews you like a consultant, finds the missing information, and
generates a complete, model-tailored master prompt for you.

> **Mission:** to bridge human thinking and AI understanding by helping
> anyone — from complete beginners to professionals — master AI communication
> through intelligent conversation.
>
> Great prompts are not written. They are discovered through conversation.

## ✨ What it does

1. **Adaptive interview** — Prompt Master asks dynamic follow-up questions
   based on your answers. There is no fixed questionnaire; every interview
   adapts to your goal, your answers, and what is still missing.
2. **Expert consultants** — the interview switches between specialized
   consultants (business, website/app, study, content creation, and more
   defined in `src/lib/experts.ts`).
3. **Missing-information tracking & goal lock** — the engine tracks which
   details are still needed for a complete prompt and keeps the conversation
   anchored to your original goal.
4. **Prompt evaluation** — generated prompts are scored and benchmarked by a
   dedicated evaluator (`src/lib/prompt-evaluator.ts`,
   `src/lib/prompt-benchmark.ts`) before being presented.
5. **AI Optimization Engine** — the final output is not one generic prompt.
   The engine (`src/lib/ai-optimization-engine.ts`) produces platform-native
   master prompts tailored for **ChatGPT, Claude, Gemini, Perplexity, Grok,
   Cursor, and Windsurf**, with anti-fabrication discipline built into the
   generated instructions.
6. **Threads & saved prompts** — conversations are organized into threads,
   and finished prompts can be saved and revisited. Optional Firebase
   authentication enables cloud sync (`src/lib/cloud-db.ts`,
   `firestore.rules`).
7. **Natural language in, any language** — the interview understands typos,
   slang, short answers, and mixed Bangla–English conversation.

## 🏗 Architecture

```
User
  │
  ▼
Greeting & intent detection
  │
  ▼
Expert selection            (src/lib/experts.ts)
  │
  ▼
Project understanding       (src/lib/project-understanding-engine.ts)
  │
  ▼
Adaptive interview          (src/lib/interview-intelligence.ts)
  │   dynamic questions · missing-info tracking · goal lock
  ▼
Prompt evaluation           (src/lib/prompt-evaluator.ts / prompt-benchmark.ts)
  │
  ▼
AI Optimization Engine      (src/lib/ai-optimization-engine.ts)
  │   7 platform-native master prompts
  ▼
Final prompt card           (src/components/final-prompt-card.tsx)
```

The chat API route (`src/routes/api/chat.ts`) streams responses from the AI
provider layer (`src/lib/ai-provider.ts`, Google Gemini via the Vercel AI
SDK), with deterministic fallback handling if a stream fails.

## 🛠 Tech stack

| Layer | Technology |
| --- | --- |
| Framework | TanStack Start (React 19, TypeScript, file-based routing, SSR) |
| Styling / UI | Tailwind CSS 4, Radix UI, shadcn-style components, Motion, Lucide |
| AI | Google Gemini via Vercel AI SDK (`ai`, `@ai-sdk/google`, `@ai-sdk/react`) |
| Auth & cloud sync | Firebase (Auth + Firestore) |
| Data / forms | TanStack Query, React Hook Form, Zod |
| Tooling | Vite, ESLint, Prettier, Bun / npm |

## 🚀 Getting started

```bash
git clone https://github.com/kiyotaka0484/Prompt-Master.git
cd Prompt-Master
npm install
cp .env.example .env.local   # then fill in your keys
npm run dev                  # http://localhost:3000
```

### Environment variables

Names only — see `.env.example` for where to obtain each key. Never commit
real secrets.

| Variable | Required | Purpose |
| --- | --- | --- |
| `GEMINI_API_KEY` | Yes | Server-side Gemini provider for live consultation & generation |
| `GOOGLE_GENERATIVE_AI_API_KEY` | Yes | Google Generative AI key used by the AI SDK provider |
| `VITE_FIREBASE_API_KEY` | Optional | Firebase client key for cloud authentication & sync |
| `FIREBASE_API_KEY` | Optional | Firebase API key |

### Scripts

| Script | What it does |
| --- | --- |
| `npm run dev` | Dev server on port 3000 |
| `npm run build` | Production build |
| `npm run build:dev` | Development-mode build |
| `npm run preview` | Preview the production build |
| `npm start` | Run the production server (`server.js`) |
| `npm test` | Run the test suite (`tests/**/*.test.ts`) |
| `npm run lint` | ESLint |
| `npm run format` | Prettier over `src/` |

## 📁 Project structure

```
src/
  routes/          File-based routes: landing (/), chat (/chat/$threadId),
                   API route (api/chat.ts), root shell (__root.tsx)
  components/      Chat window, thread sidebar, final prompt card,
                   saved-prompts & auth modals, landing, ui/ primitives
  lib/             Core engines:
                     interview-intelligence.ts      adaptive interview
                     project-understanding-engine.ts
                     ai-optimization-engine.ts      7 platform prompts
                     prompt-evaluator.ts / prompt-benchmark.ts
                     experts.ts                     consultant personas
                     ai-provider.ts                 Gemini provider layer
                     firebase.ts / cloud-db.ts / threads.ts
  contexts/ hooks/ assets/
tests/             Engine, provider, feasibility, and security tests
```

## 🧪 Tests

The `tests/` directory covers the interview intelligence, AI optimization
engine, project understanding engine, prompt evaluator/benchmark, AI provider,
and credential security. Run them with `npm test`.

## 📅 Roadmap

- [x] Adaptive interview mode with dynamic question planning
- [x] Expert consultants
- [x] Missing-information tracking, goal lock, prompt quality scoring
- [x] AI Optimization Engine — 7 platform-native master prompts
- [x] Threads, saved prompts, optional Firebase cloud sync
- [x] Public live demo — [promptmaster2.ai.studio](https://promptmaster2.ai.studio/)
- [ ] AI model recommendation engine
- [ ] Long-term memory & prompt learning mode
- [ ] Team collaboration & prompt marketplace

## 📄 License

MIT — see [LICENSE](LICENSE).

## 🤝 Contributing

Issues and pull requests are welcome.

## 👨‍💻 Author

**Md. Naziur Rahman** — Computer Science & Engineering, North South University

---

<div align="center">

Building the future of human–AI communication.

</div>
