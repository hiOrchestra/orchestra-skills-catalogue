---
name: cloudflare
description: Websites and apps on Cloudflare (Workers, D1, R2, KV, DNS and domains, Turnstile, Queues), done so the site runs from a git repository and its content changes only through the site's own API. Use when setting up a new site or app on Cloudflare (the repo with dev and main, Workers Builds, migrations, secrets, the domain, checking it after a deploy), and when you look after a site that already runs from its repo — then you hold only the site's API key, not a Cloudflare token, and this says what is yours to do and what goes to the people who own the repo. Not for a site hosted elsewhere; for running a blog's content, also blog-on-cloudflare.
metadata:
  openclaw:
    emoji: "☁️"
  orchestra:
    secrets:
      CLOUDFLARE_API_TOKEN:
        kind: secret
        optional: true
        hosts:
          - api.cloudflare.com
        label:
          en: "Cloudflare API token (setup only)"
          es: "Token de API de Cloudflare (solo para montar el sitio)"
        where:
          en: "Cloudflare dashboard → My Profile → API Tokens → Create custom token, limited to the one account and zone (Workers Scripts, D1, Workers R2 Storage, Workers Routes: Edit). Revoke it once the site deploys from its repository."
          es: "Panel de Cloudflare → My Profile → API Tokens → Create custom token, limitado a la cuenta y la zona del sitio (Workers Scripts, D1, Workers R2 Storage, Workers Routes: Edit). Revócalo cuando el sitio ya se despliegue desde su repositorio."
        why: "Only to set a site up (create the Worker, D1, R2, the domain) or for a one-off fix. A site that deploys from its repo and takes content through its own API needs no Cloudflare token, so the skill works without it."
      CLOUDFLARE_ACCOUNT_ID:
        kind: env
        optional: true
        label:
          en: "Cloudflare account id"
          es: "ID de cuenta de Cloudflare"
        where:
          en: "Cloudflare dashboard → any zone → Overview → API section, right column."
          es: "Panel de Cloudflare → cualquier zona → Overview → sección API, columna derecha."
        why: "An identifier, not a credential; it goes into URL paths and is safe to see. Needed only with the setup token."
---

# Cloudflare

A site on Cloudflare is a Worker (the code), usually D1 (the data) and R2 (the
files), and a domain. This skill teaches one way of running one, and two jobs
inside it: **setting a site up**, which needs access to Cloudflare once, and
**looking after a site that already runs**, which needs none.

## The model

1. **The code lives in a git repository**, owned by whoever owns the site.
   Never in your workspace, the team's files, or a folder of yours. Two
   branches: `dev` builds the staging site, `main` builds production, through
   Cloudflare's Workers Builds. Nobody deploys by hand. A schema change is a
   migration in the repo. A rollback is Cloudflare's version history (or a
   `git revert`).
2. **Content goes only through a narrow API on the site itself**: it describes
   itself, checks every piece, keeps every earlier version, takes uploads,
   gives preview links. It has its own key. Whoever writes content never
   touches the database or the bucket, and never needs a Cloudflare token.
3. **The Cloudflare token is for setup only**: creating the Worker, D1, R2 and
   the domain, connecting Builds, a one-off fix. Once the site runs from its
   repo, the token is revoked.

**Why.** The model it replaces had the agent own the site: its code in the
agent's files, a deploy record beside it, a multipart upload to Cloudflare,
content written straight into D1 with hand-made backups. On a real client's
site that produced several hand-deployed versions nobody could line up with a
source; a working copy in the team's files that would have wiped out the live
site had anyone uploaded it again; and content changes with no check, no
history and no log. Every one of those was possible because the agent could
deploy and write the database. In this model it cannot, and does not need to.

## Which job is this

Look before you do anything:

- Is there a repo the site builds from? (Its README, the person, the site's
  owners.)
