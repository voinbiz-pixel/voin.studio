# Voin.Studio v4

## New in v4
- New home hero. The Voin mark pops in, becomes a pill with the name, and the pill grows into a full-screen rounded card over the moving sunset gradient. The name flies into the header logo, and your portrait draws itself in ink dots on a honeycomb grid.
- New file: hero-portrait.jpg (the processed black and white portrait the dots are drawn from). To change the portrait, replace this file with another photo on a plain light background.
- Only index.html and hero-portrait.jpg changed since v3. site.css and site.js are the same, so the ?v=3 cache numbers stay.

# v3 notes

Drop these files into the repo root, replacing what is there.

## What changed from v2
- Page changes: the slow sunset wash is replaced by a quick focus pull (about half a second out, a little longer in). The header stays in place and the nav highlight slides to the page you opened.
- Home: copy is now website design, logos and branding (films removed). New "What I do" scene between the project tiles and the ending. Each tile opens its own project page.
- Stuff: each card opens its project page.
- New pages: madison-and-park.html, greenwich-and-delancey.html, lox-new-york.html, rinne.html, voin-typeface.html.
- Canonical links, sitemap and robots.txt now use www.voin.studio, the address the site serves from.

## Adding real images to a project page
Each picture slot is a `<figure class="shot ...">`. Put an `<img src="..." alt="...">` as its first child and it fills the frame. Edit the `<figcaption>` text to caption it, or delete the figcaption.

## Delete from the repo (no longer used)
gsap.min.js, me.html, work-*.html, shot-*.webp

## Cache
site.css and site.js are cached forever by vercel.json. This build uses `?v=3`. When you change either file, bump the number in every HTML file.
