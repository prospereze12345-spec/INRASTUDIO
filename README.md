# INRA Studio

INRA Studio is an AI-assisted marketing workspace for product sellers. It is designed to turn a product photo into campaign-ready creative assets and make those assets easier to review, edit and export.

**Live application:** https://inrastudio.vercel.app

## What the application does

- Provides account registration and login flows.
- Accepts product-image uploads to start a campaign-generation job.
- Tracks asynchronous generation jobs through status and result endpoints.
- Presents generated flyer content in an editor-oriented workflow.
- Displays recent campaign results and generated captions/video assets returned by the API.
- Includes pricing, payment and account-related screens.
- Provides installable/PWA-related frontend components.

## Architecture

The frontend is built with the Next.js App Router and communicates with a separate Django REST API. In production, Next.js rewrites `/api/*` requests to the backend service.

```text
Browser / PWA
    |
    v
Next.js frontend (this repository)
    |
    | /api/*
    v
Django REST API (inrabackend)
    |
    +--> campaign generation and job status
    +--> media storage and generated assets
    +--> account, pricing and payment services
```

The backend owns the generation pipeline and job lifecycle. The frontend handles the user experience, API integration, campaign presentation and editing/export interfaces.

## Technology

- Next.js 15 / React 19
- TypeScript
- Tailwind CSS
- Motion
- Lucide React
- Remotion player/rendering packages
- Django REST API integration

## Run locally

Requirements: Node.js 20 or a compatible supported version, and access to the INRA backend for authenticated and generation workflows.

```bash
npm ci
npm run dev
```

Open http://localhost:3000.

To run the production build:

```bash
npm run build
npm start
```

To run ESLint separately:

```bash
npm run lint
```

The frontend reads `NEXT_PUBLIC_API_URL` when configured. If it is unset, the app uses the same-origin API path and the rewrites in `next.config.ts`.

## Related repository

- [INRA Studio backend](https://github.com/prospereze12345-spec/inrabackend)

## Engineering notes

- Generation is asynchronous: the frontend creates a job, polls its status and fetches the completed result.
- Authentication and API requests are centralised in `lib/auth.ts`.
- Campaign API types and polling/cache helpers are in `lib/campaign-api.ts`.
- The repository currently does not define an automated test script. Tests should be added for authentication, job polling, editor state and export flows before claiming test coverage.
