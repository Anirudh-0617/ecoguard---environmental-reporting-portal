# ecoguard — Environmental Reporting Portal

A web portal for reporting and tracking environmental issues, built
with React, TypeScript and Vite, backed by Supabase, with Google
Gemini for AI-assisted features.

## Features

- Report environmental issues through a structured web UI
  (`pages/`, `components/`)
- Supabase-backed data layer — see `supabase-schema.sql` for the
  database schema
- AI assistance via the Google Gemini API (`@google/genai`)
- Charts/analytics with Recharts
- PDF report generation with jsPDF + jspdf-autotable
- Client-side routing with React Router

## Getting started

**Prerequisites:** Node.js and npm.

1. Install dependencies:

   ```bash
   npm install
   ```

2. Set the `GEMINI_API_KEY` in `.env.local` to your Gemini API key
   (and add your Supabase project URL/anon key if your setup uses
   them — never commit real keys).

3. Run the dev server:

   ```bash
   npm run dev
   ```

## Scripts

| Command           | What it does              |
| ----------------- | ------------------------- |
| `npm run dev`     | Start the Vite dev server |
| `npm run build`   | Production build          |
| `npm run preview` | Preview the build locally |

## Tech stack

React 19 · TypeScript · Vite 6 · Supabase · Google Gemini ·
React Router · Recharts · jsPDF · lucide-react
