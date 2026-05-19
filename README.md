# 🐉 AI Training Dashboard — Dragon Ball Z Edition

> A read-only Job Opportunities Dashboard with a Dragon Ball Z theme, built entirely through AI-assisted development using **GitHub Copilot** and the **SpecKit** methodology.

<div align="center">

```
╭─────────────────────────────────────────────────────────────────╮
│  ⭐ ⭐ ⭐ ⭐     AI TRAINING DASHBOARD     ⭐ ⭐ ⭐ ⭐  │
│                                                                 │
│  Built with:  React 19 · Vite · Tailwind CSS · Express · SQLite │
│  Themed:      Dragon Ball Z 🟠🔵🟡                              │
│  Approach:    100% AI-Assisted (Prompt-Driven Development)      │
╰─────────────────────────────────────────────────────────────────╯
```

</div>

---

## 📸 Screenshots

| Dark Mode Dashboard | Analytics Page |
|:---:|:---:|
| ![Dashboard](docs/dashboard-dark.png) | ![Analytics](docs/analytics.png) |

| Job Detail | Settings |
|:---:|:---:|
| ![Detail](docs/job-detail.png) | ![Settings](docs/settings.png) |

---

## 🎯 What Is This Project?

This is a **read-only dashboard** for browsing job opportunities — styled with a Dragon Ball Z visual theme. It demonstrates how a complete, production-quality web application can be built **entirely through AI prompting** using a structured specification-driven workflow.

### Key Features

- 🔍 **Search & Filter** — Real-time text search, status/location/salary filters, sorting
- 📊 **4 Dashboard Metrics** — Total, Open, Filled opportunities + Avg Time to Fill
- 🃏 **Job Cards Grid** — 4-column responsive layout with color-coded status badges
- 📋 **Job Detail Page** — Full info including salary (€Xk format), company, location
- 📈 **Analytics Page** — Recharts visualizations (pie, bar charts) of job market data
- 👥 **Candidates Page** — Role-aggregated skill/salary directory
- ⚙️ **Settings Page** — Theme (Light/Dark/System) + card density preferences
- 🌗 **Dark Mode** — Full dark/light mode with DBZ theming in both
- 🐉 **Dragon Ball Z Theme** — Custom color palette, themed benefit icons, DBZ company names

---

## 🏗️ How I Built This — The AI-Assisted Workflow

This entire project was created using a **prompt-driven development** approach with GitHub Copilot's agent mode. I used the **SpecKit** methodology which follows this flow:

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   SPECIFY   │ ──▶ │    PLAN     │ ──▶ │    TASKS    │ ──▶ │  IMPLEMENT  │
│             │     │             │     │             │     │             │
│ Write the   │     │ Choose tech │     │ Break into  │     │ AI writes   │
│ feature spec│     │ & structure │     │ small tasks │     │ all code    │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
     ▲                                                              │
     │                                                              │
     └──────────── Iterate with new specs if needed ◀───────────────┘
```

### The 4 Commands I Used

| # | Command | Purpose |
|---|---------|---------|
| 1 | `/speckit.specify` | Wrote a detailed functional specification from my description |
| 2 | `/speckit.plan` | Generated an implementation plan with tech stack & architecture |
| 3 | `/speckit.tasks` | Broke the plan into 62 sequenced, parallelizable tasks |
| 4 | `/speckit.implement` | AI implemented all tasks — writing every file |

---

## 💬 The Exact Prompts I Used

Below are the **exact prompts** I wrote to build this entire project from zero to completion:

### Prompt 1 — Feature Specification (`/speckit.specify`)

```
Write a detailed functional spec for the read-only job opportunities dashboard.
The dashboard must have a landing page with a list of cards with (4 cards by row):
- Job Title
- Status (Open, Filled, Closed, On Hold), use different colors
- Role (Frontend Developer, Backend Developer, Full-Stack Developer, ...)
- Description (max 500 chars)
- Required Skills (React, Java, CSS, HTML)
- Benefits (Health Insurance Coverage, Education Assistance, ...), use icons for each option
- Posted Date

It should be possible to select the card and open the full details. The details must include
the above information and the:
- Salary
- Company Name
- Location
- Last Updated
- Version
- Job ID

The landing page must have 4 metrics on the top: total opportunities, open opportunities,
filled opportunities, avg time to fill.

The application must have a left menu, collapsed by default where we can see icons to access
the available pages.

