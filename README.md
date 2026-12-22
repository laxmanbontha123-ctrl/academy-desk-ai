# AcademyDesk AI

**AI-Powered Student Support, Academy Management, and Complaint Resolution**

AcademyDesk AI is a student and administrator portal that brings common academy activities and student support workflows into one place. Students can track their learning information and raise support requests; administrators can review and manage those requests through a ticket dashboard.

**Live application:** [academy-desk-ai.vercel.app](https://academy-desk-ai.vercel.app)

## Application preview

The live link opens the public sign-in page. A verified account is required to access a student or admin workspace.

The screenshot shows the public sign-in page with student/admin role selection. A verified account is required to access the corresponding workspace.

## Core features

### Student portal

- Email OTP sign-in with student/admin role selection.
- Student overview dashboard.
- Enrolled courses, course details, learning modules, resources, and progress.
- Class schedule and attendance-related information.
- Payment records and certificate status.
- Internship opportunities and academy announcements.
- Student profile and support request history.
- AcademyDesk AI Agent for asking questions about academy information and requesting support.

### Admin portal

- Admin dashboard and support ticket queue.
- Search and filter tickets by status.
- View ticket priority, category, department, and issue details.
- Update ticket status, write an admin response, and escalate when needed.
- Overview counts for total, pending, high-priority, and resolved tickets.

### AI-assisted support workflow

A student describes an issue and the support workflow can classify the category, determine priority, suggest a department, summarize the issue, detect urgency, and draft a response. The application validates structured AI output before using it and includes a deterministic fallback triage result when AI triage is unavailable.

## Technology stack

- **Framework:** Next.js App Router, React, TypeScript
- **Styling:** Tailwind CSS
- **Authentication:** Firebase Authentication
- **Database:** Cloud Firestore
- **Server-side services:** Firebase Admin SDK and Next.js API routes
- **AI support triage:** OpenAI Responses API with Zod schema validation
- **Email verification:** Resend
- **UI icons:** Lucide React

## Getting started

### Prerequisites

- Node.js and npm
- A Firebase project with Authentication and Cloud Firestore enabled
- Firebase Admin service-account credentials
- A Resend API key for email OTP delivery
- An OpenAI API key for AI-assisted triage

### 1. Clone and install

```bash
git clone https://github.com/laxmanbontha123-ctrl/academy-desk-ai.git
cd academy-desk-ai
npm install
```

### 2. Configure environment variables

Create a local `.env.local` file in the project root and provide your own Firebase configuration and server credentials:

```env
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=

FIREBASE_ADMIN_PROJECT_ID=
FIREBASE_ADMIN_CLIENT_EMAIL=
FIREBASE_ADMIN_PRIVATE_KEY=

RESEND_API_KEY=
RESEND_FROM_EMAIL=

OPENAI_API_KEY=
AI_MODEL=
```

The `NEXT_PUBLIC_FIREBASE_*` values configure the client SDK. Firebase Admin credentials, the Resend API key, and the OpenAI API key must remain server-side. Never commit `.env.local` or expose private keys in frontend code.

AI triage has a fallback path when the AI service is unavailable; configure the OpenAI key to enable the AI-backed path.

### 3. Seed sample data (optional)

After configuring Firebase Admin credentials, run:

```bash
npm run seed
```

The seed script creates sample academy records in Firestore and marks seeded documents with an `isSeed` flag. Review the script before running it against a shared or production Firebase project.

### 4. Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Useful commands

```bash
npm run lint
npm run build
npm run start
```

## Security and implementation notes

- Firestore rules distinguish active students from admins and restrict access to user-owned records where applicable.
- Keep Firebase Admin private keys and all server API keys out of public repositories.
- Payment information is represented as academy payment records; this project does not provide a live payment gateway.
- Do not use real student personal information in screenshots, demo data, or public examples.

## Main project areas

- `src/app/` — Next.js pages and API routes
- `src/components/student/` — student dashboard sections
- `src/components/admin/` — admin dashboard and ticket management
- `src/lib/` — Firebase clients, authentication, and server-side AI utilities
- `firestore.rules` — Firestore access rules
- `scripts/seed.mjs` — optional sample-data seeder

---

Built to explore full-stack academy workflows, Firebase security, and AI-assisted student support.
