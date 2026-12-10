# Amirhossein Azizi's personal website

Content is based on the canonical applicant profile and the supplied CV. Research in preparation is deliberately presented under Research, not as published work. No personal portrait was supplied, so the homepage is text-only.

## Edit content

- `_pages/about.md`: biography and contact details
- `_pages/research.md`: academic research
- `_pages/industry.md`: professional experience at AVASIM
- `_pages/projects.md`: selected projects
- `_pages/teaching.md`: teaching assistant experience
- `_data/cv.yml`: web CV
- `_data/socials.yml`: social links
- `_config.yml`: identity, domain, and feature settings

The CV is web-only; no personal CV PDF is included or linked. Upstream demo collections and unused pages are excluded from the build, but retained in the repository.

`assets/css/main.scss` overrides the theme's stylesheet entry point to set a dark electric-blue light-mode accent (`#0047ab`) and a deep-green dark-mode accent (`#23875b`). Other theme styles remain imported from the gem. The override is tracked in `.al-folio-overrides.yml`.

## Local preview

```bash
bundle install --path vendor/bundle
bundle exec jekyll serve --host 127.0.0.1 --port 4000
```

Open <http://127.0.0.1:4000/>. Stop with Ctrl+C. If changing `_config.yml`, restart the server.

The starter's `/al-folio` base URL is intentionally replaced by an empty base URL: this personal site is hosted at the root of `amirhosse-in.github.io`. Do not pass `--baseurl /al-folio` for this site.

## Publish later

No remote deployment is performed by local setup. Push to your own `amirhosse-in/amirhosse-in.github.io` repository when ready. The included Deploy site workflow builds Jekyll and publishes to `gh-pages`; select that branch and `/ (root)` under Settings → Pages.
