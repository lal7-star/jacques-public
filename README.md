# Jacques — AI Legal Risk Assistant for Gmail

> **Think Before You Send.**  
> Jacques analyzes your emails in real time and alerts you to legal risks before you hit send.

[![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-Available-blue?logo=googlechrome)](https://chromewebstore.google.com)
[![Website](https://img.shields.io/badge/Website-tbys.fr-black)](https://tbys.fr)

---

## What is Jacques?

Jacques is a Chrome extension that sits inside Gmail and acts as your personal legal advisor. Before you send an email, Jacques detects potential legal risks — aggressive phrasing, contractual commitments, harassment patterns, out-of-hours sends — and suggests a safer reformulation.

It uses a RAG (Retrieval-Augmented Generation) pipeline built on 21 French legal reference documents to ground every alert in real case law and labor code articles.

---

## Features

- **On-demand analysis** — analyze any draft and get an instant legal risk report
- **Multi-risk detection** — detects up to 4 risk types per email with individual explanations
- **Suggested reformulations** — one click to replace your draft with a legally safer version
- **Full email rewrite** — rewrites the entire email while preserving your intent
- **Behavioral alerts** — flags aggressive tone, implicit commitments, discriminatory language
- **Temporal alerts** — warns when sending outside working hours (right to disconnect, Art. L.2242-17)
- **Profile-based tone** — adapts advice to your role: Manager, HR, Legal, Finance, Tech…

---

## Tech Stack

| Layer | Technology |
|---|---|
| Chrome Extension | Manifest V3 · Vanilla JS |
| Frontend (dashboard) | React 18 · Vite · TypeScript · Tailwind CSS · shadcn/ui |
| Backend | Supabase Edge Functions (Deno) |
| AI | Anthropic Claude (claude-sonnet-4-6) |
| RAG | 21 French legal reference documents |
| Auth | Supabase Auth |
| Database | Supabase PostgreSQL |
| Hosting | VPS · Nginx |

---

## How It Works

```
User writes a Gmail draft
        ↓
Triggers Jacques analysis
        ↓
content.js extracts draft text
        ↓
background.js calls Supabase Edge Function
        ↓
Claude analyzes email against 21 legal documents (RAG)
        ↓
Returns { alertes: [...] } with type, explanation, reformulation
        ↓
Jacques displays risk banner + side panel in Gmail
```

---

## Screenshots

| Risk detected | Suggested reformulation |
|---|---|
| ![Banner](screenshots/banner.png) | ![Panel](screenshots/panel.png) |

---

## Extension Structure

```
extension/
├── manifest.json       # Chrome Manifest V3
├── content.js          # Gmail DOM injection & UI
├── background.js       # Service worker · Supabase calls · Auth
├── popup.html/js       # Extension popup (login + profile selector)
└── content.css         # Extension styles
```

---

## Legal Coverage

Jacques detects risks across these categories:

- Harassment & moral harassment (Code du travail)
- Right to disconnect violations (Art. L.2242-17)
- Implicit contractual commitments
- Discriminatory or defamatory content
- Excessive workload pressure
- Privacy violations (RGPD)
- Whistleblower protection breaches

---

## Links

- **Website & Dashboard** → [tbys.fr](https://tbys.fr)
- **Chrome Web Store** → [Install Jacques](https://chromewebstore.google.com)
- **Contact** → contact@tbys.fr

---

*Jacques is designed for French labor law context. Legal alerts reference French legislation (Code du travail, RGPD, etc.).*
