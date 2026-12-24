# Changelog

Releases are numbered `X.Y.Z` (git tags and image tags alike, never with a `v`) and published
once each: `ghcr.yml` pushes `ghcr.io/deveshgupta30/okinvo:X.Y.Z` and creates the tag and a GitHub
Release (notes: the version's section below) the first time a `package.json` version reaches
`main`. Release 1.0.0 is the first public one and contains
every milestone below it; the `v1.0`, `v1.1` and `M0` to `M5` headings are the feature milestones
of `IMPLEMENTATION_PLAN_v2.md` §22, dated when their tests went green on the development branch.

## 1.0.6 (2026-12-24)

- Tooling: pnpm 11.29.1 in CI and the image build, which closes the pnpm tarball decompression
  advisory GHSA-8phr-vrxr-cgqc accepted in 1.0.5. pnpm 11 no longer reads the `package.json`
  `pnpm` field or non-auth `.npmrc` keys, so the overrides, the audit exception and the install
  settings move to `pnpm-workspace.yaml` and `.npmrc` is gone. Install scripts are now an explicit
  allow-list (`allowBuilds`): Prisma runs its scripts, while `@parcel/watcher`, `@swc/core`,
  `esbuild` and `unrs-resolver` stay skipped as before. The dependency tree and lockfile are
  unchanged.
- Notices: `pnpm licenses list --prod` under pnpm 11 no longer includes development tools
  (vitest, vite, Playwright, TypeScript and their dependencies), so `THIRD_PARTY_NOTICES.md` now
  lists only packages that ship.

## 1.0.5 (2026-12-24)

- Runtime: Node.js 24.24.0 in both images, CI and `.node-version` (the November and December
  2026 security releases: 32 CVEs in HTTP/2, TLS session and certificate checks, proxy error
  messages and the permission model), and pnpm 10.34.10 (cross-spawn command injection on
  Windows, `userAgent` variable expansion from an untrusted workspace file, terminal escapes in
  `pnpm licenses`). The pnpm tarball decompression advisory GHSA-8phr-vrxr-cgqc is fixed only in
  pnpm 11; pnpm is a build tool here, reads tarballs only from the npm registry and is removed
  from both images.
- Security: Next.js 16.4.6, better-auth 1.7.31, the MCP SDK 1.32.3, Prisma 7.10.1,
  `@hookform/resolvers` 5.9.2, and in development vite 8.3.8 and fast-xml-parser 5.12.1; pnpm
  overrides move hono, `@hono/node-server`, effect, mysql2, semver (6 and 7), cross-spawn,
  unzipper and minimatch (11.0.22, still behind `vendor/minimatch-callable` for the old-API
  dependants) to their fixed releases. Dependabot, `pnpm audit`, grype and Trivy report nothing
  open apart from the documented zod 3 exception.

## 1.0.4 (2026-11-02)

- Security: every minimatch is 11.0.4 (GHSA-g3hv-75wg-m249, denial of service through glob part
  amplification), so the last open advisory and its audit ignores are gone. minimatch 11 matches
  without regular expressions and dropped the old API, so the dependants still written against
  minimatch 3 (glob 7 under exceljs, and the import, jsx-a11y and react eslint plugins) load
  `vendor/minimatch-callable`, a small adapter over minimatch 11 that restores the callable
  module, `makeRe` and what glob 7 reads from a pattern part; `tests/unit/minimatch-callable.test.ts`
  exercises each of them.
- Releases: `ghcr.yml` now also creates the GitHub Release for each new version, with this
  changelog's section as the notes.

## 1.0.3 (2026-11-02)

- The migration image carries production dependencies only (`pnpm prune --prod` in its build
  stage; `prisma` moved to `dependencies`, since a deploy needs the CLI). Dev tooling such as the
  `@google/design.md` linter, and the zod 3 copy inside it that Docker Scout flagged, no longer
  ship in it.

## 1.0.2 (2026-11-02)

- Security: Next.js 16.4.4 (two critical unauthenticated remote code execution advisories, in
  `use cache` functions and in image optimisation of SVG files, and a server-action denial of
  service), nodemailer 10.3.1, zod 4.6.7 (memory exhaustion on oversized constrained
  collections) and the MCP SDK 1.32.2; pnpm overrides move body-parser, fast-uri, ip-address
  and qs to their fixed releases.
- Audit ignores: the withdrawn braces advisory is gone; two new ones are documented in
  `.trivyignore.yaml` (zod 3 inside the dev-only `@google/design.md` linter, minimatch, which
  never sees a user-supplied pattern).

## 1.0.1 (2026-10-22)

- Security: `@modelcontextprotocol/sdk` 1.32.1 (experimental MCP tasks are now bound to the
  session that created them) and `vite` 8.3.5 (the bundled `launch-editor` advisories, dev
  server only).
- Each version is published once: `ghcr.yml` pushes `:X.Y.Z` only when that version has no git
  tag yet and then creates the tag, so later merges never move a version tag. Tags carry no
  `v`, and `scripts/release.sh` follows the same rule.

## 1.0.0 (2026-10-19)

The first public release: every milestone below, plus the work that made the repository
public.

- Published images: every merge to `main` pushes the app and migration images to
  `ghcr.io/deveshgupta30/okinvo` (`.github/workflows/ghcr.yml`), and `compose.example.yml` runs
  the stack from them without building. Docker Scout reports each image's fixable CVEs.
- Both images scan clean: `apk upgrade` in the build picks up Alpine fixes (zlib), and the
  migration image runs the Prisma CLI with `node` and no longer carries pnpm, npm or yarn.
- Dependencies: patched `deepmerge-ts`, `mysql2`, `uuid` and `js-yaml` through pnpm overrides;
  CodeQL findings fixed in the i18n and env-docs scripts (one was a real prototype-pollution
  path in `i18n-merge`) and in the flag image.
- E-invoicing: the first PDF version is settled before an IRN is generated, recorded or
  cancelled, so a fast registration can no longer race the initial render.
- `AUTH_RATE_LIMIT` turns the sign-in throttle off for the end-to-end suite; it stays on by
  default.
- Community: issue forms (something broke, the maths is off, feature request, docs), discussion
  forms, `SECURITY.md` with private vulnerability reporting, and the wordmark in the README.
- Repository: history rewritten so only the approved logo marks remain, no sample secrets in
  any commit, and no em or en dashes in any tracked file.

## v1.1 (2026-10-15)

- Launch checklist: gated outbound module (`OUTBOUND_ALLOW`), force-HTTPS behind the proxy, the
  air-gap guard over the production build, `pnpm vendor:update`; meta descriptions, social
  preview, sitemap and robots; alt-text lint, a WCAG contrast test over every token and accent,
  one call to action per view; a broken-link crawl, production performance budgets, honeypot
  fields on the public forms, and optional local page-view counts at Settings → Usage. The
  end-to-end suite runs its production server with `FORCE_HTTPS=false`, since it talks plain
  http to localhost.

- beui components (vendored through the shadcn registry, air-gap safe): the shared inputs,
  checkbox, switch, tooltip, status pill, toast stack and loader; the animated sidebar (desktop
  rail with Cmd/Ctrl+B, phone sheet), the phone dock, the breadcrumb, the settings tabs and the
  circle-blur theme switch; every list table virtualised and sortable from `md` up (cards below),
  date fields with a calendar, searchable issuer, client and catalogue pickers, a multi-select for
  profile tags, sliders for the template's header opacity and heights, masked tax and bank
  identifiers with Reveal/Edit, a custom accent colour next to the eight pastels, the Settings
  → Legal sections as an accordion; confirmations and the share dialog open as a bottom sheet
  on phones, copy buttons morph into a tick, receipts and image assets go through a drop zone,
  phone lists pull down to refresh, and both 404 pages use the stacked-cards block.
- Payments: several receipts and bills per payment (PDF or image through the drop zone, listed
  and downloadable from the ledger, bundled under `receipts/` in the documents export and
  listed in `data.json`), and a "Payment progress" checklist on the invoice page (Issued, Sent,
  one line per payment, Paid in full, Receipt attached). A corrupt image upload is refused
  like any other unsupported file instead of failing the request.
- Currency rates: a bundled USD-based table (`data/exchange-rates.json`, `pnpm vendor:update
  rates`), an optional daily refresh through the outbound gate (`RATES_ONLINE`, stored as
  `ExchangeRateSnapshot`, silent fallback), and Tools → Currency, a converter in the style of the
  beui swap block that says which table it used and when.
- Review fixes: a custom accent colour now takes whichever ink reads better on it and a focus
  ring tuned per theme; the usage counter is a beacon that also counts soft navigations; a
  failed exchange-rate refresh is not retried until the next day; the vendored sheet, toast
  and calendar close/dismiss/choose labels are translated; receipt sizes use the locale's
  kilobyte unit.
- Documentation site: the user guide under `docs/wiki/` (23 pages, screenshots of every screen in
  both themes and the phone layouts generated by `pnpm docs:screenshots` from `pnpm docs:seed`
  demo data), the optional Wiki.js Compose profile `docs` with its own database, Caddy host and
  `k8s/overlays/with-docs`, and `pnpm docs:sync` publishing the tree through the GraphQL API.
- Builder: the line-item table keeps its inputs usable in a narrow form column (it scrolls inside
  its card instead of squeezing them).
- E-invoicing (EU and UK): EN 16931 outputs for issued invoices and credit notes when the profile's
  EU profile is EN 16931: UN/CEFACT CII XML, Peppol BIS Billing 3.0 UBL 2.1 XML, and a Factur-X
  PDF/A-3b copy with the CII embedded (stored as its own `PDF_A3` version, veraPDF-validated,
  available on the pages, through `/api/v1/.../facturx` and in the documents ZIP).
- E-invoicing (India): GST e-invoice JSON (INV-01 v1.1) from the issue-time snapshots, IRN
  registration through a manual connector or the NIC IRP API (sandbox or production, credentials
  encrypted), registration state on the invoice with audit and a regenerated PDF carrying the IRN,
  acknowledgement and signed QR, cancellation within 24 hours, register filter; Settings →
  E-invoicing per issuer profile; Peppol identifiers and structured addresses frozen at issue.
- Translated documents: every invoice and credit note carries a document language; labels, titles,
  footers and watermarks print from that language's catalogue, dates and amounts format with it,
  and non-Latin scripts render from the vendored Noto families (Indic, Thai, Lao, Myanmar, Khmer,
  Arabic, Hebrew, Syriac, Georgian, Armenian, Ethiopic, Greek, Cyrillic, CJK), run by run, with
  right-to-left documents mirrored.

- Shell & identity: brand marks and favicons, selectable pastel accents (mint default), avatars with
  a circular crop, collapsible sidebar with an icon rail, mobile drawer, theme toggle and user menu
  in the sidebar footer, dashboard greeting, Settings → Appearance, phone layouts.
- Onboarding: three-step first-run wizard (country guessed from the browser, GSTIN / UK VAT check
  digits) that prefills the first issuer profile; Account region, currency and language.
- Roles: EDITOR role, `requireRole` guards across DAL, pages, actions and API; Settings → Users with
  invitations (allow-list rows), role changes, deactivation; role-aware navigation and exports.
- Catalogue: products with SKUs, printed on documents and exported; services and products tagged
  to issuer profiles, with the builder picker following the selected issuer.
- Templates: heading and body fonts chosen from a 100-family Google font catalogue vendored from
  Fontsource (`pnpm fonts:vendor`); Minimal, Letterhead and Modern templates; a header band or
  uploaded image with opacity and height across every page.
- Input charset: every text field, on the client and at every server boundary, accepts only
  standard keyboard characters (SPEC §6.6).
- Localisation (all screens): every page, component, flash message and the common
  validation messages read from the catalogues (`actions`, `errors.validation`, one namespace per
  area); `pnpm i18n:check --strict` also refuses a bare English phrase left in JSX. The keyboard
  guarded `Input`/`Textarea` are now client components (server pages with a text field crashed).
- Localisation: next-intl with a 115-language table (Settings → Account → Language, grouped by
  region, each named in itself), locale resolution user → cookie → Accept-Language → en-US,
  `<html lang dir>` from the choice, hand-written en-US and en-GB catalogues for the shell,
  sign-in, Settings, onboarding, legal chrome and error pages, and `pnpm i18n:check` in CI.
- MCP and skill: a stateless MCP server at `/api/mcp` whose tools follow the API key's scopes
  (create/issue invoices and credit notes, catalogue, status, PDFs as resources; nothing
  destructive), `docs/mcp.md` client snippets and the `skills/okinvo-invoicing` agent skill.
- OpenAPI and SDK: `/api/openapi.json` (OpenAPI 3.1 from the Zod schemas, with scopes per
  operation), the committed `openapi/okinvo.json` and a generated TypeScript SDK in `sdk/`
  (`pnpm sdk:generate`, checked in CI).
- REST API v1: `/api/v1` invoices (list, get, draft, issue, pdf, docx), credit notes, clients,
  profiles, services, products, payment methods and status with `{ data }` / `{ error }`
  envelopes, cursor pagination, scope checks and 405 on DELETE/PUT/PATCH.
- API keys: Settings → API creates scoped, hashed `okv_` keys shown once (role ceiling at creation
  and use, expiry, revocation, 120 req/min), usable as bearer tokens on `/api/*`; audit entries
  name the key.
- Status: Settings → Status (every role) and `/api/health/status` with version and build
  provenance, database latency and last migration, a storage write/read/delete probe, rate-limit
  store, SMTP and last test, backup freshness and 24-hour e-mail counts.
- Legal: public Terms of Service, Acceptable Use, Privacy Policy, data retention schedule,
  security page and licences at `/legal/*`, driven by Settings → Legal (operator details with
  highlighted placeholders until filled); footer links on sign-in and share pages.
- Privacy: a cookie notice on first visit (strictly necessary cookies only, one "Got it"), a
  public cookie policy at `/legal/cookies` generated from the cookie registry, and "show the
  notice again" under Account → Privacy.
- DOCX copies: "Download DOCX" on issued documents, a DOCX attachment choice in the e-mail
  composer and optional DOCX copies in the documents ZIP, rendered from the same view-model.
- Share links: public `/i/<token>` viewer with an optional password gate (generated passphrase
  or your own), expiry, revocation, view and download counts, rate limits and audit; a protected
  link only ever serves its own protected copy.
- Protected copies: AES-256 password-protected PDF versions (open + print only) with an EFF
  passphrase generator and a password strength hint.
- Documents: wider description column, tax rate under the tax amount, totals never split across
  pages, section titles kept with their text, the page footer restored on every page (react-pdf
  drops a bottom-anchored fixed box holding a page-number text), and an approximate page count
  on the live preview.

## Review follow-ups (2026-10-02)

- Whole-branch review fixes: row locks on the issue, void, payment and credit-note
  transactions; password sign-up only for addresses listed exactly; number formats need a year
  token; orphaned PDFs adopted; no void while a credit note is issued; dashboard scoped to the
  base currency.
- Secrets at rest: verification tokens stored as SHA-256 hashes (encrypted copy for links),
  payment-method snapshots encrypted, Zod on every snapshot read, DAL role checks ahead of the
  Viewer role, and JWT API tokens (`/api/auth/token`, `/api/auth/jwks`, `Authorization: Bearer`).
- Rules: overdue outranks partially paid; line bounds and zero-decimal rounding; UK VAT exempt
  lines; payments and credit notes not before the invoice; exchange rate required for a
  foreign-currency invoice; archived parties cannot be invoiced; a final credit note absorbs the
  invoice's rounding; "received" counts cash only.
- Exports: guard catches leading whitespace and full-width symbols; names frozen at issue; GSTIN
  fallback in the GST summary; a wrong fiscal-year label is an error; CSVs stream inside the
  all-data ZIP; uploads refuse an oversized body up front.
- Ops: backup containers get only the database variables; release script checks untracked files
  and existing tags and scans both images; NetworkPolicy allows in-cluster identity providers
  and relays; the SeaweedFS overlay is marked experimental. The runtime and migration images
  ship no npm, npx, corepack or yarn (Trivy flagged npm's bundled dependencies), and the restore
  drill removes root-owned backup files through a container so cleanup cannot fail a passed run.
- "New credit note" from the dashboard and the register, with an invoice picker.

## M4 - Exports, data and polish (2026-10-01)

- Eight CSV/XLSX datasets (invoices register, line items, payments ledger, credit notes, clients,
  services, GST summary, TDS summary) with cursor pagination, formula-injection guard, typed
  Excel cells and a `Filters` sheet; Export menu on every index page.
- Settings → Data: "export all data" ZIP (CSV + `data.json` + README), "export documents" ZIP
  (PDFs by number + `index.csv`, missing PDFs rendered on the way), dataset table with a period and
  issuer applied, backup status and instructions.
- Backup service (`docker/backup`): nightly `pg_dump` + storage tarball with retention; restore
  script; `scripts/restore-drill.sh` run in CI (seed → backup → wipe → restore → verify).
- `classic` and `compact` templates, full template customisation with import/export and a
  per-profile override (landed in M2's follow-up).
- Client page lifetime totals; error, not-found and forbidden pages; Enter in a line item adds the
  next line instead of submitting the form.

## M3 - Money in, mail out (2026-10-01)

- Payments ledger with running balance, TDS, FX, bank fees, receipts, write-offs and refunds;
  balances recalculated in the same transaction; derived statuses (sent, partially paid, paid,
  overdue).
- Amount-based credit notes with tax apportioned within each tax type, their own sequence, caps
  against the invoice's outstanding taxable amount and balance, void, PDF and verification.
- Dashboard: outstanding and overdue per currency, billed and received this fiscal year in the
  base currency, drafts, recent invoices, top clients.
- Email: SMTP from Settings or environment, composer with the stored PDF attached, mail-app
  fallback with "mark as sent", sent log, test email, invoice history page; Mailpit in
  `compose.dev.yml`.

## M2 - Invoices (2026-10-01)

- Builder with catalogue and ad hoc lines, discounts, rounding, live preview from the same pure
  modules the server uses.
- Tax engine for India GST (intra/inter-state, export under LUT, reverse charge), UK VAT, US sales
  tax and none, rounded half-up at the currency's minor units per line and component.
- Issue transaction: validation, snapshots of issuer, client, payment methods and template,
  number allocation with `INSERT … ON CONFLICT … RETURNING` (safe under concurrency), PDF render
  and storage, verification token and QR; void and void-and-reissue.
- Register with fiscal-year, date, issuer, client, status and currency filters; public
  verification page with hash list and browser-side hash check.

## M1 - Identity and master data (2026-10-01)

- Better Auth with an allow-list enforced at user creation, GitHub, Google, Microsoft, Apple and
  generic OIDC providers, optional password sign-in for environments without an IdP; sessions page;
  account settings (name, timezone, theme).
- Issuer profiles (individual and company, uploads for logo, signature and stamp, encrypted US tax
  id), clients, service catalogue, payment methods with encrypted details; archive instead of
  delete; audit log viewer.

## M0 - Scaffold (2026-09-30)

- Repo tooling (pnpm, TypeScript 6, ESLint, Prettier, Vitest, Playwright), design tokens generated
  from `DESIGN.md`, Next 16 app shell, Prisma 7 schema and first migration, validated environment,
  Dockerfile and Compose stack, CI, Renovate.
