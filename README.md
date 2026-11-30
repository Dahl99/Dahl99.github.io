# danieldahl.info

Source for my portfolio site at [danieldahl.info](https://danieldahl.info), hosted on GitHub Pages.

The site is plain HTML and CSS, so there is no build step or dependencies.

| File          | Purpose                                                           |
| ------------- | ----------------------------------------------------------------- |
| `index.html`  | All page content: intro, projects, about, contact                 |
| `styles.css`  | Styling. One Dark colours live as variables at the top            |
| `404.html`    | Shown by GitHub Pages for unknown URLs                            |
| `favicon.svg` | Browser tab icon                                                  |
| `CNAME`       | Tells GitHub Pages which custom domain to serve. Don't delete it  |
| `.nojekyll`   | Skips GitHub's Jekyll processing; files are served as they are    |

## Preview locally

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deploy

Push to `main`. GitHub Pages is set to deploy from the `main` branch, root folder,
and the site updates within a minute or two.
