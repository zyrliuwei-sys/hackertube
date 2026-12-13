## 2026-12-13 — Hosted ads.txt

`GET` and `HEAD` requests for `/ads.txt` now return a 302 redirect to
`https://adstxt.creatorshouse.ai/23346632110`. Manage authorized sellers in
CreatorsHouse. The AdSense environment variables still control the account
meta tag and advertising script. No database or environment changes are needed.

## 2026-11-13 — Enable the owner-supplied AdSense snippet

The owner supplied the official loader, account meta tag and ads.txt entry for
`ca-pub-2841223102464177`. The local development and production environment files
now set `VITE_ADSENSE_ENABLED=true` with that publisher ID. The existing shared
`Ads` component outputs one async Google loader and one account meta tag in the
head; `/ads.txt` uses the same ID. Cookie-consent restrictions still apply.
Rebuild and deploy to change the live site. No AdSense application or account-level
Auto ads setting is changed by this configuration update.

## 2026-11-13 — Rank the watch rollout by distinct HN recommenders

The editorial batch now includes all 1,320 videos with at least four distinct
HN recommenders, in descending recommendation order (archive score and video ID
break ties). All 326 videos with eight or more recommenders are included, including
`aircAruvnKk`. These pages now display discussion titles, links and reference
months from the original public mentions export independently of reviewed prose.
The five reviewed articles remain reviewed; expanding the batch does not mark
other videos as reviewed. All 6,454 existing watch URLs remain accessible and in
the video sitemap, now ordered by recommenders. Sitemap dates reflect the new
context on selected pages without changing video upload dates.

To regenerate the batch and its sources, run
`node --import tsx scripts/select-editorial-batch.ts --mentions <public-mentions.jsonl>`;
verify provenance with `scripts/editorial-status.ts --mentions`.
The public publisher ID and AdSense enable flag now also live in
`cloudflare/production.json`, so automatic builds retain ads.txt and the existing
consent-aware loader. No database or secret changes are required.

## 2026-11-13 — AdSense preparation and sourced editorial pages

- Set `VITE_ADSENSE_CLIENT` to the verified publisher ID (`ca-pub-` or `pub-`
  followed by 16 digits). Both the verification meta tag and `/ads.txt` now use
  this deployment setting instead of the administrator's `adsense_code` setting.
  An invalid or missing value produces no advertising elements and an empty
  ads.txt response. Never put placeholder publisher IDs on a live site.
- `VITE_ADSENSE_ENABLED=false` keeps the official Google loader disabled while
  preserving verification metadata and ads.txt. Set it to `true` only when ads
  should run; the existing advertising-consent gate still applies. Rebuild after
  changing these public environment variables. No new analytics service is added.
- Added About, Contact, reviewed channel profiles and eight fixed learning paths.
  Sitemap entries are derived from the same published records used by the routes.
  Existing URLs, titles and the site's no-trailing-slash convention are retained.
- Watch-page additions are limited to the 300 IDs in `editorial-batch.json`.
  Only complete `reviewed` records with sources pass publication validation.
  Missing records keep the old page. A timestamp must reference a source marked
  `transcript` or `chapters`; archive ranking scores are never used as HN scores.
  The first delivery contains five reviewed records, not 300 completed summaries.
  Run `node --import tsx scripts/editorial-status.ts` for current coverage and
  `node --import tsx --test tests/editorial-catalog.test.ts` before publishing edits.
- No database migration, permission change or new browser dependency is required.

## 2026-11-13 — Product copy cleanup

Removed template marketing sections, their unused translations, the optional
vendor footer badge, generator metadata and the identifying response header.
Public and administrator copy now describes HackerTube AI. Storage test files
use neutral names and the configured product name. Portable admin downloads use
`site-admin`, `SITE_ADMIN_*` and a private `.site-admin` credentials directory;
the existing local CLI contract stays compatible. Do not overwrite an installed
client or move existing credentials as part of this update. Source-code license
notices remain in LICENSE. No schema, secret rotation or permission changes are
required.

## 2026-11-12 — IndexNow submissions on Cloudflare Workers

Redeploy to pick up the Workers-compatible manual redirect policy. IndexNow
submissions no longer fail immediately because of the unsupported `error`
redirect mode. Redirects are reported as failed attempts and may fall back only
to the next configured search engine; ownership keys are never forwarded to a
redirect destination. No database migration or key rotation is needed.

## 2026-11-06 — Follow-up launch review

- First-touch attribution now obeys analytics withdrawal, DNT/GPC and the
  consent-required setting. Only HTML page navigations set attribution cookies;
  opting out removes existing attribution cookies, and signup no longer copies
  stale attribution into new accounts. Existing server records are not erased.
- Homepage player opens and its YouTube link now emit the same event kinds as
  the watch page. No new event kind or database migration is introduced here.
- Saved paths accept the catalog's own thumbnail paths as well as HTTPS images.
  Changing the learning goal updates the restore URL after a successful save;
  reopening a saved path promotes it to the most recent position. Storage failure
  keeps the current result visible with the existing download warning.
- URL navigation uses the router's search parser, preserving numeric pagination,
  repeated parameters and punctuation. The first topic page drops `page=1` from
  generated links. Empty learning goals are omitted too, keeping the canonical
  learning-path page free of an unnecessary redirect. Scalar search terms such
  as `1984` remain searchable.
- Invalid local collection JSON can recover on the next save; the topic page
  reports storage failures. Footer labels normalize repeated literal escapes as
  well as real whitespace. The Chinese privacy source is translated again.

No production configuration or database was changed by this review. The migration,
mail configuration and deployment steps in the earlier launch entry remain pending.
Evidence: `docs/quality/SECOND-REVIEW-2026-11-06.md`.

## 2026-11-06 — HackerTube launch fixes

