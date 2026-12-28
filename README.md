# Kothar Home

The Home extension for [Kothar](https://github.com/billwang7599/kothar), a desktop app for running coding agents.

The main chat beside your spaces: your assistant for general questions and personal tasks. It can list, read and message every space, and make new ones.

## This repo is no longer used

Home is part of Kothar itself and always on, so there's nothing to install.
Its code lives in [Kothar's own repo](https://github.com/billwang7599/kothar/tree/main/extensions/home) now. This is the older version that was installed from the Marketplace.

## Working on it

You need Node 26 or later.

```sh
npm install
npm run kothar      # fetches Kothar's source at the ref in .kothar-ref into ./kothar (or set KOTHAR_DIR)
npm run typecheck   # against Kothar's extension API
npm test            # on Kothar's own core and its fake engine; no real models
npm run build       # bundles src/ into main.mjs
npm run check       # checks main.mjs and manifest.json with Kothar's own checks
```

The tests start Kothar's core with this extension, as Kothar runs it. They never call a real model or engine.

To try a change in Kothar, build it, copy `manifest.json` and `main.mjs` into `<Kothar's folder>/community/home/`,
and restart Kothar.

## Releases

Bump `version` in `manifest.json`, then push a tag of the same version (`v1.2.0` for `1.2.0`). The release workflow
typechecks, tests, builds and checks, then publishes `manifest.json` and `main.mjs` as the release's assets, the
Marketplace's release format. Kothar offers the new version as an update; it never checks GitHub on its own.

## License

MIT. Kothar itself is under its own license.
