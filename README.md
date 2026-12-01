<div align="center">

<img src="public/echo-logo.png" alt="VocalWell" width="200"/>

# VocalWell Frontend

**Next.js app for voice-health screening: record a 3–5 second sustained "aaah" in the browser, get a screening
result for laryngitis and vocal polyps from the [vocalB](https://github.com/auraCodesKM/vocalB) API, and download a
PDF report with your measured jitter, shimmer and HNR. Started as the 1st-place project of 436 teams at Swasth-a-thon,
IIT Delhi.**

[![live: vocalwell.vercel.app](https://img.shields.io/badge/live-vocalwell.vercel.app-000000?logo=vercel&logoColor=white)](https://vocalwell.vercel.app)
[![backend: vocalB](https://img.shields.io/badge/backend-vocalB-FFD21E?logo=huggingface&logoColor=black)](https://github.com/auraCodesKM/vocalB)

![Next.js 14](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)
![TypeScript 5](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Supabase: auth](https://img.shields.io/badge/Supabase-auth-3ECF8E?logo=supabase&logoColor=white)
![Tailwind + Radix](https://img.shields.io/badge/Tailwind-Radix%20UI-06B6D4?logo=tailwindcss&logoColor=white)

</div>

- **Live app:** [vocalwell.vercel.app](https://vocalwell.vercel.app) (Google sign-in) · **API:** `https://auracodes-vocalwell-backend.hf.space`
- **Model, evaluation and API docs:** [`auraCodesKM/vocalB`](https://github.com/auraCodesKM/vocalB)

**Research prototype, not a diagnostic device.** The screening model scores 0.51 balanced accuracy (3 classes, chance
0.33) and 0.70 for healthy vs any pathology on 169 held-out speakers of the Saarbrücken Voice Database; see the
backend's model card for the evaluation and its limits.

<img src="screenshots/homepage.png" width="100%" alt="VocalWell homepage"/>

## What it does

| Area | What the user gets | Where |
|---|---|---|
| Voice analysis | Record in the browser (auto-stops at 8 s) or upload a `.wav`; the recorder asks for a sustained "aaah", the input the model was trained on | `app/analysis/page.tsx` |
| Results | Screening result, risk level, confidence chart, and a 2-page PDF report (view or download) | `app/analysis/page.tsx`, `lib/config.ts` |
| History | Past analyses saved per user in Supabase; dashboard with counts, trends and risk distribution | `lib/reportService.ts`, `app/dashboard/` |
| Vocal exercises | 8 guided exercises with difficulty tiers, daily streaks and progress | `app/dashboard/exercises/`, `lib/exercises-context.tsx` |
| Auth | Google OAuth through Supabase, protected routes, password reset | `lib/supabase.ts`, `components/protected-route.tsx` |
| Experimental | On-chain report hashes (EduChain testnet, IPFS via Pinata), a resource marketplace, chatbots, and a demo specialist map with placeholder listings | `lib/blockchain.ts`, `app/resource-hub/`, `app/dashboard/doctor-connect/` |

The experimental Web3 features need a funded testnet wallet and `NEXT_PUBLIC_PINATA_JWT`, and are not part of the
screening flow.

## How a recording reaches the model

```
MediaRecorder (webm / ogg / m4a, named by its real container)  or  .wav upload
  → POST {API}/analyze  (multipart field "audio")
  → vocalB: ffmpeg decode → input checks → 11 Praat measures → calibrated classifier
  ← { Class, Prediction, RiskLevel, PlotPath, ReportPath }
  → GET /plot/{PlotPath} (chart) · GET /report/{ReportPath} (PDF) → saved to Supabase history
```

The browser never claims a recording is WAV: `MediaRecorder` output keeps its real MIME type and extension, and the
backend decodes every format. Invalid audio (silence, clipping, under 1 s of voice) comes back as HTTP 400 with a
readable reason.

## Tech stack

| Layer | Used |
|---|---|
| Framework | Next.js 14 (App Router), React, TypeScript 5 |
| UI | Tailwind CSS, Radix UI, Framer Motion, Recharts, Leaflet |
| Auth and data | Supabase (Google OAuth, Postgres) |
| Backend | [vocalB](https://github.com/auraCodesKM/vocalB) Flask API on Hugging Face Spaces |
| Experimental | ethers.js v6, EduChain testnet, Pinata (IPFS) |
| Deployment | Vercel (deploys on push to `main`) |

## Quickstart

```bash
git clone https://github.com/auraCodesKM/VocalF.git && cd VocalF
npm install
cp .env.example .env.local      # then fill in the values below
npm run dev                     # http://localhost:3000
```

| Variable | Required | Value |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | yes | your Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | yes | your Supabase anon key |
| `NEXT_PUBLIC_API_BASE_URL` | yes | `http://localhost:7860` for a local vocalB, or `https://auracodes-vocalwell-backend.hf.space` |
| `NEXT_PUBLIC_PINATA_JWT` | no | only for the experimental IPFS upload |
| `NEXT_PUBLIC_CONTRACT_ADDRESS` | no | EduChain contract (defaults to the deployed one) |

Production build: `npm run build && npm run start`. Supabase setup: enable Google under Authentication → Providers and
add `https://<your-domain>/auth/callback` as a redirect URL. Vercel details: [`VERCEL_DEPLOYMENT.md`](VERCEL_DEPLOYMENT.md).

## Repository layout

```
app/
  page.tsx                 homepage
  analysis/                recording, upload, results
  dashboard/               stats and history, exercises, doctor-connect (demo), chatbots, recommendations
  profile/                 account and report history
  resource-hub/, report-verification/   experimental Web3 features
  signin/, signup/, auth/  Google OAuth flow
components/                layout, protected route, 60+ Radix/Tailwind UI components
lib/
  config.ts                backend endpoints
  supabase.ts, auth-context.tsx, reportService.ts
  blockchain.ts, contractUtils.ts, uploadUtils.ts   experimental
public/, screenshots/      static assets
```

## Design choices

- **Record what the model was trained on.** The model learned from sustained /a/ vowels, so the recorder asks for a
  3–5 second "aaah" rather than a read sentence; mismatched input would make the screening meaningless.
- **Honest numbers in the UI.** Marketing stats and testimonials with nothing behind them were removed; the homepage
  shows the evaluation scale (868 clinical sessions, 169 held-out speakers), and results are labelled as screening, not
  diagnosis.
- **Thin client.** All audio handling, validation and inference live in vocalB, so the frontend's API contract stayed
  unchanged when the model was replaced.
