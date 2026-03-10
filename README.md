# openclaw-rag-memory-layer

Provider-agnostic OpenClaw plugin for narrow memory recall before model
dispatch.

Plugin id:
- `global-memory`

What it does:
- hooks into `before_prompt_build`
- runs `openclaw memory search --json`
- injects a compact recall block through `prependContext`
- keeps a hard character budget to reduce prompt noise

## Requirements

- OpenClaw with plugin support
- `memory-core` available
- `agents.defaults.memorySearch` configured and healthy
- memory search working on the host where the gateway runs

## Install

From a local clone:

```bash
git clone git@github.com:alexandermelodica/openclaw-rag-memory-layer.git
cd openclaw-rag-memory-layer
openclaw plugins install .
```

Then enable/configure it in OpenClaw:

```json
{
  "plugins": {
    "allow": ["global-memory"],
    "entries": {
      "global-memory": {
        "enabled": true,
        "config": {
          "maxResults": 3,
          "minScore": 0.35,
          "maxChars": 1400,
          "maxSnippetChars": 320,
          "timeoutMs": 12000,
          "minPromptChars": 12,
          "userTriggersOnly": true
        }
      }
    }
  }
}
```

Restart the gateway after changing config.

## Install From Tarball

This repo is shaped as an installable local pack. You can also archive it and install via:

```bash
openclaw plugins install ./openclaw-rag-memory-layer-0.1.0.tgz
```

OpenClaw does not install plugins directly from Git URLs. The supported paths are:
- a local folder
- a local `.tgz` / `.tar.gz` / `.zip`
- an npm package

So public distribution works in three ways:
- clone this repo and install from the local checkout
- download a release tarball and install it locally
- publish the same package to npm for one-command registry install

## Build Release Tarball

Build a clean distributable archive:

```bash
npm pack
```

This produces:

```bash
openclaw-rag-memory-layer-0.1.0.tgz
```

That archive can be attached to a GitHub release and installed with:

```bash
openclaw plugins install ./openclaw-rag-memory-layer-0.1.0.tgz
```

## Safety

This repository contains only the plugin base:
- `index.ts`
- `openclaw.plugin.json`
- `package.json`
- docs/license

It does not include:
- workspace memory
- `openclaw.json`
- `.env`
- sessions
- project data
- runtime state

## Publishing Notes

OpenClaw local plugin installs expect:
- `openclaw.plugin.json`
- `package.json` with `openclaw.extensions`

If you want one-command installs for everyone, publish this package to npm and
install it with:

```bash
openclaw plugins install openclaw-rag-memory-layer
```

See [RELEASE.md](./RELEASE.md) for the release and publish flow.
