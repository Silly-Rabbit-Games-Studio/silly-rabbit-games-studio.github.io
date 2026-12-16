# Silly Rabbit Gaming website

The source of https://silly-rabbit-games-studio.github.io, the home of Silly Rabbit Gaming: our projects, dev blog and community links.

It is a plain [Jekyll](https://jekyllrb.com/) site. GitHub Pages builds it by itself every time something is committed to `main`, so there is nothing to install to keep it running.

## What is where

| Path | What it is |
|---|---|
| `_posts/` | Blog posts, one Markdown file each, named `YYYY-MM-DD-slug.md` |
| `_drafts/TEMPLATE.md` | Copy this to start a new post |
| `index.html` | Home page |
| `our-projects.md`, `veloria.md`, `about-the-studio.md`, `community.html`, `privacy-policy.md` | The other pages |
| `blog/index.html` | The blog list |
| `_layouts/`, `_includes/` | Page templates, header, footer, sidebar |
| `assets/css/site.css` | All the styling (gold, cream and navy; Fredoka and Nunito) |
| `assets/fonts/` | The Fredoka and Nunito font files (SIL Open Font License) |
| `assets/images/` | Images and the rabbit logo |
| `_config.yml` | Site title, menu, social links and plugins |

The menu is the `nav:` list in `_config.yml`. The links in the top bar are `social_links:` in the same file.

## Writing a blog post

See [docs/WRITING-A-POST.md](docs/WRITING-A-POST.md). It can be done entirely in the GitHub website.

## Previewing on your own computer (optional)

With Ruby installed:

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000. Or with Docker:

```
docker run --rm -p 4000:4000 -v "$PWD:/srv/site" -w /srv/site ruby:3.3 bash -c "bundle install && bundle exec jekyll serve --host 0.0.0.0"
```

## Extras the site makes automatically

- RSS feed at `/blog/feed.xml` (jekyll-feed)
- `sitemap.xml` (jekyll-sitemap)
- Page titles, descriptions and social preview cards (jekyll-seo-tag)
- Redirects from old post addresses (jekyll-redirect-from)
