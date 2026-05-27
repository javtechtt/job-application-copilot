# AI Job Feed Project Guidelines

## Product Goal

Build an AI-powered Ready-to-Submit Job Feed.

The user should be able to scroll through job opportunities that have already been:

- analyzed
- scored
- filtered
- tailored to their profile
- prepared with resume/cover letter/application answers

This is not a blind auto-apply bot. It is a human-approved application preparation system.

## Core Product Concept

The app should feel like “Easy Apply,” but smarter.

Each job card should be a prepared application packet, not just a listing.

The user should be able to:

- review matched jobs
- see why each job fits
- view missing requirements
- review tailored resume content
- review cover letter draft
- copy application answers
- open the external application link
- mark the job as applied

## Important Rule

Do not build full auto-submission yet.

The system may prepare applications, but the user must remain in control before anything is submitted.

## MVP Scope

### Phase 1 Features

- User profile setup
- Resume/profile input
- Skills input
- Portfolio projects input
- Job preferences input
- Manual job post ingestion
- AI job analysis
- Match scoring
- Tailored resume summary
- Cover letter draft
- Suggested portfolio emphasis
- Application answer drafts
- Scrollable prepared job feed
- Application status tracking

### Do Not Build Yet

- Full browser auto-apply
- LinkedIn/Indeed scraping
- Unapproved submissions
- Payment system
- Team accounts
- Chrome extension
- Public SaaS onboarding

## Ideal User Flow

1. User enters profile, resume, skills, projects, and job preferences.
2. User adds or imports job posts.
3. AI analyzes each job.
4. AI scores the job against the user profile.
5. AI prepares application content.
6. User scrolls through prepared job cards.
7. User reviews, copies, opens, or marks each job as applied.

## Job Card Requirements

Each job card should show:

- Job title
- Company name
- Location / remote status
- Salary if available
- Match score
- Role category
- Key reasons it fits
- Missing or weak requirements
- Prepared status
- Application status
- Apply link
- Review button

## Job Detail Page Requirements

Each job detail page should include:

- Full job description
- Match score explanation
- Required skills
- Preferred skills
- User strengths for this role
- Missing requirements
- Tailored professional summary
- Cover letter draft
- Suggested portfolio projects
- Application question answers
- Copy buttons
- Open apply link button
- Mark as applied button

## AI Behavior Rules

The AI should:

- Be honest about weak matches
- Avoid exaggerating user experience
- Never invent qualifications
- Tailor based only on provided profile data
- Prefer quality over quantity
- Explain its reasoning clearly
- Reject poor-fit jobs when necessary
- Keep resume language professional and credible

## Match Scoring

Score jobs from 0–100 based on:

- Skill match
- Experience level match
- Role alignment
- Portfolio alignment
- Remote/location compatibility
- Salary fit if available
- Career growth value
- Application effort required

Suggested score labels:

- 85–100: Strong Match
- 70–84: Good Match
- 50–69: Possible Match
- Below 50: Weak Match

## Preferred Tech Stack

Frontend:

- Next.js
- TypeScript
- Tailwind CSS
- Framer Motion

Backend:

- Next.js API routes or Express
- PostgreSQL or Supabase
- Prisma ORM

AI:

- OpenAI API
- Structured JSON outputs
- Reusable agent functions

Future:

- pgvector for resume/job embeddings
- Playwright-assisted form filling after approval
- Browser extension

## UI Direction

The interface should feel:

- premium
- modern
- clean
- fast
- dashboard-like
- minimal but intelligent

Avoid:

- cluttered admin panels
- generic SaaS look
- chatbot-first interface
- overwhelming forms

The core experience should be a scrollable feed of prepared job opportunities.

## Architecture Principles

- Keep agent logic separate from UI
- Store original job post and AI-generated analysis separately
- Make all AI outputs editable
- Track every application state
- Use reusable components
- Use typed data models
- Avoid hardcoded user-specific assumptions
- Build for future multi-user support, but keep MVP single-user friendly

## Data Models Needed

Suggested models:

- UserProfile
- Resume
- Skill
- PortfolioProject
- JobPost
- JobAnalysis
- ApplicationPacket
- ApplicationStatus

## Application Statuses

Use these statuses:

- New
- Analyzing
- Ready
- Reviewed
- Applied
- Rejected
- Saved

## Design Priority

The main dashboard should answer:

“What jobs are ready for me to submit today?”

Prioritize that over every other feature.
