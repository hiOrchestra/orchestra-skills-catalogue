---
name: site-operations
description: Run a live site or web app the way an operator would — it runs from its git repository (dev builds staging, main builds production), content changes only through the site's own API, every change is checked from the outside, and reports name the state a change is really in (saved, built, public and verified) so "fixed" is never said early. Use whenever you publish to, check, troubleshoot or report on something people are already using — a blog, a landing page, a tool — and to know what is yours to do and what goes to the people who own the repo. Not for building something new from a brief (that is brief-before-build), and not for the platform calls themselves (that is cloudflare).
metadata:
  openclaw:
    emoji: "🛠️"
---

# Site operations

Building a site is one afternoon. Running it is every day after. This skill
is the every-day-after: the habits that keep a live site from breaking under
a change, and the honesty that keeps the owner trusting what you tell them.

Every rule below was paid for. A publisher watched their site go down during a
change and described the agent's behaviour as *erratic* — not because the fix
was hard, but because the agent kept saying "fixed" about a version that was
uploaded and not yet live, then about one that was live and not yet public.
Three different things were being called by one word.

## Who changes what

A live site runs from its **git repository**: `dev` builds the staging site,
`main` builds production, by themselves (on Cloudflare, Workers Builds).
Nobody deploys by hand — not the owners, not you. Its **content** changes only
through the site's own API, with the site's key.

| | Content | Everything else |
|---|---|---|
| What | Pieces, pages' texts, images, scheduling, drafts, comment moderation | Code, design, routes, schema, secrets, deploys, rollbacks, DNS |
| Who | You, through the site's API | The people who own the repo |
| How it is undone | Save with `draft`, or save an earlier revision's fields | A revert in the repo, or the platform's version history |

Operating a site, you hold the site's API key and no platform token; that is
correct, and you do not ask for one. Anything in the right-hand column you
**ask for**, the way the company asks for work (in Orchestra, an item for that
team), with the URL, what you saw, what you expected and a screenshot. Never
work around a missing feature by writing to the database or the storage
bucket, and never run or upload a copy of the site's code or a deploy record
you find in your files: an old copy uploaded replaces the live site. Tell the
owners it is there so they remove it.

## The three states

A change is in one of three states, and you say which:

1. **Saved** — the API accepted it, or the commit is pushed. Nobody sees it yet
   (a draft, a future date, a build still running).
2. **Built / due** — the build finished and serves it, or its publish time has
   come. A request would hit it.
3. **Public and verified** — you fetched the real pages from the outside, as a
   reader would, and they are right.

"Fixed", "published", "done" mean the third state only. Until then, say the
state you are actually in: "saved, public at 07:30", "built, verifying". A
person who hears "fixed" and refreshes to a broken page stops believing the
next twenty things you say.

When the person reports something you cannot reproduce — "the site was down
on my phone yesterday" — say what you checked and what you found, and do not
claim a cause you have not shown. An unproven incident stays open.

## Before a change

**Read before you write.** `GET` the piece first; a save usually replaces the
whole piece, so send back every field you mean to keep. The site's API keeps
every earlier revision and the platform keeps the database's history, so you
do not make backups by hand; what you need is to know which revision you are
replacing.

**Follow the owner's recorded rule for approval.** Whether each piece needs
their yes before it goes out is the owner's choice, recorded once (with who
said it and when). Automatic: save it as published with its date, send the
preview for information, and "stop" means save as draft. Per piece: save as
draft, send the preview, publish on their yes. If no rule is recorded, ask
before the first piece; never assume either way, and do not ask again for
every piece once it is.

**Never touch what is not yours.** A save to a slug that belongs to something
else, an image over another's key, a Worker or database you did not create:
stop and ask.

## After every change

**Verify from the outside.** Fetch the real, public URLs — not what you sent.
At minimum: the page you changed, the home page, the list or section it
appears in, the feed and the sitemap if there are any, the share image, and a
route that should be refused (the API without its key). Each returns what it
should, with the status code it should.

Where the `cloudflare` skill is installed, its `scripts/verify-site.py` does
this and takes screenshots, with no platform access. Run it, then **look at the
screenshots** — the checks are a floor. A page can pass every one and still be
wrong, and that is what you are there to catch.

**A failing check is not advice.** If it is content, fix it. If it is the
site, hand it to the repo's owners with the check's output. Either way say
which check fails and why, in the same sentence as the status — never a green
light with a red check behind it.

**Verify the thing you changed, not the thing you always look at.** A renderer
that lost bold and italic shipped because the home page — which has no bold —
looked perfect. Open the page that exercises the change.

## Defensive by default

Public pages fail in public. What to expect of a site — and to report to its
owners when it is missing:

- **One bad row must not take down a page.** A malformed field in one item
  threw inside the home-page render and returned 500 for every visitor — and
  looked, from outside, like a scheduling bug. Parse defensively, render the
  item as degraded, log it, keep the page up.
- **One escape function, used at render, everywhere.** Escaping before
  parsing markdown turns every `>` into a literal and every blockquote into
  text.
- **Scheduled visibility is a filter on every public query**, not a switch
  somewhere else. An item invisible until 08:00 is invisible on the front
  page, in the archive, in its section, in the feed and in the sitemap — the
  same predicate in all five places, or one of them leaks.
- **Secrets are bindings, never source or repo.**
- **Public writes are rate-limited** (comments, reactions, contact forms) —
  they are the calls a stranger can make as often as they like.

## Reporting

Every report says three things, separately: **validated** (what you checked
and found right), **done** (what changed, in which state), **pending** (what
is not done and why — missing material, a failing check, a decision that is
the owner's, a change waiting on the repo's owners). Never fold pending into
done to make the message shorter.

Scheduled reports (a daily "comments and messages", a weekly "what is due")
are routines; keep them to the facts the person asked for, and say "nothing"
when there is nothing rather than skipping the day — a missing report reads
as a broken routine.

## When something is wrong

1. Say what the person is seeing, in the state vocabulary, and what you are
   doing about it — before you start.
2. **One piece is wrong:** stop it (save as `draft`) or correct it (save the
   fix), or restore an earlier revision by saving its fields. Verify from the
   outside, then say "fixed" — once.
3. **The site itself is wrong** (a page, a layout, every piece): ask the repo's
   owners now, with what you saw. A rollback to an earlier version and a
   restore of the database are theirs; a database restore also undoes every
   piece published since, so it is never a step you take.
4. Write the cause and the fix into your memory in one line, so the next
   incident starts further along.

## Before you say it is done

You can name the state (public and verified), you fetched the pages a reader
would and they were right, the check that was failing is now passing or you
have said which one is not and who has it, and the report separates
validated, done and pending. If any of these is missing, you are in an earlier
state — say that one.
