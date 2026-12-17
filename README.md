[![make.fun · u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce](https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce.svg)](https://make.fun/bounty/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce)
[![rank](https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/mohamad824/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce-v1/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce)
[![reward](https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/mohamad824/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce-v1/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce)

# Fastest Nested JSON Flattener to Dotted CSV

`main.ts` (plain JavaScript, run as `node main.ts` per the competition
rules) reads the single JSON file in `/input`, flattens nested objects
into dotted column names, and writes the CSV table to `/output/<id>.out`.

Approach: one `JSON.parse`, one recursive walk per row interning column
names to integer ids via a null-prototype object (so `__proto__` and
friends are ordinary columns), cells stored pre-escaped in flat parallel
arrays, column names sorted once with the default UTF-16 string sort,
then rows rendered either by sparse-array `join(',')` (dense tables) or
by sorting each row's few cells and filling empty runs with
`','.repeat(gap)` (very wide sparse tables, ~30% faster there in
in-process benchmarks). Output is flushed in ~64 KiB pieces.

Cells: strings as-is, numbers as `JSON.stringify` writes them,
`true`/`false`, null/missing empty, arrays as compact JSON text, empty
objects contribute no column. Fields are quoted exactly when they
contain a comma, double quote, LF or CR, with inner quotes doubled;
every line ends with one LF.

Verified byte-for-byte against all five public examples (including the
0.8 MB practice file) plus hand-checked edge cases: `__proto__` /
`constructor` keys, dotted-key/nested-path column merging, one-element
arrays needing quotes, 32-level nesting, exponent numbers, empty
rows, and a wide-sparse table exercising the gap-repeat path.