The application must have a top header with the application name (AI Training Dashboard)
and a logo.

The application layout must strictly follow the mockup on the pasted image. However it should
have a Dragon Ball Z theming with characters and artifacts from that cartoon series.

The layout and element positions must follow the pasted image.
```

> 📎 I also attached a **mockup screenshot** showing the desired layout structure.

---

### Prompt 2 — Implementation Plan (`/speckit.plan`)

```
This is a web application implemented at least with this stack (feel free to add more
if needed):

Frontend
- React 19
- Vite 7
- Tailwind CSS
- Headless UI
- Heroicons
- recharts

Backend
- Node.js + Express
```

---

### Prompt 3 — Task Breakdown (`/speckit.tasks`)

```
/speckit.tasks
```

> This command took the spec + plan and generated 62 sequenced tasks organized by user story.

---

### Prompt 4 — Implementation (`/speckit.implement`)

```
/speckit.implement
```

> This command executed all tasks — the AI wrote every single file in the project.

---

### Prompt 5 — Second Feature Spec (Search, Filter & Pages)

```
The current implementation doesn't have nothing on Setting tab, nor on the Analytics or on
Candidates. And the function to filter and search is also not implemented. I want these
features addressed.
```

---

### Prompt 6 — Implement Second Feature

```
/speckit.implement
```

> This added the search/filter bar, Analytics charts, Candidates directory, and Settings page.

---

## 📐 Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                            BROWSER                                       │
│                                                                         │
│  ┌─────────┐ ┌──────────────────────────────────────────────────────┐  │
│  │         │ │                    MAIN CONTENT                       │  │
│  │   S     │ │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐       │  │
│  │   I     │ │  │ Total  │ │ Open   │ │ Filled │ │  Avg   │       │  │
│  │   D     │ │  │  12    │ │   6    │ │   3    │ │ 21 days│       │  │
│  │   E     │ │  └────────┘ └────────┘ └────────┘ └────────┘       │  │
│  │   B     │ │                                                      │  │
│  │   A     │ │  ┌─ Search ──────────────────────────────────────┐  │  │
│  │   R     │ │  │ 🔍  Search jobs...  │ Status ▼│ Location ▼│  │  │  │
│  │         │ │  └───────────────────────────────────────────────┘  │  │
│  │  ┌──┐   │ │                                                      │  │
│  │  │🎯│   │ │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐       │  │
│  │  │📊│   │ │  │ Job 1  │ │ Job 2  │ │ Job 3  │ │ Job 4  │       │  │
│  │  │👥│   │ │  │ Open 🟢│ │ Filled │ │ Open 🟢│ │On Hold │       │  │
│  │  │⚙️│   │ │  └────────┘ └────────┘ └────────┘ └────────┘       │  │
│  │  └──┘   │ │                                                      │  │
│  └─────────┘ └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

### Tech Stack

```
Frontend                          Backend
─────────────────────────        ─────────────────────────
React 19          (UI)           Node.js 20 LTS  (Runtime)
Vite 6            (Build)        Express 5       (HTTP)
Tailwind CSS 4    (Styling)      better-sqlite3  (Database)
Headless UI 2     (A11y)         cors            (CORS)
Heroicons 2       (Icons)
Recharts 2        (Charts)
React Router 7    (Navigation)
date-fns 4        (Dates)
```

### Project Structure

```
my-project-name/
├── backend/
│   ├── src/
│   │   ├── index.js                    # Express server
│   │   ├── routes/jobs.js              # GET /api/jobs, /api/jobs/:id, /api/metrics
│   │   ├── db/
│   │   │   ├── schema.sql              # SQLite table definition
│   │   │   ├── seed.sql                # 12 sample jobs (DBZ-themed companies)
│   │   │   └── database.js             # Connection + queries
│   │   ├── formatters/job-formatter.js # snake_case → camelCase
│   │   └── middleware/read-only.js     # Rejects non-GET methods
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── App.jsx                     # Router (5 routes)
│   │   ├── pages/
│   │   │   ├── DashboardPage.jsx       # Landing page
│   │   │   ├── JobDetailPage.jsx       # Detail view
│   │   │   ├── AnalyticsPage.jsx       # Charts & insights
│   │   │   ├── CandidatesPage.jsx      # Role directory
│   │   │   └── SettingsPage.jsx        # Display preferences
│   │   ├── components/
│   │   │   ├── layout/                 # Header, Sidebar, Layout shell
│   │   │   ├── dashboard/             # MetricCard, JobCard, JobGrid, SearchFilter
│   │   │   ├── detail/                # JobDetail
│   │   │   └── shared/                # StatusBadge, SkillTag, BenefitIcon, RelativeDate
│   │   ├── theme/dbz-theme.js         # DBZ colors, benefit icons, status mapping
│   │   ├── utils/                     # formatDate, formatSalary, constants
│   │   └── api/jobs.js                # GET-only fetch helpers
│   ├── public/logo.svg                # Dragon Ball logo
│   └── package.json
├── package.json                        # npm workspaces root
└── .specify/                           # SpecKit specs, plans, tasks
```

---

## 🐉 Dragon Ball Z Theming

| Element | DBZ Reference |
|---------|--------------|
| Color Palette | Goku Orange, Vegeta Blue, Ki Yellow, Shenron Green |
| Logo | 4-Star Dragon Ball |
| Company Names | Capsule Corporation, Red Ribbon Army Tech, King Kai Systems |
| Locations | West City, North City, Other World |
| Benefit: Health | 🫘 Senzu Bean |
| Benefit: Education | 📚 Master Roshi's wisdom |
| Benefit: Retirement | 🔮 Dragon Ball |
| Benefit: PTO | ☁️ Flying Nimbus |
| Benefit: Remote Work | 💊 Capsule Corp |
| Benefit: Fitness | 🏋️ Weighted Training |
| Benefit: Stock Options | 📡 Scouter |
| Benefit: Flexible Hours | ⏳ Hyperbolic Time Chamber |

### Status Badge Colors

| Status | Color | Inspiration |
|--------|-------|-------------|
| Open | 🟢 Green | Shenron's power |
| Filled | 🟣 Purple | Spirit Bomb energy |
| Closed | ⚪ Grey | Frieza's cold empire |
| On Hold | 🟡 Gold | Super Saiyan transformation |

---

## 🚀 Getting Started

### Prerequisites

- Node.js 20+
- npm 10+

### Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/ai-training-dashboard.git
cd ai-training-dashboard

# Install all dependencies (root + backend + frontend)
npm install
```

