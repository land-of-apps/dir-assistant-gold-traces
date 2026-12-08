# dir-assistant: the embedding cache is keyed by file path and mtime, so a model change serves the old vectors

<!-- cover:start -->
## At a glance

dir-assistant lets you chat with a folder of files: it chunks and embeds them into a search index, and caches the embeddings by file path and modification time. PR 43 let users choose a different embedding model, but the cache key does not include the model, so after a model change it keeps serving vectors made by the old model and search quietly degrades. **Data correctness, caching, other I/O.** Control case (found from the upstream fix); captured, not reproduced.

![What goes wrong](diagrams/issue-flow.svg)

## Recordings

This case was captured from the upstream fix and has not been reproduced or recorded with AppMap yet. The issue graph is drawn from the code at the commit before the fix.

## Where to look

The defect and the fix are quoted from the code in the sections below; the fix itself is in [`files/fix.diff`](files/fix.diff).

---
<!-- cover:end -->

upstream       curvedinf/dir-assistant
    what it is     Command-line chat with a directory. Files are chunked, embedded and put
                   in a FAISS index. Chunks and embeddings are cached in a SqliteDict so a
                   second run does not re-embed unchanged files
    stack          Python, SqliteDict (sqlite), FAISS, llama-cpp or LiteLLM embeddings
    BASE           764876ed094a4f4b1f98037b10b17b053d0fe71d   first parent of the merge
    HEAD           7fe2d7fb549aad17299a84250fad47ff7d3b2a23   merge of "feat: Add embedding model
                                                              config to index keys" (#43),
                                                              2025-09-16
    pull request   https://github.com/curvedinf/dir-assistant/pull/43
    taxonomy       AI-K10  response cache keyed on user input only, a prompt or model change
                           serves the old answer
    crawl record   files/crawl-record.json (agent: Google_Jules, kind: fixes, confidence: medium)
    status         captured, not reproduced

HEAD is the fix. The defect is on BASE. The PR is titled "feat", but the crawl record and
the diff read as a repair: a cache that returns wrong data after a configuration change.

## The defect, read from the code at BASE

`dir_assistant/assistant/index.py`:

```python
def get_files_with_contents(directory, ignore_paths, cache_db, verbose):
    with SqliteDict(cache_db, autocommit=True) as cache:
        for filepath in text_files:
            file_stat = os.stat(filepath)
            file_info = cache.get(filepath)
            if file_info and file_info["mtime"] == file_stat.st_mtime:
                files_with_contents.append(file_info)
            ...
            cache[filepath] = file_info

def create_file_index(embed, ...):
    ...
    def process_file_concurrently(item):
        with SqliteDict(cache_db, autocommit=True) as cache:
            cached_chunks = cache.get(f"{filepath}_chunks")
            if cached_chunks and cached_chunks["mtime"] == item["mtime"]:
                return cached_chunks   # chunks and embeddings from the cache
            ...
            cache[f"{filepath}_chunks"] = {"chunks": ..., "embeddings": ..., "mtime": ...}
```

The chunk cache stores embeddings under `<path>_chunks` with the file mtime as the only
freshness check. The embedding model (`embed`) is a parameter of `create_file_index` and
takes no part in the key. Change `ACTIVE_EMBED_IS_LOCAL`, the model path, the LiteLLM
model name, or the chunk size in `embed_options`, and every unchanged file hits the cache
and contributes vectors computed by the previous model to the FAISS index. Queries are
embedded with the new model. Nearest-neighbour search across two embedding spaces returns
noise, with no error anywhere.

## The fix

`BaseEmbed.get_config()` (empty by default) is implemented by both embedders to return
the model path and options, or the LiteLLM completion options. `create_file_index` hashes
`json.dumps(config, sort_keys=True)` with SHA-256 and prefixes every cache key with it:
`f"{embed_config}-{filepath}"` and `f"{embed_config}-{filepath}_chunks"`. Full diff in
`files/fix.diff` (four files, +39 −8).

## Why nothing names it

CWE-524 and its neighbours are about sensitive data in caches, not stale data. "Cache key
omits a dimension the value depends on" has no entry. A static tool would need to know
that an embedding depends on the model, which is domain knowledge. In a recording it is
the persistence shape from the scan checklist: a cache read (`SqliteDict.__getitem__`) that
returns on the second run with a different `embed` object in the enclosing frame and no
embedding call underneath it.

## Reproduction plan (not run)

1. `pip install -e .` at BASE. Embeddings must not hit a network model: use
   `LiteLlmEmbed` pointed at a fake, or better, a small local test double that
   implements `BaseEmbed` and returns a vector derived from `(model_name, text)` so two
   "models" give different vectors deterministically.
2. Probe, pytest, in a temporary `CACHE_PATH`: a directory with two small text files.
   Run `create_file_index(embed_a, ...)`, then `create_file_index(embed_b, ...)` with the
   same files untouched.
   BASE: the second run performs zero embedding calls, and the vectors in the index equal
   `embed_a`'s.
   HEAD: the second run embeds every chunk again, vectors equal `embed_b`'s.
3. Control: touch a file's mtime between runs. Both sides re-embed that file, showing
   the mtime check works and the model dimension is what is missing.
4. Record with `appmap-python` around pytest. `appmap.yml` records `dir_assistant`,
   `sqlitedict` shallow. The trace to keep is the second run: `create_file_index →
   process_file_concurrently → SqliteDict.get` returning without a call into
   `embed.embed_chunks` on BASE, with it on HEAD.

Expected: step 2 assertion on the index vectors fails on BASE, passes on HEAD. Step 3
passes on both.

## What is in this folder

    README.md                 this file
    files/crawl-record.json   the AI-K10 crawl record, verbatim
    files/fix.diff            the fix, dir_assistant/ only
