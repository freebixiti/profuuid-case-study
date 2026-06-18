# Profuuid Case Study

AI-powered career guidance platform for students, job seekers, universities, and HR teams.

Live product: https://profuuid.com  
Sample career report: https://www.profuuid.com/career-report/share/PicbyWQClYDrGVGoAsb_D  
GitHub profile: https://github.com/freebixiti

## Why This Repository Is Public

This is a public case-study repository, not the full production source code. It is designed for recruiters and interviewers who need to understand the product, technical scope, AI workflows, and product judgment without exposing the complete application implementation.

The full product contains proprietary frontend flows, backend functions, prompts, database policies, and business logic. This repository keeps the signal while reducing copy risk.

## Product Summary

Profuuid helps users turn fragmented personal, psychometric, resume, and vacancy data into structured career insights, reports, interview preparation, and candidate-job fit analysis.

The product connects several workflows:

- Career assessment and AI-generated career reports
- Resume parsing, structured resume editing, and AI feedback
- Vacancy parsing and job-fit analysis
- Mock interview generation and feedback
- HR job description parsing and candidate search
- University recommendation flows
- Shareable career and profession reports
- Multilingual English, Russian, and Vietnamese experience

## Role-Relevant Signals

For AI Product Manager roles, this project demonstrates:

- 0 to 1 product execution
- AI workflow prioritization
- Technical product specs and API-level fluency
- LLM output design as structured data, not only chat
- User testing and iteration-ready interaction loops
- Cross-functional alignment between UX, engineering, data, and AI constraints
- Delivery bias: the product is live, not a static prototype

## What To Review

- [Product overview](docs/product-overview.md)
- [Architecture](docs/architecture.md)
- [AI workflows](docs/ai-workflows.md)
- [Product management notes](docs/product-management-notes.md)
- [Selected code excerpts](code-excerpts/README.md)
- [Security and sharing notes](docs/security-and-sharing.md)

## Tech Stack

- Frontend: React, TypeScript, Vite, React Router
- UI: Tailwind CSS, shadcn/ui, Radix UI, lucide-react
- State/data: TanStack Query, Supabase client
- Backend: Supabase, PostgreSQL, Supabase Edge Functions
- AI: OpenAI-powered parsing, generation, scoring, transcription, and feedback flows
- Payments/access: Stripe, paid routes, promo/referral logic
- Export/rendering: PDF export and shareable report flows

## Product Architecture

```text
React/Vite app
  |
  |-- Auth, routing, paid/role-based guards
  |-- Student workflows
  |     |-- assessment
  |     |-- resume parsing and editing
  |     |-- career report
  |     |-- profession recommendations
  |     |-- mock interviews
  |     |-- vacancy analyzer
  |
  |-- HR/university workflows
  |     |-- job description parsing
  |     |-- candidate search
  |     |-- student profile review
  |
  |-- Supabase
        |-- PostgreSQL tables and policies
        |-- Edge Functions for AI workflows
        |-- Auth and storage
```

## Important Note

This repository intentionally omits the full production source code. It includes selected, sanitized excerpts and product documentation so reviewers can assess product and technical thinking without receiving a cloneable copy of the business.