- `/pricing` now permanently redirects to `/guide` and is omitted from the sitemap.
  Generic template checkout is disabled by `PUBLIC_PLANS_ENABLED = false`.
  Credits, billing and payment pages default to off; explicit previously saved
  feature settings still win. Set those three switches off on existing installations
  if they were explicitly enabled. Existing payment callbacks and guest-post flows
  are unchanged. Do not enable public plans until real entitlements are implemented.
- The planner stores the last five generated paths in browser storage, restores the
  latest matching goal and preserves existing completion keys. A local-only learning
  section now leads the account dashboard. No account sync or shared links are implied.
  Python beginners use a fixed two-step introductory outline with the archive's gaps
  and Python-version caveat; other beginner selections exclude unverified advanced
  steps. Machine-learning outline order is validated on AI output.
- **Production schema review required:** `drizzle/0001_far_pet_avengers.sql` adds only
  `analytics_event` and two indexes, with a cascading FK to `analytics_visitor`.
  It was generated with Drizzle and contains no alteration/drop of existing tables.
  Review and approve this migration before applying it to the production D1 database.
  For a deployment already baselined in D1 migrations, apply pending migrations using
  the normal Wrangler workflow. For installations originally provisioned with push,
  inspect migration history first: do not blindly replay `0000` against existing tables.
  This change does not apply a production migration automatically.
- Product activity is separate from first-touch signup/payment cohorts. It counts
  browsers visiting during the selected period, returning browsers, core actions,
  valid generation requests/outcomes and elapsed time. Playback attempts are not
  watch time. Client events cannot submit server generation outcomes or user IDs.
  Staff, API accounts and test browsers are excluded from the report. Historical
  activity cannot be reconstructed; an unapplied migration displays unavailable.
- Event rows older than 90 days and visitor rows older than 365 days are cleaned up
  during subsequent recording (at most hourly per worker). Check this retention
  policy against your own reporting needs before deploying. Goals and search terms
  are never included in product-event rows. Privacy copy and an opt-out control now
  describe these flows. An opt-out also suppresses first-party telemetry when the
  general consent banner is disabled. Cloudflare edge-injected analytics is separate.
- Locale-aware links now split pathname, query and hash before calling the router;
  this fixes duplicated query strings on pagination and saved-collection links.
- Topic pages return 24 cards per page, with crawlable next/previous links and
  self-canonicals. Robots allows topic pagination. Public routes share OG/Twitter
  defaults. Latin font faces and a heading-font preload reduce CSS/font discovery work.
- Runtime responses add CSP framing/plugin/base restrictions, nosniff, same-origin
  framing, referrer policy and HTTPS-only HSTS. This is not a strict script-src CSP.
- pnpm 11 settings now live in `pnpm-workspace.yaml`. Seroval/plugins are 1.6.11;
  affected esbuild/minimatch versions are overridden. `shadcn` is a dev dependency.
  **deepmerge 4.3.1 has no published fixed version as of this check:** the committed
  pnpm patch uses own-property definitions instead of invoking `__proto__` setters,
  with a regression test against the installed package. Version-only audit still
  reports its Low advisory; do not hide it with an audit ignore. Replace the patch
  with an upstream release when available. Run install with the committed lockfile.
- Password reset/email verification still requires a real configured mail provider
  and delivery test. The production admin check found no Resend key or sender. No
  fake credentials, verification bypass or untested enabling of mail is included.

Validation: production build, TypeScript, learning/operations/payment/SEO regressions,
footer integration, dependency audit, worktree security scan and local browser checks.
Detailed results are in `docs/quality/LAUNCH-FIXES-2026-11-06.md`.

## 2026-11-05 — Automatic badge installation

Deploy `POST /api/integrations/footer-badges`, set the server-only
`FOOTER_BADGE_AUTOMATION_TOKEN_HASH` to the SHA-256 hash of a dedicated per-site
credential, then connect the matching owned website in Backlora. Empty disables
the endpoint. This grants only badge check/add access, never administrator access.
No schema, login identity or role migration is required.

Official text links and inert verification attributes now survive validation,
storage and server rendering. Automatic additions merge atomically by exact href
and are safe to retry. Existing administrator APIs keep their current contracts.
Run `pnpm test:footer-badge-integration`, `pnpm test:footer-badge-integration:d1`
and `pnpm build` before deploying through `pnpm run cf:deploy`.

# Upgrading an existing project

Read this when a project built from this template pulls newer template code.
Entries are newest first. Apply **every entry dated after the template version
the project last pulled**, oldest of those first.

## 2026-11-03 — Approved self-hosted Plausible analytics host

Production now sets `PLAUSIBLE_SCRIPT_HOSTS=stats.cadcraft.org` in the versioned
Workers configuration. This permits the operator-selected self-hosted Plausible
script both when saving admin settings and when rendering analytics. Other
unapproved script hosts remain blocked. CI retains this allow-list on subsequent
deployments. No schema, credentials or analytics account changes are needed.
An existing local `wrangler.jsonc` should carry the same runtime variable before
a manual deployment; the script URL itself stays in the site's admin settings.

## 2026-11-03 — Public sign-in and administrator entry

The public header now exposes Sign in on desktop and mobile. Signed-in users
get the existing account menu, including Admin Panel when the server permission
summary reports administrative access. The sign-in page links to `/admin`,
whose existing session guard preserves the destination through login. This adds
navigation only: existing authentication and server-side RBAC stay authoritative.
No migration, new account, role grant or secret is required.

## 2026-11-03 — AI video learning paths

Added `/learning-paths` and the public, rate-limited POST `/api/learning-paths`.
The homepage, header and quick search link to the planner. The server ranks the
real video catalog before sending a bounded shortlist to Workers AI; returned
video IDs must belong to that shortlist and cannot repeat. Learning goals and
model output are plain text and never execute tools or write database records.

