---
name: blog-on-cloudflare
description: Everything worth knowing about a blog or publication on Cloudflare — building it (the content model, publishing states, a content API, comments, reactions, images, feeds, the traps that only show up in production) and running it (publishing, scheduling, stopping and correcting pieces through the site's own API, with the owner's approval rule asked once and followed). Use when someone wants a blog, magazine, newsletter archive or any site where they publish over time, or when you publish on one. Builds on the `cloudflare` skill (the repo, deploys, setup) and `design-taste-frontend` (the look). Contains no template; never writes the database directly.
metadata:
  openclaw:
    emoji: "📝"
  orchestra:
    requires:
      skills:
        - cloudflare
---

# A blog on Cloudflare

**There is no starter worker in this skill, on purpose.** An earlier version
shipped one and every blog built from it came out looking identical — same
type, same column, same page, whoever it was for. A working file beats good
advice every time, so the file is gone.

What is here is the part that is genuinely hard: the decisions that are easy to
get wrong and expensive to discover later, and how a publication is run once it
is live. The site itself is yours to design.

You are in one of two places, and `cloudflare` says how to tell:

- **Building the blog** (its "A. Setting up"): the code goes in the owner's
  repo, deploys by Workers Builds from `dev` and `main`, and the content API
  below is part of what you build.
- **Running its content** (its "B. Looking after"): you hold the site's API key,
  no Cloudflare token, and everything you publish goes through that API.

Nothing about a particular publication belongs in your instructions as a fact
you assume: its name, voice, sections, schedule, who approves what. Those come
from the person, the site's own description (`GET /api/<name>`) and its README,
or you ask.

## Decide these before you write anything

**What is a post, for this person?** Not "title, body, date" by default. A
woodworker's piece has wood, dimensions, whether it was commissioned. A
restaurant's has a season. A researcher's has citations. Ask, or infer from the
brief, and model *that*. The model becomes the API's fields and its checks.

**How is the front page organised?** Reverse-chronological is a default, not an
answer. Work is often better as a gallery. A columnist may want sections.
Someone with forty pieces needs a way in that is not scrolling.

**What does the reader do here?** Read and leave? Subscribe? Comment? Browse
by material, place, year? That decides the routes, and therefore the shape.

## Publishing states

Two states carry a publication:

- **draft** — stored, invisible everywhere, including by direct URL
- **published** — public from its publish date

**Scheduling is not a third state and needs no cron.** A scheduled piece is a
published one with a future date, and every public query — the front page, the
archive, its section, the feed, the sitemap, the piece's own URL — filters on
that date at request time (and at the hour the owner chose, in their time
zone). One mechanism, nothing to run at 3 am, nothing to break.

**A piece that is not public yet has a preview link**: signed, expiring, never
indexed, showing that version as a reader will see it. That is how the owner
looks at a draft or a scheduled piece without logging in anywhere.

## Who approves a piece: the owner's choice, recorded once

Whether a person must say yes to each piece before it goes out is **the
owner's decision, not this skill's**. Owners choose differently, and both
choices are common:

- **Automatic.** The owner's yes was given once, for every piece that is
  complete (often: "finished in the folder means publish"). You save it as
  `published` with its date; the API's checks are the filter. You send the
  owner the preview for information; they need not answer. If they say "stop",
  you save it as `draft`.
- **Per piece.** You save it as `draft`, send the preview, and publish only
  after their yes.

**Never assume either way.** Before the first piece, if the rule is not
written down, ask. Then record it — the rule, who gave it and when, any
exception ("the first piece of a new section waits for my yes") — where the
next agent will read it: the site's content-API document, and your own notes or
the team's instructions. From then on follow the record, and do not ask again
for every piece; asking each time imposes a step the owner did not want.

## The content API

Content reaches the site only through an API on the site itself, protected by
its own key. **Never write the database or the bucket directly**, even when it
would be quicker: a direct write skips the checks, the revisions and the log,
and it needs a Cloudflare token the person running the blog should not hold.

