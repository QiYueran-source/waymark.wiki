# Waymark

**Work items are Markdown files in your repo. No database, no daemon —
`git clone` is the whole install.**

Waymark is a local-first, Git-friendly work tracker. One Markdown file per work
item, YAML frontmatter, under `work/`; configuration in `.waymark/`. Git holds
the history, so a ticket can be reviewed, diffed, and reverted like code.

> **Pre-1.0.** The document format and the CLI may still change between
> releases. The macOS and Windows binaries are unsigned, so verify every
> archive against its `.sha256` before running it.

## Packages

Both variants are built from the same tag and read the same project format:

- **Basic** — the `waymark` CLI and the `waymark-mcp` Model Context Protocol
  server.
- **Web** — the same commands plus the read-only Web view served by
  `waymark serve`.

Neither variant downloads or installs anything at run time.

## Install

Download the archive for your platform from the
[Releases](https://github.com/QiYueran-source/waymark/releases), check it against
its `.sha256`, extract it, and put the extracted directory on `PATH`. The full
walkthrough, including the unsigned-binary notes for macOS and Windows, is in
the [README](https://github.com/QiYueran-source/waymark#install).

With a Rust toolchain the same binaries also install from crates.io:

```sh
cargo install waymark-cli   # the `waymark` binary
cargo install waymark-mcp   # the MCP server
```

The CLI crate is `waymark-cli`, not `waymark`: `waymark` on crates.io is an
unrelated crate.

## First commands

```sh
waymark init
waymark create --title "Try Waymark" --category task --owner "Your Name"
waymark list
```

`waymark init` creates `.waymark/config.toml` and the category directories under
`work/`. `waymark --help` lists every command in this release, and
`waymark agent-doc` prints the same reference as a Markdown capability document
for agents.

## Where to go next

| Topic | Link |
| --- | --- |
| Full install guide, Web view, build from source | [README](https://github.com/QiYueran-source/waymark#readme) |
| Point Claude Code, DSH, or a generic MCP client at a project | [MCP clients](https://github.com/QiYueran-source/waymark/blob/master/docs/mcp-clients.md) |
| Local CI gates and development setup | [Development](https://github.com/QiYueran-source/waymark/blob/master/docs/development.md) |
| Why the archive is irreversible, the write lock, error codes | [ADRs](https://github.com/QiYueran-source/waymark/tree/master/docs/adr) |
| Domain vocabulary: work item, category, owner, operator | [Glossary](https://github.com/QiYueran-source/waymark/blob/master/GLOSSARY.md) |
| Release history | [Changelog](https://github.com/QiYueran-source/waymark/blob/master/CHANGELOG.md) |
| Reporting a vulnerability | [Security](https://github.com/QiYueran-source/waymark/blob/master/SECURITY.md) |
| 简体中文 | [README.zh-CN.md](https://github.com/QiYueran-source/waymark/blob/master/README.zh-CN.md) |

Waymark is dual-licensed under either the MIT Licence or the Apache License,
Version 2.0, at your option.
