# INRA Studio

INRA Studio helps product sellers create marketing content from a product photo. The frontend lets users upload a photo, follow the generation job, edit the result and export their assets.

Live site: https://inrastudio.vercel.app

## Frontend

This repository contains the Next.js application. It handles the pages and user interface for:

- Account registration, login and payment flows.
- Product photo uploads and campaign creation.
- Campaign status and generated results.
- Flyer editing and asset export.
- Pricing, account settings and the installable web app.

The campaign generation work runs in the separate Django API. The frontend sends requests to that API and displays the job status and returned assets.

## Stack

- Next.js 15 and React 19
- TypeScript
- Tailwind CSS
- Motion
- Lucide React
- Remotion packages for video-related UI

## Run locally

Use Node.js 22 (the version used by the CI workflow).

```bash
npm ci
npm run dev
```

Open http://localhost:3000.

To check the app before pushing changes:

```bash
npm run lint
npm run build
```

The app uses `NEXT_PUBLIC_API_URL` when it is set. Otherwise, API requests use the same-origin routes configured in `next.config.ts`.

Some features, including login and campaign generation, need a running backend and the relevant service configuration.

## Related repository

- [INRA Studio backend](https://github.com/prospereze12345-spec/inrabackend)
