# mailer-kit project guidelines

`@andrewpopov/mailer-kit`: the fleet's outbound-mail transport primitive, nodemailer over SMTP configured from env. It owns transport only; email content and templates stay in the app. One entry point (`src/index.ts`). Behaviour and exports: the README `## API`. Fleet-wide boundaries: `packages-meta`.

## Commands and gates

Run each through `lane run --repo mailer-kit --lane <lane> -- <cmd>` (`~/proj/CLAUDE.md`, *Tests and lanes*).

| Command | What it does |
|---|---|
| `npm run typecheck` | `tsc --noEmit -p tsconfig.typecheck.json` |
| `npm test` | `vitest run` (`src/__tests__/index.test.ts`) |
| `npm run compile` | `tsc` into `dist/` |
| `npm run verify:dist-fresh` | fails when committed `dist/` differs from a fresh compile |
| `npm run verify:pack` | packs the tarball and checks CJS and ESM named exports in a throwaway project |
| `npm run verify` | typecheck, test, compile, verify:dist-fresh, verify:pack, in that order |
| `npm run release:check` / `release:hygiene` | release-kit gates (see `RELEASING.md`) |

`.githooks/pre-push` (enabled by `npm run hooks`) runs `npm install --prefer-offline`, fails if the lockfile moves, runs `deploy-kit verify-pins`, then `npm run verify`. `.github/workflows/ci.yml` runs typecheck, test, verify:pack, a `git diff --exit-code dist` after compile, and `release:hygiene` on pull requests.

## Architecture rules

- `src/index.ts` is the only entry point; every export is a compatibility commitment.
- One runtime dependency: `nodemailer`. The transport is injectable (`transportFactory`) so tests never open a socket.
- No retries: an SMTP retry can duplicate a message. Retries and idempotency belong to the app's queue.
- `onSent` and `onSkipped` are observers; their failures are swallowed and never change the delivery outcome.
- Malformed host, port, from address, default or timeout throws `MailerConfigurationError` before any transport exists.
- `from` accepts a bare email or `Name <email>`; control characters are rejected (header injection). The `SMTP_USER` fallback must be a bare email.
- `dist/` is committed and must match `src/`.

## Conventions

- A user-visible change adds a fragment under `.changes/unreleased/` (`RELEASING.md`).
- Code standards: `agent_brain/knowledge/shared-package-standards.md`. Contribution and release mechanics: `CONTRIBUTING.md`, `RELEASING.md`.

## Pointers

- `README.md` `## API`: exports, options, env vars, errors.
- `packages-meta`: fleet architecture and composition rules.
