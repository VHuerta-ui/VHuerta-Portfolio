# GitHub Pages Jekyll Site

This repository contains a complete Jekyll website ready to publish with GitHub Pages.

## What is included

- Jekyll scaffold site
- `github-pages` gem in the Gemfile
- Supported GitHub Pages theme: `jekyll-theme-cayman`
- Six content pages, meeting the requirement of at least five pages
- Blog post example
- Basic navigation
- GitHub Pages compatible configuration

## How to use

1. Create a GitHub repository. For a personal site, name it `YOUR-USERNAME.github.io`; for a project site, any repository name is fine.
2. Upload or push all files from this repository.
3. In GitHub, go to **Settings > Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder.
6. Save and wait a few minutes.
7. Visit your GitHub Pages URL.

## Preview locally

Install Ruby and Bundler first, then run:

```bash
bundle install
bundle exec jekyll serve
```

Open:

```text
http://localhost:4000
```

If this is a project site rather than a `username.github.io` site, update `baseurl` in `_config.yml` to your repository name, for example:

```yaml
baseurl: "/my-repository-name"
```
