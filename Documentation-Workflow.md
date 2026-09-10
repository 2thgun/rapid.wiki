# Documentation workflow

## Canonical locations

- GitHub wiki: guides, architecture, validation status and dated development logs.
- Source `HANDOFF.md`: short checkpoint and next tasks, readable in a plain clone.
- Source `AGENTS.md`: repository working conventions.
- Source `CHANGELOG.md`: concise user-visible changes.
- Ignored `.local/sessions/`: disposable session outputs.
- Private key/config storage: local only; never commit to either Git repository.

## Start a session

```sh
git status --short
git submodule update --init --recursive
```

Read `HANDOFF.md`, then `wiki/Resume-Work.md`. Check implementation and device
state rather than treating historical logs as current deployment evidence.

## Finish a session

1. Update the relevant wiki guide and append a dated entry to Development-Log.
   Record what changed, what ran, results, deployment state and outstanding work.
2. Update Resume-Work and source HANDOFF only when the current checkpoint changes.
3. Review both diffs for secrets and private details.
4. Commit and push the wiki first, then commit its pointer with the source changes:

```sh
git -C wiki add -A
git -C wiki commit -m "docs: describe the completed change"
git -C wiki push origin HEAD
git add wiki HANDOFF.md
git commit -m "docs: update handoff and wiki checkpoint"
git push origin main
```

An initialized submodule may have detached HEAD. Before editing, use
`git -C wiki switch master` and `git -C wiki pull --ff-only` if it has no local
changes. Preserve local changes; do not reset them.

## Edits made on GitHub

The website advances the wiki independently. To bring reviewed website updates
into the source checkpoint:

```sh
git -C wiki fetch origin
git -C wiki switch master
git -C wiki merge --ff-only origin/master
git add wiki
git commit -m "docs: pin reviewed wiki updates"
```

Normal submodule update uses the pinned revision for reproducibility.
`git submodule update --remote` is an intentional upgrade, not the default.

## Offline demo documentation

The demo packager reads the pinned wiki checkout and exports its Markdown guides
beside the companion, rewriting wiki links to local filenames. Run
`git submodule update --init --recursive` before packaging. Keys are passed
separately and are never sourced from the wiki.

GitHub's ordinary ZIP source download omits submodule contents. Use a recursive
clone when documentation or demo packaging is needed.