Deploy with the updated `cloudflare/production.json`: Workers AI binds as `AI`,
and the native `LEARNING_PATH_LIMITER` allows three requests per minute per IP.
Existing local `wrangler.jsonc` files need these two new binding entries copied
from the public config; CI reconstructs them automatically. No new API key,
D1 table or migration is required. Model usage is charged to the Cloudflare
account under its Workers AI plan. A one-hour, 50-entry in-memory cache avoids
repeating successful requests within an isolate; a 30-second deadline falls
back to explicitly labeled catalog-based paths. Local Node development uses
that fallback unless a binding is supplied. The fixed example is labeled as an
example, not as a newly AI-generated answer.

Completion progress is stored only in the current browser. Goals are sent to
Cloudflare for generation, so the privacy page documents that data flow.
Run `pnpm test:learning-paths` for grounding, failure, input and HTTP limit checks.

## 2026-11-03 — Single-language metadata and verified video enrichment

Removed hreflang from the English-only site, including the root head inherited
by every page. Watch/topic descriptions now use source sentence boundaries and
never exceed 160 characters. Watch tags link to existing categories where known;
unmapped tags and saved collections use buttons and transient frontend state.
Existing topic routes, sitemap partitioning and retired blog behavior are retained.

`scripts/enrich-youtube-metadata.mjs` reads `YOUTUBE_API_KEY` (offline only) and
stores YouTube Data API v3 `snippet.publishedAt`/`contentDetails.duration` in
`src/data/hackertube/youtube-metadata.json`. Run through `scripts/with-env.ts`,
then rebuild/deploy. Refresh API metadata at least every 30 days. Never use HN
years as upload dates. A watch page without verified API upload metadata emits
no VideoObject; verified records include the publisher and ISO 8601 duration.

Video sitemap entries now have stable lastmod values from this release's watch
content update or a later actual metadata update. The timestamp is recorded in
`catalog-state.json`, never generated anew per request and never used as uploadDate.
This release does not require a database migration or new runtime secret.

## 2026-11-02 — Topic pages and SSR structured data

All 150 configured categories now resolve at `/topics/<area>/<category>`.
Legacy homepage category queries return 301 to the corresponding topic page;
the topic directory switches views in local state. Existing public paths remain.
The sitemap is now an index over `/sitemap-pages.xml` (157 current entries) and
`/sitemap-videos.xml` (6,454 entries); real published blog posts are added when
present. Two template articles are retired and an empty blog returns 404.
Topic pages link to six sibling topics; watch pages link back to their categories.
Router-generated internal URLs explicitly omit trailing slashes.

WebSite, CollectionPage/BreadcrumbList and VideoObject JSON-LD are rendered in
route heads during SSR. The public export has no verified video upload dates or
durations: those fields are emitted only when actually available. In particular,
do not substitute HN recommendation years for `uploadDate`. Video rich-result
eligibility remains incomplete until real upload dates are supplied. Rebuild and
deploy to apply these routing/content changes; no database migration is needed.

## 2026-11-02 — Search-engine discovery sitemap

The public sitemap now includes all 6,454 watch pages plus the public product and
legal pages. Template pricing and demo article URLs are excluded from submission;
real published articles remain eligible. Video last-modified dates are omitted
because the source snapshot does not provide page modification dates. No database
change is required; the existing `/sitemap.xml` and robots declaration remain.

## 2026-11-02 — Cloudflare production and Git deployment

`cloudflare/production.json` now records the public Worker/D1/domain settings.
`pnpm cf:prepare` reconstructs gitignored working configuration in CI;
`cf:deploy` invokes it automatically. Runtime secrets stay in Cloudflare.
Drizzle migrations are now versioned so fresh checkouts retain migration history.
Production schema changes still require review and explicit migration execution.
See `docs/deployment/CLOUDFLARE.md`. Existing D1 records and administrator remain.

## 2026-11-02 — Discovery atlas and public experience quality

Home now features real archive selections and an interactive atlas derived from
shared video classifications. `/topics?view=map` opens the atlas; the topic
directory remains at `/topics`. Public navigation adds keyboard search (Cmd/Ctrl K
or `/` outside text fields), with accessible results and focus restoration.
Mobile controls have larger targets, public text is more readable, and auth pages
now expose the visible form title as their H1. Local bookmarks retain the same key.

Atlas payloads contain only displayed fields; bounded translation maps avoid
loading all admin copy on public pages. Nitro builds now generate gzip/Brotli
static assets; hosts must preserve the generated variants and content negotiation.
See `docs/quality/REVIEW.md` for lab conditions and known limits. No schema,
environment variable, payment or authorization change is required.

## 2026-11-02 — English-only interface and simplified footer

The site now supports only English. Language switches are removed, saved locale
cookies no longer change the interface, and legacy `/zh` URLs redirect to the
equivalent English URL. Rebuild to regenerate Paraglide and the English-only
sitemap. The public footer no longer renders its template attribution bottom bar.
No database migration is required.

## 2026-11-02 - HackerTube AI brand and public pages

The public website now uses the editorial archive identity: pine/graphite tokens,
DM Serif Display headings, Manrope interface type and IBM Plex Mono metadata.
Manrope is a new font preset and the code default; previously saved font choices
retain their meaning. Admin-configured appearance remains supported.

New public routes: `/topics`, `/guide` and `/watch/<YouTube ID>`. Topic/category
links populate the homepage URL filters; `?collection=saved` opens the existing
browser-local collection. Header/footer, login/signup and legal shells share the
new visual system. Bookmarks retain the existing localStorage key and synchronize
between page components. No database migration or new API credential is needed.

Vector marks, wordmarks, the social cover and design tokens are in `public/brand/`;
see `/brand/brand-board.html` and `docs/brand/BRAND.md` for usage.

## 2026-11-02 - HackerTube AI video discovery

The demo homepage is replaced with the HackerTube AI catalog at `hacker-tube.com`.
Set `VITE_APP_NAME=HackerTube AI`, `VITE_APP_URL=https://hacker-tube.com` and a
product description in each deployment environment. The default color mode is
now light, with a neutral palette, Lato body and Space Grotesk display type.
The homepage also includes localized HackerTube discovery copy, a visible usage
guide and native FAQ disclosures; its title and description now target the
HackerTube / Hacker News video discovery intent. No new environment variables
are needed for this content update.

