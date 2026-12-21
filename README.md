# orchestra-skills-catalogue

First-party catalogue of OpenClaw **skills** for Orchestra — the place where we
(admins) grow a library of agent capabilities and install them, per-instance,
from GitHub. Mirrors the `orchestra-jobs-catalogue` pattern.

A "skill" teaches an agent how to use a tool or external API via a `SKILL.md`
(YAML frontmatter + markdown instructions). The agent follows it and runs the
needed `exec curl` / commands. Progressive disclosure: only each skill's
name+description sits in context; the body loads when triggered.

## Structure

```
catalog.json                 # index of every skill (slug, description, requires.env, path)
skills/
  <slug>/SKILL.md            # the skill itself
```

`catalog.json` entry:

```json
{
  "slug": "coingecko",
  "name": "CoinGecko",
  "description": "Live crypto prices & market data.",
  "category": "data",
  "path": "skills/coingecko/SKILL.md",
  "version": "0.2.1",
  "requires": { "env": ["COINGECKO_API_KEY"] },
  "secrets": { "COINGECKO_API_KEY": { "kind": "secret", "hosts": ["api.coingecko.com", "pro-api.coingecko.com"], "label": { "en": "CoinGecko API key", "es": "…" }, "where": { "en": "…", "es": "…" } } }
}
```

## Adding a skill

1. Create `skills/<slug>/SKILL.md` (frontmatter `name`, `version`, `description`,
   `metadata.openclaw.requires.env` for any keys it needs, and one
   `metadata.orchestra.secrets` entry per key — see "Secrets").
2. Add an entry to `catalog.json`.
3. Open a PR. Once merged, it's installable on any instance.

## Installing onto an instance (admin)

Instances read this catalogue from **`main`** (staging instances too), through
the backend's broker; a change on `dev` reaches no instance until it is merged.

In the portal, an admin installs a skill from Skills › the catalogue, choosing
who it reaches (everyone, or one agent). The instance records what it installed
(the version), so when `main` carries a newer `version` the skill shows
"Update available", with the changelog entries since the installed one and a
diff of the SKILL.md and its files; **Update** rewrites the SKILL.md and every
file in `files` in place, keeps who it reaches, and removes files the new
version dropped. The catalogue is cached for a minute.

A skill copied in by hand (below) has no install record, so it never shows an
update: install it once more from the catalogue (`POST /api/skills/catalogue/install`
with its slug, the call behind the portal's install) to put it under the update
path. That install overwrites the SKILL.md and the declared files but removes
nothing, so delete files an older version had that the new one dropped.

Quick manual install (an instance without the portal action) — have an agent
on the target instance run:

```bash
exec sh -c 'mkdir -p ~/.openclaw/workspace/skills/coingecko && \
  curl -fsSL https://raw.githubusercontent.com/hiOrchestra/orchestra-skills-catalogue/main/skills/coingecko/SKILL.md \
  -o ~/.openclaw/workspace/skills/coingecko/SKILL.md && echo installed'
```

Then add any required key in the instance's secret store (the Skills page, or
the agent asks with the secure prompt), and the skill triggers on matching prompts.

## Secrets

Skills never contain secrets, and a person never types one into a chat. A key
lives in the tenant instance's **secret store** (the gateway's, one per
instance), entered through the masked prompt — by the agent when it needs it,
or on the Skills page. A skill process never sees the plaintext: it gets a
sealed sentinel in its environment, and the gateway's egress proxy swaps the
real value in only for requests to the hosts the key is bound to.

So a skill declares, per key, the contract the platform needs to store it
correctly and to explain it to the person:

```yaml
metadata:
  openclaw:
    requires:
      env: [SERVICE_API_KEY]          # bare names — the gateway gates on these
  orchestra:
    secrets:
      SERVICE_API_KEY:
        kind: secret                  # secret (default for *_TOKEN/*_KEY/*_SECRET/*_PASSWORD) | env
        hosts: [api.service.com]      # the ONLY hosts the value may reach (secret kind)
        label: { en: "Service API key", es: "Clave de API de Service" }
        where: { en: "Where to get it.", es: "Dónde conseguirla." }
```

**A key the skill can work without** — a token needed only to set something
up, not to run it day to day — is declared in `metadata.orchestra.secrets`
with `optional: true` and a `why:` saying when it is needed, and is left
**out** of `requires.env`:

```yaml
metadata:
  orchestra:
    secrets:
      CLOUDFLARE_API_TOKEN:
        kind: secret
        optional: true                # not in requires.env: the skill loads without it
        hosts: [api.cloudflare.com]
        label: { en: "…", es: "…" }
        where: { en: "…", es: "…" }
        why: "Only to set a site up; a running site needs none."
```

The gateway gates on `requires.env` and the Skills page shows every key there
as missing until it is set, so a setup-only key listed there blocks the skill
and invites someone to add back a key that was removed on purpose. The contract
still tells the store how to seal the key (kind, hosts) on the day it is
needed. `check-schema.py` fails a contract that is neither in `requires.env`
nor `optional: true`, and one that is both.

`kind: env` is a plain variable the process can read (an id, a URL, a
username — or a real credential when the skill genuinely cannot send it
through an HTTP header to a fixed host: HTTP Basic auth base64-encodes it,
so `wordpress`'s app password is `env`, with a `why:`). Say why in `why:`;
`check-schema.py` requires a `secret` to name at least one host and every
key in `requires.env` to have an entry. Names carry no `USR_` prefix any
more (the prefix marked the old `config.env` path, retired 2026-09-16).

## What a skill requires

A requirement is true in exactly one place, the SKILL.md frontmatter, and
`catalog.json` copies it so the index can be read alone — `check-schema.py`
fails when the two disagree.

```yaml
metadata:
  openclaw:
    requires:
      env: [SERVICE_API_KEY]          # the gateway gates on these
  orchestra:
    requires:
      skills: [cloudflare]            # another catalogue skill this one builds on
      integrations: [gmail]           # Composio toolkit slugs — a bundle cannot be
                                      # hired until the tenant has connected them
```

Bundled agents (orchestra-agents-catalogue) never repeat any of this: what a
bundle needs from the person is derived from its skills at read time.
