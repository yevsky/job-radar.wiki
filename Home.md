# JobRadar AI

JobRadar AI is a full-stack web application for people looking for a job. It finds job offers on the web, keeps the ones you want, tracks every application from "saved" to the final answer, and uses an AI module to read postings and CVs and to tell you how well you match an offer.

It is developed as an engineering thesis project at Wrocław University of Science and Technology. The thesis document itself is not part of the repository.

## What the app does

| Area | What you can do |
|---|---|
| **Accounts** | Register, log in, stay logged in for 30 days on one browser, log out |
| **Profile** | Desired position, experience level, preferred cities, employment types and skills |
| **CVs** | Upload PDF CVs; the AI reads the position, level and skills and writes a career snapshot |
| **Job search** | Search job boards on the web (Tavily, JSearch) with a form prefilled from your profile |
| **Job board and My offers** | Browse public offers, add a private offer by hand or by pasting a posting |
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
