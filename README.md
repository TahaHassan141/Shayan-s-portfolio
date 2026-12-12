# Portfolio

A single-file portfolio site: light theme, greyscale with an orange accent, no build step.

## Edit the content

Everything visible on the site lives in the `CONTENT` object near the bottom of `index.html`:

- name, role, city, time zone, email and links
- projects, where a project with the full case-study fields gets its own case-study page
- experience, toolbox, about text and archive

All current text is **sample content**. Replace it with your own real work before sharing the link.

## Pages

Routing uses `#hash` links, so it works on any static host:

`#home` · `#work` · `#case-<slug>` · `#about` · `#contact`

## Intro loader

On first load the site counts from 1 to 100%, writing each step in a different language (about 4 seconds). The languages are the `NAT` and `LAT` lists in the small script right after `<body>`. Visitors who turn on reduced motion skip it.

## Colours

The colours are CSS variables at the top of the file. The orange accent is `--or`.

## Deploy

GitHub Pages: Settings → Pages → Deploy from branch → `main` / root.