The existing authentication, admin, payments and database settings are retained;
the catalog needs no schema migration or YouTube API key.

`/api/videos` searches a bundled snapshot of 6,454 videos and 150 topics.
Refresh it with `node scripts/import-hackertube.mjs --thumbnails`, then rebuild.
See `docs/research/DATA_SOURCE.md` for source, attribution and metadata limits.
Browser bookmarks are local to each device and do not sync to user accounts.
Playback requires access to YouTube and can be restricted by the uploader or region.

## 2026-11-02 — Local development against remote D1

With `DATABASE_PROVIDER=d1`, the Vite server now loads the `DB` binding through
Wrangler. To share the cloud database with production, set `account_id` and
`remote: true` on the D1 binding in `wrangler.jsonc`, authenticate with `wrangler login`, and leave
`DATABASE_URL` empty in `.env.development`. Restart the dev server after switching.
Both environments then read and write the same data, including admin settings.
Keep `CONFIG_ENCRYPTION_KEY` identical in both environments.
Local remote queries use D1's official REST API with Wrangler's saved login,
including OAuth refresh, so they also work behind an HTTP proxy. Production
continues using the native D1 binding. Batch writes remain one atomic request.

For D1, `pnpm db:generate` still generates SQLite migrations, but Drizzle no
longer falls back to `data/local.db`. Apply migrations with
`pnpm exec wrangler d1 migrations apply <database_name> --remote`; review
production migrations before applying them. Existing SQLite projects keep
their current behavior.

## How to upgrade (every time)

1. **Find the baseline.** The last template commit the project took. Check
   `git log` for a `Template-sync:` trailer. If there isn't one, use the date of
   the last template pull.
2. **Bring the code over.** Merge or cherry-pick the template changes. When a
   file conflicts, keep the project's own changes, but re-apply the template's
   fixes inside it. Never keep the project's old copy of one service while
   taking the template's new copy of a service that depends on it, or the build
   breaks. Pairs that must move together are listed in each entry.
3. **Port the schema by hand.** `src/config/db/schema.ts` is the project's
   gitignored working copy, so pulling does not update it. Diff the template's
   `schema.<dialect>.ts` against the previous version and copy the new
   columns and tables into `schema.ts`.
4. **Apply the schema.**
   - Dev: `pnpm db:push`.
   - Production: `pnpm db:generate`, review the SQL, then `pnpm db:migrate`.
   - Cloudflare D1: re-run `/deploy-cloudflare`. Its Phase 4 generates and
     applies migrations.
5. **Register new permissions.** Run `pnpm admin:token sync-permissions`. It
   adds missing `admin.*` permission rows and never changes role assignments.
   Re-running `/deploy-cloudflare` does **not** do this, because it skips RBAC
   once roles exist. For remote D1, run the command against the local D1 copy
   and apply the `INSERT OR IGNORE` dump, the same way Phase 4.5 of that skill
   does. `super_admin` holds `*` and works without this step. You only need the
   new rows to grant new permissions to other roles.
6. **Install and verify.** Run `pnpm install`, `pnpm build`, and the
   `pnpm test:*` scripts. On Workers, also run `pnpm cf:build`.
7. **Record the sync.** End the upgrade commit with
   `Template-sync: <template sha>`.