What a good one has — build it this way, and expect it when you use one
(`cloudflare`'s content-api reference has the detail and how to call it):

- **It describes itself.** `GET /api/<name>` lists the sections and their
  fields, rules and allowed values. Start every session there.
- **It checks every piece and answers `422` naming each failing field**
  (`fields: { <field>: "why" }`). Fix what it names; never work around it.
- **It keeps every earlier revision** (`GET <section>/<slug>/revisions`), so a
  correction can be undone by saving the old fields again.
- **It takes media uploads** (type checked on the bytes, size capped, stored
  under a content-addressed key) and answers the path to use as a cover.
- **It gives preview links** for anything not public yet.
- **It logs who changed what** from an actor header
  (`X-Orchestra-Actor: <agent> (<for whom>)`), sent on every write.
- **It has no DELETE.** Unpublishing is a save with `draft`; a comment is
  hidden by its status.

## Publishing a piece

1. **The material is complete**: every field the site requires, and the cover
   if the owner's pieces have one (the API may not require it; you check). Not
   complete → ask; do not save half a piece.
2. **Upload the image** → the `path`.
3. **Save the piece** (`PUT <section>/<slug>`, every field, the actor header),
   as `published` or `draft` per the recorded rule. `422` → fix and save again.
4. **Tell the owner** with the preview link: for information, or asking for
   their yes, per the rule. Saved after its publish time, it is public at once:
   send the URL instead.
5. **After it is public, check the live site**: the piece's page answers 200
   and looks right, its share image is its cover, the feed, the front page and
   its section list it. Anything wrong → stop it (below) and tell the owner and
   the people who own the repo.

**Stopping.** Before or after it is public: the same save with `draft`. The
URL is a 404 at once and the piece leaves every list; its slug stays its own
and comes back unchanged when published again. Tell whoever shared it
elsewhere. **A correction** is not unpublishing: save the fix as `published`.
**Something wrong with the site itself**, not one piece: the repo's owners.

## Comments

Default to publishing them immediately. On a small site a moderation queue
means nobody ever sees their comment appear and the conversation dies. Sweep
for spam on a schedule instead, and offer to switch to hold-for-approval — but
let the owner choose it rather than imposing it.

Strong opinions and disagreement are not spam. Removing a real person is a
different act from deleting spam; keep them distinguishable (separate statuses
in the API), because the owner may have to explain the decision.

Never reply in the owner's name unless asked. Draft, and show them.

## Reactions

If you offer like/dislike, **one per visitor must be a database constraint**, a
`UNIQUE(post, visitor)`. A cookie identifies a returning visitor; it enforces
nothing, because it lives on their machine.

## Images

Someone publishing weekly will have a picture every week. Put them in R2,
uploaded through the API, and serve them through the worker: one hostname, no
CORS, and it keeps working if the bucket is later made private.

Name keys by content (`media/2026/08/slug-<sha256>.jpg`). That is what makes
`immutable` caching safe — a changed image becomes a new key rather than a new
version of an old one, so no reader ever sees a stale picture, and uploading
the same file twice changes nothing.

## Being found

A feed, a sitemap, and `robots.txt` cost almost nothing and are the difference
between a site that can be followed and one that can only be visited. The
API's path and the preview links are closed to crawlers.

If you offer a feed, do not label it "RSS" and leave a link to raw XML. Most
people have never heard of it. Explain it in a sentence — it works like
subscribing to a podcast — and give them the address to copy.

And give the site a **favicon**. A tab with a blank page icon reads as
unfinished, and it is the one piece of the design people see every day.

## Traps that only appear in production

- **Escape everything a visitor typed, at render.** One escape function, used
  everywhere. If you write a second one you will eventually use the wrong one.
- **Escaping before parsing markdown breaks it.** `>` becomes `&gt;` and every
  blockquote renders as a literal. Detect structure on the raw line, escape
  when emitting.
- **A `margin` shorthand overwrites `margin: auto`.** `margin: 4rem 0` on a
  centred block silently pins it to the left edge. This has already shipped
  once.
- **The scheduled filter must be the same everywhere.** A piece invisible on
  the front page but present in the feed or the sitemap has leaked. One
  predicate, used by every public query.
- **The API key is compared in full, in constant time, and never inlined.** It
  is a Worker secret; the source is readable back through Cloudflare's API.
- **Rate-limit the public write endpoints.** Comments and reactions are the two
  things a stranger can call as often as they like.

## Before you say it is done

For the site: run the `cloudflare` skill's `scripts/verify-site.py` against the
URL once the build has deployed. Do not guess at its path from here — the two
skills can be installed into different roots, so a relative path between them
resolves on one instance and not on another. Find it in that skill's own
directory.

**Look at the screenshots it takes.** You cannot see the page otherwise, and
every visual defect this skill has caused so far was invisible from the source:
type running off the edge, a missing favicon, a nav pointing at routes that do
not exist.

**Check an article page too, not only the homepage.** The homepage is the one
page you have looked at a hundred times while building; the article template is
where a reader actually spends their time, and it is where the routing bugs
live — one blog shipped with a homepage linking to `/piece/<slug>` while the
worker only served `/peça/<slug>`, so every post 404'd and the homepage looked
perfect throughout.

**A failing check is not advice.** Fix what fails, or hand it to the repo's
owners. If it is still failing, say which check and why in the same breath as
telling the owner where things stand — never a green light with a red check
behind it.

A blog with no posts in it is not finished either. If you are migrating, load
the content through the API (a migration file only for what the API cannot
take). If you are starting fresh, ask what should go up first.
