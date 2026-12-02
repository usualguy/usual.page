# usual.page

The front page of [usual.page](https://usual.page): the header, and under it a
grid of everything published under the domain. A key in a tile's corner marks a
site behind the login for friends, a lock one for admins only. No build step,
no dependencies.

| Path | What it is |
|---|---|
| `public/index.html` | The page. |
| `public/style.css` | Its styles: The Monospace Web (reset, index, tokens, a11y) concatenated, then this page's own rules at the end. |
| `public/fonts/` | JetBrains Mono, self-hosted (SIL OFL 1.1), latin + cyrillic. |
| `bin/publish` | Copies `public/` to the VM. |

## Serving it

From the Oracle VM, like sport.usual.page: `usualguy/edge` serves
`usual.page` from `/opt/usual-page/public`, mounted read-only into Caddy. The
record is proxied by Cloudflare and Caddy answers it for Cloudflare alone, with
a CSP that allows this host's own files only. (Until 2026-12-02 it was a
Cloudflare Worker uploaded by hand; nothing in this repository deployed it.)

```sh
bin/publish     # see the top of the script for the one-time setup on the VM
```

Cloudflare may keep the old copy for up to 5 minutes.

## Keep the list in step with the edge

A new site in `usualguy/edge`'s Caddyfile, or one removed, means an edit here:
a tile in `index.html` and a `.t-<name>` rule for its size in `style.css`;
sites under `behind.usual.page` get the key, or the lock if Authelia lets only
`admins` in.

## The CSS

The base stylesheets come from
[the-monospace-web](https://github.com/usualguy/the-monospace-web), a fork of
[Oskar Wickström's design](https://github.com/owickstrom/the-monospace-web),
concatenated in load order. The upstream MIT notice sits at the top of
`style.css`, because copying the code is redistributing it. **This is a
snapshot**: editing a stylesheet in that repository does not reach this page.
`index.css`'s `@import` of a webfont is removed; `fonts/fonts.css` serves the
font from here.

Everything sits on whole multiples of the 1.20rem line unit;
`tools/check-grid.js` in the design-system repository measures it.
