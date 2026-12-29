# Day 17 — API to DataFrame

Fetching paginated JSON data from a REST API with `requests`, assembling it into a pandas DataFrame, and persisting it to CSV.

## What's Inside

| File | Description |
| --- | --- |
| [day17_api_to_dataframe.ipynb](day17_api_to_dataframe.ipynb) | 18 code cells fetching paginated API responses and exporting CSV |
| `posts.csv` | Exported posts dataset (`id`, `title`, `body`; ~20.8 KB, multi-line `body` fields) |

## Key Concepts & Walkthrough

- Calls `https://jsonplaceholder.typicode.com/posts` via `requests.get()` and checks HTTP errors with `response.raise_for_status()`.
- Selects target columns (`id`, `title`, `body`).
- Loops over pages `1..10` with query params `{'_page': page, '_limit': 10}` and `timeout=10`, collects each page into a list `frames`, and concatenates them cleanly.
- Exports the result with `df.to_csv('posts.csv', index=False)` and validates by reloading with `pd.read_csv('posts.csv').head()`, `shape`, `info()`, and `isnull().sum()`.

## Notes / Gotchas

- Cell 9 writes an intermediate `movies.csv` (from an earlier iteration following the lecture example) before cell 12 saves the final `posts.csv`. Only `posts.csv` is stored in this folder.

## Interview Quick-Hits

- **Why collect page DataFrames in a list and `pd.concat` once?** Calling `df.append` / `pd.concat` inside a loop reallocates memory each iteration ($O(n^2)$); collecting into a list and concatenating once is $O(n)$.
- **Why always pass `timeout` and call `raise_for_status()`?** Prevents hanging scripts on stalled sockets and fails fast instead of silently parsing error JSON payloads.
