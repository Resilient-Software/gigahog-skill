---
name: gigahog-disk
description: Use when the user asks about disk space or storage on their Mac, such as "where is my disk space going?", "what's filling my disk?", "what grew?", "what can I delete?", "how full is the disk?" or "what is System Data?". Answers with the gigahog CLI, starting with `gigahog brief`, which reads a saved index and deletes nothing.
---

# Disk space questions with Gigahog

Gigahog keeps an index of the disk and a history of free space. `gigahog brief`
answers "where is the space, what is growing, what can I free" in one call, in
under a second, without scanning.

## Answer in this order

1. Run `gigahog brief`. Use `gigahog brief --json` when you need the numbers
   (schema `gigahog.brief/1`; `gigahog help agents` documents every field).
   Its first line is the headline: free space, when the disk fills at today's
   rate, and the three largest consumers.
2. Drill down only as far as the question needs:
   - `gigahog explain PATH`: why a directory is big, what deleting it would
     free, and whether that is safe (uncommitted or unpushed work, stashes,
     programs working inside).
   - `gigahog top --by exclusive` for more of the largest directories, or
     `gigahog top --root DIR` inside one directory.
   - `gigahog du DIR --depth 1` for one directory's children.
   - `gigahog growth --base 24h` (or `1h`, `7d`) for what grew and where.
3. Answer in a few lines: the headline, the two or three consumers that
   matter for the question, and at most three recommendations.

## When there is no answer yet

- `gigahog` isn't found: if `/Applications/Gigahog.app` exists, run
  `/Applications/Gigahog.app/Contents/Helpers/gigahog install-cli`. Otherwise
  ask the user to install Gigahog from https://gigahog.com/download/. Don't
  install it for them without asking.
- `brief` exits with code 3: nothing has been scanned. Tell the user, start
  `gigahog scan ~` in the background, and run `brief` again when it finishes.
  A home directory takes minutes.

## Keep the index fresh

When `brief` marks an index `stale`, start the rescan it names in the
background, for example `gigahog scan ~ &`. Tell the user you started it, and
answer from the current index meanwhile. Don't wait for it unless they ask.
Background scans pause when the app's trial ends without a licence; scans you
start from the command line still work.

Some sizes are carried forward. Background scans can't read protected
directories, such as `~/Library/Group Containers`, without Full Disk Access,
so `brief` shows the last size measured and when. Quote these with their age
("66.6 GiB, measured 5 h ago"). When `brief` names Full Disk Access as the
reason, pass on its one-line fix. The permission carries over to later updates.

When a directory's size changes a lot between two scans, check it before
blaming the scanner: `gigahog ls PATH` (live) or `du -sh PATH` shows what is
there now. A large `unaccounted` right after a big change can simply be timing;
`brief` says how long ago Data in use was measured.

## Report sizes correctly

- `exclusive` is what deleting a directory would free. Use it for "what can I
  free" and when ranking. It ignores local Time Machine snapshots, which can
  hold the space until they expire.
- `attributed` counts each block on disk once; directories add up to the
  space in use. Use it for "what is the disk made of".
- `naive` counts every copy of a cloned file, as `du` does. It overstates what
  deleting frees, and naive sizes of different directories must not be added
  together.
- Say which size you quote when they differ by much.

## Never delete

You recommend; the user decides. Never run a delete, `go clean`, a prune or
`git worktree remove` yourself. Present each candidate from brief's free list
with its size, its method and its safety note, and wait for the user's yes.
When an item says its checks did not finish, run `gigahog explain PATH` (or
`gigahog brief --deadline 3s`) before recommending it. When explain reports
uncommitted changes, unpushed commits, stashes or programs working inside,
say so plainly and don't recommend deleting it.
