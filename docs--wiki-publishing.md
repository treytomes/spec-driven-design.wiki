<!-- Generated from docs/wiki-publishing.md; edit the repository source. -->

# Publishing documentation to the GitHub Wiki

The `wiki` GitHub Actions workflow generates wiki pages from every Markdown file
under `docs/`, including nested folders. It runs on relevant pushes to `main` and
can be run manually from the default branch. PRs test the generator through the
normal CI suite; they do not receive wiki credentials or publish anything.

## One-time setup

1. Open the repository's **Wiki** tab and create an initial **Home** page. GitHub
   requires an initial page before its separate `.wiki.git` repository can be cloned.
   Link Home to `Documentation`, the generated index. Home stays manually maintained.
2. Create a dedicated token with write access to this repository's wiki and save
   it as the repository Actions secret **WIKI_TOKEN**. A classic personal access
   token with `repo` scope is a compatible option; limit the token's lifetime and
   account access. Do not assume the workflow's `GITHUB_TOKEN` can write the separate
   wiki repository. Do not reuse or commit a developer's local credential.
3. Run the **wiki** workflow from the default branch, or push a change to `docs/`.

Missing credentials or an uninitialized/inaccessible wiki fail with actionable
errors. The workflow does not create tokens or silently skip publication.

## Generated pages

`docs/example.md` becomes `docs--example.md` in the wiki; a nested
`docs/guides/setup.md` becomes `docs--guides--setup.md`. Case-insensitive filename
collisions fail rather than overwrite a page. Markdown is preserved, with local
links rewritten for the wiki: links to other docs become wiki links, repository
files become GitHub links, and images use raw repository URLs. External links,
anchors, code spans, and fenced/indented code are not rewritten.

Inline links and reference-link definitions are supported. Keep link labels simple
and put destinations on one line; this is a link rewriter, not a complete Markdown
parser. Missing relative link targets fail generation. Non-Markdown assets remain
in the source repository rather than being duplicated into the wiki.

The generated **Documentation** index lists all source pages. `_Sidebar.md` is
generated unless a manually maintained sidebar already exists. Generated pages
carry a source comment; edit their files in `docs/`, not in the wiki.

`.sdd-docs-manifest.json` records ownership and content hashes. Publishing deletes
only previously generated pages whose sources were removed. Unrelated manual
pages and Home are preserved. Conflicting manual edits, unowned filename collisions,
or a non-fast-forward push stop publication for reconciliation; there is no force push.

## Local preview and checks

Generate into a new directory outside the repository:

```sh
python scripts/generate_wiki.py --repository treytomes/spec-driven-design --output /tmp/sdd-wiki-preview
python -m unittest discover -s tests -p test_wiki.py
sh tests/test-all.sh
```

The generator is standard-library Python 3.9+ and does not need credentials.
Local tests do not prove that wiki authentication and publishing work. The setup
and live publishing results are tracked in [issue #2](https://github.com/treytomes/spec-driven-design/issues/2).
