# Architecture

## Frontend

The frontend is a React and TypeScript application built with Vite. Product surfaces are organized around route-level workflows: assessment, career report, resume, vacancy analyzer, mock interview, HR dashboard, university recommendations, and shareable reports.

## Backend

Supabase provides authentication, PostgreSQL persistence, storage, and Edge Functions. AI workflows are implemented as server-side functions so prompts, service-role access, and privileged operations are not exposed in the browser.

## AI Boundary

The main architectural choice is to avoid treating AI as a single chat surface. Each AI workflow has:

- a user-facing task
- an input contract
- a server-side function boundary
- a structured output target
- a persistence or review step

## Example Workflow Shape

```text
User action
  -> frontend validation
  -> authenticated API/function call
  -> AI parsing or generation
  -> structured JSON output
  -> database persistence
  -> review/edit/share UI
```

## Why This Matters

For AI products, reliability is partly a product architecture problem. Users need clear review states, repeatable outputs, understandable progress, and ways to correct or reuse generated content.
