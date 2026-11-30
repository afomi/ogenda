# Ogenda

The open pattern for publishing public meeting agendas, at [ogenda.app](https://ogenda.app).

Ogenda's app features (meetings, typed agendas, votes, entities, bills, municipal codes and agenda ingest) now live in the [Public Registry](https://registry.jurisdictional.org).
This site keeps Ogenda's design and explains the pattern, so any body or tool can follow it.
The original Elixir app is archived at [afomi/ogenda-elixir](https://github.com/afomi/ogenda-elixir).

Built from [jekyll-with-tailwind](https://github.com/afomi/jekyll-with-tailwind) (Jekyll, Tailwind CSS 4), the same way as [neighborshed.app](https://neighborshed.app).

## Run it

```sh
npm ci
bundle install
bundle exec jekyll serve --livereload
```

`_plugins/tailwind.rb` builds `assets/css/main.css` on every Jekyll build.

## Deploy

Pushing to `main` deploys to GitHub Pages (`.github/workflows/deploy-github-pages.yml`), served at `ogenda.app` (`CNAME`).

## Design

See [DESIGN.md](DESIGN.md).
Industrial and utilitarian with editorial touches: warm paper surfaces, navy ink, one teal accent, flat cards with a 1px border.

## License

MIT. See [LICENSE](LICENSE).
