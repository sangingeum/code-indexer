# operations -- first contact, shared indexes, the vector plane

Governed by: ADR-0009 section 2 (this file's contents and budget) and section 4
(the installed copy is the tracked copy); ADR-0003 section 1 (write commands and
the `--refresh` rule) and section 3 (the read-only guarantee); ADR-0001 (core and
extension separation, which is where the vector plane lives). Open this reference
when the tree is new to you, when several agents share one index, or when the
vector plane's location or mode is in question.

## First contact with a tree

**The binary lives at `~/.local/bin/code-indexer`** (a uv-tool symlink), not under
`~/.hermes/bin/` — that directory holds house scripts. A brief that names
`~/.hermes/bin/code-indexer` is wrong and costs a worker a turn to discover it.

Registration is the first command, not a query: `add-project <path>` registers the
tree and runs the first pass in the same call (it prints `files_indexed`,
`chunks_embedded`, `duration_s`). There is no `index` subcommand — `index-more`
extends a scope and `reindex-project` rebuilds. Until a tree is registered, every
read that names it fails `project not registered`, including
`index-status --refresh`, which reads like a broken tool rather than a missing
step. `--project <path>` is a subcommand option and goes AFTER the subcommand;
`add-project` takes the path positionally.

## Operating an index shared with other agents

- **One registration per repository, when the agents share a tree.** Several clones of the
  same repo (one per agent, plus gate worktrees) are duplicate coverage: same
  chunks, repeated embed cost, and divergent answers after any fetch. Register
  the canonical dev checkout and have the others read it by absolute
  `--project <canonical>`. That is only safe while the two trees are at the same
  commit: an index answers about the tree it was built from, so an agent
  standing on a different revision (a gate at its own tip, a worktree at a
  baseline sha) reads someone else's code and cannot tell. When that agent must
  query its own tree, register that checkout too with
  `add-project <its path>` (measured: 2,281 files, ~83 s, `vectors=off` so no
  embed spend) rather than reading a sibling's index.
- **Mutations are single-writer.** Run exactly one `reindex-project` for a
  project at a time, and never start a second one in the foreground "to see its
  output" while a background one runs. The loser is terminated (exit 143, empty
  output), which reads like a silent failure; the winner's JSON is the real
  result. If a pass may be slow: start it once, in the background, and read the
  completion notice.
- **A registration outlives its tree.** `list-projects` prints a
  `staleness check did not run (project path absent: ...)` warning for every dead
  root: treat that warning as a cleanup queue and clear an entry with
  `remove-project --project <path>` (drops the collection, manifest and registry
  row). Do it after deleting a checkout, a scratch clone or a gate fixture; dead
  rows also slow every `list-projects` / `doctor` read.
- **`vectors_state=current` is a manifest fact, not a collection fact.** Those
  fields are read from the manifest; nothing verifies that the vector store
  still holds the rows. A semantic read that exits 3 with `Collection idx_<slug>
  doesn't exist` while `list-projects` reports `vectors=on,
  vectors_state=current` is a missing alias over a truncated or absent
  collection, not a dead backend -- see failures.md, "a missing alias".
- **After a large corpus change, one repair pass is enough - verify the LINE,
  not the exit code.** A tree that gained hundreds of files (a documentation
  corpus landing, a generated tree) needs one `reindex-project`; confirm by
  reading its own line in `list-projects` (`files=`, `chunks=`,
  `vectors_state=current`, `last_indexed=`) and by the warning being gone.
  `files_indexed: 0` with `chunks_reused` near the whole corpus is a correct,
  successful pass, not a no-op failure: it means the scan found nothing
  changed.

## Where the vector plane lives

The vector store and the embedder are **network services**, named in
`src/code_indexer/config.py` (`qdrant_url`, `ollama_url`), not processes on the
host running the CLI. An exit 3 with `service unreachable` is therefore a
topology question -- check those URLs and reachability -- not a broken local
install, and "stop the container" may name a different machine than the one you
are on. Confirm with `curl -s -m3 <url>/collections` and `hostname -I` before
repeating a premise about where the backend runs.

The two planes are separable: only `semantic-search` and `eval` read the vector
store; `overview`, `skeleton`, `outline`, `get-code-context`, `find-*` and
`deps` answer from the manifest rows, and a project recorded `vectors=off`
answers every structural query normally. So retiring the vector store costs
semantic search only, and it is never a reason to retire the tool.

**`vectors` is a recorded per-project mode, and every pass writes it.** The
manifest carries `meta.vectors = on|off`; `add-project` records `off` for a new
project, `--vectors auto` follows the recorded mode, and `watch` follows it too,
so the mode outlives the command that set it. `reindex-project --vectors off`
is therefore a MODE CHANGE, not a one-off fast rows pass: from then on every
pass, the watcher's included, is rows-only and `semantic-search` refuses with
`ConfigError`. Use it when the vector side is genuinely unwanted; when the rows
must be rebuilt on a project that keeps its vectors, start the pass in the
background once and read the completion notice instead.

- Why the temptation exists: a vectors-on pass embeds every chunk over the
  network. A ~70 k-chunk tree at 4096 dimensions is roughly 1.5 k embed requests
  at `EMBED_BATCH` 48, i.e. tens of minutes, where the same rows rebuild with
  vectors off finishes in about a minute. Size the embed job before starting it
  and say the cost out loud rather than letting a worker discover it.
- Diagnosing "why is this project off": read
  `~/.code-indexer/<slug>/manifest.db` (`select value from meta where
  key='vectors'`) and compare the row's `created_at` in
  `~/.code-indexer/registry.db`. A registration that predates the off default
  and now reads `off` was FLIPPED by a pass; every later registration was born
  off. Both are rows-healthy and answer every structural query.
- `vectors=off` beside `vectors_state=current` is not a contradiction: the state
  is the leftover marker of the last vectors-on pass. Only
  `reindex-project --vectors on` (which embeds from the stored chunk text, no
  reparse) moves the project back, and it pays the embed cost above.

Upkeep runs without a session: the systemd user timer
`code-indexer-watcher.timer` fires `scripts/watcher-keeper.sh` every 10 minutes
and keeps one detached `watch --background` per registered project alive; the
store lives in `~/.code-indexer` (per-project `manifest.db`, GBs at a dozen
registrations). A removal is therefore tool + timer + store + skill + the
CONVENTIONS entries that call it mandatory -- size that footprint before
answering, and never stop at uninstalling the binary.
