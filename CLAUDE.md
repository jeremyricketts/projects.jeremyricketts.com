# CLAUDE.md — projects.jeremyricketts.com

Static site served by GitHub Pages (custom domain in `CNAME`). Each project lives in its own
top-level folder and is served at `https://projects.jeremyricketts.com/<folder>/`.
Every folder must be ready to serve as-is: commit the built output (for example, `2sv-prototype/`
is a Vite app built with `base: '/2sv-prototype/'`).

## Keep the index up to date (always)

`index.html` at the repo root is the project directory: one card per project, inside the
`<ul class="grid">` list. **Whenever you add, remove, rename or substantially change a project
folder, update `index.html` in the same change.** That means:

- **New project:** add a card. Copy an existing `<li>` and set the `href` (`/<folder>/`), the title,
  a one-sentence description, two or three tags, an `--accent` color, and a simple inline SVG icon.
  Put the newest project first.
- **Removed or renamed project:** delete or fix its card so that no link breaks.
- **Changed project:** update the card's title or description if they no longer fit.

Before you finish, check that every top-level project folder has a card and every card's `href`
points to a folder that exists.
