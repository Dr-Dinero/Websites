# Websites

Demo and live websites built by Claude for Isaias Poche.

## Where things are

- `scrollcraft/builds/<site-name>/`: one folder per site. Each holds the page
  (`index.html`), its assets, and `BRIEF.md` (what the site is for and why it
  looks the way it does).
- `scrollcraft/FINGERPRINTS.md`: one row per finished site, so no two sites
  end up looking alike.
- `.claude/skills/scroll-craft/`: the build method. It's a copy of
  [nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)
  (MIT licence, v0.3.1), so it loads automatically in every Claude session
  opened on this repo.

## How a site gets made

Brief, then plan, then assets, then build, then a screenshot check on desktop,
phone and reduced motion. The details are in
`.claude/skills/scroll-craft/SKILL.md`.

Assets come from your own photos or free stock images for now. AI image and
video generation (kie.ai) can be added later by putting `KIE_AI_API_KEY` in a
`.env` file (see `.env.example`). Never commit `.env`.

## Looking at a site locally

```bash
node .claude/skills/scroll-craft/scripts/serve.mjs --root scrollcraft/builds/<site-name> --port 4500
```

Then open http://localhost:4500.
