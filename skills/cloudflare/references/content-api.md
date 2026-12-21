<!-- Part of the `cloudflare` skill. Opened on demand — see SKILL.md. -->

# A site's content API

The one door through which content reaches a site: an agent writes, schedules,
unpublishes, uploads images and moderates comments through it, and through
nothing else. It cannot change code, deploy, or read anything outside content.
It lives on the site itself, under one prefix (`/api/<name>`, the site's
choice), so a firewall or a login wall can treat it as one thing.

## What a good one has (when you build it)

| Property | What it means | Why |
|---|---|---|
| **Self-description** | `GET /api/<name>` answers the environment, the limits, and every section with its fields (type, rules, allowed values), its actions and its parts | The agent learns the site from the site, not from a document that drifts; a module can draw its forms from it |
| **One shape for every section** | `GET <section>` lists, `GET`/`PUT`/`PATCH <section>/<slug>` read, create or replace, change part; `GET <section>/<slug>/<part>` (e.g. `revisions`) | A new kind of content is one file and one line, not a new protocol |
| **Checks every piece** | Unknown fields refused; required fields, lengths, enumerations, dates, slug pattern checked; Markdown bodies without scripts, iframes, forms or SVG; a request size cap | The API is the editor's filter; nothing reaches readers that it did not accept |
| **`422` naming each field** | `{ ok: false, error, fields: { <field>: "why" } }` | The agent can fix exactly what is wrong instead of guessing |
| **Publishing states** | `status: draft \| published` plus a publish date; a future date schedules it, filtered at request time on every public page, feed and sitemap | Nothing to run at 3 am, nothing to forget |
| **Every earlier revision kept** | Each save stores the row it replaced; `GET <section>/<slug>/revisions` lists them | The undo, and the record of who changed what |
| **Media upload** | `PUT /api/<name>/media?slug=<slug>` with the bytes; type checked against the bytes, size capped, stored under a content-addressed key; answers the `path` to use | Images go where the site serves them from, cacheable forever |
| **Preview links** | A piece not public yet answers a signed, expiring, `noindex` link that shows that version as readers will see it | The owner can look before or after, without logging in anywhere |
| **An actor header** | `X-Orchestra-Actor: <agent> (<for whom>)` written to a change log with every change | Who did what, stated; the key is what is proven |
| **No DELETE** | Unpublishing is a save with `draft`; a comment is hidden with a status; anything else answers `405` saying what is allowed | Nothing is lost by mistake; real deletion is a developer's job |
| **Its own key** | `Authorization: Bearer <key>`, one per environment, 32+ random bytes, compared in constant time on digests; no key configured → `503` | Leaking it exposes content, not the account |
| **Rate limits** | Reads, writes and uploads per hour, `429` with `Retry-After`; counted in D1 (isolates share no memory) | A loop cannot flood the site |

## How to call one (when you look after a site)

The key is in Orchestra's secret store under the site's name (for example
`<SITE>_API_KEY` for production, `<SITE>_API_KEY_STAGING` for staging), bound to
the site's hostnames. Name it in the header; the gateway puts the value in on
the way out. Never echo, print or write it anywhere.

```bash
API=https://<site>/api/<name>
curl -s "$API" -H "Authorization: Bearer $SITE_API_KEY"          # first: what the site offers

curl -s -X PUT "$API/<section>/<slug>" \
  -H "Authorization: Bearer $SITE_API_KEY" \
  -H "Content-Type: application/json" \
  -H "X-Orchestra-Actor: <your name> (<for whom>)" \
  --data @piece.json
```

Use the key's real name in place of `SITE_API_KEY`.

- **Start with `GET /api/<name>`.** The fields, the allowed values and the
  limits are there. Do not rely on an old copy of them.
- **A `PUT` replaces the whole piece.** `GET` it first, change what you mean
  to, send every field back.
- **`422`:** fix what `fields` names and save again. Never work around a check
  — not by another field, not by another route, never by writing to the
  database.
- **`401`:** the key is wrong or missing. Do not retry; tell the person (the
  key is theirs to set). **`503`:** the site has no key configured: the owners'.
- **`429`:** wait for `Retry-After`.
- **`409`:** the slug belongs to something else; the answer says what.
- **Images first:** upload, then use the `path` it answers in the piece.
- **Stopping a piece is a save with `draft`.** A correction is a save with the
  fix. An earlier version is restored by saving its fields again
  (`/revisions`).
- **Production is where content goes.** Staging has its own data and key and
  exists for trying the site's code; it is not a step of publishing unless the
  owners say so.
- **What the API does not offer** (a new field, a new kind of content, a
  delete) is a change to the site's code: ask the repo's owners.
