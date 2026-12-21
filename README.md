# @andrewpopov/mailer-kit

The single **outbound-mail transport primitive** for the fleet. One superset of
four hand-rolled `mailer.ts` copies (bewks, cairn, savoro, sano-os — the last
three literally "ported from bewks"). It owns only the **transport**; email
content and templates stay app-specific.

nodemailer over SMTP, configured from the environment:

| Env var | Required? | Default | Description |
|---|---|---|---|
| `SMTP_HOST` | Yes (via env or `defaultHost`) | *none* | Any SMTP relay hostname. No implicit default — an explicit host is required, or `resolveSmtpConfig`/`createMailer` throw a `MailerConfigurationError`. |
| `SMTP_PORT` | No | `587` (or `defaultPort`) | Strict integer 1–65535; `465` ⇒ implicit TLS, otherwise STARTTLS is required. |
| `SMTP_USER` | Yes | *none* | Absent (with `SMTP_PASS`) ⇒ mailer reports "not configured" rather than throwing. |
| `SMTP_PASS` | Yes | *none* | See `SMTP_USER`. |
| `MAIL_FROM` | No | `SMTP_USER` | Visible From address. Either a bare email (`no-reply@example.com`) or the display-name form `Name <no-reply@example.com>`. The `SMTP_USER` fallback (when unset) is always a bare email, since it's a login. |

The env var names above are the defaults — remap them per consumer via
`envKeys` (see [Remapping env var names](#remapping-env-var-names) below).

## Install

```
npm install github:andrewpopov/mailer-kit#v0.6.1
```

## Use

```ts
import { createMailer, isValidEmail } from '@andrewpopov/mailer-kit';

const mailer = createMailer({
  defaultHost: 'smtp.resend.com',   // required — no implicit default; set here or via SMTP_HOST
  defaultPort: 465,
  timeoutMs: 10_000,
  onSent: ({ to, subject }) => logger.info('email sent', { to, subject }),
});

// Strict: throws if unconfigured or the relay rejects.
await mailer.sendMail({ to, subject, text, html });

// Graceful: no-ops with { sent: false } when unconfigured, so signup/reset flows
// can call unconditionally. Still throws on a real transport failure.
const { sent } = await mailer.sendMailBestEffort({ to, subject, text });
```

Re-export the bound functions to preserve a module-level API:

```ts
const mailer = createMailer({ onSent });
export const sendMail = mailer.sendMail;
export const isEmailConfigured = mailer.isEmailConfigured;
export { isValidEmail } from '@andrewpopov/mailer-kit';
```

## API

One entry point: `@andrewpopov/mailer-kit` (`dist/index.js`).

### Functions

- `createMailer(options: MailerOptions = {}): Mailer`: builds a mailer bound to `options`. Config is read lazily on each call; only the transporter is cached.
- `resolveSmtpConfig(options: MailerOptions = {}): SmtpConfig | null`: pure env to config. `null` when the user or pass env var is empty or absent. Throws `MailerConfigurationError` (`host`: "SMTP host is required — set SMTP_HOST (or pass defaultHost)", or a host with whitespace; `port`: "SMTP_PORT must be an integer between 1 and 65535", or a bad `defaultPort`; `from`: bad `MAIL_FROM`, or `MAIL_FROM` unset while `SMTP_USER` is not a bare email: "MAIL_FROM must be a valid email address"; `timeout`: "timeoutMs must be a positive integer"). `secure` is true only on port 465; `requireTLS` is `!secure && !allowInsecureStarttls`.
- `isValidEmail(value: string | null | undefined): boolean`: trimmed value matches `^[^\s@]+@[^\s@]+\.[^\s@]+$`.
- `isValidFromAddress(value: string | null | undefined): boolean`: a bare email, or `Name <email>` with a non-empty name and balanced brackets; any control character returns `false`.

### `Mailer`

- `isEmailConfigured(): boolean`.
- `getSmtpConfig(): SmtpConfig | null`.
- `sendMail(input: SendMailInput): Promise<void>`: throws `Error("Email is not configured (set SMTP_USER and SMTP_PASS)")` when unconfigured, and rethrows transport errors. Calls `onSent` after a successful send.
- `sendMailBestEffort(input: SendMailInput): Promise<SendMailResult>`: `{ sent: false }` (calling `onSkipped`) when unconfigured; `{ sent: true }` after sending; transport errors still throw.
- `resetCache(): void`: drops the cached transporter.

### Classes

- `MailerConfigurationError extends Error`: `name` is `'MailerConfigurationError'`; `code: MailerConfigurationErrorCode`; constructor `(code, message)`.

### Types

- `MailerOptions`: `env?` (default `process.env`), `envKeys?`, `defaultHost?` (no default), `defaultPort?` (`587`), `allowInsecureStarttls?` (`false`), `timeoutMs?` (`10000`, applied to connection, greeting and socket), `onSent?(info: { to, subject, attachments: number })`, `onSkipped?(info: { to, subject })`, `transportFactory?(config: SmtpConfig): Transporter` (default `nodemailer.createTransport`).
- `MailerEnvKeys`: `host?`, `port?`, `user?`, `pass?`, `from?`; the env var names to read instead of the defaults.
- `MailerConfigurationErrorCode`: `'host' | 'port' | 'from' | 'timeout'`.
- `Mailer`: above.
- `SmtpConfig`: `host`, `port`, `secure`, `requireTLS`, `connectionTimeout`, `greetingTimeout`, `socketTimeout`, `user`, `pass`, `from`.
- `SendMailInput`: `to`, `subject`, `text`, `html?`, `attachments?: MailAttachment[]`.
- `MailAttachment`: `filename`, `content: Buffer`, `contentType?`.
- `SendMailResult`: `{ sent: boolean }`; `false` means email was not configured.

### Remapping env var names

Consumers whose environment already uses different variable names can remap
what mailer-kit reads via `envKeys`, without renaming their own env vars.
Unmapped keys keep reading the standard name (fully backward compatible):

```ts
const mailer = createMailer({
  envKeys: {
    host: 'MAIL_HOST',   // read MAIL_HOST instead of SMTP_HOST
    user: 'MAIL_USER',   // read MAIL_USER instead of SMTP_USER
    // port/pass/from still read SMTP_PORT/SMTP_PASS/MAIL_FROM
  },
});
```

Malformed explicit ports, hosts, From addresses, defaults, and timeouts throw a
`MailerConfigurationError` before a transport is created. SMTP connection,
greeting, and socket phases are each bounded by `timeoutMs` (default 10 seconds).
On non-implicit-TLS ports, STARTTLS is required by default; setting
`allowInsecureStarttls: true` is an explicit compatibility opt-out.

The package deliberately does not retry sends: SMTP retries can create duplicate
messages. Put retries and idempotency keys in a durable application queue.
`onSent` and `onSkipped` are observer hooks: failures inside either callback are
isolated so logging cannot turn a successful delivery or intentional no-op into
an apparent failure.

## Verify locally

```bash
npm ci
npm run verify
npm audit --omit=dev --audit-level=high
```

## Standards

See `agent_brain/knowledge/shared-package-standards.md` for the shared package standards.

## Project policies

See [Contributing](./CONTRIBUTING.md), [Support](./SUPPORT.md), and the
[Security Policy](./SECURITY.md). This package is licensed under [MIT](./LICENSE).
