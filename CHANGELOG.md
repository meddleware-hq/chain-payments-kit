# Changelog

## [Unreleased]

- CI: the green-CI read is pinned to the web-foundation commit that refuses a tag on a commit that is not on main, even when the CI fallback would pass (workspace FU-0361).
- Dependencies: an override gives postcss-html (stylelint's HTML/Vue syntax, development only) htmlparser2 ^12, so domutils is 4.1.2 and the high advisories of 2026-12-24 no longer fail the audit.

## [0.0.7] - 2026-12-20

### Changed

- Platform packages moved to their latest releases: `@meddleware/chain-payments-client` 0.0.5, `@meddleware/ui` 0.1.52, `@meddleware/design-tokens` 0.1.19, `@meddleware/frontend-config` 0.0.24.
- The browser-test workflow is read from `meddleware-hq/web-foundation` (the foundation packages moved into that one repository).

## [0.0.6] - 2026-12-19

### Changed

- Published from the GitHub organisation `meddleware-hq`: the repository moved, so the release signature, provenance and registry namespace follow. No code change.

## [0.0.5] - 2026-12-10

## [0.0.4] - 2026-11-27

- Documentation: every file is annotated line by line and has a header (every declaration has a doc comment, the tests say what they prove); `CONTRIBUTING.md` added; README Props and events and Development sections; CLAUDE.md Gotchas and Related.
- `package.json` declares `engines: { node: ">=24" }` (the CI job `node24-compat` already tested Node 24 and was named for that field; the other packages declare it).
- CI: the audit step runs `npx --no-install mw-audit-gate` from `@meddleware/frontend-config` instead of a copy of the gate in `.github/` (FU-0196); same gate, same allowlist.
- CI: the release workflow's `verify` job calls `node-ci.yml` (as `ui` does) instead of repeating every check in one job with `playwright install --with-deps`; the browser tests now run as one job per browser in Playwright's image (D129/D138). `node-ci.yml` gained the build and packed-files checks the old verify job ran, so they run on every push.
- CI: `HOME=/root` is set on the browser-test command only, not the whole job, so the runner no longer warns that it cannot read
  `/root/.docker/config.json`.

## 0.0.3 — 2026-11-19

- `network` prop: the network the host app's wallet is on. When the chosen coin's network is another, the checkout says
  "This checkout is for Sui testnet; this app is on Sui mainnet." and **Pay** stays disabled, so the wallet is never asked
  (FU-0144). The gallery has the state and the accessibility sweep covers it.

## 0.0.2 — 2026-11-17

- A signed payment is kept in `sessionStorage` (this tab, the quote and the digest only) until the service answers. A
  failed submission is retried 5 times with backoff, a reload resumes it without signing again, and "Check again" is
  offered while the payment is unconfirmed (FU-0124).
- The gallery has every state, and the accessibility sweep covers twelve (choose, quoted, paid, closed, loading, error,
  quoting, expired, signing, confirming, rejected, unapplied), in five browsers (FU-0129).

## 0.0.1 — 2026-11-17 (first npm release)

After the first pass of the security audit:

- Built and tested against `@meddleware/chain-payments-client` 0.0.1 from npm (no longer a sibling folder, FU-0129).
- The platform fee row stacks its label over the amount, so it reflows at 320 CSS pixels.
- `suiClient` (required): the checkout reads the platform fee from the chain (`readPlatformFee`) when it shows a quote
  and again just before the wallet opens. It shows "Platform fee (included)" with the amount and treasury, and signs
  nothing if the fee cannot be read.
- A payment that arrives for a checkout already paid or closed (`unapplied`) is shown as such: it bought nothing here,
  the seller has been told, and `failed` is emitted with `unapplied`.
- The quote shows the network the payment is on ("Network: Sui testnet.") before the wallet is asked to sign.

First built 2026-11-16:

- First release: `ChainCheckout` (choose a coin, exact quote with a countdown and re-quote, pay through the host's wallet,
  follow to confirmation), its gallery and the AAA accessibility sweep.