### Running the Application

```bash
# Start both backend (port 3001) and frontend (port 5173)
npm run dev
```

Then open **http://localhost:5173** in your browser.

### Individual Commands

```bash
# Backend only
npm run dev:backend

# Frontend only
npm run dev:frontend

# Production build
npm run build
```

---

## 🧠 What I Learned

### AI-Assisted Development Observations

1. **Specification is King** — The more detailed the spec, the better the output. The mockup image + written requirements produced exactly what I wanted.

2. **Iterative Prompting Works** — I didn't try to build everything in one prompt. I started with the core dashboard, verified it worked, then added search/filter and secondary pages.

3. **The SpecKit Flow is Powerful** — Going Specify → Plan → Tasks → Implement creates a traceable chain from requirements to code. Every decision is documented.

4. **Constitution as Guardrails** — Defining a "constitution" (rules the app must follow) prevented the AI from adding unwanted features or violating architectural decisions.

5. **Total Prompts Used: 6** — That's all it took to go from zero to a fully functional, themed, multi-page dashboard application.

### Stats

| Metric | Value |
|--------|-------|
| Total prompts written | 6 |
| Files generated | 30+ |
| Lines of code | ~2,000 |
| Time from zero to MVP | ~15 minutes |
| Manual code written | 0 lines |

---

## 📜 Constitution (Design Rules)

This project follows a strict constitution that governs all implementation:

- ✅ **Read-Only** — No data mutations. GET endpoints only.
- ✅ **No Modals** — All navigation is inline or page-based.
- ✅ **Relative Dates** — Never show absolute timestamps.
- ✅ **€Xk Salary Format** — Always abbreviated euro ranges.
- ✅ **snake_case DB** — All database columns use snake_case.
- ✅ **Dark + Light Mode** — Equal quality in both themes.
- ✅ **No Auth** — No user accounts, sessions, or saved state.

---

## 📄 License

This project is for educational/training purposes. Dragon Ball Z is a trademark of Toei Animation / Akira Toriyama.

---

<div align="center">

**Built with 🤖 AI + ❤️ Human Creativity**

*"Power comes in response to a need, not a desire."* — Goku

</div>
