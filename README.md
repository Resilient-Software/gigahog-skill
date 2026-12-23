# gigahog-disk

A skill that teaches AI coding agents to answer questions about disk space on a Mac, using the free [Gigahog](https://gigahog.com) command line. It works with Claude Code, Codex, Cursor, Antigravity and other tools that support [Agent Skills](https://agentskills.io).

Ask your agent "where is my disk space going?", "what grew overnight?" or "what can I clear before this build?". The agent then:

1. Runs `gigahog brief` for free space, when the disk will be full, what grew, and the largest directories. It reads a saved index, so it answers in under a second.
2. Runs `gigahog explain` on anything worth a closer look. This shows what deleting a directory would really free when APFS clones share its blocks, and whether it holds uncommitted changes, unpushed commits, stashes or running programs.
3. Suggests what to clear, and waits for you. The skill tells agents never to delete anything themselves.

## Install

You need macOS 14 or later on Apple silicon.

Install Gigahog and its command line:

```sh
curl -fsSL https://gigahog.com/install.sh | sh -s -- --cli
```

Or with Homebrew, then open Gigahog once to link the `gigahog` command:

```sh
brew install --cask resilient-software/tap/gigahog
```

Add the skill:

```sh
npx skills add Resilient-Software/gigahog-skill
```

Gigahog needs one scan before it can answer. The app makes it when you first open it, or run `gigahog scan ~`.

## Cost

The command line is always free. The Mac app is free for 14 days, then £5 once for one Mac at a time. After the trial its background scans pause until you enter a licence; `gigahog scan` still works.

## Links

- [Commands](https://gigahog.com/cli/)
- [Why deleting a directory can free almost nothing](https://gigahog.com/guides/apfs-clones/)
- [Privacy](https://gigahog.com/privacy/)

The skill in this repository is under the [MIT licence](./LICENSE). The Gigahog app and command line have their own [terms](https://gigahog.com/terms/).
