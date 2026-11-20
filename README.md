# champaignengineering

Dev site for Champaign Engineering & Sales, LLC, built with the
[Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes) remote theme
(from `mmistakes/mm-github-pages-starter`).

Live dev URL: https://pspowell.github.io/champaignengineering/

- Pages: `index.md` (Home, splash layout), `_pages/services.md`, `_pages/about.md`, `_pages/contact.md`
- Top nav: `_data/navigation.yml`
- `baseurl: /champaignengineering` in `_config.yml` -- use `relative_url` for internal links
- `_includes/head/custom.html` adds `noindex` -- remove when going to production

## Going to production (champaignengineering.com)

1. Copy the hero image into `assets/images/office.jpg` and point `index.md` at it.
2. Set `url: "https://www.champaignengineering.com"` and `baseurl: ""`.
3. Remove the `noindex` meta tag.
4. Add a `CNAME` file and update DNS (or deploy the built site to the existing host).