8. **Hand over what code can't do.** Some items need the project owner:
   deployment env vars, running migrations on production, re-entering
   secrets. List every such unchecked item to the user when the upgrade is
   done, with the exact value to set (e.g. `PLAUSIBLE_SCRIPT_HOSTS=stats.example.com`,
   taken from the project's own settings), not just a link to this file.

When you change the template itself, add an entry here for anything an
existing project must act on. That covers schema, env vars, renamed or removed
exports, permission codes, and behavior that changes for end users.

---

## 2026-11-02: First-party operations dashboard

`/admin/operations` adds same-time today/yesterday comparisons (UTC+08:00),
per-currency net revenue, unpaid checkout users, AI health, first-touch
visitor cohorts by channel/country/entry/build, daily reports, CSV export,
and an experiment journal. The shared admin operations also expose these
reports and logs to authenticated agents; no external analytics service is
required. The journal does not allocate A/B traffic or change prices.

### Action required

- [ ] Copy `analyticsVisitor` and `operationsExperiment` from the matching
      schema template into `schema.ts`. For development run `pnpm db:push`;
      for production generate and review migrations before applying them.
- [ ] Run `pnpm admin:token sync-permissions` to register
      `admin.operations.read` and `admin.operations.write`. Existing super
      administrators work immediately. Grant the explicit codes to other
      roles as needed; the command preserves current role assignments.
- [ ] Take the operations tracker, root integration, auth signup hook,
      signed-cookie helper, build configuration, module, admin operations,
      routes, blocks and translations together. Visits start being collected
      after installation. Historical anonymous visits cannot be reconstructed.
- [ ] Visitor collection honors cookie consent, DNT and GPC. Entry pages
      exclude queries; no IP addresses or raw referrers are stored in the
      new table. First-touch cohorts remain fixed across return visits.
      Authenticated users are deduplicated to the earliest linked browser;
      staff with active admin-access roles, API accounts and marked test
      browsers are excluded. Mark a fresh test browser's first public visit
      with `?ops_test=1` to exclude it.
- [ ] Builds embed the current Git revision. Optionally set `VITE_BUILD_ID`
      in CI for a release label (maximum 191 characters). Cohort revenue
      excludes renewals; daily totals include them. Recorded refunds revise
      the original payment day. Each currency stays separate.
- [ ] Run `pnpm test:operations` and `pnpm build`. Provider-balance estimates,
      automatic A/B traffic and scheduled reports require product-specific
      integrations and are not enabled by the journal.

## 2026-10-31: IndexNow administration

The admin sidebar now includes `/admin/indexnow`: save an ownership key,
verify `/{key}.txt`, and submit sitemap URLs or specific changed pages.
The existing `config` table stores `indexnow_key`; no schema migration or
additional package is needed. This public verification token is managed by
IndexNow, excluded from general/custom settings, and read without caching.

### Action required

- [ ] Run `pnpm admin:token sync-permissions` to register
      `admin.indexnow.read`, `admin.indexnow.write`, and
      `admin.indexnow.submit`. Super admins already have access. Grant the
      explicit codes to other roles as needed; ordinary admin seeds grant
      read and submit, while key changes require a separate write grant.
- [ ] Set `VITE_APP_URL` to the public site's origin before deploying and
      save your IndexNow key on the new page. Local preview supports saving
      and checking the key file; external submission is disabled for local
      origins. Each request accepts at most 10,000 same-host URLs.
- [ ] Submission acceptance (HTTP 200/202) is not a guarantee of indexing.

## 2026-10-31: Install administrator-managed footer badges

Super administrators can manage HTTPS badge links at `/admin/footer-badges`.
Badges are stored under `footer_badges` in the existing `config` table;
no schema change or database migration is required. The generic settings
and custom settings APIs cannot overwrite or remove this module-owned key.

Take the footer-badges feature, module, admin handlers/operations, routes,
translations, root loader, public config, user permissions endpoint, footer
block/component, and marquee CSS together. Custom footers can render badges
through the new optional `SiteFooter.badges` slot. Keep the root loader
integration so badges appear in server-rendered HTML for backlink verification.

The new `admin.footer-badges.read` and `admin.footer-badges.write` operations
also require the global `*` permission; ordinary administrator wildcards
cannot grant access. Existing super administrators work without re-seeding.
No badges appear until one is added in the admin page.

## 2026-10-31: Hide the footer attribution by default

`SiteFooter` no longer displays the template attribution badge by default.
No action is required to hide it. Projects that want to display it can pass
`builtWith="pill"` or `builtWith="text"` explicitly.

## 2026-10-31: Load the translation plugin locally

The message-format plugin is now an installed development dependency instead
of a jsDelivr download at dev/build time. An unavailable CDN could previously
produce an empty message module and crash pages with errors such as
`m.landing.nav.features is not a function`.

### Action required

- [ ] Take `package.json`, `pnpm-lock.yaml`, and
      `project.inlang/settings.json` together, run `pnpm install`, and restart
      `pnpm dev` to regenerate `src/paraglide/`. Translation keys and locale
      URLs are unchanged.

## 2026-10-28: Dependency security upgrade

`pnpm audit` went from 189 advisories (8 critical, 78 high) to 2 (one
moderate in `drizzle-kit`'s bundled esbuild, dev-only; one low in
`deepmerge`, no fix published). Notable: TanStack Start (reflected XSS),
drizzle-orm 0.45 (SQL injection via identifiers), vite, undici, ws, postcss,
zod, markdown-it, tiptap/prosemirror (paste XSS). Major versions were not
taken (stripe, resend, lucide-react, motion, TypeScript, react-table).

### Action required

- [ ] **Lockfile**: take `package.json` and `pnpm-lock.yaml`, run
      `pnpm install`, then `pnpm audit`.
- [ ] **`next` override**: `pnpm.overrides.next = "-"` stops pnpm from
      installing Next.js as better-auth's optional peer (it carried most
      of the critical advisories and is never used here). Keep it.
- [ ] **Server functions**: TanStack Start renamed `.inputValidator()` back
      to `.validator()` on `createServerFn`. The old name is gone at runtime
      too (the build still passes, the call throws), so search your own code
      for `inputValidator` and rename it.
- [ ] **Docker**: rebuild with `docker build --pull` so `node:22-alpine`
      picks up the latest Node 22 security release.

## 2026-10-28: Subscription renewals could skip credits (fix)

Since the 2026-10-11 renewal hardening, a renewal was treated as "already
handled" whenever the subscription's stored period had already moved forward.
Stripe sends `customer.subscription.updated` (new period) and
`invoice.payment_succeeded` (the payment) together, and the update usually
arrives first. When it did, the payment was dropped silently: the user was
charged, but no renewal order and no credits were created. Creem and PayPal
went through the same path.

Renewals are now claimed by a renewal order number derived from the period
(`<subscriptionNo>-<periodStartMs>`, unique), so event order no longer
matters. Subscription updates only move the period forward.

### Action required

- [ ] **Merge**: take `handleSubscriptionRenewal` and
      `handleSubscriptionUpdated` in `src/modules/payment/service.ts` together,
      plus `tests/payment-idempotency.test.ts`. No schema change.
- [ ] **Find missed renewals** if the project ran the 2026-10-11 code with
      recurring plans. Compare the provider's paid renewal invoices (Stripe:
      `billing_reason = subscription_cycle`) since then with
      `order` rows where `payment_type = 'renew'`. Grant the missing credits
      by hand from the admin, and contact the affected users.
- [ ] **Custom renewal code**: if you look up renewal orders by `order_no`
      format, note the new format above. Older renewals keep their snowflake
      numbers.

## 2026-10-17: Guest posts (off by default)

Outside authors can submit paid articles: they write at
`/settings/guest-posts` and pay to submit, an admin reviews at
`/admin/guest-posts`, and an approved article is published to the blog with
a Sponsored label and `rel="sponsored nofollow"` links. Rejecting refunds the
author in full; a refund from the Payments page has the same effect.
`/guest-post` explains it publicly. It stays off until an admin turns on
Settings → Users → Guest Posts → Accept guest posts.

A paid submission or a free resubmission sends a bot message through the
admin Notify settings (on by default; switch Notify → Guest posts off
to stop it). No emails are sent: authors follow the review result at
`/settings/guest-posts`. Admins can also take a published post down and
later republish it or send it back for changes.

### Action required

