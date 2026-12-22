# NEXUSOPS — AI Operations Copilot for Gaming Communities

**NEXUSOPS** is a modern SaaS dashboard and AI operations copilot built for esports organizers and gaming communities. Manage tournaments, teams, announcements, community analytics, rulebooks, and meeting briefs from a single workspace powered by **Next.js**, **Supabase**, and **Google Gemini 2.5 Flash**.

**Live Demo:** [https://nexus-ops-ai.vercel.app/](https://nexus-ops-ai.vercel.app/)

![NEXUSOPS Dashboard Preview](public/dashboard-preview.png)

---

## Features

- **AI Operations Copilot (`/ai-copilot`, `/api/chat`)**: Chat with a Gemini-powered assistant that understands natural-language commands to create or cancel tournaments, navigate tabs, publish announcements, filter events, and answer rulebook questions.
- **Knowledge Base Grounding (`knowledge_base/`)**: Automatically reads `.md`, `.txt`, and `.pdf` rulebooks (including preloaded Valorant and BGMI rulebooks) and injects them into the AI Copilot context for dispute handling and rule checks.
- **Document & Meeting Intelligence (`/api/meeting`)**: Upload a PDF or paste raw meeting notes to extract a structured transcript/outline, bulleted summary, prioritized action items with assignees, and key metadata.
- **Tournament & Team Management (`/tournaments`, `/dashboard`)**: Create and delete events, manage registered teams per tournament, filter/search active brackets, and track Live, Upcoming, and Completed counts reactively.
- **Community & Participant Insights (`/communities`, `/events`, `/analytics`)**: View community integration statuses (Discord/Telegram sync), per-event participant breakdowns, and interactive traffic trend charts built with Recharts.
- **Announcements & Activity Feed**: Publish operational updates stored in Supabase with automatic starter seeding for new accounts.
- **Auth + Built-in Demo Mode**: Email/password authentication via Supabase Auth with Row Level Security (RLS). When Supabase env vars are missing or set to placeholders, the app gracefully runs in local demo mode.
- **Offline AI Fallback**: If `GEMINI_API_KEY` is unconfigured or the Gemini API is unavailable/throttled, both `/api/chat` and `/api/meeting` fall back to local rule-based parsing so workflows stay usable.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Framework** | [Next.js 16](https://nextjs.org/) (App Router), React 19, TypeScript 5 |
| **Styling & Motion** | Tailwind CSS v4, Framer Motion, Lucide React |
| **Charts** | Recharts |
| **Backend & Database** | [Supabase](https://supabase.com/) (`@supabase/supabase-js`, `@supabase/ssr`), PostgreSQL with RLS |
| **AI & Document Parsing** | Google Gemini 2.5 Flash API, `pdf-parse` |
| **Tooling** | ESLint 9, PostCSS |

---

## Project Structure

```text
nexusops/
├── knowledge_base/              # Local rulebooks (.md / .pdf) indexed by the AI Copilot
│   ├── BGMI_RULEBOOK.md
│   ├── BGMIrulebook.pdf
│   ├── VALORANT_RULEBOOK.md
│   └── valorant-official-rules-spring-2025.pdf
├── public/
│   ├── dashboard-preview.png    # README screenshot
│   └── *.pdf                    # Static rulebook assets
├── schema.sql                   # Supabase PostgreSQL schema & RLS policies
└── src/
    ├── proxy.ts                 # Next.js 16 request proxy invoking Supabase session middleware
    ├── context/
    │   └── DashboardContext.tsx # Shared dashboard state, Supabase CRUD, AI & toast actions
    ├── lib/supabase/
    │   ├── client.ts            # Browser Supabase client
    │   ├── server.ts            # Server Supabase client
    │   └── middleware.ts        # Route protection & demo-session handling
    └── app/
        ├── page.tsx             # Landing page
        ├── login/page.tsx       # Login page
        ├── signup/page.tsx      # Signup page
        ├── (dashboard)/         # Protected workspace routes
        │   ├── layout.tsx       # Sidebar, top bar, modals, floating Copilot
        │   ├── dashboard/       # Overview KPIs, charts, meetings & smart search
        │   ├── tournaments/     # Active brackets & team management
        │   ├── events/          # Community participant breakdowns
        │   ├── communities/     # Server integration cards
        │   ├── analytics/       # Advanced traffic & engagement metrics
        │   └── ai-copilot/      # Full-screen AI Copilot workspace
        └── api/
            ├── chat/route.ts    # Gemini Copilot + knowledge base RAG + offline fallback
            └── meeting/route.ts # PDF / text meeting intelligence + offline fallback
```

---

## Getting Started

### Prerequisites

- **Node.js** 18.18+ (20+ recommended)
- **npm** (or pnpm / yarn / bun)
- A **Supabase** project (optional if running in Demo Mode)
- A **Google Gemini API key** (optional if testing with offline fallback)

### 1. Clone and install dependencies

```bash
git clone <your-repo-url>
cd nexusops
npm install
```

### 2. Configure environment variables

Create a `.env.local` file in the project root:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project-ref.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
GEMINI_API_KEY=your-google-gemini-api-key
```

| Variable | Required | Description |
| --- | --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Optional | Your Supabase project URL. Omit or use placeholder to enable Demo Mode. |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Optional | Your Supabase public anon key. |
| `GEMINI_API_KEY` | Optional | Google Gemini API key used by `/api/chat` and `/api/meeting`. Falls back locally if missing. |

> **Note:** Never commit `.env.local` to version control (it is already ignored in `.gitignore`).

### 3. Initialize the Supabase database

If you are using Supabase:

1. Open your project's **SQL Editor** in the Supabase dashboard.
2. Copy and run the contents of [`schema.sql`](schema.sql).

This creates the following tables with Row Level Security (RLS) scoped to `auth.uid()`:

- `public.profiles` — User display name, organization name, email, and avatar
- `public.events` — Tournaments/events with status (`Live`, `Upcoming`, `Completed`), schedule, team limit, and format
- `public.event_teams` — Teams registered under each event (`ON DELETE CASCADE`)
- `public.announcements` — Broadcast announcements per user

On first login, the dashboard automatically seeds sample tournaments, teams, and announcements if your tables are empty.

### 4. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create a production build |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint across the project |

---

## API Routes

### `POST /api/chat`

Accepts a JSON payload and returns a structured action + markdown reply grounded in `knowledge_base/`:

```json
{
  "prompt": "Create a 32 team Valorant tournament called Summer Clash",
  "userName": "Admin",
  "orgName": "NexusOps Hub"
}
```

Supported `action` values returned by the model:
`CREATE_EVENT` · `CANCEL_EVENT` · `NAVIGATE_TAB` · `POST_ANNOUNCEMENT` · `SEARCH_EVENTS` · `CLEAR_FILTER` · `NONE`

### `POST /api/meeting`

Accepts either `multipart/form-data` (with `type: "pdf"` and a `file` upload) or JSON (`{ "type": "text", "text": "...", "userName": "Admin" }`), returning:

- `transcript` — Formatted outline or speaker transcript
- `summary` — Bulleted key decisions and discussion points
- `actionItems` — Tasks with `text`, `assignee`, and `priority` (`High` | `Medium` | `Low`)
- `details` — Extracted label/value metadata

---

## Extending the Knowledge Base

Add any `.md`, `.txt`, or `.pdf` tournament rulebooks or guidelines to the `knowledge_base/` directory. The `/api/chat` route scans that folder on every request and supplies the extracted text as context to the AI Copilot.

---

## Deployment

You can deploy NEXUSOPS directly on [Vercel](https://vercel.com/):

1. Push the repository to GitHub.
2. Import the project in Vercel.
3. Add `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, and `GEMINI_API_KEY` in the project's **Environment Variables** settings.
4. Deploy.
