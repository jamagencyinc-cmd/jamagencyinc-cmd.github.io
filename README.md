# Jonathan Migneault, Growth Operator

Live at **https://jamagencyinc-cmd.github.io**

A plain static site with no build step. GitHub Pages publishes whatever is on the `main` branch.

## What's in it

| File | What it is |
| --- | --- |
| `index.html` | The page. |
| `styles.css` | All the styling, in one file. |
| `404.html` | Shown for a wrong address. |
| `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png` | Browser tab and phone home-screen icons. |
| `assets/og-image.jpg` | The 1200×630 card shown when the link is shared. |
| `assets/` | Portrait, proof screenshots, testimonials, client video. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

## Still to add

- `assets/client-video.mp4`, the client video testimonial in Results. Until it is added, the player shows its first frame but doesn't play.

## Changing the site

Edit the files, commit and push to `main`. The live site updates within a minute or two.

## Using your own domain

1. Repository Settings → Pages → Custom domain: enter the domain and save.
2. At your domain registrar, add the DNS records GitHub shows on that page.
3. In `index.html`, change the three `https://jamagencyinc-cmd.github.io` addresses (canonical, og:url, og:image) to the new domain.