- [ ] **Schema**: one new table, `guest_post`, and one new nullable column,
      `order.reference` (what an order buys beyond its product, e.g.
      `guest_post:<id>`). Port both into `schema.ts` from the template for
      your dialect and apply them (steps 3–4).
- [ ] **Permissions**: run step 5 to register `admin.guest-posts.read`,
      `admin.guest-posts.review` and `admin.guest-posts.reject`. New seeds give
      read/review to `admin` and `editor`; reject refunds money, so only
      `super_admin` (`*`) has it until you grant it explicitly. Existing roles
      need them granted by hand.
- [ ] **Pricing**: `src/config/pricing.ts` gains two guest post packages
      (`kind: 'guest_post'`). Adjust their prices or remove them. If you use
      Creem, map them in `creem_product_ids_mapping`.
- [ ] **Merge pairs**: `modules/payment/service.ts` now calls
      `modules/guest-posts/service.ts`; take both together. The generic
      checkout's price logic moved to `src/server/payment/charge.ts`.
- [ ] **Blog**: `/blog/<slug>` now serves only `article` and `guest` posts.
      A published `page` or `log` post is no longer reachable there.
- [ ] **Bot notifications**: payment, ticket and guest post messages now start
      with the site name (`【<App Name>】Stripe 收款成功`) instead of a
      `产品：/Product:` line. Webhook `data.app_name` is unchanged; update any
      automation that matched the old message text.
- [ ] **Customized posts admin**: `/api/admin/posts` hides and refuses
      `guest` posts; keep that check if you merge it by hand.
- [ ] **Custom checkout callers**: `/api/payment/checkout` (and the guest
      post checkout) now take an optional `locale` and send the buyer back to
      that locale's success/cancel page. Pass `getLocale()` if you call them
      from your own UI; without it the buyer lands on the default locale.

---

## 2026-10-17: Users settings tab; user-center pages can be switched off

Admin Settings has a new **Users** tab after General. Signup credits, default
role and a new **User Features** group moved there, as did the Guest Posts
settings (the Guest Posts tab is gone). User Features switches the optional
user-center pages, defined in `src/config/user-features.ts`. A page that is
off disappears from the sidebar and the overview, and opening it sends the
user to the overview:

- **Credits** (`credits_enabled`), **Billing** (`billing_enabled`) and
  **Payments** (`payments_enabled`), on by default. Their read-only APIs keep
  working (the balance is shown elsewhere too). With Billing off, users
  can't cancel a subscription themselves.
- **API keys** (`apikeys_enabled`), **off** by default. `/api/apikeys` also
  refuses to list, create or delete keys while it is off. Existing keys stay
  in the database.
- **Support tickets** (`tickets_enabled`), on by default. While off, the
  floating support button disappears too and the user `/api/tickets` routes
  refuse. Admins still see existing tickets.

### Action required

- [ ] **Projects whose users use API keys**: turn the API keys switch on, or
      users lose the page after the upgrade.
- [ ] **Your own routes that call `validate()` from
      `@/modules/apikeys/service`**: it doesn't check the switch. If keys
      should stop working while it is off, add
      `if (!(await userFeatureEnabled('apikeys_enabled')))` from
      `@/server/user-features` to that route.

No schema or permission changes.

---

## 2026-10-17: Per-project session cookies in dev

Browsers share cookies across ports, so several projects running `pnpm dev`
on `localhost` overwrote each other's `better-auth.*` session cookie, and a
reload in one project signed you out of all of them. In dev the cookie prefix
now comes from `AUTH_COOKIE_PREFIX`, or else a slug of `VITE_APP_NAME` (e.g.
`My App` → `my-app.session_token`). Production keeps `better-auth` unless
`AUTH_COOKIE_PREFIX` is set, so deployed users stay signed in.

### Action required

- [ ] **Code that reads `better-auth.session_token` directly**: build the name
      from `getAuthCookiePrefix()` (`@/core/auth`) instead, as
      `src/routes/api/auth/token.ts` does. Otherwise it breaks in dev.
- [ ] **Several local projects with the same `VITE_APP_NAME`**: give each a
      different `AUTH_COOKIE_PREFIX` in `.env.development`.

Local dev sessions sign out once after the upgrade. No schema, permission or
production changes.

---

## 2026-10-17: Appearance settings (off by default)

Admin Settings → General → Appearance gets a master switch, **Enable
appearance settings** (`appearance_enabled`). It is **off by default**, and
while off the site renders exactly from code: the `:root`/`.dark` palette in
`globals.css`, the fonts there, `DEFAULT_APPEARANCE` for the sidebar, light/dark
per visitor, and `<Toaster richColors>`. No `data-theme` attribute or inline
style is put on `<html>`.

Turned on, the admin picks:

- **Light / dark** (`app_color_mode`): the default for visitors who haven't
  picked one. With "Let users pick their own theme color" off, Light or Dark
  is forced on everyone and the toggles are hidden.
- **Site theme** (Classic, Forest, Ocean, Violet, Sunset, Rose, Slate): this
  replaces the code palette (Classic is a layered neutral, not your
  `:root`). The colored themes paint the dashboard sidebar and tint the main
  area.
- **Font** (Inter, System, Rounded, Serif). Self-hosted, OFL-licensed.
- **Font size** (Small, Medium, Large): scales rem, like browser zoom.
- **Sidebar style** (Inset, Floating, Classic = shadcn `variant`) and
  **collapse** (hide completely, or collapse to icons = shadcn `collapsible`).
- **Let users pick their own theme color** (`user_theme_enabled`): adds a
  theme color picker to the user menu (cookie `app_theme`). Users can change
  nothing else.

Appearance fields save on click. Presets live in `src/config/appearance.ts`.

### Action required

- [ ] **Install**: `pnpm install` (adds `@fontsource-variable/nunito` and
      `@fontsource-variable/source-serif-4`).
