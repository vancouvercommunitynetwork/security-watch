# security-watch contributor guide

This file gives durable repository guidance to Cursor, Claude, and other AI-assisted contributors.

## Repository status

`security-watch` currently contains a README and repository metadata only. It is **not** yet an Astro project:

- There is no `package.json`, so `npm install`, `npm run build`, and the supplied npm scripts cannot run yet.
- There is no `astro.config.mjs`, Tailwind configuration, `src/styles/`, or `src/` directory.
- There is no `wrangler.toml`, Cloudflare configuration, or `dist/` directory.
- No Cloudflare Pages deployment is configured in the checked-out repository.

Do not report the site as deployed or claim that Astro, Tailwind, Wrangler, `dist/`, or the scripts below are present until they are added and verified.

## Intended stack

- Static Astro site, with `astro build` writing production output to `dist/`
- Existing styling patterns should be reused in `src/styles/`
- Tailwind should be treated as a future enhancement unless it is explicitly added and configured
- Static Cloudflare Pages deployment through Wrangler assets

Do not add `@astrojs/cloudflare` to establish an ordinary static deployment. An adapter is appropriate only if the project intentionally moves to SSR.

## Initial Astro setup

Before framework or deployment commands can work, scaffold or add Astro and its package scripts in this repository. Use the official Astro package setup and verify the generated files rather than assuming a template.

The intended package scripts should include:

```json
{
  "scripts": {
    "build": "astro build",
    "preview": "astro preview",
    "cf:dev": "npm run build && wrangler dev --local",
    "cf:deploy": "npx wrangler deploy",
    "cf:preview": "npx wrangler preview"
  }
}
```

Only add the exact scripts above after the corresponding tools and configuration have been installed.

## Development

After Astro is installed, the normal local workflow is:

```bash
npm install
npm run dev
npm run build
npm run preview
```

The repository does not currently define a `dev` script or an `astro dev` background-server integration. Do not invent those commands; verify the final scripts and framework version from `package.json`.

## Cloudflare Pages / Wrangler setup

Once this repository becomes a static Astro project, configure deployment only with verified repository files.

The intended static deployment model is:

- `astro.config.mjs` uses `output: "static"`
- `wrangler.toml` sets `[assets] directory = "./dist"`
- `wrangler.toml` sets `[build] command = "npm run build"`
- The build output is `dist/`
- No Cloudflare SSR adapter is used

Create or adjust these settings only when adding real deployment configuration. An empty `[previews]` block is not currently present and should not be claimed or removed until the repository has a Wrangler configuration that requires it.

Useful commands after the relevant scripts and configuration exist:

```bash
npm run build
npx wrangler deploy
npx wrangler preview
npx wrangler dev --local
npm run cf:deploy
npm run cf:preview
npm run cf:dev
```

Recommended Cloudflare dashboard values, to use only after the configuration is established:

- Root directory: `/`
- Build command: `npm run build`
- Deploy command: `npx wrangler deploy`
- Preview command: `npx wrangler preview`
- Node.js version: `22`

## Deployment gotchas

- This repository is static-oriented, not SSR-oriented. Do not add a Cloudflare adapter unless SSR is intentionally requested.
- Wrangler must deploy from `dist/`. If `dist/` is stale or missing, fix the Astro build first.
- Tailwind is not installed or configured in the current repository. Reuse existing CSS patterns after the site structure exists; do not add Tailwind casually.
- Verify every deployment command against `package.json` and the final Wrangler configuration before using or documenting it.

## Preferred git workflow

- Keep `develop` as the active integration branch if it is created or adopted for the project.
- Do not update `main` until a change is reviewed and accepted.
- Promote only reviewed changes to `main`.
- The current checkout has only `main` and a feature branch locally; no `develop` branch is currently checked out or configured in this worktree.

## Agent task automation

Repository operators can use the manual [agent task automation](docs/agent-task-automation.md) workflow to create an issue, feature branch, and draft PR. When assigned a bootstrapped task, continue on the branch and PR it created and read the task brief in `.github/agent-tasks/`; do not create duplicates.

## Documentation

Primary Astro docs: https://docs.astro.build

Consult these guides before related changes:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)
