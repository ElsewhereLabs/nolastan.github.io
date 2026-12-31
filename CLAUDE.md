# stanfordr.com

Stan's portfolio. Plain HTML with no build step, served by GitHub Pages: merging to `main` publishes it. `stanfordrosenthal.com` redirects here.

| Path | Page |
| --- | --- |
| `index.html` | Bio, work, writing, projects |
| `podcast/index.html` | Podcast guest page |
| `wishlist/index.html` | Wishlist |
| `images/work/` | Work screenshots: a full image and a `-thumb` version of each |

- **Each page carries its own CSS.** The color tokens and fonts (Lora, DM Mono) are repeated in all three, so change them in all three.
- **Both color schemes.** Use the tokens in `:root` and check pages in light and dark. Phones matter as much as desktop.
- **Don't edit between `<!-- substack:start -->` and `<!-- substack:end -->`.** A daily job (`scripts/update_substack.py`) rewrites that list. To hide a post, add its slug to `EXCLUDED_SLUGS` in the script.
- **Every page loads the same Fathom script.** Copy it into any new page.
- **The bio and work history are facts about a real person.** Don't invent or embellish them; ask Stan.
