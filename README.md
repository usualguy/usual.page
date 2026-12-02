# usual.page

The front page of [usual.page](https://usual.page): a list of everything
published under the domain, open sites first, then the ones behind the login
(marked with a key). Two files, no build step, no dependencies — `index.html`
is the entire site.

**Keep the list in step with the edge.** A new site in `usualguy/edge`'s
Caddyfile, or one removed, means an edit here: open sites are the ones
outside `behind.usual.page`; the rest say who may log in (Authelia's
`access_control`: `friends` for one factor + listeners, `admins` for two).

| File | What it is |
|---|---|
| `index.html` | The page. A header table, `WHAT'S HERE/` with a blinking cursor, the list of sites, a footer. |
| `CNAME` | The custom domain. GitHub Pages reads it at the published root and serves the site for that host. |

## Serving it

Settings → Pages → Source: branch `main`, folder `/`. The `CNAME` above fills
in the custom domain by itself; the DNS records go in at the registrar, and
GitHub's own Pages settings page lists the values once the domain is entered.

## The CSS

The page carries its stylesheets inline rather than linking them, so it owes
the network nothing but the webfont. They come from
[the-monospace-web](https://github.com/usualguy/the-monospace-web), a fork of
[Oskar Wickström's design](https://github.com/owickstrom/the-monospace-web),
concatenated in load order — `reset.css`, `index.css`, `tokens.css`,
`a11y.css` — with `index.css`'s `@import` of the webfont hoisted to the top of
the `<style>`, the only place a browser still honours it. The upstream MIT
notice sits above them, because inlining the code is redistributing it.

**This is a snapshot.** Editing a stylesheet in that repository does not reach
this page; the CSS here has to be re-inlined by hand.

## The grid

Everything sits on whole multiples of the 1.20rem line unit, and the two hero
columns are whole numbers of character cells. `tools/check-grid.js` in the
design-system repository measures this and reports every element that drifts —
worth re-running against this file after any change to it.
