# Prepwise — AI Mock Interview Platform

<div align="center">

![Prepwise Banner](https://github.com/user-attachments/assets/1c0131c7-9f2d-4e3b-b47c-9679e76d8f9a)

**Next-generation interview preparation — practice with an AI voice agent, get instant structured feedback.**

[![Next.js](https://img.shields.io/badge/-Next.JS-black?style=for-the-badge&logoColor=white&logo=nextdotjs&color=black)](https://nextjs.org)
[![Vapi](https://img.shields.io/badge/-Vapi-white?style=for-the-badge&color=5dfeca)](https://vapi.ai)
[![Tailwind CSS](https://img.shields.io/badge/-Tailwind_CSS-black?style=for-the-badge&logoColor=white&logo=tailwindcss&color=06B6D4)](https://tailwindcss.com)
[![Firebase](https://img.shields.io/badge/-Firebase-black?style=for-the-badge&logoColor=white&logo=firebase&color=DD2C00)](https://firebase.google.com)
[![TypeScript](https://img.shields.io/badge/-TypeScript-black?style=for-the-badge&logoColor=white&logo=typescript&color=3178C6)](https://typescriptlang.org)

*A [JavaScript Mastery](https://www.youtube.com/@javascriptmastery/videos) project*

</div>

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [System Design & Architecture](#2-system-design--architecture)
3. [Tech Stack](#3-tech-stack)
4. [How It Works](#4-how-it-works)
5. [Getting Started](#5-getting-started)
6. [Project Structure](#6-project-structure)
7. [API Reference](#7-api-reference)
8. [Future Scope](#8-future-scope)
9. [Contributing](#9-contributing)
10. [License](#10-license)

---

## 1. Project Overview

### What is Prepwise?

Prepwise is a full-stack AI-powered interview preparation platform that allows job seekers to practice realistic interview sessions with a voice-enabled AI interviewer. It bridges the gap between passive learning (watching tutorials, reading guides) and real-world pressure by simulating live interview conditions — complete with voice interaction, dynamic questioning, and data-driven feedback.

### The Problem It Solves

- **Lack of practice opportunities** — Most candidates prepare passively but never rehearse under realistic pressure.
- **No immediate feedback** — After real interviews, candidates are left guessing what went wrong.
- **Limited access to mentors** — Professional mock interviews are expensive and time-consuming to arrange.

Prepwise solves this by providing an on-demand AI interviewer that adapts to your role, experience level, and tech stack — available 24/7, at zero cost.

### Key Features

- **AI Voice Interviews** — Conduct realistic phone-screen style interviews powered by Vapi AI with real-time voice interaction.
- **Dynamic Question Generation** — Questions are generated on-the-fly using Google Gemini based on role, level, and technologies.
- **Structured AI Feedback** — Receive a detailed breakdown across 5 scoring categories with actionable improvement suggestions.
- **Multi-Role Support** — Behavioral, Technical, or Mixed interview types across any job role.
- **Tech Stack Customization** — Tailor questions to specific technologies (React, TypeScript, Node.js, etc.).
- **Practice & Community** — Browse and practice interviews shared by other users on the public dashboard.

---

## 2. System Design & Architecture

### High-Level Architecture

Prepwise follows a **client-server** architecture built on the **Next.js App Router**. The system is divided into three primary layers:

```
┌─────────────────────────────────────────────────────────────┐
│                      Client Layer                            │
│  Next.js 15 (App Router) · React 19 · Tailwind CSS v4      │
│  shadcn/ui · React Hook Form + Zod · Vapi Web SDK          │
└─────────────────────────┬───────────────────────────────────┘
                          │ HTTPS
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                    External Services                         │
│  Vapi AI (Voice Agent) · Google Gemini (Question Gen)       │
│  Firebase Auth · Firebase Firestore · Devicon CDN          │
└─────────────────────────┬───────────────────────────────────┘
                          │ Server Actions / API Routes
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                     Data Layer                               │
│  Firebase Firestore (NoSQL) · Firebase Admin SDK           │
│  Firebase Session Cookies (JWT)                             │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow

```
User Action
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  1. Authentication                                           │
│     sign-in/sign-up → Firebase Auth → Session Cookie        │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  2. Interview Generation                                    │
│     User selects role/level/type/techstack                   │
│          │                                                   │
│          ▼                                                   │
│     POST /api/vapi/generate                                  │
│          │                                                   │
│          ▼                                                   │
│     Google Gemini generates 5-10 questions                  │
│          │                                                   │
│          ▼                                                   │
│     Interview saved to Firestore (questions embedded)        │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  3. Interview Session (Voice Call)                          │
│     User joins /interview/[id]                              │
│          │                                                   │
│          ▼                                                   │
│     Vapi Voice Agent starts call                            │
│     (Assistant reads questions, listens to responses)        │
│          │                                                   │
│          ▼                                                   │
│     Transcript streamed to frontend via Vapi events         │
│     Responses stored locally / in Firestore                 │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  4. Feedback Generation                                     │
│     After call ends, user requests feedback                  │
│          │                                                   │
│          ▼                                                   │
│     Server Action: createFeedback()                          │
│     (Full transcript sent to Gemini for analysis)            │
│          │                                                   │
│          ▼                                                   │
│     Structured JSON feedback → Firestore                     │
│     Displayed on /interview/[id]/feedback                     │
└─────────────────────────────────────────────────────────────┘
```

### Component Architecture

| Component | Responsibility |
|-----------|----------------|
| `Agent.tsx` | Manages the full Vapi voice call lifecycle — start/end calls, transcript display, speaking animations, real-time message handling |
| `AuthForm.tsx` | Unified sign-in / sign-up form with Firebase Auth, React Hook Form, and Zod validation |
| `InterviewCard.tsx` | Dashboard card showing interview metadata, cover image, score badge, and action buttons |
| `Particles.tsx` | 3D particle background rendered via OGL (WebGL) with mouse-interactive effects |
| `DisplayTechIcons.tsx` | Fetches and displays tech stack icons from Devicon CDN with hover tooltips |
| `FormField.tsx` | Reusable wrapper bridging React Hook Form's `Controller` with shadcn/ui form primitives |

### Route Structure

| Route | Access | Purpose |
|-------|--------|---------|
| `/sign-in` | Public | Email/password sign-in via Firebase |
| `/sign-up` | Public | User registration |
| `/` | Protected | Dashboard — user's interviews + public practice interviews |
| `/interview` | Protected | Interview configuration form — generates new interview |
| `/interview/[id]` | Protected | Live interview session with AI voice agent |
| `/interview/[id]/feedback` | Protected | View structured AI feedback and scores |

---

## 3. Tech Stack

### Core Framework

| Technology | Version | Purpose |
|------------|---------|---------|
| [Next.js](https://nextjs.org) | 15.2.2 | Full-stack framework with App Router, Server Actions, and Turbopack |
| [React](https://react.dev) | 19.0.0 | UI library |
| [TypeScript](https://typescriptlang.org) | 5.x | Static type safety |

### AI & Voice

| Technology | Purpose |
|------------|---------|
| [@vapi-ai/web](https://www.vapi.ai/docs) | Voice agent SDK — handles call setup, transcription, and real-time events |
| [@ai-sdk/google](https://sdk.vercel.ai) | Google Gemini integration for question generation |
| [ai](https://sdk.vercel.ai) | Vercel AI SDK — powers structured output generation for feedback |

### Database & Authentication

| Technology | Purpose |
|------------|---------|
| [Firebase](https://firebase.google.com) (Client SDK 11.10.0) | Authentication (email/password) and Firestore |
| [firebase-admin](https://firebase.google.com/docs/admin) (13.2.0) | Server-side Firestore access and session management |

### UI & Styling

| Technology | Purpose |
|------------|---------|
| [Tailwind CSS](https://tailwindcss.com) v4 | Utility-first CSS via `@tailwindcss/postcss` |
| [shadcn/ui](https://ui.shadcn.com) | Accessible, unstyled Radix UI primitives |
| [class-variance-authority](https://github.com/joeattla/cva) | Component variant management |
| [clsx](https://github.com/lukeed/clsx) + [tailwind-merge](https://github.com/dcastil/tailwind-merge) | ClassName utility helpers |
| [lucide-react](https://lucide.dev) | Icon library |
| [next-themes](https://github.com/pacocoursey/next-themes) | Dark/light mode support |
| [sonner](https://sonner.emilkowalski.ski) | Toast notifications |

### Form Handling

| Technology | Purpose |
|------------|---------|
| [react-hook-form](https://react-hook-form.com) | Performant form state management |
| [@hookform/resolvers](https://github.com/react-hook-form/resolvers) | Schema-based form validation |
| [zod](https://zod.dev) | TypeScript-first schema validation |

### 3D & Animation

| Technology | Purpose |
|------------|---------|
| [ogl](https://github.com/oframe/ogl) | Lightweight WebGL library for particle effects |

### Utilities

| Technology | Purpose |
|------------|---------|
| [dayjs](https://day.js.org) | Date formatting |
| [Mona Sans](https://fonts.google.com/specimen/Mona+Sans) | Custom typography via `next/font/google` |

---

## 4. How It Works

### 4.1 Authentication Flow

1. User visits `/sign-in` or `/sign-up`.
2. `AuthForm.tsx` collects email/password credentials.
3. Firebase Client SDK (`firebase/client.ts`) creates or verifies the user.
4. `auth.action.ts` (`signUp` / `signIn`) creates a **Firebase session cookie** (7-day expiry) via `firebase-admin`.
5. The session cookie is set via `setSessionCookie()`, and all subsequent requests are authenticated via `getCurrentUser()`.

### 4.2 Interview Generation Flow

1. User fills the interview form at `/interview`: selects **role** (e.g., "Frontend Developer"), **level** (Junior/Mid/Senior), **type** (Behavioral/Technical/Mixed), and **tech stack** (multi-select).
2. Form is validated with Zod, then submitted.
3. `POST /api/vapi/generate` is called with the parameters.
4. The route calls **Google Gemini** via the AI SDK with a carefully crafted system prompt that instructs the model to generate realistic interview questions.
5. The generated questions (array of strings) and interview metadata are saved to Firestore under `interviews/{id}` with `finalized: true`.
6. User is redirected to `/interview/{id}`.

### 4.3 Live Interview Session Flow

1. On `/interview/[id]`, `Agent.tsx` initializes the Vapi voice agent using `@vapi-ai/web`.
2. The Vapi assistant is pre-configured (see `constants/index.ts`) with:
   - **System prompt** — Instructs the AI to act as a professional interviewer, asking questions one at a time.
   - **Voice** — 11Labs `sarah` voice.
   - **Transcriber** — Deepgram for speech-to-text.
3. When the user clicks **Start Call**, Vapi initiates a voice session.
4. The AI asks the first question from the generated list. User responds via microphone.
5. Vapi streams **real-time transcript messages** back to the frontend via `on-message` events.
6. The `Agent.tsx` component displays the running transcript and shows speaking/listening animations.
7. After all questions are answered, the user or AI ends the call.
8. The full conversation transcript is captured and can be submitted for feedback.

### 4.4 Feedback Generation Flow

1. After a call ends, the user clicks **Get Feedback** on the interview card.
2. `createFeedback()` server action is invoked with the interview ID.
3. The interview document and full transcript are fetched.
4. The transcript is sent to **Google Gemini** with the `feedbackSchema` (a Zod schema defining the expected output structure):
   - `totalScore` (0–100)
   - `categoryScores` — 5 categories (e.g., Communication Skills, Technical Knowledge, Problem Solving), each with a score and comment
   - `strengths` — Array of observed strengths
   - `areasForImprovement` — Array of specific weaknesses
   - `finalAssessment` — Overall narrative summary
5. Gemini returns a structured JSON object matching the schema.
6. The feedback document is saved to Firestore under `feedback/{id}`.
7. User is redirected to `/interview/[id]/feedback` where the results are displayed.

---

## 5. Getting Started

### Prerequisites

- **Node.js** 18.x or later
- **npm** or **bun** as package manager
- A **Firebase project** with Firestore and Authentication enabled
- A **Vapi AI** account with a workflow and web token
- A **Google Gemini** API key

### Installation

```bash
# Clone the repository
git clone https://github.com/adrianhajdin/ai_mock_interviews.git
cd ai_mock_interviews

# Install dependencies
npm install
```

### Environment Variables

Create a `.env.local` file in the root directory with the following variables:

```env
# ──────────────────────────────────────────────
# Vapi AI — Voice Agent Configuration
# ──────────────────────────────────────────────
NEXT_PUBLIC_VAPI_WEB_TOKEN=     # Public token from Vapi dashboard
NEXT_PUBLIC_VAPI_WORKFLOW_ID=   # Workflow ID from Vapi dashboard

# ──────────────────────────────────────────────
# Google Gemini — Question & Feedback Generation
# ──────────────────────────────────────────────
GOOGLE_GENERATIVE_AI_API_KEY=   # API key from Google AI Studio

# ──────────────────────────────────────────────
# Firebase — Client SDK (safe to expose)
# ──────────────────────────────────────────────
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=

# ──────────────────────────────────────────────
# Firebase — Admin SDK (server-side only, keep secret)
# ──────────────────────────────────────────────
FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=

# ──────────────────────────────────────────────
# Application
# ──────────────────────────────────────────────
NEXT_PUBLIC_BASE_URL=http://localhost:3000
```

> **Note:** The Firebase Client SDK variables are prefixed with `NEXT_PUBLIC_` because they are used in client-side code. The Admin SDK variables must be kept private — never expose them to the browser.

### Running Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 6. Project Structure

```
prepwise/
├── app/                          # Next.js App Router
│   ├── (auth)/                   # Auth group — accessible without login
│   │   ├── layout.tsx            # Redirects authenticated users to dashboard
│   │   ├── sign-in/page.tsx
│   │   └── sign-up/page.tsx
│   ├── (root)/                   # Protected group — requires authentication
│   │   ├── layout.tsx            # Auth guard + navigation shell
│   │   ├── page.tsx              # Dashboard
│   │   └── interview/
│   │       ├── page.tsx          # Interview generation form
│   │       └── [id]/
│   │           ├── page.tsx      # Live interview session
│   │           └── feedback/
│   │               └── page.tsx  # Feedback display
│   ├── api/
│   │   └── vapi/generate/
│   │       └── route.ts          # POST — generates interview questions
│   ├── globals.css               # Tailwind v4 theme, custom utilities
│   └── layout.tsx                # Root layout (fonts, providers, metadata)
│
├── components/
│   ├── Agent.tsx                 # Vapi voice agent + transcript UI
│   ├── AuthForm.tsx              # Sign-in / sign-up form
│   ├── DisplayTechIcons.tsx      # Devicon tech stack icons
│   ├── FormField.tsx             # react-hook-form + shadcn wrapper
│   ├── InterviewCard.tsx         # Dashboard interview card
│   ├── Particles.tsx             # OGL WebGL particle background
│   └── ui/                       # shadcn/ui primitive components
│       ├── button.tsx
│       ├── form.tsx
│       ├── input.tsx
│       ├── label.tsx
│       └── sonner.tsx
│
├── constants/
│   └── index.ts                  # Vapi assistant config, feedback schema,
│                                 # tech stack name mappings, cover images
│
├── firebase/
│   ├── admin.ts                  # firebase-admin init (server-side)
│   └── client.ts                 # Firebase app init (client-side)
│
├── lib/
│   ├── actions/
│   │   ├── auth.action.ts        # signUp, signIn, signOut, getCurrentUser
│   │   └── general.action.ts     # createFeedback, getInterviewById,
│   │                              # getInterviewsByUserId, etc.
│   ├── utils.ts                  # cn(), getTechLogos(), dayjs formatting
│   └── vapi.sdk.ts               # Vapi instance initialization
│
├── types/
│   ├── index.d.ts                # User, Interview, Feedback TypeScript types
│   └── vapi.d.ts                 # Vapi message event types
│
├── public/
│   ├── ai-avatar.png             # AI interviewer avatar
│   ├── user-avatar.png           # User avatar placeholder
│   ├── logo.svg                  # Prepwise logo
│   ├── robot.png                 # Hero illustration
│   ├── covers/                   # Company-themed interview cover images
│   └── *.svg                     # UI icons
│
├── .env.local                    # Environment variables (gitignored)
├── next.config.ts                # Next.js configuration
├── tsconfig.json                 # TypeScript path aliases (@/*)
├── tailwind.config.ts            # Tailwind theme extension
├── postcss.config.mjs            # PostCSS (Tailwind v4)
├── components.json               # shadcn/ui CLI configuration
└── package.json
```

---

## 7. API Reference

### POST `/api/vapi/generate`

Generates a set of interview questions using Google Gemini and creates an interview record in Firestore.

**Request Body**

```json
{
  "type": "Technical",
  "role": "Frontend Developer",
  "level": "Senior",
  "techstack": ["React", "TypeScript", "Next.js"],
  "amount": 5,
  "userid": "firebase-uid"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `type` | `string` | Interview type: `"Behavioral"`, `"Technical"`, or `"Mixed"` |
| `role` | `string` | Job title (e.g., `"Frontend Developer"`) |
| `level` | `string` | Experience level: `"Junior"`, `"Mid"`, or `"Senior"` |
| `techstack` | `string[]` | Technologies to focus on |
| `amount` | `number` | Number of questions to generate |
| `userid` | `string` | Firebase UID of the requesting user |

**Response**

```json
{ "success": true }
```

**Errors**

| Status | Condition |
|--------|-----------|
| `400` | Missing or invalid fields |
| `500` | Gemini API failure or Firestore write error |

---

## 8. Future Scope

The following improvements would elevate Prepwise to a production-grade interview preparation platform:

| Feature | Description |
|---------|-------------|
| **Multi-turn Conversations** | Enable follow-up questions and deeper probing based on user responses — moving beyond a fixed question list. |
| **Role-specific Question Banks** | Curated, expert-vetted question sets per role (SWE, DevOps, Data Science, etc.) as alternatives or supplements to generative AI. |
| **Recorded Playback & History** | Store audio recordings of interview sessions so users can replay and review at their own pace. |
| **Peer Mock Interviews** | Allow users to schedule and conduct text or voice interviews with each other, with AI moderation and feedback. |
| **Progress Tracking & Trends** | Longitudinal score tracking across multiple sessions — chart improvements in Communication, Technical, and other categories over time. |
| **Resume Parsing Integration** | Let users upload their resume; AI tailors interview questions based on actual work history and the target job description. |
| **Calendar Scheduling** | Integrate with Google Calendar / Cal.com for scheduled mock interview slots with reminders. |
| **Whiteboard Mode** | A collaborative code editor or whiteboard for live system design and coding interview practice. |
| **Custom AI Personas** | Allow users to configure the interviewer's tone, difficulty, focus areas, and industry expertise. |
| **Mobile App** | A React Native or Expo-powered mobile app so users can practice on the go. |
| **SSO & Enterprise SSO** | Add Google, LinkedIn, or SAML-based SSO for enterprise hiring use cases. |

---

## 9. Contributing

Contributions are welcome. Please follow these guidelines:

### Reporting Issues

- Search existing issues before opening a new one.
- Use the issue template if available.
- Include reproduction steps, expected vs. actual behavior, and your environment.

### Pull Requests

1. Fork the repository and create a feature branch from `main`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. Run the development server and verify your changes:
   ```bash
   npm run dev
   ```
3. Ensure your code passes linting:
   ```bash
   npm run lint
   ```
4. Open a pull request with a clear description of the change and its motivation.

### Code Style

- Use **TypeScript** for all new files and components.
- Follow the existing **Tailwind CSS** patterns and custom utility classes.
- Prefer **Server Actions** over client-side API calls for server-side logic.
- Use **shadcn/ui** components for UI primitives — do not reimplement accessible components from scratch.

---

## 10. License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## Related Projects

- [Pravi Interview AI](https://github.com/NipunKushwaha-web/Pravi-Interview-Ai) — Another AI-powered interview preparation platform

---

<div align="center">

**Built with Next.js, Firebase, and Vapi AI** — a [JavaScript Mastery](https://www.youtube.com/@javascriptmastery/videos) production.

</div>
