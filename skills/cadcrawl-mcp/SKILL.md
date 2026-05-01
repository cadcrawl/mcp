---
name: cadcrawl-mcp
description: Use when an agent needs to find, inspect, index, or compare local CAD files through CADCrawl MCP tools. Covers one-shot semantic CAD search, scoped search over indexed folders, preview inspection, file metadata lookup, and avoiding wasteful repeated CADCrawl tool calls.
---

# CADCrawl MCP

Use CADCrawl as local semantic CAD retrieval. It searches indexed CAD embeddings and returns ranked CAD matches. It is not a filename grep tool.

## Core Rules

- Treat `cadcrawl_search_by_text` and `cadcrawl_search_by_image` as semantic retrieval tools.
- Prefer one search call per user task.
- After search, inspect only the top 1-2 results unless the user asks for a broader review.
- Use `folder_paths` only to restrict search to folders that are already indexed.
- `folder_paths` filters the existing index; it does not scan, index, or discover new files.
- Use previews to decide visual relevance; do not infer shape or color from filenames.
- Keep user-facing output minimal.

## Available Tools

```text
cadcrawl_index_folder
cadcrawl_search_by_text
cadcrawl_search_by_image
cadcrawl_list_indexed_folders
cadcrawl_get_file_info_by_id
cadcrawl_get_image_preview_by_id
cadcrawl_get_cad_preview_image_by_id
cadcrawl_get_similarity_between_text_and_id
cadcrawl_get_similarity_between_image_and_id
```

## Default Find Workflow

For requests like "find me a lamp CAD model on this computer":

1. Call `cadcrawl_search_by_text` once with a concise semantic query.
2. Use `limit: 5` unless the user asks for more.
3. Use `include_paths: true` when the final answer should include a file path.
4. Use `include_preview: false` if you will inspect previews separately.
5. Inspect the preview for only the top 1-2 results when visual relevance matters.
6. Return the absolute path to the best file. Do not include score, id, filename, preview path, or ranking metadata unless the user asks.

Example search:

```json
{
  "query": "table lamp 3d model",
  "limit": 5,
  "include_paths": true,
  "include_preview": false
}
```

Use `cadcrawl_get_cad_preview_image_by_id` when the model needs to see the PNG preview. Use `cadcrawl_get_image_preview_by_id` only when a preview path is enough.

## Scoped Search

Use scoped search when the user gives a folder/project/scope or when you already know the correct indexed folder.

```json
{
  "query": "desk lamp bracket",
  "limit": 5,
  "include_paths": true,
  "folder_paths": [
    "C:\\path\\to\\indexed-cad-folder"
  ]
}
```

Rules for `folder_paths`:

- It only filters folders already present in the CADCrawl index.
- It does not index new folders.
- It does not perform literal filename/path search.
- If results are empty and scope coverage is unclear, call `cadcrawl_list_indexed_folders`.

## Bad Patterns

Avoid:

1. Calling `cadcrawl_search_by_text` many times with small query variants.
2. Searching for literal folder names or full paths as text queries.
3. Calling previews for many results without the user asking.
4. Using file metadata lookup to enumerate adjacent IDs.
5. Treating filenames as the primary retrieval signal.

Better:

1. One broad semantic search.
2. Optional `folder_paths` if scope is known and already indexed.
3. Preview top 1-2.
4. Return only the best absolute file path.
