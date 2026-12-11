---
name: code-indexer
description: "Use for structural code queries and index upkeep."
version: 1.0.0
---

# code-indexer -- the agent entry document

One CLI over one index. This page is the whole surface an agent loads before
it acts: which command answers which question, which commands write, what an
exit code means, and which reference to open next. A new agent starts in
the `Core` panel of `code-indexer --help`; `Advanced` is everything else.

## Decision tree

| Your question | Command |
|---|---|
| What is this project made of? | `overview`, then `skeleton` |
| Where is a symbol declared? | `find-definition <name>` |
| Who references a symbol? | `find-references <name>` |
| What does a symbol call, or who calls it? | `find-callees <name>` / `find-callers <name>` |
| What does this file import, and who imports it? | `deps <file>` |
| What is declared in this file? | `outline <file>` |
| Show the source of a symbol or a line range | `get-code-context <file>` |
| Find code by meaning | `semantic-search "<query>"` |
| Find symbols by shape (kind, container, language, visibility) | `find-symbol` |
| What changed in the tree or between two revisions? | `changed-symbols` |
| Is the index current, and in what state? | `index-status`, `list-projects` |
| Register, extend, rebuild or drop an index | `add-project`, `index-more`, `reindex-project`, `remove-project` |
| Keep the index following the tree | `watch` / `unwatch` |
| Change code through a reviewed plan | `plan-replace-body`, `plan-insert-symbol`, `plan-delete-declaration`, then `plan-validate`, `plan-show`, `plan-apply` |
| Is the installation healthy, or how good is retrieval? | `doctor`, `eval`, `eval-compare` |

## The command roster

<!-- generated:roster:begin -->
| Command | Class | Reference | Reach for it when |
|---|---|---|---|
| `add-project` | write | `indexing.md` | Register a project directory for semantic indexing ... |
| `index-more` | write | `indexing.md` | Extend a project's indexed scope with another ... |
| `reindex-project` | write | `indexing.md` | Force a full rebuild of a project's index ... |
| `remove-project` | write | `indexing.md` | Deregister a project and DELETE its collection + ... |
| `sweep-orphans` | write (with --apply) | `indexing.md` | Remove residue rows for files that are gone from ... |
| `watch` | write | `indexing.md` | Optional long-lived watcher: inotify-based re-index ... |
| `unwatch` | write | `indexing.md` | Stop the watcher started by `watch` — the reverse ... |
| `index-status` | read | `indexing.md` | Report indexing state ... |
| `list-projects` | read | `indexing.md` | List registered projects with per-project index ... |
| `lookup-project` | read | `indexing.md` | Check whether a project is registered ... |
| `doctor` | read | `indexing.md` | Health-check the installation: runtime versions, ... |
| `overview` | read | `query.md` | Project-level map from manifest data: languages, ... |
| `skeleton` | read | `query.md` | Whole-project or per-subtree structural map from ... |
| `map` | read | `query.md` | Whole-project or per-subtree structural map from ... |
| `outline` | read | `query.md` | One file: declarations, signatures, one-line ... |
| `file-outline` | read | `query.md` | One file: declarations, signatures, one-line ... |
| `find-symbol` | read | `query.md` | Look up symbols by name in the manifest symbol ... |
| `find-definition` | read | `query.md` | Find where a symbol is declared ... |
| `find-references` | read | `query.md` | Find references TO a symbol in the single reference ... |
| `find-callers` | read | `query.md` | Who references this symbol: fan-in BFS over the ... |
| `find-callees` | read | `query.md` | What this symbol references: fan-out BFS over the ... |
| `get-code-context` | read | `query.md` | Retrieve ONLY the relevant source lines instead of ... |
| `deps` | read | `query.md` | Import graph around one file (resolved edges only) |
| `changed-symbols` | read | `query.md` | What changed in symbols: parse NEW/OLD contents ... |
| `semantic-search` | read | `semantic.md` | Semantic code search over the index as of ... |
| `eval` | read | `semantic.md` | Run a labeled query set against a project's index ... |
| `eval-compare` | read | `semantic.md` | Compare two eval reports: metric delta table + ... |
| `plan-replace-body` | write | `plans.md` | Prepare a plan that replaces one declaration's body |
| `plan-insert-symbol` | write | `plans.md` | Prepare a plan that inserts a block at a ... |
| `plan-delete-declaration` | write | `plans.md` | Prepare a plan that deletes one declaration's whole ... |
| `plan-validate` | read | `plans.md` | Report each structural check of a plan |
| `plan-show` | read | `plans.md` | Print a plan, and with --diff the change it would ... |
| `plan-apply` | write | `plans.md` | Apply a plan through filekeeper and report what ... |
<!-- generated:roster:end -->

## Flags, and one argument shape for the symbol reads

| Flag | Where | Meaning |
|---|---|---|
| `--version` | top level, no command | the installed package version, one line, exit 0 |
| `--format text\|json` | every read command that takes `--json` | `--json` is the exact alias of `--format json`; the pair is accepted when it agrees (`--json --format json`) and is exit 2 when the two name different formats |
| `--format compact` | `overview`, `index-status`, `skeleton`, `outline`, `find-symbol`, `find-definition`, `semantic-search` | one line per record built from normalized field names (`loc`, `directory`, `share`, `hotspot-fan-in`), not the text form's own labels; refused elsewhere (exit 2) naming text\|json |

`get-code-context`, `find-symbol` and `find-definition` take the symbol as
`--symbol <name>` beside `--project`; the positional NAME is its alias.
`get-code-context --symbol <name>` with no FILE resolves the name project-wide
and refuses an ambiguous one with every candidate (exit 2); a FILE keeps its
meaning, scoping `--symbol` to a range inside it. `deps --format` is unchanged.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | success, including zero hits -- "no results" is an answer |
| 1 | any other runtime failure |
| 2 | usage or argument error |
| 3 | backend or extension unavailable: service unreachable, extension or language server not installed |
| 4 | the index requires a rebuild: fingerprint mismatch, vectors absent, needs-reindex |
| 5 | lock or concurrency conflict -- the meaning filekeeper gives 5 too |

`ErrorType: message` on stderr is the semantic discriminator; the number is
the coarse branch, and a failed command prints no answer on stdout.

## Staleness, in three sentences

Every read answer describes the index as of `meta.last_indexed`, never the
working tree, and reports `fresh`, `stale` or `unknown` -- `unknown` is not
`fresh`. `--refresh` is the only repair a read offers, one pass then the
answer; otherwise repair is a pass command or the watcher. Stale prints this:

```
Warning: index is stale: 2 modified files -- <path>; answers describe the index, not the tree; refresh with code-indexer reindex-project <path>
```

## The read-only guarantee

A read command never writes the manifest, the vector store or the sources.

## First contact with a tree

**The binary lives at `~/.local/bin/code-indexer`** (a uv-tool symlink), not under a
hand-managed bin directory next to other house scripts. A task brief that names the
wrong path costs the agent a turn to discover it.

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

## The references

| Reference | Open it when |
|---|---|
| [indexing.md](references/indexing.md) | the task is to build or repair an index, or to ask what state one is in |
| [query.md](references/query.md) | a query answered the wrong shape and its flags need reading |
| [semantic.md](references/semantic.md) | a question is asked in words rather than as a name, or a ranked answer's order needs reading |
| [plans.md](references/plans.md) | the task is to change code through a plan |
| [machine-output.md](references/machine-output.md) | an agent parses output instead of reading prose |
| [failures.md](references/failures.md) | a command failed and the remedy is not obvious from its line |
