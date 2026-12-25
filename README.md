# PruneReceipt v1.0

[配布ZIPをダウンロード](./PruneReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline Parquet row-group pruning and layout comparison, for analysts reviewing a filtering workload before choosing a file layout. It shows which row groups the native Arrow metadata filter retains, which actually contain matching records, and whether a second layout can be compared without changing any data.

Free local command-line application. Python 3.10+ with PyArrow 25.0.1. The test suite also uses pandas 2.2.3 for a separate end-user consumer check. No network, account or paid API is required.

## Why this exists

Parquet stores grouped rows and column statistics. Arrow's ParquetFileFragment.split_by_row_group(filter=...) returns fragments whose row-group metadata does not rule out a predicate. A surviving row group can contain no matching row, for example when its column summaries cannot encode dependencies between columns. Missing or incomplete statistics may also limit pruning. The native filtering scanner then applies the predicate to the records.

PruneReceipt uses that actual Arrow API, reads every row group without pushdown to determine exact matching IDs, and separately runs a native filtered scanner. It records candidate groups, verified matches, empty candidates, group statistics, and the compressed-byte sum of relevant column chunks. It compares two layouts only after checking the complete supported row content by stable ID. It is an audit tool, not a new pruning engine, nor a claim about physical disk bytes read.

## Quick start

From the extracted PruneReceipt directory, use a local Python environment with the listed free packages (requirements.txt). Run:

    python prune_receipt.py examples/interleaved.parquet examples/predicate.json
    python prune_receipt.py examples/interleaved.parquet examples/predicate.json --candidate examples/clustered.parquet --output review.json

Use py -3 if that is how Python is invoked on Windows. The output is JSON; the input files are never intentionally replaced. Existing output paths are refused.

Included synthetic examples:
- Interleaved and clustered contain exactly the same 16 records and use four row groups. The predicate x≥10 AND y≥10 matches three IDs. Interleaved retains all four groups, two of which have no match despite complete metadata. Clustered retains one group, which has all three matches.
- Clustered with statistics disabled retains all four groups for the same predicate; the matched records are unchanged. The report records the difference without assuming a physical I/O speedup.
- Drift changes one record's x value without changing its ID. The comparison correctly refuses to rank layout candidates.
- Native pandas.read_parquet(engine="pyarrow", filters=...) independently returns the same three matching IDs in each same-data example.

## Input contract

Each file must contain one unique non-null UTF-8 string column named id (global unique ASCII token IDs using letters/digits/dot/underscore/hyphen, 1–64 characters), plus 1–12 flat int64 data columns. Values may be null. Data-column names use ASCII letters, digits and underscore, beginning with a letter, at most 32 characters. No user-provided SQL or executable predicate expression.

Supply a JSON predicate such as:

    {
      "op": "and",
      "args": [
        {"op":"ge","column":"x","value":10},
        {"op":"ge","column":"y","value":10}
      ]
    }

Comparison ops eq/ne/lt/le/gt/ge require column and value (an int64 JSON integer). Use is_null or is_valid with column only; and/or with 2–8 expressions in args; not with one arg. Predicates are bounded to depth 8 and 64 nodes; field id is not a predicate column. Ordinary comparisons against NULL produce unknown; AND, OR and NOT follow three-valued/Kleene logic, and only true rows match. NULL is not NaN; floating-point fields are outside this subset.

## Receipt

For each file:
- SHA-256, physical file size, data and predicate field names.
- Native candidate row-group indices, group/row totals, zero-match candidate rows/groups and metadata completeness indicators.
- Per row group: original ordinal row offset, native candidate status, exact matching IDs from unfiltered full reading, visible null/min/max statistics (min/max decimal strings), and projected compressed chunk byte proxy (id + predicate columns).
- Native scanner result discrepancies (missing, extra, duplicates), and rows that matched in full reading but were unexpectedly excluded. Such a discrepancy blocks a layout comparison.

The field candidate_missing_stats_groups includes all retained groups with an absent or incomplete predicate-column statistic. Complete_for_model is a presence check: null count and min/max unless the whole group is null. It does not establish correctness, optimality or why Arrow retained a group. Complete-statistic zero-match groups demonstrate that completeness is not identical to selectivity.

Candidate projected chunk bytes sum the footer's total_compressed_size for id and predicate-column chunks of the retained groups. This is a proxy only. It does not include all footer/header/cache/read-ahead overhead, page-level filtering, dictionary reuse or actual disk/network I/O. Candidate group/row counts likewise describe native metadata candidates, not instrumented physical reads. Different row-group sizes make the raw group count alone an inadequate comparison.

When a second file is supplied, sorted field names and values of every supported row (including null) must exactly match by unique ID. Field order may differ; row order/row-group placement may differ. Field metadata, comments and non-data metadata are not compared. Schema drift, added/removed IDs, changed values or native scanner disagreement produce a noncomparable receipt, with drift counts and up to 20 affected IDs. For comparable inputs, candidate-minus-baseline metrics are reported (negative numbers indicate fewer candidate groups/rows/chunk bytes in the candidate layout, not measured runtime savings). The CLI exits 2 on malformed/unsupported input, output path refusal or noncomparable audit. A valid drift/disagreement audit still writes the receipt when requested.

## Verification

Verified locally with Python 3.12.16 / PyArrow 25.0.1 / pandas 2.2.3. No second PyArrow installation was available. Independent construction uses known logical rows, random Parquet layouts, and a separate signed three-valued truth evaluator; it does not get matching IDs from application output or Arrow filter pushdown.

- 144 layout comparisons, 288 native Parquet files, 9,150 row instances, 2,517 row groups, 3,651 column-statistic checks.
- 288 filtered scanner result sets agreed with full-scan truth; no group with a genuine match was pruned in these fixtures. 1,912 retained/605 excluded groups, 682 retained groups had no match; 66 of those had complete predicate-column statistics. 1,217 candidates had absent/incomplete stats.
- 12 separate-process CLI randomized cases and 80 additional guards (including null/Kleene semantics, drift refusal, invalid schema/IDs, external column chunks, output safety, actual pandas reads, and simulated scanner-disagreement receipt guards).
- Bundled examples and their receipts regenerated identically in the tested environment.

    python tests/oracle.py
    python tests/guards.py

Read verification/ for machine-readable results. Tests have no network dependency. To regenerate bundled example files use tests/fixtures.py after moving the existing examples directory aside; the CLI refuses to overwrite existing receipts.

## Scope

One or two explicitly supplied local Parquet files, each up to 64 MiB compressed file size, 256 MiB advertised total uncompressed chunk size, 100,000 rows, 512 nonempty row groups, 13 columns and 64 KiB predicate JSON. The limits are guards, not resource guarantees for adversarial/corrupt files. No external column chunks, directories, partitioned data lakes, hidden storage metadata, decimals, floats, timestamps, nested types, encryption, SQL execution, re-layout writer, physical I/O instrumentation or GUI. The full audit deliberately reads every supported row and therefore is intended for manageable representative snapshots, not as a faster query executor. No production workload or other Arrow version has been verified. Receipts contain matching IDs and visible column statistics; keep sensitive data local.

## Primary sources

- Apache Arrow v25.0.1 ParquetFileFragment, split_by_row_group, scanner behavior: https://arrow.apache.org/docs/25.0/python/generated/pyarrow.dataset.ParquetFileFragment.html
- Apache Parquet file and row-group concepts: https://parquet.apache.org/docs/file-format/ and https://parquet.apache.org/docs/concepts/
- Apache Parquet page-level metadata (distinct from this row-group proxy): https://parquet.apache.org/docs/file-format/pageindex/

MIT license. All bundled examples and test data are synthetic.
