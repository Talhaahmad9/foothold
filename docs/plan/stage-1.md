# Stage 1: the record

**Result:** you sign in, add companies and proof projects, and the same company can never be saved twice.

Run each step with `/step N`, then `/clear`. "Light" steps suit Sonnet.

## - [ ] Step 1. Create the app (light)

**Goal:** an empty Next.js app with one command that checks everything.

- Next.js refuses to install into a folder that already has a `CLAUDE.md`. Create it in a temporary folder, then move the files here. Keep our `README.md`, `CLAUDE.md` and `.gitignore`.
  `npx create-next-app@latest outreach-app --ts --tailwind --eslint --app --src-dir --use-npm --disable-git --yes`
- Set `name` to `outreach` in `package.json`.
- Add the test tools. Node types must be version 22, or npm refuses Vitest 5.
  `npm i -D @types/node@22 vitest @electric-sql/pglite`
- Add the script `"check": "tsc --noEmit && eslint && vitest run --passWithNoTests"`.
- Replace the demo home page with the word "Outreach".

**Learn:** what each file at the top level is for, and what `package-lock.json` protects you from.
**Done when:** `npm run dev` shows the page and `npm run check` passes.
**Explain it back:** which parts of the page run on the server, and how can you tell?

## - [ ] Step 2. First table

**Goal:** a `companies` table, defined in code and created by a migration.

- `npm i drizzle-orm postgres` and `npm i -D drizzle-kit`
- Files: `src/db/schema.ts`, `src/db/client.ts`, `drizzle.config.ts`, `src/db/test-db.ts`.
- Columns: `id`, `owner_id`, `name`, `domain`, `country` (optional), `created_at`. Unique on `owner_id` plus `domain`.
- The client passes `prepare: false`, because Supabase's transaction pooler does not support prepared statements.
- `test-db.ts` starts an in-memory PGlite database and applies every migration.
- `npm audit` lists four moderate warnings through `drizzle-kit`. It is a development tool and never ships in the app. Do not run `npm audit fix --force`.

**You write:** the unique rule in the schema.
**Learn:** migrations, constraints, and why the database should refuse bad data even when the code has a bug.
**Done when:** a test inserts the same domain twice and the database refuses it.
**Explain it back:** why is the unique rule on two columns and not only on `domain`?

## - [ ] Step 3. One company, one domain (light)

**Goal:** turn whatever someone types into one clean domain.

- `npm i tldts`. It knows endings such as `.co.uk`, which hand-written code gets wrong.
- File: `src/modules/companies/domain.ts`, with a test file beside it.

| Input | Result |
| --- | --- |
| `https://www.Example.co.uk/about` | `example.co.uk` |
| `blog.example.com` | `example.com` |
| `localhost`, `not a site`, empty | rejected |
| `someone.github.io` | rejected, because many people share that host |

**You write:** the whole function. The tests come first.
**Learn:** writing a test before the code, and pure functions.
**Done when:** all the cases above pass.
**Explain it back:** what would go wrong later if two spellings of a site made two companies?

## - [ ] Step 4. Add and list companies

**Goal:** the two functions the screens will call.

- `npm i zod`
- Files: `src/modules/companies/schema.ts` and `companies.ts`, with tests.
- `addCompany(db, ownerId, input)` returns either the new company or the existing one, and says which.
- `listCompanies(db, ownerId)` returns only that owner's companies, newest first.

**You write:** the owner filter in `listCompanies`, and its test with two owners.
**Learn:** checking input at the edge, and handling two requests that arrive together.
**Done when:** adding a company twice leaves one row, and one owner cannot see another's.
**Explain it back:** why is "look first, then insert" not safe on its own?

## - [ ] Step 5. Sign-in, for you only

**Goal:** nobody else can get in.

- Create a free Supabase project. Turn off new sign-ups, then add yourself as the only user. Copy `env.example` to `.env.local` and fill it in yourself.
- `npm i @supabase/supabase-js @supabase/ssr`
- Files: `src/lib/supabase/`, `src/proxy.ts`, `src/app/sign-in/`, `src/lib/require-owner.ts`.
- Next.js 16 uses `proxy.ts` where older guides say `middleware.ts`. It belongs beside `app`, so here that is `src/proxy.ts`.
- `requireOwner()` verifies the session with `getClaims()` and compares the email with `OWNER_EMAIL`. Every page and action calls it.
- Run the migration on the real database, following the `db-change` skill.

**You write:** the comparison in `requireOwner()`, including what happens when `OWNER_EMAIL` is missing.
**Learn:** cookies, sessions, and why hiding a page is not the same as protecting it.
**Done when:** signed out, every page sends you to sign in, and calling an action directly is refused. Reading `companies` with only the publishable key returns no rows.
**Explain it back:** Drizzle skips row level security. So what protects your data, and what is that setting still for?

## - [ ] Step 6. Company screens

**Goal:** add a company, see the list, open one.

- Files: `src/app/companies/`, plus a few shared parts in `src/components/`. Read the `ui` skill first.
- Start with the design variables: colours, spacing, type. Agree on them before any screen.
- A server action checks the owner, checks the input, then calls `addCompany`.
- Adding a company that exists opens it and says so. That is not an error.

**You write:** the empty state, both words and layout.
**Learn:** server components, server actions, and forms that keep what was typed.
**Done when:** it works by keyboard, at 375px and 1280px, in light and dark.
**Explain it back:** follow one click on "Add company" from the browser to the database and back.

## - [ ] Step 7. Proof library

**Goal:** store true facts about your finished projects. Later stages may only claim what is here.

- Tables: `proof_projects` (name, one-line summary, link, status) and `proof_claims` (project, text, confirmed date).
- Files: `src/modules/proof/`, `src/app/proof/`.
- A claim cannot be used until you confirm it. Editing its text removes the confirmation.
- Enter StayDue, Market Mayhem and Vestra yourself, in the past tense.

**You write:** the rule that an edit removes the confirmation, with its test.
**Learn:** one-to-many tables, and rules that protect you from your own future mistakes.
**Done when:** the three projects are in, and an edited claim shows as unconfirmed.
**Explain it back:** why keep claims as separate rows and not one long description?

## - [ ] Step 8. Close the stage

- Run `/code-review low` and fix what is real.
- Run `/security-review`.
- Delete anything unused. Check that no secret was ever committed.
- Write three lines in `docs/decisions.md` on what you would do differently.

**Done when:** `npm run check` passes and you can explain every file in `src/`.

Next is stage 2: one Claude call that turns a web page into claims, each with a quote that code can check. Write that plan when you get there.
