---
name: project-starter
description: Set up a new website from Aaron's project-starter, a TypeScript monorepo with his usual stack, lint rules, CI and speed checks. Use when starting or scaffolding a new site, or adding one to a repo that only has docs so far.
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
3. **Make it the site's own:** in `packages/web`, the title and description in `app/layout.tsx`, the title in `stylebook.config.ts`, the name in `components/Logo.tsx`, and the mark in `components/icons/LogoMark.tsx` and `app/icon.svg` (the same drawing twice). Then the first lines of the root README.
4. **Check it:** `yarn lint`, `yarn test` and `yarn build` pass. If lint only complains about formatting, run `yarn lint:fix`. `yarn dev` shows "Backend online" at http://localhost:4000. Every site uses ports 4000 and 4001, so another one running will clash. Don't stop a server you didn't start. Run this one on other ports instead, each command in its own terminal:

   ```bash
   PORT=4201 yarn workspace @<name>/backend start
   BACKEND_URL=http://localhost:4201 yarn workspace @<name>/web next dev --port 4200
   ```
5. **Before the first commit**, in a new folder, run `git init`. Check that no `new-project` or `.starter` file is left and no real `.env` is staged.

Then follow the site's own README. It says which checks to run when. When a speed limit is hit, look for an obvious cause, then ask the owner. Never bend the code to fit, and never raise a limit yourself.

## Improving the starter

A fix that every new site would want belongs in project-starter too: suggest it to the owner. Sites already made don't get later changes. The starter is public, so nothing in it may name another project or hold anything private.
