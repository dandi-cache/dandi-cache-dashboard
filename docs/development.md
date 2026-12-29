# Development

## Columns

Sizes are in decimal units: 1 kB is 1000 bytes and 1 GB is 10⁹ bytes.

- **Cache and an example record**: the cache's name and, on the last line or two of its row, one real record of its output, to show what a record looks like. It is read from the published `dist` branch: the first record that is not empty in the first 64 KiB (compressed) of the output named after the cache, or its very first record if all of those are empty. Any other output the cache publishes is not shown. The record is shortened: a string of more than 32 characters is cut to its first 16, a decimal is rounded to four significant digits, a list keeps its first item, and when the record would still not fit in two lines, each object in it keeps only its first entries. An ellipsis (…) stands for what is left out of a string, a list or an object. A cache has no example when `dist` has no such output, when its first record does not end within those 64 KiB, or when the output cannot be decoded, which the run warns about.
- **Sourcedata**: the caches the cache's `cache.toml` declares as `[[inputs]]`, one per line. *DANDI archive* means it declares none and reads the archive itself.
- **Used by**: the caches that declare it as an input.
- **Data**: the data under `derivatives/` on the cache's `derivatives` branch. A Zarr store counts the bytes of data it holds.
- **On disk**: the same files as they sit in a clone. A store's last chunk file is padded with newlines to the full chunk size, so a small cache takes a whole chunk per output; the padding compresses to almost nothing in git.
- **dist**: everything on the cache's `dist` branch, which is what it publishes, compressed.
- **Cache last updated**: when the `derivatives` branch last changed, colored by how long ago that was when the table was drawn: green when just updated, through amber, to red at three days or more.
- **Processed**: how many of the cache's candidates are recorded, from the `Progress:` line the last run wrote to its log under `logs/`. A dash means the latest runs did not write one: the cache predates that line in `dandi-cache-utils`, or it selects its own batch.
  Under it, in orange, a cache whose sourcedata is itself not fully processed shows how far it is end to end: its own fraction times that of every cache upstream of it that reports one. A cache done with half-done sourcedata stands at half. A cache upstream that reports no fraction counts as whole.

## Caches that need attention

Above the table, in red, are the caches whose last `Update` run on `main` failed and those with no update for three days or more. Nothing is drawn there when there are none. The TSV has the same in its `last_run_failed` and `stale` columns.

A cache that stops updating is also emailed about once, by the workflow, and again only if it recovers and then stops once more. While that email cannot be sent, the published TSV keeps its old numbers and the drawing stays current. This catches what no failure email reports: a schedule GitHub has turned off, runs that are always cancelled, or runs that fail before their job starts. An ordinary failed run is not emailed about from here, because the cache's own workflow does that.

GitHub does not say which runs were tests, so a failed run in testing mode is listed too, until the next run.

## Row order

The rows are ordered by their sourcedata: first by the longest chain of inputs from the DANDI archive, which is the diagram's column, then by where a cache's inputs sit among the rows above, so caches built from the same sources sit together. That is about how the diagram reads, left to right and then top to bottom, though Mermaid can reorder a column to uncross its arrows.

## Branches

- `main` holds [`code/dashboard.py`](../code/dashboard.py), which reads every cache through the GitHub API, and the workflow that runs it every hour.
- `dashboard` holds the drawing and its TSV. Every run replaces it with a single commit, so it has no history of its own.

## The diagram

The README's diagram of how the caches feed each other is written by hand from `python3 code/dashboard.py --mermaid`, since a README can only show a Mermaid diagram written into it. Run it again and paste the output when a cache is added or changes its inputs.
