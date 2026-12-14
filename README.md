# Kanbot Client

A modern, feature-rich Kanban and project management single-page application built with React 19, TypeScript, and Vite, featuring an integrated AI assistant for intelligent sprint planning and task generation.

---

## Features

- **Project Management**: Create, update, and organize multiple projects with seamless switching.
- **Backlog & Sprints**: Manage product backlogs, plan sprints, start/complete active sprints, and track progress.
- **Kanban Board**: Interactive drag-and-drop task board powered by `@dnd-kit` for intuitive status transitions.
- **AI Assistant Integration**: Dedicated AI drawer for generating todo drafts, auto-planning sprints, and summarizing workflow progress.
- **Robust Type Safety & Validation**: Strict TypeScript configuration paired with Zod schemas and React Hook Form.

---

## Tech Stack

- **Framework**: React 19 (Strict Mode)
- **Language**: TypeScript ^5.9 (`strict` mode)
- **Build Tool**: Vite ^8
- **Routing**: React Router ^8
- **Server State**: TanStack Query v5
- **Client State**: Zustand v5
- **Styling**: Tailwind CSS v4
- **Drag & Drop**: `@dnd-kit/core`, `@dnd-kit/sortable`
- **Validation**: Zod & React Hook Form
- **Markdown & Icons**: `react-markdown`, `lucide-react`

---

## Project Architecture

The client follows a feature-driven modular architecture:

```
src/
├── api/          # Shared Axios instance and HTTP interceptors
├── components/   # Reusable UI primitives and layout components
├── features/     # Feature modules (ai, auth, backlog, board, projects, sprints, todos)
├── hooks/        # Global cross-feature hooks
├── lib/          # Utilities (error extraction, etc.)
├── router/       # Route definitions and guards
└── types/        # TypeScript API contracts and domain models
```

---

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- Running Kanbot backend API

### Installation

1. Clone the repository and install dependencies:
   ```bash
   npm install
   ```

2. Configure environment variables:
   Copy `.env.example` to `.env` and set your API base URL:
   ```env
   VITE_API_BASE_URL=http://localhost:5000/api
   ```

3. Run the development server:
   ```bash
   npm run dev
   ```

Open [http://localhost:5173](http://localhost:5173) to view the application.

---

## Available Scripts

- `npm run dev`: Start Vite development server
- `npm run build`: Type-check (`tsc -b`) and build for production
- `npm run lint`: Run ESLint checks
- `npm run preview`: Locally preview production build
