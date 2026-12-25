# recordings

Pages that read the designs of tunnel49's repositories aloud. Each one is a single file with the sound inside, and
opens at `https://tunnel49.github.io/recordings/<repository>-<issue>.html`.

- `.github/workflows/pages.yaml` makes a page when it is asked to with a `repository_dispatch`, and publishes the site.
  [Loom's spec](https://github.com/tunnel49/loom/blob/main/openspec/specs/design-site/spec.md) says what it does.
- The pages are kept as the files of the release `pages`, so no recording takes a commit. `site/` holds the first page,
  which was made by hand.
- The repository, its site and its logs are public: no secrets or private data.
