# Working on MinIO Design System

As of 2026-12-30, verified against the code

## Scope

This fork provides MinIO's React and TypeScript component library with support for custom branding. The package exports UI components, and the container serves the static Storybook. Applications that consume the library and the Kubernetes workload definitions live outside this repository.

## Where to look

| Topic | Path |
| --- | --- |
| Library entry point and public exports | `src/index.ts`, `src/components/index.ts` |
| Application logo variants and props | `src/components/ApplicationLogo/` |
| Light and dark themes and theme selection | `src/global/themes.ts`, `src/components/ThemeHandler/` |
| Story discovery and preview themes | `.storybook/main.js`, `.storybook/preview.js` |
| Package entry points, scripts, and bundle outputs | `package.json`, `rollup.config.js` |
| Jest settings and an example component test | `jest.config.js`, `src/components/Button/__tests__/Button.test.tsx` |
| GitHub Actions and Storybook container | `.github/workflows/jobs.yml`, `.github/workflows/deployer.yml`, `Dockerfile` |

## Workflows

1. Change components under `src/components/`. Update `src/components/index.ts` if the public exports change. Run `yarn build` to generate the CommonJS and ES module bundles and TypeScript declarations in `dist/`.
2. For a custom application logo, pass the image URL as `customLogoSrc` and select `custom` or `customwhite` as `applicationName`. The `customwhite` variant applies a white filter. The only ApplicationLogo story renders `console`, so set both props there before previewing with `yarn storybook`.

## Delivery

A merge into `fcs` leaves the checked-in workflows idle. The build and formatting workflow runs on pushes to `master` and pull requests targeting `master`.

Publishing a GitHub Release starts deployment. The workflow builds Storybook into `docs/`, pushes the Nginx image to the registry hard-coded in the workflow without a version tag (overwriting `latest`), then deletes the matching Kubernetes pods. Treat release publication as a deployment action. The repository does not establish when the new image goes live.

## Pitfalls

- Edit under `src/`. `yarn build` deletes and recreates `dist/`, which is also checked in. The checked-in bundles and declarations lack the custom logo variants, so rebuild before validating them through the package entry points.

## Checks

The build workflow reads Node.js 18 from `.nvmrc` and runs `corepack enable`, `yarn install`, `yarn build`, then `./check-prettier.sh`. The last script runs `yarn install` and `yarn prettier --check ./src`.

For local unit tests, run `yarn test` (Jest with `ts-jest` and `jsdom`).
