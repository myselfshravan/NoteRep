<div align="center">

# NoteRep

### The campus super-app one student built for MSRIT: every semester's notes, your results in one tap, and AI bots that answer in under a second.

[![Live site](https://img.shields.io/badge/live-noterep.vercel.app-0a6dd6)](https://noterep.vercel.app)
[![CI](https://github.com/githubhosting/NoteRep/actions/workflows/ci.yml/badge.svg)](https://github.com/githubhosting/NoteRep/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Next.js 14](https://img.shields.io/badge/Next.js-14-black?logo=nextdotjs)](https://nextjs.org)
[![Groq](https://img.shields.io/badge/AI-Groq-f55036)](https://groq.com)
[![Firebase](https://img.shields.io/badge/Firebase-realtime-ffca28?logo=firebase&logoColor=black)](https://firebase.google.com)
[![PWA](https://img.shields.io/badge/PWA-installable-5a0fc8?logo=pwa)](https://noterep.vercel.app)
[![Views](https://img.shields.io/badge/views-100K%2B-blue)](https://noterep.vercel.app)
[![Commits](https://img.shields.io/badge/commits-320%2B-brightgreen)](https://github.com/githubhosting/NoteRep/commits/main)

![NoteRep: notes, results and AI bots for MSRIT students](https://cdn.hashnode.com/res/hashnode/image/upload/v1687677374025/e87015a0-b063-4208-8eb6-165222be5c8f.png?w=1600&h=840&fit=crop&crop=entropy&auto=compress,format&format=webp)

**[Open NoteRep](https://noterep.vercel.app)** · [Report a bug](https://github.com/githubhosting/NoteRep/issues) · [Join the Discord](https://discord.gg/YqqfGsatw4)

</div>

## The story

What started in 2020 as one student's notes folder is now **MSRIT's go-to academic companion**. NoteRep pulls **100,000+ views**, serves **1,000+ daily active users**, ranks **#1 on Google** and scores **98/100 on PageSpeed**. Behind it: **4 AI bots**, **320+ commits since 2022**, and **one developer** who designs, builds and runs all of it.

## What's inside

- **Notes for every semester.** Curated Google Drive folders for every course in CSE (AI & ML) and Cyber Security, semesters 3 to 8, plus the syllabus PDFs.
- **Mini SIS.** Log in once with your USN and date of birth. See your CGPA, your SGPA history, the SEE marks you need for every grade, and three predicted SGPAs: minimum, most likely and maximum.
- **NoteRep Bot.** An AI study assistant on Groq with a Fun Mood switch. Every answer shows its response time.
- **Roast and Compliment bots.** They read your actual marks, then roast your semester or hype it up. An Exam-Roast bot completes the set.
- **Live chat rooms.** Anyone can read. Posting takes one Google sign-in.
- **Syllabus GPT and Calculla.** A syllabus bot for CSE (AI ML & CY), and a GPA estimator featured in the Streamlit gallery.
- **An installable app.** Add NoteRep to your home screen, and pages you have opened load even when the network drops.

## How it works

```mermaid
flowchart LR
    browser["Student's browser or installed PWA"]
    subgraph Vercel
        pages["Next.js 14 pages, prerendered"]
        proxy["/api/chat"]
    end
    groq["Groq: gpt-oss-20b, then gpt-oss-120b"]
    firebase[("Firebase: Firestore, Realtime Database, Auth")]
    sis["reconnect-msrit API"]

    browser --> pages
    browser -->|bot messages| proxy
    proxy -->|server-side key| groq
    browser -->|live chat, bot persona, sign-in| firebase
    browser -->|Mini SIS lookup| sis
```

- **Server-side AI proxy.** The bots call `/api/chat`, a Next.js API route that holds the Groq key, so the key never reaches the browser. It tries `openai/gpt-oss-20b` first and falls back to `openai/gpt-oss-120b`. Set `GROQ_MODELS` to swap models without touching code. Requests are capped at 60 messages and 60,000 characters, and reasoning effort stays low, so replies come back fast.
- **A persona that updates live.** NoteRep Bot loads its system prompt and few-shot examples from Firestore at runtime, so its personality changes with no redeploy.
- **Static by default.** Every launch page is prerendered at build time and served from Vercel's CDN.
- **Offline-first PWA.** next-pwa generates a Workbox service worker on every production build, with a NetworkFirst cache: 15-second network timeout, 150 entries, 30 days.
- **Observability built in.** Vercel Analytics, Google Tag Manager and Firebase Analytics, with dates of birth scrubbed from logged URLs.
- **Smoke-tested on every push.** CI builds the production bundle, boots `next start` and checks every launch page, the PWA files and the chat API's method guard, without spending a single Groq token.

## Quickstart

You need Node 24 (see `engines` in `package.json`) and npm.

```bash
git clone https://github.com/githubhosting/NoteRep.git
cd NoteRep
npm ci
cp .env.example .env.local   # fill in your Firebase web config; GROQ_API_KEY is optional
npm run dev                  # open http://localhost:3000
```

Check a production build the way CI does:

```bash
npm run build && npm test
```

The Firebase web config is read from `NEXT_PUBLIC_FIREBASE_*` variables in `src/firebaseconfig.js`. Point them at your own Firebase project when you fork; the build fails if the API key is empty.

## Configuration

| Variable | Scope | What it does |
| --- | --- | --- |
| `GROQ_API_KEY` | Server only | Switches on the AI bots. Without it, `/api/chat` answers with an error and the rest of the site works as usual. |
| `GROQ_MODELS` | Server only, optional | Comma-separated model fallback chain, tried in order. Default: `openai/gpt-oss-20b,openai/gpt-oss-120b`. |
| `NEXT_PUBLIC_FIREBASE_*` | Browser (public) | Firebase web config: `API_KEY`, `AUTH_DOMAIN`, `PROJECT_ID`, `STORAGE_BUCKET`, `MESSAGING_SENDER_ID`, `APP_ID`, `MEASUREMENT_ID`. Required to build. |

## Deploy

NoteRep runs on [Vercel](https://vercel.com). Push a commit to `main` with `#deploy` in its message, and `.github/workflows/vercel-deploy.yml` fires the production deploy hook. Separately, `.github/workflows/ci.yml` installs, builds and smoke-tests every push and pull request.

## Contribute

- **Notes.** Use the **Add Notes Here** link on the [home page](https://noterep.vercel.app), or drop files into the "Upload Here" folder inside any course folder. Questions? Ask on [Discord](https://discord.gg/YqqfGsatw4).
- **Code.** Bug reports and pull requests are welcome, and CI checks every one.
- **Your college.** NoteRep is MIT-licensed, so fork it for your campus: swap in your Drive links, point Firebase at your project and add a Groq key.

## License

The code is released under the [MIT License](LICENSE). Course PDFs in `public/documents/`, third-party logos and template-derived UI belong to their respective owners and are not covered by that grant.

## Credits

Designed, built and run by [Shravan Revanna](https://myselfshravan.github.io) since 2020. The name NoteRep came from Gautam Menon.