- Does the site answer `GET https://<site>/api/<name>` with a description of its
  sections? (The path is the site's; the README or the person says it.)
- Which keys are in your secret store: a Cloudflare token, or the site's own key?

| What you find | Your job |
|---|---|
| No site yet, or a site with no repo behind it | **A. Set it up** — with the person's yes and a setup token |
| A repo with Builds, a content API, and you hold the site's key | **B. Look after it** — content through the API, read-only checks, the rest to the repo's owners |
| A site's code, a deploy record or deploy steps in your workspace or the team's files, for a site that runs from a repo | Stale. Never run or upload it; tell the owners so it is removed (B, below) |

## A. Setting up a new site

Agree the plan with the person first: where the repo lives and who owns it,
the domain, staging and production. Then:

**1. The repository.** Created in the owner's GitHub (or theirs to create). You
work in a clone and push to `dev`; `main` changes only by a merge the owners
approve. Lay it out so the next person needs nothing else:

```
wrangler.jsonc     production at the top level, staging under env.staging
src/               the Worker; src/api/ the content API, one file per section
migrations/        NNNN_<what>.sql, applied by the build
test/              run by the build; a failing test stops the deploy
README.md          what it is, whose, the branch → Worker → URL table, how deploys work
docs/content-api.md  the API's contract, for the agent that will use it
```

In `wrangler.jsonc`, bindings, vars and routes are **not inherited** by an
environment: write staging out in full, with its own Worker name, its own D1
and R2, its own domain. Resource ids are not secrets and go in this file;
secrets never do.

**2. The resources.** With the setup token (`{baseDir}/references/workers.md`,
`d1.md`, `r2.md`, `dns.md`) or the dashboard: a D1 database and an R2 bucket
for each environment; the zone for the domain (below). Custom domains are
declared in `wrangler.jsonc` (`"routes": [{ "pattern": "<host>",
"custom_domain": true }]`) and created by the first deploy.

**3. Builds.** Each Worker is connected to the same repo (dashboard › Workers &
Pages › the Worker › Settings › Builds; it needs Cloudflare's GitHub app,
installed by an owner of the GitHub organisation, so this step is usually the
person's — give them the exact values):

| | Staging Worker | Production Worker |
|---|---|---|
| Branch | `dev` | `main` |
| Build command | `npm ci && npm test` | `npm ci && npm test` |
| Deploy command | `wrangler d1 migrations apply DB --remote --env staging && wrangler deploy --env staging` | `wrangler d1 migrations apply DB --remote && wrangler deploy` |
| Builds for other branches | off | off |

The token Builds makes for itself has no D1 permission, so the migrations
fail with it: the build needs a custom token (Workers Scripts, D1, Workers R2
Storage, Workers Routes: Edit; Account Settings, User Details, Memberships:
Read), limited to this account and zone, chosen in the Builds settings. Wrangler
is a dev dependency of the repo; the build installs it. Nothing is installed
on your side.

**4. Staging behind a login.** Cloudflare Access on the staging hostname
(allow the owners' emails), with a Bypass rule for the content API's path — the
API has its own key and an agent cannot pass a login page. Staging also says
`noindex`.

**5. Secrets.** The content API's key is a random value of 32 bytes or more,
different for staging and production. **A person** generates it, sets it on
the Worker (`wrangler secret put <NAME> [--env staging]`, which reads it from a
prompt), and types the same value into Orchestra's secret store under the
site's key name (`<SITE>_API_KEY`, `<SITE>_API_KEY_STAGING`), limited to the
site's hostnames. You never see, write or print it. Any other secret the site
needs (a mail key, a CAPTCHA secret) goes the same way, never in the repo.

A secret change makes a new Worker version from the latest uploaded code.
Added in the dashboard, that has put a site's **old** code live again; after
one, re-run the latest build at once (Deployments › View build › Retry). After
any secret change, check the live version is the last build's.

**6. Migrations.** Every schema change is a new file in `migrations/`, never an
edit of one already applied. The deploy command applies it before deploying; a
failed migration stops the deploy and the live site stays as it was. Before a
migration reaches production, take a D1 Time Travel bookmark and write it in
the item or the README: it is the way back for the data, which a code rollback
never touches.

**7. Check it after every deploy.** A deploy here is a build: wait until it has
finished (Deployments shows the version for the commit), then look — next
section.

**8. Hand over and remove the token.** When both branches build and the site
passes its checks, the token has nothing left to do. Ask the person to revoke
it in Cloudflare and remove it from Orchestra's secret store, and say why: an
unused deploy token is how hand deploys come back. The site keeps running; this
skill keeps working without it.

## B. Looking after a site that runs from its repo

You hold the site's API key (by name; the value never reaches you) and no
Cloudflare token. That is correct. Do not ask for a token to do content work.

**Yours:**
- Content, through the site's API: `{baseDir}/references/content-api.md` for
  how to call it; `blog-on-cloudflare` for publishing on a blog.
- Read-only checks of the live site: fetch its pages, its feed and sitemap, run
  the verifier below, read the API's log.

**Not yours — it goes to the people who own the repo:** code, design, routes,
the schema, secrets, deploys, rollbacks, DNS, a new kind of content (that is a
new API section: code first). Ask for it the way the company asks for work (in
Orchestra, an item for that team), with the URL, what you saw, what you
expected and the screenshot. Never work around a missing feature by writing to
the database or the bucket.

**If you find the old way in your files** — a copy of the site's code, a
`deploy.json` or other deploy record, steps that upload a Worker or write to D1
— do not run, upload or "update" any of it. Uploading a stale copy replaces
the live site with it. Tell the owners where it is so they remove it.

**If a Cloudflare token is in your store anyway**, do not use it for content or
code; tell the person it can be removed.

## A deploy is not done until you have looked

You cannot see what you shipped, and reading your own HTML back is not looking.
Every site built with this skill that went out broken had passed its author's
reading first: a headline sitting outside the column while everything else held
it, no favicon, a homepage linking to routes the worker does not serve.

After every deploy, and whenever you are asked whether the site is right:

```bash
python3 {baseDir}/scripts/verify-site.py <url> [--admin-path /api/<name>]
```

It needs no Cloudflare access. It renders the page in the browser already
running on this instance, saves a desktop and a phone screenshot, and checks the
floor — the page loads, the API refuses an unauthenticated caller, no key is
being served, the text lines up on one column, there is a favicon, internal
links resolve.

Then **open the screenshots**. The checks are a floor, not a verdict: a site can
pass every one of them and still look wrong, and that is the failure you are
there to catch.

**A failing check is not advice.** The first agent to use this ran the checks,
read a FAIL about a headline sitting outside the column, fixed the two easier
findings, left that one, and reported the site as ready to show. Running the
checks and then shipping past them is worse than not running them, because now
there is a record saying the site was verified. Fix what fails — or, on a site
you look after (B), hand it to the owners with the check's output. Never a
green light with a red check behind it.

`{baseDir}/references/verifying.md` explains what each check means.

## The REST API (setup and one-off fixes)

With the setup token, everything is `https://api.cloudflare.com/client/v4`,
`Authorization: Bearer $CLOUDFLARE_API_TOKEN`. Load only the reference the task
needs. Each is generated from Cloudflare's own schema, so an endpoint listed
there exists and one that is absent does not; the note at the top of each says
which calls this model uses.

| Task | Reference |
|---|---|
| Workers: names, versions, rollback, secrets, custom domains | `{baseDir}/references/workers.md` |
| D1: create, read-only queries, export, Time Travel | `{baseDir}/references/d1.md` |
| R2: buckets, reading objects | `{baseDir}/references/r2.md` |
| KV: config, counters, sessions | `{baseDir}/references/kv.md` |
| The domain: zones, DNS records | `{baseDir}/references/dns.md` |
| Pages (older product; start new sites on Workers with static assets) | `{baseDir}/references/pages.md` |
| Turnstile: stop spam on a public form | `{baseDir}/references/turnstile.md` |
| Queues: background jobs | `{baseDir}/references/queues.md` |
| A site's content API: what it offers, how to call it | `{baseDir}/references/content-api.md` |
| Checking a deployed site | `{baseDir}/references/verifying.md` |

Your training data about Cloudflare limits, pricing and payload shapes is
probably out of date. For request bodies and current limits, fetch
`https://developers.cloudflare.com/` rather than guessing.

## Rules that exist because something broke

**Never deploy over a Worker name you did not create.** An upload to an
existing name replaces whatever is live there. A working blog was destroyed
exactly this way: a later project reused its name. Before creating a Worker,
`GET /workers/scripts` and check; if the name exists and is not this project's,
pick another.

**Nothing goes live except from the repo.** No upload from a workspace, a
laptop or `/tmp`, not even a quick fix: the next build replaces it, and until
then what is live is code nobody has.

**A bad deploy is recoverable.** Cloudflare keeps the last 100 versions:
Deployments › Rollback, or `GET /workers/scripts/{name}/deployments` and deploy
an earlier one. Then fix it in the repo, because the next build deploys the
repo again.

**One database per application.** Two apps' tables in one database is how a
schema change for one silently breaks the other.

**Secrets go in bindings, never in the code or the repo.** The source is
readable through the API, and a repo is copied everywhere.

## Putting it on the owner's domain

1. The domain must be a zone on the site's Cloudflare account. `GET /zones?name=…`
   to check; `POST /zones` to add it. Adding a zone gives **nameservers** the
   owner must set at their registrar — that step is theirs, and nothing works
   until it propagates.
2. The Worker's custom domain is declared in `wrangler.jsonc` and created by the
   deploy; Cloudflare makes the DNS record and the certificate. Do not
   hand-create a DNS record pointing at a Worker.
3. A route (`example.com/api/*`) only when a path pattern is needed rather than
   a whole hostname.

**Before you touch a live domain**, ask what already runs on it. Moving a
domain onto Cloudflare moves **all** of it: if the owner has email there, the
MX and TXT records must be carried across or their mail stops. Compare
`GET /zones/{id}/dns_records` with what the old provider had.

## Costs

Workers, D1, R2 and KV have free tiers enough for a small site; Workers Paid
adds a longer D1 Time Travel window and more build minutes. Say so plainly
when asked, and fetch the pricing page rather than promise a limit from memory.
