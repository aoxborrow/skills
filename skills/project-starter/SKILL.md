---
name: project-starter
description: Set up a new website from Aaron's project-starter, a TypeScript monorepo with his usual stack, lint rules, CI and speed checks. Use when starting or scaffolding a new site, adding one to a repo that only has docs so far, or bringing a site made from it up to date.
---

# Starting a site from project-starter

[aoxborrow/project-starter](https://github.com/aoxborrow/project-starter) holds the stack and a script that copies one flavor of it into a folder. Use it instead of `create-next-app` or writing the setup by hand. It needs Node 24 or later and Yarn (`corepack enable`).

## Pick a flavor

| Flavor | Pick it for | Packages |
| --- | --- | --- |
| `nextjs` | An app: pages made per request, accounts, a database | Next.js, Tailwind, shadcn and a stylebook in `web`; a Hono API in `backend`; Zod schemas in `shared` |
| `astro` | A site of plain pages, with no React and next to no JavaScript | Astro, Tailwind, the fulldev/ui components and a stylebook in `web`; a Cloudflare Worker in `edge`; `shared` |
| `astro-bejamas` | The same kind of site as `astro`, when the bejamas/ui components suit it better | The same as `astro`, with the bejamas/ui components in place of fulldev/ui |
| `astro-react` | A static site with some interactive parts | The same as `astro` with React, and shadcn in place of fulldev/ui, in `web`; `edge`; `shared` |

In the Astro flavors, the Worker in `edge` serves the built pages and the API. There is no `backend`.

The starter's README lists the current flavors, so check it before saying one doesn't exist. If none fits the site, say so and ask. Don't bend one into another framework.

## Set it up

```bash
npx giget gh:aoxborrow/project-starter /tmp/project-starter --force-clean
node /tmp/project-starter/setup.ts <name> <flavor> <folder>
```

- `<name>` is lowercase letters, digits and dashes. It becomes the package scope (`@my-site/web`) and the placeholder title.
- `<folder>` can be new, or an existing repo with only docs in it. The script never overwrites a file and runs no git commands. It stops if there is already a `package.json` or a `packages` folder.
- Pass all three arguments. Without them it asks, which hangs or fails with no terminal.

## Finish the setup

1. **Merge the `.starter` files**, if the script listed any. Each sits beside a file that was already there (`README.starter.md`, `.gitignore.starter`). Keep what the project had, add the starter's part, then delete the `.starter` file.
2. **Check the agent rules.** `AGENTS.md` and `CLAUDE.md` should be links to `README.md`. In a repo that had its own README, agents don't see the starter's rules until step 1 is done. If the repo had its own `AGENTS.md`, merge the rules there.
3. **Make it the site's own**, in `packages/web`:

   | | `nextjs` | `astro`, `astro-bejamas` | `astro-react` |
   | --- | --- | --- | --- |
   | Title and description | `app/layout.tsx` | `src/layouts/Base.astro` | `src/layouts/Base.astro` |
   | Name in the logo | `components/Logo.tsx` | `src/components/Logo.astro` | `src/components/Logo.tsx` |
   | Mark | `components/icons/LogoMark.tsx` | in `Logo.astro` | `src/components/icons/LogoMark.tsx` |
   | Favicon, the same drawing as the mark | `app/icon.svg` | `public/icon.svg` | `public/icon.svg` |
   | Stylebook title | `stylebook.config.ts` | `stylebook.config.ts` | `stylebook.config.ts` |

   Then the first lines of the root README. Leave the default look (denim blue, neutral gray, Inter, slightly tight corners) unless asked to change it: "Change the look" in `packages/web/README.md` says where each part is set. In the Astro flavors, a new font goes in two places, the site and the stylebook.
4. **Check it:** `yarn lint`, `yarn test` and `yarn build` pass. If lint only complains about formatting, run `yarn lint:fix`. With `yarn dev`, http://localhost:4000 shows "Backend online" (`nextjs`) or "API online" (Astro). Every flavor also has `/stylebook` there, in dev only: the theme and the components. Look at it in a browser, since in the Astro flavors a plain `curl` gets a 404. In `astro` and `astro-bejamas` it runs on Preact, which is only a dev dependency: no page uses it.

   Every site uses ports 4000 and 4001, so another one running will clash. Don't stop a server you didn't start. Use other ports instead:

   ```bash
   # nextjs, each command in its own terminal
   PORT=4201 yarn workspace @<name>/backend start
   BACKEND_URL=http://localhost:4201 yarn workspace @<name>/web next dev --port 4200

   # the Astro flavors, each command in its own terminal
   API_PORT=4201 yarn workspace @<name>/edge dev
   API_PORT=4201 yarn workspace @<name>/web dev --port 4200
   ```

   An Astro site whose `packages/edge/package.json` doesn't mention `API_PORT` is older than that setting and ignores it, so its page can show another site's API as online. Bring it up to date first.
5. **Before the first commit**, in a new folder, run `git init`. Check that no `new-project` or `.starter` file is left and no real `.env` is staged.

A new site is hidden from search engines until `ALLOW_INDEXING` is `true`, in `packages/web/indexing.ts` (`nextjs`) or `packages/web/src/indexing.ts` (Astro). That is a launch step for the owner to decide. Never change it as part of setup, and mention it when you hand the site over.

The Astro flavors deploy by hand with `yarn deploy`. It puts the site on a public address and replaces any Worker of the same name in the Cloudflare account, so run it only when the owner asks, after checking that `name` in `packages/edge/wrangler.jsonc` isn't taken by another site.

In `astro-react`, a React component is plain HTML until the page gives it a `client:` directive, such as `<Menu client:load />`. Without one, its clicks and state do nothing.

Every flavor has its components in `components/ui` (under `src` in the Astro flavors). Build from them, and add another with `yarn workspace @<name>/web ui:add <component>`. Don't run shadcn's `init`, which replaces the theme. In `astro` they are [fulldev/ui](https://ui.full.dev), shadcn's set as `.astro` files: `ui:add` brings each one's examples too, which are its stories in `/stylebook`, and a component's script loads only on the pages that use it. An `astro` site with no `src/components/ui` is older than them: bring it up to date first.

In `astro-bejamas` they are [bejamas/ui](https://ui.bejamas.com)'s, which work the same way: `ui:add` turns the examples in a component's comment into its stories. It has some that `astro` lacks, such as a navigation menu, a hamburger menu, a carousel and a toast, and it has no sidebar or sheet. Don't run `bejamas init`, `apply` or `add` directly: they change the theme. Some components have fixes made by hand, listed in `packages/web/README.md`.

Then follow the site's own README. It says which checks to run when. When a speed limit is hit, look for an obvious cause, then ask the owner. Never bend the code to fit, and never raise a limit yourself.

## Bring an existing site up to date

Sites already made don't get the starter's later changes by themselves. To carry them over:

1. Download the starter again and run `setup.ts` into a new temp folder, with the site's flavor and the `name` from its root `package.json`, so that names don't show up as differences.
2. Compare the two:

   ```bash
   diff -rq -x .git -x node_modules -x .next -x .astro -x .wrangler -x dist -x install-state.gz -x '*.tsbuildinfo' -x next-env.d.ts <temp-folder> <site>
   ```

3. On a branch, carry over what the site is missing and keep what it changed on purpose. Ask when you can't tell which it is. Run `yarn install` if a `package.json` changed, then the checks in step 4 above, and open a PR.
4. Delete the temp folder.

Never change a site's `ALLOW_INDEXING` in an update. If the site has no `indexing.ts` yet, the starter's copy would hide it from search engines, so ask the owner which value it should get before adding the file.

## Improving the starter

A fix that every new site would want belongs in project-starter too: suggest it to the owner. The starter is public, so nothing in it may name another project or hold anything private.
