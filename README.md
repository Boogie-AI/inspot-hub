<!-- CASE-STUDY README for INSPOT HUB. Public repo = this README + /docs screenshots. Code stays private. -->

# 💬 INSPOT HUB — Internal Team Platform

**A private forum, live-chat, and knowledge platform for a ~30-person company — with an integrated AI agent.**

![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-38B2AC?style=flat&logo=tailwind-css&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)
![status](https://img.shields.io/badge/status-in%20production-success)

> 🔒 Source private (business IP). Documented case study — code walkthrough available on request.

## Screenshots
| Feed | Live chat | Profiles |
|---|---|---|
| ![Feed](docs/feed.png) | ![Chat](docs/chat.png) | ![Profiles](docs/profiles.png) |

## The problem
Company communication was spread across ad-hoc channels with no shared knowledge base and no controlled access. Staff needed one private, moderated place to talk, share, and find answers.

## What it does
- **Registration with admin approval** and role-based access
- **User profiles** with avatar upload and moderation controls
- **Live chat** powered by Supabase Realtime
- **Integrated AI agent** for quick answers inside the platform
- **Two-layer knowledge base** so information is easy to find and maintain

## Architecture
```mermaid
flowchart LR
    U[React App on Vercel] -->|Realtime + REST| S[(Supabase)]
    S --> DB[Postgres · RLS]
    S --> RT[Realtime chat channels]
    S --> AU[Auth · admin approval]
    U --> AI[AI agent endpoint]
```

## Tech stack
**Backend:** Supabase (Postgres, RLS, Realtime, Auth) · **Front-end:** React · Tailwind · **Hosting:** Vercel · **AI:** LLM agent integration

## My role
Designed the data model and access controls, built the full React front-end, wired the realtime chat and AI agent, and deployed on Vercel. In daily use by company staff.
