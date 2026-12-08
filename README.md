# dir-assistant gold trace examples

<!-- cover:start -->
## The issues in this repository

Each issue has its own folder with its own README and `reproduce.sh`. Pick one, open its folder, and follow "Reproduce it". The pictures are drawn from the recordings in that folder.

### [dir-assistant: the embedding cache is keyed by file path and mtime, so a model change serves the old vectors](controls/dir-assistant-embedding-cache-ignores-model-change/)

dir-assistant lets you chat with a folder of files: it chunks and embeds them into a search index, and caches the embeddings by file path and modification time. PR 43 let users choose a different embedding model, but the cache key does not include the model, so after a model change it keeps serving vectors made by the old model and search quietly degrades. **Data correctness, caching, other I/O.** Control case (found from the upstream fix); captured, not reproduced.

[![What goes wrong](controls/dir-assistant-embedding-cache-ignores-model-change/diagrams/issue-flow.svg)](controls/dir-assistant-embedding-cache-ignores-model-change/)

This case was captured from the upstream fix and has not been reproduced or recorded with AppMap yet. The issue graph is drawn from the code at the commit before the fix.

Details: [controls/dir-assistant-embedding-cache-ignores-model-change/](controls/dir-assistant-embedding-cache-ignores-model-change/).
<!-- cover:end -->

AppMap gold trace review cases for dir-assistant: each case folder holds the setup files Devin wrote (appmap.yml, the gold trace manifest, focused tests, setup scripts), the recordings, the review, and a `reproduce.sh` that rebuilds it.

How every case is built is in [PROTOCOL.md](PROTOCOL.md). Folder layout is the same as the original `evlawler/goldtrace-examples` repository, so relative paths in the scripts still work.

## Cases

- [`controls/dir-assistant-embedding-cache-ignores-model-change`](controls/dir-assistant-embedding-cache-ignores-model-change) — from `devin/1790200099-controls-crawl-fix-cases`

Copied from `evlawler/goldtrace-examples` on 2026-11-23. That repository is unchanged and still holds the full history and Devin's original branches.
