# Synq API

<escape>⚠️</escape> **Work in progress — not ready to present as a finished project or use as a complete integration API.**

This repository is an early backend codebase for Synq. The current implementation is incomplete: `routes/toolRoutes.ts` contains an unfinished GitHub connection route, so the integration flow is not complete.

## Current status

- Repository and service structure are still under development.
- The GitHub connection route is a stub and needs an explicit request/response contract, authentication behavior, OAuth state validation, callback handling, and error handling before it can be implemented safely.
- Other integration routes and their end-to-end behavior have not been verified in this documentation pass.
- No automated test or deployment status is claimed here.

## Stack

The package manifest lists TypeScript, Express, Mongoose, Axios, Octokit, Zod, JWT, and related Node.js packages. Dependency presence alone does not mean each integration is implemented or operational.

## Local setup

```bash
pnpm install
pnpm dev
```

The package currently defines `pnpm dev` as the TypeScript watch-mode entry point. Review the current entry point and environment configuration before attempting a deployment.

## Before calling this complete

1. Define the intended integrations and their API contracts.
2. Implement and validate OAuth/connect routes, including state and callback handling.
3. Add authentication and authorization checks to protected routes.
4. Add request validation and consistent error responses.
5. Add tests for success, failure, and authorization paths.
6. Verify the build and run an end-to-end integration test with configured credentials.

Until those steps are complete and verified, describe Synq API as an in-progress backend prototype rather than a finished portfolio project.
