---
name: project-starter
description: Set up a new website from Aaron's project-starter, a TypeScript monorepo with his usual stack, lint rules, CI and speed checks. Use when starting or scaffolding a new site, adding one to a repo that only has docs so far, or bringing a site made from it up to date.
---

# Starting a site from project-starter

[aoxborrow/project-starter](https://github.com/aoxborrow/project-starter) holds the stack and a script that copies one flavor of it into a folder. Use it instead of `create-next-app` or writing the setup by hand. It needs Node 24 or later and Yarn (`corepack enable`).

## Pick a flavor

| Flavor | For | Packages |
| --- | --- | --- |
| `nextjs` | Apps and dynamic sites | Next.js, Tailwind, shadcn and a stylebook in `web`; a Hono API in `backend`; Zod schemas in `shared` |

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
3. **Make it the site's own:** in `packages/web`, the title and description in `app/layout.tsx`, the title in `stylebook.config.ts`, the name in `components/Logo.tsx`, and the mark in `components/icons/LogoMark.tsx` and `app/icon.svg` (the same drawing twice). Then the first lines of the root README. Leave the default look (Tailwind blue, neutral gray, Inter, slightly tight corners) unless asked to change it: "Change the look" in `packages/web/README.md` says where each part is set.
4. **Check it:** `yarn lint`, `yarn test` and `yarn build` pass. If lint only complains about formatting, run `yarn lint:fix`. `yarn dev` shows "Backend online" at http://localhost:4000. Every site uses ports 4000 and 4001, so another one running will clash. Don't stop a server you didn't start. Run this one on other ports instead, each command in its own terminal:

   ```bash
   PORT=4201 yarn workspace @<name>/backend start
   BACKEND_URL=http://localhost:4201 yarn workspace @<name>/web next dev --port 4200
   ```
5. **Before the first commit**, in a new folder, run `git init`. Check that no `new-project` or `.starter` file is left and no real `.env` is staged.

A new site is hidden from search engines until `ALLOW_INDEXING` in `packages/web/indexing.ts` is `true`. That is a launch step for the owner to decide. Never change it as part of setup, and mention it when you hand the site over.

Then follow the site's own README. It says which checks to run when. When a speed limit is hit, look for an obvious cause, then ask the owner. Never bend the code to fit, and never raise a limit yourself.

## Bring an existing site up to date

Sites already made don't get the starter's later changes by themselves. To carry them over:

1. Download the starter again and run `setup.ts` into a new temp folder, with the site's flavor and the `name` from its root `package.json`, so that names don't show up as differences.
2. Compare the two:

   ```bash
   diff -rq -x .git -x node_modules -x .next -x install-state.gz -x '*.tsbuildinfo' -x next-env.d.ts <temp-folder> <site>
   ```

3. On a branch, carry over what the site is missing and keep what it changed on purpose. Ask when you can't tell which it is. Run `yarn install` if a `package.json` changed, then the checks in step 4 above, and open a PR.
4. Delete the temp folder.

Never change a site's `ALLOW_INDEXING` in an update. If the site has no `indexing.ts` yet, the starter's copy would hide it from search engines, so ask the owner which value it should get before adding the file.

## Improving the starter

A fix that every new site would want belongs in project-starter too: suggest it to the owner. The starter is public, so nothing in it may name another project or hold anything private.
