# DriveWise

TypeScript telemetry calculations, driving event detection and reusable React trip summaries.

[Engineering case study and component example](https://flegardev-portfolio.vercel.app/work/drivewise) · [FlegarDev portfolio](https://flegardev-portfolio.vercel.app/)

## Project status

This repository provides a calculation module and UI components. Pass validated telemetry to the engine, then render the resulting trip and scores with the React components. The checked-in build compiles TypeScript.

## Development and verification

Use Node.js 24 and the committed npm lockfile.

```sh
npm ci
npm audit --audit-level=high
npm run lint
npm run typecheck
npm test
npm run build
```

GitHub Actions runs the same checks on pull requests and changes to `main`.

## Architecture

- `src/types` validates inputs at the application boundary.
- `src/services` contains domain calculations independent of React.
- `src/hooks` and `src/components` connect those results to the interface.
- `tests` covers the calculations and their edge cases.

For a reproducible report, include the commit, Node version and command output. Use sample records and omit credentials.

[Security reporting](SECURITY.md)
