# Daybook — AI-Powered Workplace Productivity Assistant

**🔗 Live app:** [workmate-co-pilot.lovable.app](https://workmate-co-pilot.lovable.app)

A single, integrated AI dashboard that helps professionals automate everyday workplace tasks: writing and summarizing email, researching topics, planning the workday, and getting quick answers from a chatbot — all in one platform.

Built for the CAPACITI "AI-Powered Workplace Productivity Assistant" project.

## Project Overview

Daybook is one dashboard, not four separate tools. A Home view gives a quick read on the day, and a left-hand sidebar switches between four AI-powered features that all share the same design system, input/output pattern, and responsible-AI disclaimer, so it reads as a single cohesive product rather than a bundle of demos.

## Features

**Home Dashboard**
- Landing view with a light/dark mode toggle for the whole app
- Widget cards summarizing session activity for each feature, with quick links to jump straight in

**1. Smart Email Assistant**
- Write a new email from rough notes, in a formal, friendly, or persuasive tone
- Summarize a long email thread into bullet points, decisions, and action items

**2. AI Research Assistant**
- Paste an article or type a topic
- Get a plain-language summary plus 3–5 practical recommendations for applying it at work

**3. AI Task Planner**
- Paste a raw task list
- Get it turned into a prioritized, time-blocked schedule for today or the week

**4. AI Chatbot**
- A general-purpose workplace assistant for quick questions, with full conversation memory during the session

## Tools Used

| Tool | Purpose |
|---|---|
| **Lovable AI** | Scaffolding, building, and iterating on the app from a natural-language prompt |
| **Anthropic Claude API** (`claude-sonnet-4-6`) | Powers all four AI features — email, research, planning, chat |
| **ChatGPT** | Used for prompt drafting/refinement and troubleshooting during development |
| **React** | Front-end UI framework |
| **lucide-react** | Icon set used throughout the interface |
| **Google Fonts** (Space Grotesk, Inter, IBM Plex Mono) | Typography |
| **GitHub** | Version control and project submission |

**Prompt engineering approach:** each feature has its own dedicated system prompt tuned to a specific task (drafting vs. summarizing vs. scheduling vs. open conversation) instead of one generic prompt reused everywhere. This keeps outputs on-task and reduces irrelevant or overconfident responses.

## UI/UX Design

- **Layout** — fixed left sidebar for navigation, a Home dashboard, and a single-column content area per feature, so the whole app reads as one product rather than four separate pages
- **Theming** — a sun/moon toggle switches the entire app between a light theme (warm paper background) and a dark theme (deep navy background), keeping the teal and amber accents consistent in both
- **Color palette** — ink navy (`#12203A`) sidebar, warm paper (`#F6F5F0`) content background, teal accent (`#2B8C7E`) for actions, amber (`#E8A33D`) as a small highlight — a professional, non-default SaaS look
- **Typography** — Space Grotesk for headings (distinct, modern character), Inter for body text and inputs (readability), IBM Plex Mono for labels/eyebrows (a "data" feel for a productivity tool)
- **Signature detail** — a thin gradient timeline in the sidebar (amber → teal → navy) with a dot marking the current time of day, tying the "workday" concept into the interface itself
- **Interaction states** — loading spinners while the AI responds, copy-to-clipboard on outputs, disabled buttons until there's input, so the app never feels stuck or ambiguous
- **Responsive design** — sidebar collapses to a horizontal bar on mobile widths (≤720px); content padding and spacing scale down for small screens
- **Consistency** — every feature panel follows the same input → generate → editable output pattern, with the same disclaimer placement, so the product feels cohesive rather than bolted together

## Setup Instructions

**Quickest way to view it:** open the live app — no setup required.
👉 [https://workmate-co-pilot.lovable.app](https://workmate-co-pilot.lovable.app)

**To run it locally / edit the code instead:**

1. Clone this repository
   ```
   git clone https://github.com/kenneththapelo29/DayBook-AI-Powered-Production-Assisstant.git
   ```
2. Open the project in [Lovable](https://lovable.dev) or your local React environment
3. Add your Anthropic API key as an environment variable (never commit it to the repo)
4. Run the app:
   ```
   npm install
   npm run dev
   ```

## Responsible AI Practices

- Every feature shows a visible disclaimer: AI-generated output should be reviewed before it's sent or acted on
- The chatbot and other features do not store or transmit personal data beyond the current session
- Prompts are scoped narrowly to each task to reduce irrelevant or overconfident responses
- Outputs are always editable — nothing is auto-sent

## Team Members

- Thapelo Kenneth Tlhomelang

## Evaluation Focus (per project brief)

Problem relevance · Prompt engineering quality · Functionality · Innovation · Responsible AI practices · Presentation quality
