---
name: setup-project
description: Set up a fresh copy of this template as a new project. Asks a few questions, then renames the project, creates .env, runs the checks, and removes the setup files.
disable-model-invocation: true
---

# Set Up Project

Turn a fresh copy of this template into the user's project. Run every command from the repository root and follow the steps in order.

## 1. Check the repository

Run `git remote get-url origin`. If it points to `acethekawaii/nestjs-template`, this is the template itself. Change nothing. Tell the user to click **Use this template** on GitHub, clone the new repository, and run setup there.

A missing remote is fine. Continue.

If `git status --porcelain` prints anything, tell the user and ask whether to continue, so the setup changes stay reviewable.

## 2. Ask about the project

Ask all questions in one message and show each default. Accept "use the defaults" for every question that has one. Wait for the answers before editing.

| Key | Question | Default |
|---|---|---|
| `name` | Project name | Repository name from `origin`, else the folder name |
| `description` | One-sentence description | None, required |
| `holder` | Author, person or company | `git config user.name` |
| `license` | MIT or proprietary | None, required |
| `database` | Database name | `name` with hyphens replaced by underscores |
| `port` | API port | `8000` |
| `origins` | Allowed frontend origins, comma-separated | `http://localhost:4200` |

Validate the answers, and ask again for any value that fails:

- `name`: lowercase letters, digits, and hyphens. Starts with a letter. At most 214 characters.
- `database`: lowercase letters, digits, and underscores. Starts with a letter. At most 63 characters.
- `port`: integer from 1 to 65535.
- `origins`: each entry is an `http` or `https` origin with no path or trailing slash.

Never ask for database passwords or other secrets in chat.

## 3. Update the files

| File | Change |
|---|---|
| `package.json` | Set `name`, `description`, and `author` (`holder`). |
| `README.md` | Set the title to `name` and the line under it to `description`. Set the port in the API URL. |
| `.env.example` | Set the database name in `DATABASE_URL`, `PORT`, `BETTER_AUTH_URL` to `http://localhost:<port>`, and `CORS_ALLOWED_ORIGINS`. |
| `AGENTS.md` | Set the title to `<Name In Title Case> Agent Guide`. |
| `src/modules/auth/auth.ts` | Set `appName` to `name`. |

Apply the license choice:

- **MIT**: in `LICENSE`, set the copyright line to `Copyright (c) <current year> <holder>`. Keep `"license": "MIT"`.
- **Proprietary**: delete `LICENSE`, set `"license": "UNLICENSED"` in `package.json`, and replace the body of the README `License` section with `Proprietary. All rights reserved.`

Do not change anything under `prisma/migrations`.

## 4. Create .env

If `.env` already exists, leave it alone and tell the user which values to compare with `.env.example`.

Otherwise, copy `.env.example` to `.env`, then write a generated auth secret into it:

```bash
node -e "const fs=require('fs');fs.writeFileSync('.env',fs.readFileSync('.env','utf8').replace('replace-with-at-least-32-random-characters',require('crypto').randomBytes(32).toString('base64url')))"
```

Do not read or print `.env` after this step.

## 5. Verify

```bash
pnpm install --frozen-lockfile
pnpm exec prisma generate
pnpm exec prisma validate
pnpm exec eslint "src/**/*.ts" "test/**/*.ts" prisma.config.ts "vitest.config*.ts"
pnpm exec tsc -p tsconfig.json --noEmit
pnpm test
pnpm test:e2e
```

If a command fails, report it with its output and stop. Keep the setup files so setup can run again.

## 6. Create the database

Ask the user to set the PostgreSQL username and password in `DATABASE_URL` inside `.env` and to confirm that PostgreSQL is running. After they confirm, run:

```bash
pnpm exec prisma migrate dev
```

If the user wants to do this later, skip it and list it as a remaining step.

## 7. Clean up

After step 5 passes:

1. Remove the `Use this template` section from `README.md`.
2. Delete `.claude/skills/setup-project/`.
3. Run `git grep -niE "backend[-_ ]boilerplate"` and fix any match.

Do not commit. Summarize the changed files and any remaining steps, and ask the user to review the diff.
