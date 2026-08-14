# shashank.tech

The personal site of Shashank Mehndiratta, live at **[shashank.tech](https://shashank.tech)**.

A single self-contained page. Raw WebGL, no framework, no build step, no dependencies, and no
network requests to anyone else. The fonts are served from this repository, so opening the site
contacts nothing but the site.

## What is here

| File | What it is |
|---|---|
| `index.html` | The whole site: markup, styles, shaders, and scroll engine in one file |
| `terms.html` · `privacy.html` | Static legal pages, no script |
| `assets/fonts/` | Inter, Inter Tight, JetBrains Mono, self-hosted |
| `assets/og.jpg` | The share card, a capture of the site's own first viewport |

## Running it

No install and no build. Serve the folder over HTTP so the fonts resolve:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Opening `index.html` straight off the filesystem works too,
though some browsers will decline to load the fonts.

## Licence

Copyright 2026 Shashank Mehndiratta. All rights reserved. The composition, shaders, motion, design,
and copy are original work, published to be read rather than reused. See `LICENSE.txt`, and write to
iamshank99@gmail.com if you want to use any part of it.
