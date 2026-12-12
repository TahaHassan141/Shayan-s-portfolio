# Portfolio

A single-file portfolio site: light theme, greyscale with an orange accent, no build step.

## Edit the content

Everything visible on the site lives in the `CONTENT` object near the bottom of `index.html`:

- name, role, city, time zone, email and links
- projects, where a project with the full case-study fields gets its own case-study page
- experience, toolbox, about text, writing and archive

All current text is **sample content**. Replace it with your own real work before sharing the link.

## Pages

Routing uses `#hash` links, so it works on any static host:

`#home` · `#work` · `#case-<slug>` · `#about` · `#writing` · `#contact`

## Colours

The colours are CSS variables at the top of the file. The orange accent is `--or`.

## Deploy

GitHub Pages: Settings → Pages → Deploy from branch → `main` / root.