- [ ] **`src/styles/globals.css`**: the template only _adds_ a "Color themes"
      block and a toast block; `:root`/`.dark` are unchanged. Keep your
      palette and copy those two blocks in.
- [ ] **Dashboard sidebar header** (always on, not behind the switch): the
      brand row is now as tall as the content header, so it lines up with the
      sidebar toggle. It also shows the `VITE_APP_LOGO` image (default
      `/logo.svg`) when that URL loads. Check that your logo looks right
      there. The template's `.env.example` used to point at a missing
      `/logo.png`; fix it in your env files if you copied that.
- [ ] **`<html data-theme>`**: if your project (or a library such as
      daisyUI) already uses `data-theme` on `<html>`, keep the switch off or
      rename one of them.
- [ ] **Customized `__root.tsx`**: keep the template's `ThemeProvider`
      `defaultTheme`/`forcedTheme` and `Toaster richColors` expressions. If you
      had hard-coded `defaultTheme="dark"`, set `DEFAULT_COLOR_MODE = 'dark'`
      in `src/config/appearance.ts` instead.
- [ ] **Customized `app-sidebar.tsx` / `app-layout.tsx` / `user-menu.tsx`**:
      merge the new props (`variant`, `collapsible`, `logo`), and keep sidebar
      text on `sidebar-foreground` tokens so it stays readable on a colored
      sidebar.

No schema, env or permission changes.

---

## 2026-10-12: Activity timeline, product events, admin password reset

### Action required

- [ ] **Schema**: one new table, `user_event` (product events). Port it into
      `schema.ts` from the template for your dialect and apply it (steps 3–4).
      Nothing existing changes.
- [ ] **Permissions**: run step 5 to register `admin.passwords.reset`.
- [ ] **Self-hosted Plausible** (only if admin Settings → Analytics → Plausible
      script URL is a full URL on a host other than `plausible.io`): set the
      server env var `PLAUSIBLE_SCRIPT_HOSTS` to that host, e.g.
      `PLAUSIBLE_SCRIPT_HOSTS=stats.example.com`. On Workers put it in
      wrangler `vars`; on Docker/Node in the container or server env. A
      restart or redeploy is enough. Until it is set, the script does not load
      and saving that URL is refused. This replaces the build-time
      `VITE_PLAUSIBLE_SCRIPT_HOSTS` from 2026-10-11, which still works.
      Same-site proxy paths like `/js/script.js` need nothing.

### New, no action needed

- **Settings save** only validates fields that changed, so a stored
  Plausible URL that no longer passes no longer blocks saving the rest of
  the tab (e.g. the Google Analytics ID). The save error names the host to
  add.

- **Product events**: register kinds in `src/config/events.ts`. Record them
  with `recordEvent()` (`@/modules/events/service`) on the server, or with
  `track()` (`@/lib/track`) from the browser for kinds marked
  `client: true`. Browser reports go through `POST /api/events`, which is
  signed-in only, same-origin only, rate-limited, and capped to a small flat
  detail. `PricingTable` reports `plan_selected`. See AGENTS.md → "Product
  events".
- **Custom timeline sources**: `src/server/admin/timeline-sources.ts` plugs
  rows from the project's own tables into the timeline.
- User detail page: an "Activity" timeline (`users_timeline`,
  `GET /api/admin/users/timeline?userId=`, `users.read`). Built-in events
  come from existing tables, so existing history shows up right away: sign-up,
  orders created, paid, closed and refunded, subscriptions, credit grants and
  charges, AI tasks and tickets. It shows oldest first by default, with a
  toggle. Each row opens its record. The subscriptions and credits admin pages
  now accept `?search=`.
- Admin users list: "Set password" in the row menu
  (`users_set_password`, `POST /api/admin/users/password`). It needs the
  dedicated `admin.passwords.reset` code, which sits outside `admin.users.*`
  so the `admin` role does not pick it up; only `super_admin` has it unless you
  grant it (run step 5 to register the row). It signs the user out everywhere,
  adds an email/password login for OAuth-only users, refuses agent API keys,
  and refuses users whose roles exceed the caller's permissions. The row menu
  is also wider so labels no longer wrap.

---

## 2026-10-11: Atomic writes on D1, payment hardening, Agent API

### Action required

- [ ] **Schema** (additive only, nothing is dropped). Port these into
      `schema.ts`, then apply them (steps 3–4):
  - `user.type`: text, not null, default `'user'`. Agent accounts use `'api'`.
  - `apikey.type`: text, not null, default `'user'`. Agent keys use `'admin'`.
  - `apikey.expires_at`: nullable timestamp_ms. Null means the key never expires.
  - `order.refund_amount`, `order.refunded_at`, `order.refund_result`.
  - The new table `admin_execution`.
  - The `utm_*`, `referrer` and `country` columns on `user`, if the project
    predates them.
- [ ] **Alipay / WeChat Pay**: every product sold through them needs
      `cnyPriceInCents` in `src/config/pricing.ts`. Without it those providers
      now refuse the product. Previously a USD price was silently charged as CNY.
- [ ] **Dependencies**: run `pnpm install`. better-auth is now `^1.7.7`, and
      `seroval`/`seroval-plugins` are pinned to `1.6.8` through pnpm overrides.
- [ ] **Permissions**: run step 5. New codes include `admin.payments.refund`
      and the analytics and agent operations.
- [ ] **Self-hosted Plausible**: superseded by the 2026-10-12 entry (runtime
      `PLAUSIBLE_SCRIPT_HOSTS`, no rebuild). Old text kept for reference: if
      `plausible_src` is a full URL on a host
      other than `plausible.io` (e.g. `https://stats.example.com/js/script.js`),
      add that host to `VITE_PLAUSIBLE_SCRIPT_HOSTS` (comma-separated, exact
      hostnames) and **rebuild**. It is a `VITE_` var, so it is baked into the
      client bundle: put it in `.env.production` or the build environment.
      Setting it only at runtime (or only in wrangler `vars`) does not work.
      Without it the script silently stops loading; the stored setting is kept
      and works again once the host is listed. Also switch any `http://` URL to
      `https://`. Same-site proxy paths such as `/js/script.js` keep working
      with no change.
