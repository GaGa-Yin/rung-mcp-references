# rung-mcp-references

Public reference assets for [codesys-mcp-suite](https://github.com/GaGa-Yin/codesys-mcp-suite).

This repository holds **only release attachments** — vendor manuals (PDF) and
example CODESYS project exports (`*_XML.export`). The MCP server downloads
them on demand the first time the AI references a particular document, and
caches them locally afterwards.

## Releases

| Tag | Notes |
|---|---|
| [`v1`](https://github.com/GaGa-Yin/rung-mcp-references/releases/tag/v1) | Initial Veichi VH600 manual set + 3 example projects (~109 MB total) |

## Layout

Inside each release, files are uploaded with their **original Chinese
filenames preserved**. The MCP server's manifest
(`reference/_external_manifest.json` in the main repo) maps each file's
original `reference/...` relative path to its release download URL and
sha256 checksum.

## Not the place to send pull requests

The actual MCP server source is **not** in this repository. Issues or PRs
about CODESYS MCP behavior should go to the main project, not here. This
repo is a thin asset-hosting bucket only.
