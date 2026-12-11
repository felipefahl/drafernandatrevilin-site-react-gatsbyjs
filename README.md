# Dra. Fernanda Trevilin

Source of <https://www.drafernandatrevilin.odo.br>.

Plain HTML and CSS in `site/`. No framework, no dependencies, no build step.

- `site/index.html`: the page, including all text
- `site/404.html`: not-found page
- `site/styles.css`: brand colors are the variables at the top

## Preview

```shell
node tools/serve.mjs
```

Then open <http://localhost:4330>.

## Deploy

Netlify publishes `site/` on every push to `master` (see `netlify.toml`).
