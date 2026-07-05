# Requiem by Night — Website

The public site for Requiem by Night, built with [Eleventy](https://www.11ty.dev/) and hosted on GitHub Pages.

## For staff: how to edit a page (no coding needed)

1. Every page is a plain text file ending in `.md` inside `src/`. Find the page you want (e.g. `src/denizens/vampire.md`).
2. Open it, edit the text (it's just Markdown — `**bold**`, `## headings`, `- lists`), and save.
3. Commit and push to `main`. The site rebuilds and redeploys automatically in about a minute (see `.github/workflows/deploy.yml`).

You do **not** need to touch anything in `_includes/`, `assets/`, or `.eleventy.js` to edit page content.

## Adding a brand-new page

1. Copy an existing `.md` file in the same section as a starting template (e.g. copy `src/denizens/vampire.md` to `src/denizens/newsplat.md`).
2. Update the frontmatter at the top (between the `---` lines): `title`, `designation`, `eyebrow`.
3. Write your content below the frontmatter in Markdown.
4. Add a link to it in the navigation: edit `src/_includes/layouts/base.njk` and add an `<a href="...">` line in the relevant `nav-group`.

## Running the site locally (optional, for previewing before you push)

```
npm install
npm start
```

This serves the site at `http://localhost:8080` and rebuilds live as you edit files.

To just build the static output (into `_site/`) without serving it:

```
npm run build
```

## Connecting the custom domain

1. In your domain registrar, add a `CNAME` record pointing `www` (or your chosen subdomain) at `<your-github-username>.github.io`.
2. In this repo's root, create a file named `CNAME` (no extension) containing just your domain, e.g.:
   ```
   requiembynight.com
   ```
3. In the repo's GitHub Settings → Pages, set the custom domain and enable "Enforce HTTPS."

## Known open items (see also the in-page callout boxes marked "A note for staff")

- **Cathayan → Hellion:** the site uses "Hellion" for the Hungry Dead splat per Kai's direction, following the newer Hellion Stat Info doc (Ego/Shadow, Thousand Hells). Older docs (World Bible, Character Creation Guide, Factions doc) describe an overlapping concept under the name "Cathayan" with a different mechanical system (five Dharmas: Devil-Tiger, Crane, Shadowsong, Dragon, Living Earth) and a distinct history tying Cathayans to building the God-Machine. Worth a pass to decide how much of that older history carries over.
- **Faction list conflict:** two versions exist across source docs. This site uses Veil Keepers / Ashen Court / Sovereign Club / Searu Institute / Circle of Bone and Ivy (the more detailed doc). An older draft used Thorned Circle / God Machine Guild / Lost Mirror instead of the last three.
- **Timeline date discrepancies:** a few dates (e.g. Basilica Purgatory's founding year) differ slightly between source docs. The site currently follows the World Bible's dates.
- **Naming collision:** the city is now "Basilica Purgatory" and there's also a separate "Isle of Purgatory" nearby. Both names are intentional per Kai's direction, but worth double-checking this doesn't confuse new players.

## Content not on this public site (by design)

Discord server structure, Storyteller Operations Guide, event calendar internals, staff roster, and all "⚠ Storyteller Eyes Only" sections from the World Bible. These live in Discord / internal docs only.
