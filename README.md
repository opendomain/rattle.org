# rattle.org

Source for [rattle.org](https://rattle.org), a community site inviting people to join an
open source foundation around [Rattle](https://github.com/anthropics/rattle).

Built with Jekyll for GitHub Pages, using the
[Hacker theme](https://github.com/pages-themes/hacker) as a remote theme.

## Files

| File | Purpose |
|---|---|
| `_config.yml` | Site title, theme, navigation, links |
| `_layouts/default.html` | Hacker theme layout, with navigation and footer added |
| `_includes/head-custom.html` | Small CSS additions (nav, footer, buttons) |
| `index.md` | Home page and invitation |
| `language.md` | Rattle overview, from the project docs |
| `ai.md` | Why Rattle matters for AI |
| `domain.md` | How rattle.org came from the OpenDomain project |
| `join.md` | How to join and contact |
| `CNAME` | Custom domain (`rattle.org`) |

## Publish on GitHub Pages

1. Create a repository under `opendomain` (for example `opendomain/rattle.org`) and push
   these files to the `main` branch.
2. In the repository, go to **Settings > Pages**, set **Source** to *Deploy from a branch*,
   and pick `main` and `/ (root)`.
3. Under **Custom domain**, enter `rattle.org` (the `CNAME` file sets this too), and turn on
   **Enforce HTTPS** once the certificate is issued.
4. At your DNS provider, point the apex domain at GitHub Pages:

   | Type | Name | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | AAAA | @ | 2606:50c0:8000::153 |
   | AAAA | @ | 2606:50c0:8001::153 |
   | AAAA | @ | 2606:50c0:8002::153 |
   | AAAA | @ | 2606:50c0:8003::153 |
   | CNAME | www | opendomain.github.io |

   Optionally, verify the domain under your GitHub account's **Settings > Pages** to
   protect it from takeover.

## Preview locally

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
