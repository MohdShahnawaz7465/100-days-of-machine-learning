# Day 15 — Working with CSV Files

Practice notebook covering `pandas.read_csv()` parameters for loading messy, non-standard, remote, and large tabular files.

## What's Inside

| File | Description |
| --- | --- |
| [working-with-csv-files.ipynb](working-with-csv-files.ipynb) | 37 cells (21 code, 16 markdown) walking through 16 CSV loading scenarios |
| `aug_train.csv` | HR job-change dataset (~19,158 rows, ~1.98 MB) |
| `IPL Matches 2008-2020.csv` | IPL match metadata (816 rows, includes `date` column) |
| `movie_titles_metadata.tsv` | Tab-separated movie metadata (no header, 616 rows) |
| `test.csv` | Small 5-row CSV with a blank leading header row |
| `zomato.csv` | Restaurant dataset (~9,557 rows, requires `latin-1` encoding) |

## Key Concepts & Walkthrough

- **Sources:** Local files (`aug_train.csv`) and remote URLs (`requests` + `StringIO` on `countries.csv`).
- **Delimiters & structure:** `sep='\t'` with custom `names`, `index_col='enrollee_id'`, `header=1` to skip junk top rows, `usecols`, and `.squeeze("columns")` to return a Series.
- **Data hygiene & typing:** `nrows`, `encoding='latin-1'` (`zomato.csv`), `on_bad_lines='skip'`, `dtype={'target': int}`, `parse_dates=['date']` (`IPL Matches 2008-2020.csv`), custom `converters` (`rename()` on `team1`), and `na_values`.
- **Large files:** Streaming with `chunksize=5000` and iterating over chunks.

## Interview Quick-Hits

- **How do you load a multi-GB CSV without running out of RAM?** Use `chunksize` to iterate over batches, select only needed columns with `usecols`, and downcast column types via `dtype`.
- **Why does `read_csv` sometimes raise `UnicodeDecodeError`?** The file isn't UTF-8 (commonly `latin-1`/`cp1252`, like `zomato.csv`); pass the matching `encoding=`.
- **Difference between `usecols` + `dtype` vs post-load casting?** Doing it during parsing avoids allocating unnecessary memory for unused columns or wider default types.
