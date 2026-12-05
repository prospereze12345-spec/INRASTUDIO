# Contributing

Thanks for taking the time to improve INRA Studio.

## Development setup

1. Install Node.js 20 or a compatible supported release.
2. Run `npm ci`.
3. Start the app with `npm run dev`.
4. Run `npm run lint` and `npm run build` before opening a pull request.

## Engineering expectations

- Keep TypeScript strict; avoid introducing `any` unless there is a documented reason.
- Keep API calls and response handling in the existing service/helper layer where practical.
- Treat loading, empty, success and error states as separate UI states.
- Cancel or clean up timers, subscriptions and asynchronous work when components unmount.
- Never put secrets or private provider credentials in client-side environment variables.
- Validate untrusted API data before using it in critical UI flows.
- Keep components accessible: semantic controls, labels, keyboard operation and useful focus states.
- Avoid unrelated formatting changes in feature pull requests.

## Pull request checklist

- [ ] The change has a clear problem statement.
- [ ] Existing user flows remain intact.
- [ ] Loading, error and empty states are handled.
- [ ] Responsive layouts have been checked.
- [ ] `npm run lint` passes.
- [ ] `npm run build` passes.
- [ ] Screenshots or a short recording are attached for visual changes.
- [ ] No secrets, generated build output or user data are committed.
