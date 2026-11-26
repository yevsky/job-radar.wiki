# JobRadar

JobRadar is a full-stack web application for people looking for a job. It finds job offers on the web, keeps the ones you want, tracks every application from "saved" to the final answer, and uses an AI module to read postings and CVs and to tell you how well you match an offer.

![Dashboard](https://github.com/yevsky/job-radar-ai/blob/main/docs/img/screenshots/01-dashboard.png?raw=true)

> **About the screenshots in this wiki.** They show a synthetic demo account created with `just seed-demo` (see [Getting started](Getting-started)): the applications, their history and the companies on the Job board are made up, and the CV is a synthetic one written for the demo (`backend/seed/demo-cv.pdf`, "Alex Nowak") that describes no real person. Only the results on Find jobs are real, live search results. The AI features ran on Gemini (`gemini-3.5-flash-lite`).

## What the app does

| Area | What you can do |
|---|---|
| **Accounts** | Register, log in, stay logged in for 30 days on one browser, log out |
| **Profile** | Desired position, experience level, preferred cities, employment types and skills |
| **CVs** | Upload PDF CVs; the AI reads the position, level and skills and writes a career snapshot |
| **Job search** | Search job boards on the web (Tavily, JSearch) with a form prefilled from your profile |
| **Job board** | Browse the offers posted on the site by admins |
| **My offers** | Everything you track, plus private offers you add by hand or by pasting a posting |
| **AI analysis** | A 0-100 match score with a full breakdown, matched and missing skills, and a posting summary |
| **Applications** | A board with eight statuses, history of every change, interviews and a calendar |
| **Dashboard** | Your pipeline: funnel, week-by-week activity, stale applications, replies |
| **AI assistant** | A chat that can search, analyse and change your data, always asking you first before any change |
| **Admin panel** | Users and roles, offer import (JSON/CSV), posted offers, statistics, search source switches |

## Tech stack

- **Backend:** Python 3.12, FastAPI, SQLAlchemy 2, Alembic, Pydantic 2, PostgreSQL 17
- **Frontend:** React 19, TypeScript, Vite 7, React Router 7, plain CSS with design tokens
- **AI:** one provider interface for Ollama (local `qwen2.5:3b`), OpenAI, Gemini and Anthropic
- **Search:** Tavily Search API and JSearch (via OpenWeb Ninja)
- **Tooling:** uv, Ruff, mypy (strict), pytest, Vitest, ESLint, Prettier, `just`, pre-commit, GitHub Actions

## Wiki pages

**Start here**
- [Getting started](Getting-started): install and run the app locally
- [Architecture](Architecture): how the pieces fit together
- [Database](Database): tables, relations and design decisions

**Features**
- [Authentication and roles](Authentication-and-roles)
- [Profile](Profile)
- [Job offers and import](Job-offers-and-import)
- [Job search](Job-search)
- [AI analysis](AI-analysis)
- [AI assistant](AI-assistant)
- [Applications and dashboard](Applications-and-dashboard)
- [Admin panel](Admin-panel)

**Reference**
- [Frontend](Frontend)
- [API reference](API-reference)
- [Testing and CI](Testing-and-CI)
- [Development workflow](Development-workflow)
