# specscore code deps

Scan source files for `specscore:` annotations (typed `implements`, `verifies` and `references` directives, and legacy untyped ones) and bare `https://specscore.org/...` URLs in comments, then list the SpecsCore resources (features, plans, docs) those files depend on. With `--check`, also validate the Feature citations offline.

**CLI reference:** [`cli/code/deps`](https://github.com/specscore/specscore-cli/blob/main/spec/features/cli/code/deps/README.md)

## When to use

- **"What spec does this code implement?"** — the canonical traceability query
- **Impact analysis:** Before changing a feature, list the source files that reference it
- **CI drift detection:** Diff `code deps` output between two commits to spot newly-referenced / dropped specs
- **Onboarding:** A new contributor can follow code → spec without reading every comment by hand
- **Link gate:** `--check` fails (exit `4`) when a Feature citation names a Feature, REQ or AC that does not exist

## Command

```bash
specscore code deps \
  [--path <glob>] \
  [--type <feature|plan|doc>] \
  [--check]
```

## Parameters

| Flag | Required | Description |
|---|---|---|
| `--path` | No | Double-star glob filtering which source files to scan (e.g., `pkg/**/*.go`, `internal/cli/*.go`). Default `**/*`: inside a git work tree, every file git does not ignore; outside git, every file below the working directory. |
| `--type` | No | Filter results to one resource type: `feature`, `plan`, or `doc`. Omit to include all types. |
| `--check` | No | Validate Feature citations offline, typed or untyped: each cited Feature must exist, `implements` must target a Feature REQ, `verifies` a Feature AC or REQ, and each `#req:`/`#ac:` fragment must name exactly one heading in the current project or a local `projects:` mirror. Plan and Doc citations are listed, not checked. Never fetches. |

## Exit codes

| Code | Meaning | What to do |
|---|---|---|
| `0` | Scan completed (zero or more references reported); with `--check`, every Feature citation resolved | Parse the output. |
| `2` | Invalid `--path` or `--type` value, or a positional argument | Check arguments. |
| `4` | `--check` found invalid citations; diagnostics are sorted by file and reference | Fix the link or the target heading. |
| `10` | Unexpected I/O failure while scanning | Log and escalate. |

## Examples

### Scan the whole repo

```bash
specscore code deps
```

### Scan only Go files under `pkg/`

```bash
specscore code deps --path 'pkg/**/*.go'
```

### Check every Feature citation (CI gate)

```bash
specscore code deps --check
```

### Filter to feature references only

```bash
specscore code deps --type feature
```

### Pipe to count references per file

```bash
specscore code deps --type feature | sort | uniq -c | sort -rn
```

### Diff between commits for drift

```bash
git stash
specscore code deps > /tmp/before.txt
git stash pop
specscore code deps > /tmp/after.txt
diff /tmp/before.txt /tmp/after.txt
```

## Notes

- **Read-only** — never mutates files or state.
- **Ignored files are not read.** Inside git, build output and anything else `.gitignore` excludes is never opened, so there is no need to narrow `--path` around it. Only regular files are read: symlinked directories, dangling symlinks and FIFOs are dropped.
- **Over-long files are skipped, not fatal.** A file with a line longer than 64 KiB (a binary, a minified bundle) contributes nothing, and stderr gets `warning: <file>: skipped: a line is longer than the 64 KiB scan limit`; the exit code is unchanged.
- **Nested projects resolve against themselves.** With `--check`, each file's links resolve against the nearest directory above it that has a `specscore.yaml`. A short form (`specscore:feature/<slug>`) is relative to that project; a same-repository URL is relative to the repository root, so a Feature of a project nested at `<dir>` is `<dir>/spec/features/<slug>`.
- **Two reference forms** are detected and deduplicated per source file:
  1. `specscore:` annotations (defined by the [source-references](https://github.com/specscore/specscore/blob/main/spec/features/source-references/README.md) feature).
  2. Bare `https://specscore.org/...` URLs in comments.
  A reference appearing in both forms in the same file is reported exactly once.
- **Stable output:** files sorted, references within a file sorted — safe to diff in CI.
- **No reverse query yet.** "What source files reference *this feature*?" is not provided by `code deps`. Today, use `grep -r 'specscore:'` or [`feature refs`](../../feature/references/refs.md) for the spec-to-spec edge. A `code refs` command is an [open question](https://github.com/specscore/specscore-cli/blob/main/spec/features/cli/code/README.md#open-questions).
- **`--path` is a single glob** (no comma list) in the MVP — run the command twice if you need a union.
