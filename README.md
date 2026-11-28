My presentation card, served at https://jvanecek.dev.

## Local build

```bash
docker run --rm -v "$PWD":/site -w /site -p 4000:4000 ruby:3.3 \
  sh -c "bundle install && bundle exec jekyll serve --host 0.0.0.0"
```

Then open http://localhost:4000.
