# heroku-buildpack-typst

A Heroku buildpack that installs the [Typst](https://typst.app/) binary for PDF rendering. Downloads a prebuilt Linux release and adds it to `PATH` at runtime.

## What it does

- Downloads Typst v0.14.2 (prebuilt `x86_64` Linux musl binary) from GitHub releases
- Caches the download so subsequent deploys are faster
- Installs the binary to `vendor/typst/bin/` in your app slug
- Adds it to `PATH` at runtime via `.profile.d`, so any dyno can call `typst`

## Usage

Add the buildpack to your Heroku app:

```bash
heroku buildpacks:add https://github.com/oxfordtogether/heroku-buildpack-typst.git -a your-app-name
```

This can be stacked alongside other buildpacks (e.g. Ruby, Python, Node). To verify it was added:

```bash
heroku buildpacks -a your-app-name
```

## Updating Typst version

The Typst version is pinned in `bin/compile`. To change it, update the `TYPST_VERSION` variable.