- [ ] **Initial role**: if `initial_role_name` in admin settings points at a
      role that grants admin access, point it at a non-admin role. Otherwise new
      signups get no role (see "Behavior changes").
- [ ] **Optional data repair (D1 deployments only).** Before this change, a
      write that failed halfway on D1 could leave an order marked paid with no
      credits. Find such orders:
  ```sql
  SELECT o.order_no, o.user_id, o.credits_amount FROM "order" o
  WHERE o.status = 'paid' AND o.credits_amount > 0
    AND NOT EXISTS (SELECT 1 FROM credit c
      WHERE c.order_no = o.order_no AND c.transaction_type = 'grant');
  ```
  Grant the missing credits from the admin console after checking each one.

### Breaking code changes (only if the project calls these directly)

- `deductForRefund(...)` was replaced by `planDeductForRefund(...)`, which
  returns `{ deducted, steps }`. Run the steps with `atomic()`.
- `consume(...)` no longer accepts `tx`. To charge credits together with your
  own writes, use `planConsume(...)` and put its `steps(q)` into the same
  `atomic()` call. `src/modules/ai-tasks/service.ts` shows how.
- `enforceMinIntervalRateLimit` no longer reads cookies. Passing `extraKey`
  now keys the limit to that value, the user id, **instead of** the IP.
- **Move these together:** `src/core/db/atomic.ts`,
  `src/modules/credits/service.ts`, `src/modules/payment/service.ts` and
  `src/modules/ai-tasks/service.ts`.

### Behavior changes users may notice

- **OAuth linking**: signing in with Google or GitHub no longer attaches to an
  existing password account whose email was never verified. This closes the
  pre-registration account takeover.
- **Endpoint secrets**: changing `openai_base_url`, `anthropic_base_url` or
  `r2_endpoint`, `telegram_api_base` or `notify_webhook_url` in settings now
  requires re-entering the matching secret.
- **Uploads**: at most 10 files and 20 MB per request, 10 MB per file. Only
  jpg/png/webp/gif/avif/heic are accepted. SVG is refused because it can carry
  script, and the stored extension comes from the MIME type, never the filename.
- **Rate limits**: requests are now limited per IP, and per user once signed in.
- **Initial role**: a role that grants admin access (`*`, `admin.*`) can't be
  set as `initial_role_name`, and signup also re-checks it. If an existing
  project already points `initial_role_name` at such a role, new users now get
  no role at all (an error is logged). Point it at a non-admin role.
- **Payment test amount**: `<provider>_test_amount` now applies only to users
  with `admin.access`. Everyone else pays the catalog price.
- **Credits**: `consume` rejects amounts that aren't positive integers, and
  fails with "insufficient credits" instead of under-deducting when the
  balance runs out mid-way.
- **Refunds**: refunding requires `admin.payments.refund`. Only `super_admin`
  holds it by default; the `admin` role no longer picks it up through
  `admin.payments.*`.
- **Admin order edit**: the status can only go from an unpaid order
  (`created`/`pending`) to `failed`. Paid, refunding and refunded states change
  only through checkout and refunds. Before this, moving a paid order back to
  pending let the next payment notification grant its credits again.
- **Checkout settlement** additionally requires `paid_at` to be empty and no
  existing grant for the order. New grants use `transaction_no =
grant_<orderNo>`, so the unique index allows one grant per order. Older
  rows keep their numeric transaction numbers.
- **Alipay / WeChat**: notifications are checked against the configured
  `app_id` / `mchid` and the order amount. Mismatches are rejected.
- **Embed IDs are validated**: `google_analytics_id`, `adsense_code`,
  `crisp_website_id`, `tawk_property_id`, `tawk_widget_id` must match their
  provider's format (see `src/lib/embed-ids.ts`), and `plausible_src` must be
  a same-site path or an https URL on `plausible.io` or on a host listed in
  the deployment env `PLAUSIBLE_SCRIPT_HOSTS` (since 2026-10-12; previously
  the build-time `VITE_PLAUSIBLE_SCRIPT_HOSTS`). Bad values are refused on save. Values already stored in the
  database that don't match are no longer rendered, so check these settings
  after upgrading.
- **Checkout return page**: after a successful payment the user now lands on
  `/settings/payments` by default (pricing block, `PricingTable`, and the
  checkout/callback fallbacks). If the project pointed it somewhere else on
  purpose, keep its own `callbackUrl`.
- **Admin search**: the search boxes on users, payments, subscriptions, credits,
  tickets and invite codes are case-insensitive on every database. They also
  match the account's email and name, and an exact user ID. Subscription search
  used to be ignored by the API; it now filters.

### New, no action needed

- `atomic()` / `guard()` in `src/core/db/atomic.ts`. See AGENTS.md
  → "Atomic writes".
- Admin Agent API (`/admin/agent`), the conversion funnel, overview KPIs and the
  `analytics_report` operation. See `docs/admin-agent.md`.
- `src/lib/sql-search.ts` for admin list search.
- `src/components/user-cell.tsx` (`UserCell`): avatar + name + email that
  links to `/admin/users/$id`. Payments, subscriptions, credits and tickets
  open it in a new tab.
- Admin users list: ID column with copy, effective roles column, and a
  `utm_source` filter (`users_sources` operation, `GET /api/admin/users/sources`,
  `users.read`). The subscriptions and credits list APIs now also return
  `userName` / `userImage`.

## 2026-11-03 — Footer badge rendering and import

Footer badges now accept image or text links, preserve qualified `rel` values, and ignore safe presentation markup. Existing image records remain compatible. Keep `FooterBadgeList` mounted in custom marketing footers; the root loader supplies its server-rendered data so reciprocal-link verifiers can read the initial HTML. Rebuild and deploy to apply this change.
