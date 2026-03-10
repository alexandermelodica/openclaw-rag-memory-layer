# Release Guide

This package is safe to distribute because it contains only plugin code and
metadata:
- `index.ts`
- `openclaw.plugin.json`
- `package.json`
- `README.md`
- `LICENSE`

It does not contain workspace data, memory indexes, configs, env files, or
runtime state.

## 1. Verify

Run:

```bash
npm run check
```

## 2. Build Tarball

Run:

```bash
npm run pack:plugin
```

Expected output:

```bash
openclaw-rag-memory-layer-0.1.0.tgz
```

## 3. Publish GitHub Release

Recommended flow:
- create a git tag like `v0.1.0`
- push the tag
- create a GitHub release from that tag
- attach the `.tgz` file to the release

Users can then install from the downloaded archive:

```bash
openclaw plugins install ./openclaw-rag-memory-layer-0.1.0.tgz
```

## 4. Publish To npm

If you want one-command install support:

```bash
npm login
npm publish --access public
```

Then users can install with:

```bash
openclaw plugins install openclaw-rag-memory-layer
```

## 5. Release Checklist

- version updated in `package.json`
- `README.md` matches current config surface
- `npm run check` passes
- `npm pack` includes only intended files
- release tarball attached to GitHub release
- npm publish only after checking the tarball contents
