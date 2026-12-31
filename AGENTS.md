# security-watch contributor guide

This file gives durable repository guidance to Cursor, Claude, and other AI-assisted contributors.

## Repository status

`security-watch` is a minimal Astro project with a blank home page:

- `npm run build` creates a static site in `dist/`; `npm run preview` serves that built output locally.
- `astro.config.mjs` sets `output: "static"`, so pages are prerendered at build time.
- Tailwind is not installed or configured.
- There is no Wrangler configuration, Cloudflare adapter, or Cloudflare deployment configuration in the repository. Cloudflare Pages is intended to deploy through Git integration configured in the Cloudflare dashboard.

Do not report the site as deployed unless a deployment has been verified. Do not claim that Tailwind, Wrangler, or a Cloudflare adapter is present.

## Intended stack

- Static Astro site, with `astro build` writing production output to `dist/`
- All pages must be prerendered at build time. Keep `output: "static"`; do not opt pages out of prerendering, add server endpoints, or introduce runtime rendering.
- Cloudflare Pages Git integration deploys the generated `dist/` directory.
- Tailwind should be treated as a future enhancement unless it is explicitly added and configured.

Do not add `@astrojs/cloudflare` or Wrangler configuration for this static Git-integrated Pages deployment. An adapter is appropriate only if the project intentionally moves to SSR.

## Astro commands

The project uses npm and defines these scripts:

```json
{
  "scripts": {
    "dev": "astro dev",
    "build": "astro build",
    "preview": "astro preview"
  }
}
```

Install dependencies and run the local development server or build preview with:

```bash
npm install
npm run dev
npm run build
npm run preview
```

Run `npm run build` before `npm run preview`; the preview serves the generated static files in `dist/`.

## Cloudflare Pages Git integration

Cloudflare Pages deployment is configured by connecting the GitHub repository in the Cloudflare dashboard. Do not add Workers deployment configuration to this repository to set up Pages.

Use these Pages project settings:

- Connect the `vancouvercommunitynetwork/security-watch` GitHub repository.
- Root directory: `/`
- Build command: `npm run build`
- Build output directory: `dist`
- Production branch: `main`
- Build environment variable: `NODE_VERSION=22.23.4` (Node.js 22, matching the package's minimum supported version).
- Enable branch preview deployments. Git-integrated Pages creates preview deployments for non-production branches and pull requests without changing the production deployment.

The build command generates the static site; Pages publishes the contents of `dist/`. No deploy or preview CLI command is needed for this Git integration. For local verification, use `npm run build` followed by `npm run preview`; this does not require Cloudflare credentials.

## Deployment gotchas

- This repository is static-only. Do not add runtime rendering, server endpoints, or an SSR adapter.
- Cloudflare Pages Git integration uses `npm run build` and publishes `dist/`. Do not document `[assets]` or `wrangler deploy` as Pages configuration; those are Workers deployment concepts.
- Tailwind is not installed or configured. Reuse existing CSS patterns if styling is added; do not add Tailwind casually.
- Verify the Pages dashboard settings against the intended repository root, build command, output directory, production branch, and Node.js version.

## Preferred git workflow

- Keep `develop` as the active integration branch if it is created or adopted for the project.
- Do not update `main` until a change is reviewed and accepted.
- Promote only reviewed changes to `main`.

## GitHub Copilot coding-agent tasks

Use the native issue-assignment process in [the Copilot coding-agent guide](docs/agent-task-automation.md). This repository does not configure a generic task-bootstrap workflow.

## Documentation

Primary Astro docs: https://docs.astro.build
Cloudflare Pages Git integration: https://developers.cloudflare.com/pages/configuration/git-integration/
Cloudflare Pages build configuration: https://developers.cloudflare.com/pages/configuration/build-configuration/
Cloudflare Pages build image and Node.js versions: https://developers.cloudflare.com/pages/configuration/build-image/

Consult these guides before related changes:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)
