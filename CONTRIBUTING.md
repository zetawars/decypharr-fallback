# Contributing

Thanks for helping. This is a small project kept deliberately simple: one Python file, standard library only, no dependencies. Please keep it that way.

## Reporting a problem

Open an issue with the bug report form. The most useful things to include:

- Versions of decypharr-fallback, Decypharr, qBittorrent and the *arr.
- What you expected and what happened.
- The decypharr-fallback log lines around the problem (`LOG_LEVEL=DEBUG` gives more). Remove hashes or names you don't want public.

## Changing code

1. Fork, branch from `main`.
2. Make the change. Add or update a test in `tests/test_fallback.py`: the tests run the real service between a fake Decypharr and a fake qBittorrent, so most behaviour can be tested there.
3. Run the checks:

   ```
   python -m unittest discover -s tests -v
   ruff check .
   ```

   Python 3.11 or newer. [Ruff](https://docs.astral.sh/ruff/) is only needed for the lint step.
4. Add a line under **Unreleased** in `CHANGELOG.md` if users would notice the change.
5. Open a pull request. CI runs the same checks and builds the Docker image.

To try it against a real setup, build the image (`docker build -t decypharr-fallback .`) and point one *arr's Decypharr download client at it.

## Releases

Maintainer only: move the **Unreleased** entries in `CHANGELOG.md` under a new version, then push a tag such as `v1.1.0`. The release workflow runs the tests and publishes multi-arch images to `ghcr.io/zetawars/decypharr-fallback`.
