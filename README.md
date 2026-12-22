# My Personal Website/Blog

[dzx.cz](https://dzx.cz) is built with [Hugo](https://gohugo.io/) and hosted on [Cloudflare Pages](https://pages.cloudflare.com/).

## Local development

Install the Hugo and Dart Sass versions in `mise.toml` with [mise](https://mise.jdx.dev/).

```fish
mise trust
mise install hugo aqua:sass/dart-sass
mise exec -- make dev
```

Open [localhost:1313](http://localhost:1313/). Restart the server after changing Hugo versions.

## Cloudflare Pages

Pages builds the site from Git. Keep `HUGO_VERSION` in the preview and production build settings in sync with `mise.toml`.

To check deployments with the Cloudflare CLI, run `cf pages deployments list --project-name dzxcz`. To preview a request to rebuild the remote `main` branch, run the following command. Remove `--dry-run` to trigger the build.

```fish
cf pages deployments create dzxcz --branch main --dry-run
```
