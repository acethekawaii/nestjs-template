# backend-boilerplate

NestJS API starter with PostgreSQL, Prisma, and Better Auth. Each user belongs to one organization.

## Use this template

1. Click **Use this template** on GitHub, then clone your new repository.
2. Open it in a coding agent:
   - Claude Code: run `/setup-project`.
   - Other agents: say `Follow .claude/skills/setup-project/SKILL.md`.
3. Answer the questions, then review the changes.

The agent renames the project, creates `.env` with a generated auth secret, runs the checks, and removes this section.

## Update dependencies

**Template dependencies age quickly.** If this repository has not been updated in a while, feed this prompt into your AI coding assistant:

```text
Upgrade all dependencies, including NestJS, to their latest stable versions, majors included. Follow each official migration guide and adopt the new recommended patterns.
```

## Run locally

Requires Node.js 24.15 or newer, pnpm 12, and PostgreSQL.

1. Install dependencies and create `.env`:

   ```bash
   pnpm install
   cp .env.example .env
   ```

2. In `.env`, set your PostgreSQL credentials in `DATABASE_URL`, and set `BETTER_AUTH_SECRET` to the output of:

   ```bash
   node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"
   ```

3. Create the database tables and start the API:

   ```bash
   pnpm exec prisma migrate dev
   pnpm start:dev
   ```

The API runs at `http://localhost:8000/api/v1`.

## Authentication

[Better Auth](https://www.better-auth.com/docs) handles sign-up, sign-in, sessions, organizations, and invitations at `/api/v1/auth`. Sessions use HTTP-only cookies, so browser clients must send requests with credentials.

- Routes require a session unless marked `@AllowAnonymous()`.
- Each user can belong to one organization.
- Organization routes only return data from the active organization.

| Route | Access |
|---|---|
| `GET /api/v1` | Public |
| `GET /api/v1/health` | Public |
| `/api/v1/auth/*` | Better Auth |
| `GET /api/v1/users` | Members of the active organization |
| `GET /api/v1/users/:id` | Members of the active organization |

## Scripts

| Command | Description |
|---|---|
| `pnpm start:dev` | Start with reload on change |
| `pnpm build` | Build to `dist` |
| `pnpm test` | Run unit tests |
| `pnpm test:e2e` | Run HTTP tests |
| `pnpm lint` | Lint and fix |

## License

[MIT](LICENSE)
