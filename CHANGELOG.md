# Changelog

## 0.6.2

- Resolve @andrewpopov dependencies from the fleet registry
  Installs now resolve `@andrewpopov` dependencies from the fleet registry at `https://npm.tail615381.ts.net/` through a committed `.npmrc`, pinned to the same exact versions as before, instead of from `github:andrewpopov/<kit>#<tag>` git refs. There is no behaviour change.
- Require nodemailer 10.6.11 or later, which fixes address-parsing flaws that could misdirect mail
  Older nodemailer versions could send mail to the wrong recipient when an address held a crafted quoted name, comment or domain (fixed in 10.1.4: GHSA-8c8m-p3m8-cjg8, GHSA-m943-m63m-w62w, GHSA-85x2-q946-cp5h; fixed by 10.4.1: CVE-2026-125755, CVE-2026-137514). GHSA-g73g-hqqh-jr95 and GHSA-4ffr-jq9g-5ffx are fixed too. The dependency range now starts at 10.6.11, the newest 10.x release. The kit's own API is unchanged.

## 0.6.1

- Installing from git no longer runs a full dependency install: the `prepare` script is gone (run `npm run hooks` once after cloning) and `build` is now `compile`
  The pinned git install no longer triggers a nested devDependency install; `dist/` is committed so nothing is built at install time.
- Update shared release notes tooling
  Refresh the shared release notes package pins and lockfiles. Full release verification and production rollout remain with the next release candidate.

## 0.6.0

- The bundled nodemailer is now 10.x
  The bundled nodemailer is now 10.x, whose only breaking change is
  requiring Node.js 20 or newer — already this package's engine floor.
- Move to nodemailer 10 to fix GHSA-6vj9-mwq6-2f5v (cross-transport TLS servername reuse that can disclose SMTP credentials)
  GHSA-6vj9-mwq6-2f5v: nodemailer's process-global DNS cache could reuse a
  TLS servername across transports, letting one transport's connection be
  matched against another's certificate and potentially disclosing SMTP
  credentials. Affected versions were >=5.0.0 <10.0.2; this package now
  depends on nodemailer ^10.0.12. nodemailer 10 requires Node.js 20 or
  newer, which is already this package's engines floor, so no runtime
  requirement changed. The @types/nodemailer devDependency is also gone —
  nodemailer 10 is written in TypeScript and ships its own declarations.

## 0.5.2

- Release tooling upgraded to release-kit v0.3.1, so a feature release is graded as a minor rather than a patch
  This package's release-kit was pinned at v0.2.0, whose `stableSemver` incremented the patch component regardless of fragment kind — measured directly, a `minor` and even a `major` bump both resolved to a patch, and `bumpLevelSupport` was absent. Any release adding public surface would therefore have been published as a patch, telling every consumer the upgrade added nothing. That was not hypothetical: during the PKG-114 cuts, alert-kit on v0.2.0 derived 0.5.1 for a release that added a whole new public module, caught only because the derived version was read before cutting.
  
  No runtime change — release-kit is a devDependency and nothing this package exports is affected.
- the aggregate verification gate now rejects stale committed build output
  The package's pre-push verification can no longer pass while the commit being
  pushed contains stale generated JavaScript or declarations.
- mail observer failures no longer mask successful or skipped outcomes
  Exceptions from `onSent` and `onSkipped` are now isolated. A logger failure can
  no longer make callers retry an email the SMTP relay already accepted or turn
  an intentional best-effort no-op into an exception.

## 0.5.1

- Manage releases with release-kit (fragment-based CHANGELOG + version bump)
  Releases are now driven by release-kit: describe each change as a fragment under `.changes/unreleased/` and run `npm run release:cut` to compile them into a new CHANGELOG section, bump the version, and archive the fragments.

## 0.5.0

- Fix: `MAIL_FROM` (and the resolved `from`) now accepts the RFC-5322
  display-name form `Name <no-reply@example.com>` in addition to a bare
  email, matching what nodemailer sends and what 0.2.1 accepted. The 0.3.0
  From-address validation (see below) had unintentionally tightened this to
  bare-email-only in 0.4.0, silently rejecting the display form and breaking
  consumers relying on it — this restores support for it. The `SMTP_USER`
  fallback (used when `MAIL_FROM` is unset) is unaffected and stays a strict
  bare-email check, since it's a login rather than a display string.

## 0.4.0

- **Breaking:** remove the implicit `smtp.gmail.com` default host. An SMTP host
  must now be supplied explicitly, via `SMTP_HOST` (or the remapped host env
  key) or `defaultHost` — otherwise `resolveSmtpConfig`/`createMailer` throw a
  `MailerConfigurationError` naming the missing env key, instead of silently
  routing mail through Gmail's relay.
- Add `envKeys` to `MailerOptions`, letting consumers remap the SMTP env var
  names (`host`/`port`/`user`/`pass`/`from`) read from the environment, for
  apps whose environment already uses different names. Defaults to the
  existing `SMTP_HOST`/`SMTP_PORT`/`SMTP_USER`/`SMTP_PASS`/`MAIL_FROM` names,
  so this is backward compatible for every existing consumer.

## 0.3.0

- Add public contribution, support, and private vulnerability-reporting policies.
- Validate explicit SMTP ports, hosts, From addresses, fallback ports, and
  timeout values before creating a transporter. Invalid explicit values no
  longer silently fall back to defaults.
- Require STARTTLS on non-implicit-TLS SMTP by default, with an explicit
  `allowInsecureStarttls` compatibility opt-out.
- Bound SMTP connection, greeting, and socket phases through `timeoutMs`.
- Add the documented local `npm run verify` release gate.
- Upgrade the Vitest development toolchain to a version with no known advisories.

## 0.2.2

Fix — expose `./package.json` in the `exports` map. Without it,
`require('@andrewpopov/mailer-kit/package.json')` threw
`ERR_PACKAGE_PATH_NOT_EXPORTED` — which broke the standards' own documented way of
verifying an INSTALLED version, the guard against the `github:` re-resolve trap.

No runtime change.

## 0.2.1

- Upgrade Nodemailer from `^6.9.0` to `^9.0.3`, removing known address-parser,
  file/URL access, SMTP command-injection, and TLS-validation advisories while
  preserving mailer-kit's transport API.
- `v0.2.0` was mistakenly tagged on the unchanged `v0.1.0` source while this
  protected PR was still pending. Tags are immutable; consumers must skip it.

## 0.1.0

Initial release. The single outbound-mail transport primitive, extracted as a
superset of four hand-rolled `mailer.ts` copies (bewks, cairn, savoro, sano-os).

- `createMailer(options)` → `{ isEmailConfigured, getSmtpConfig, sendMail,
  sendMailBestEffort, resetCache }`. nodemailer over SMTP configured from env
  (SMTP_HOST/PORT/USER/PASS/MAIL_FROM; 465 ⇒ implicit TLS, else STARTTLS).
- `sendMail` throws when unconfigured; `sendMailBestEffort` returns
  `{ sent: false }` without throwing (sano-os graceful degradation), but still
  throws on a genuine transport failure.
- Supports `html` (cairn/savoro/sano) + `attachments` (bewks), injectable
  `onSent`/`onSkipped` logging, configurable `defaultHost`/`defaultPort`, and a
  `transportFactory` test seam.
- `isValidEmail` + `resolveSmtpConfig` exported. Email content/templates stay
  app-specific — this owns only the transport.
