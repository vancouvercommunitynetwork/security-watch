# security-watch contributor guide

This file gives durable repository guidance to Cursor, Claude, and other AI-assisted contributors.

## Repository status

`security-watch` is a minimal Astro project with a blank home page:

- `npm run build` creates a static site in `dist/`; `npm run preview` serves that built output locally.
- `astro.config.mjs` sets `output: "static"`, so pages are prerendered at build time.
- Tailwind is not installed or configured.
- `wrangler.jsonc` deploys the generated `dist/` directory as Cloudflare Workers Static Assets. Wrangler runs `npm run build` before deployment.
- The site does not use a Cloudflare Astro adapter or a Worker entrypoint; it is a static-assets-only deployment.

Do not report the site as deployed unless a deployment has been verified. Do not claim that Tailwind or a Cloudflare adapter is present.

## Intended stack

- Static Astro site, with `astro build` writing production output to `dist/`
- All pages must be prerendered at build time. Keep `output: "static"`; do not opt pages out of prerendering, add server endpoints, or introduce runtime rendering.
- Wrangler deploys `dist/` as Workers Static Assets; `wrangler.jsonc` owns this configuration.
- Tailwind should be treated as a future enhancement unless it is explicitly added and configured.

Do not add `@astrojs/cloudflare`, a Worker entrypoint, or runtime rendering for this static deployment.

## Astro commands

The project uses npm and defines these scripts:

```json
{
  "scripts": {
    "dev": "astro dev",
    "build": "astro build",
    "preview": "astro preview",
    "dev:wrangler": "wrangler dev",
    "deploy": "wrangler deploy"
  }
}
```

Install dependencies and run the local development server or previews with:

```bash
npm ci
npm run dev
npm run build
npm run preview
npm run dev:wrangler
```

`npm run preview` serves Astro's generated static files in `dist/`. `npm run dev:wrangler` uses Wrangler's local Workers runtime and the configured build command.

## Cloudflare Workers Static Assets

`wrangler.jsonc` configures an assets-only Worker, with `assets.directory` set to `./dist` and `build.command` set to `npm run build`. Wrangler builds the static Astro site before deployment; no adapter or Worker script is needed.

Deploy with the pinned project-local Wrangler CLI:

```bash
npm run deploy
# or: npx wrangler deploy
```

For a local deployment check that does not upload anything or require Cloudflare authentication, run `npx wrangler deploy --dry-run`. To serve the site locally through Wrangler, run `npm run dev:wrangler`.

## Deployment gotchas

- This repository is static-only. Do not add runtime rendering, server endpoints, or an SSR adapter.
- Workers Static Assets publishes the files in `dist/`; `wrangler.jsonc` is the source of truth for the Worker name, compatibility date, assets directory, and build command.
- Deploying to Cloudflare requires access to a Cloudflare account with Workers enabled and Wrangler authentication. No account ID is committed to this repository.
- Tailwind is not installed or configured. Reuse existing CSS patterns if styling is added; do not add Tailwind casually.
- Do not configure Cloudflare Pages Git integration for this workflow.

## Preferred git workflow

- Keep `develop` as the active integration branch if it is created or adopted for the project.
- Do not update `main` until a change is reviewed and accepted.
- Promote only reviewed changes to `main`.

## Documentation

Primary Astro docs: https://docs.astro.build
Cloudflare Workers Static Assets: https://developers.cloudflare.com/workers/static-assets/
Wrangler configuration: https://developers.cloudflare.com/workers/wrangler/configuration/

Consult these guides before related changes:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)
