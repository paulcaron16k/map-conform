# Changelog

All notable changes to map-conform are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/). Before 1.0, a minor version may change behaviour;
each such change is listed.

## [0.3.0] - 2026-11-30

### Added

- The Clean-Landing Contract has a copy-ready reviewer snippet for target repos, in two
  variants: for a target always behind map-conform, and for one that keeps its own cleanup
  options for other pipelines. The README links it.
- The `int16`/`int32`/`int64` casts also read PostgreSQL integer literals: `0x`, `0o` and
  `0b` prefixes in any case (`0x1F`, `-0b101`, `0x_1F`) and single underscores between
  digits (`1_000`). The rest of the numeric grammar is unchanged.

### Changed

- **Breaking:** `to_int()` reads text as PostgreSQL reads a `bigint`: optional whitespace and
  sign, then decimal digits or a `0x`/`0o`/`0b` literal, with single underscores between
  digits. It no longer accepts `"7.0"` or `"1e3"`; use `round()`, `floor()` or `ceil()` for
  those. As a `bigint`, it refuses a value outside the 64-bit range (-2**63 to 2**63 - 1),
  from text or a number; use `to_decimal()` for wider integers. `to_int(True)` is 1 and `to_int(False)` is 0 (they were errors), so
  `to_int(to_bool(x))` lands 1 or 0 in a target with no boolean type. A non-finite float
  is now a step error rather than a crash.
- Booleans follow one rule in `to_bool()` and the `boolean` cast (row and columnar): the
  words, in any case, and then a number or numeric text as a counter: 0 or less is false,
  more than 0 true. So `2`, `"2"` and `"1.0"` are true and `-1`, `"-0.5"` and `"0.0"` false,
  where only 0 and 1 were accepted before. NaN is still an error.
- **Breaking:** a key property's column is never nullable, however it is declared or the
  tap types it: the output SCHEMA and Arrow schema mark it non-null, and a null or missing
  key fails the run, as a null in any `nullable: false` column does. Before, a key column
  declared without `nullable: false`, or typed nullable by the tap, let a null key through,
  which a merge can't match and a primary key refuses. `set_null` on a key column is a spec
  error.

### Fixed

- A boolean member of a `struct` or `list` read only `true` and `false`. It now reads the
  spec's `boolean` words (`yes`, `on`, `t`, ... in any case, surrounding ASCII whitespace
  ignored) and then numbers as counters, as a boolean column does.

## [0.2.0] - 2026-11-23

### Added

- The spec reference lists every `parse` option for each type, with its default, and the
  date format keywords, all generated from the code.
- Cookbook recipes for European and Swiss formats, bad values and the rejects file, hashes
  and fake names, parquet BATCH files, nested objects, the `_sdc_*` columns, moving from
  stream maps (with the output differences), and how a spec is applied.
- `engine: row` (in `defaults`, a stream or a column) runs parquet BATCH files row by row:
  the reference to compare a vectorised result against.
- The mapper logs whether each stream's BATCH files run columnar or row-wise, and why
  (INFO once per stream, DEBUG per file).

### Fixed

- A column's `flatten: true` without a `shape` was ignored. It now flattens the column
  from the tap's schema, whatever `nested` is; its leaf columns can be declared.

- Configuration errors start "Problems in" and name the file or plan, instead of "Invalid".

- A vector cast now hands every value to the row path when an option it does not implement
  is set, instead of relying on a hand-kept list of grammar options.

- The default `pytest` run no longer needs the network: the e2e test is opt-in
  (`-m e2e`), and CI runs it in the test matrix.

- A `|` in a spec reference cell no longer splits its table row.

- `spec validate` compiles every plan, so a typo in a step or `parse` option, an unknown
  step or name, or a type mismatch fails validation rather than the run. Without
  `--catalog`, problems in a tap column with no declared type are warnings. It takes
  `--allow-python-udfs`, as `spec explain` does.

- A problem with a `parse` option is reported at `columns.<c>.parse.<key>`, not under
  `transform`.

- `map-conform functions` reported no step as vectorised. It now lists the engines that
  vectorise each step and cast (`engines`, `cast_engines` in `--json`), from the kernel
  tables themselves.

## [0.1.0] - 2026-11-23

The first release: a Singer/Meltano inline mapper that conforms names, types, values and
metadata so targets receive clean data.

### Added

- **Conform spec** (YAML or JSON, `spec_path` or inline): strict parsing with every problem
  reported at its path, `${var}` and `${env:NAME}` substitution, inheritance from
  `defaults` through stream globs to exact names, macros with parameters, and a generated
  JSON Schema (`map-conform spec schema`).
- **Types and casts** to declared canonical types: integers, floats, exact decimals,
  strings, booleans, dates, times, timestamps with and without zone, UUIDs, binary, JSON,
  structs and lists. The casts clean text on the way: currency, thousands separators,
  accounting negatives, percentages, locales, null tokens, Excel serial dates, epoch times,
  time zones with DST policies, yes/no words.
- **Name conforming**: snake_case with camelCase splitting, ASCII transliteration with a
  bundled table, reserved words of PostgreSQL, DuckDB and Snowflake, length limits with hash
  truncation, collision checks, nested member names, stream prefixes and aliases, and the
  `naming: sdk` preset matching the Singer SDK byte for byte.
- **Builtin steps** for text, numbers, temporals, privacy (hash, mask, set_null,
  redact_date, mask_number, mask_hidden, tokenize) and fake data (the `faker` extra).
- **Expressions**: a sandboxed Python subset compiled once per column, with a function
  library; `expr`, `case` and `when` steps; derived columns in dependency order; stream
  `filter`; `fields` for nested members; UDFs from installed packages or, opted in, from
  project modules.
- **Errors**: `on_error` (`raise`, `null`, `keep`, `reject`), a reject sink (JSONL or
  parquet), reject and null rate limits checked before each STATE, and per-stream metrics.
- **`_sdc_*` metadata columns** with Singer SDK semantics, when `add_record_metadata` is
  true.
- **BATCH**: parquet and JSONL manifests over fsspec, conformed into new files with the
  declared Arrow schema, or into RECORD messages; a columnar Arrow engine that gives exactly
  the row path's results, `case` lowering, and the `polars` engine (extra).
- **Flattening** with Singer SDK semantics, and from a declared JSON `shape` that keeps the
  output schema stable when the tap's schema drifts.
- **SDK compatibility**: `stream_maps`, `stream_map_config`, `faker_config` and
  `flattening_*` settings accepted unchanged, checked against the SDK's own mapper tests.
- **Tools**: `spec validate`, `spec explain`, `spec import` (from a catalog, Zamboni
  `columns` or SDK stream maps), `spec export --zamboni`, `doctor` and `functions`.
- **Docs**: README, a generated spec reference, and a cookbook whose examples are tested.
