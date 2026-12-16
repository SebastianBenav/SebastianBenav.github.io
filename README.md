# SebastianBenav.github.io

# Jekyll security blog

## Deploy
1. Create a public repo named `YOURUSERNAME.github.io`.
2. Upload the contents of this folder to the repo root.
3. In Settings > Pages, choose "Deploy from a branch", then `main` and `/ (root)`.
4. Edit `_config.yml` (title, author, url).

## Write a post
Add `_posts/YYYY-MM-DD-title.md` with `title`, `severity` (critical, high, medium, low, info) and `tags`.

## Preview locally (needs Ruby)
    bundle install
    bundle exec jekyll serve
