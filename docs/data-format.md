# Canonical data and venue normalization

Each stream covers one instrument at one venue. The canonical CSV header is
`timestamp_ns,sequence,order_id,price_ticks,quantity_lots,type,side`.
Timestamps are nonnegative signed 64-bit nanoseconds and may repeat. Sequence
numbers are nonzero unsigned 64-bit integers and must strictly increase.

Price ticks and quantity lots are positive integers except on snapshot markers
and cancellations, where both fields must be zero.

- A `Snapshot` row with ID 0 and side `Buy` opens a snapshot. A matching row
  with side `Sell` closes it. All rows, including both markers, must share one
  timestamp. Replay publishes the new book only after validating the end state.
- `Add` and `Modify` use a nonzero order ID and absolute price and size.
- `Cancel` removes the order identified by its nonzero ID.
- `Trade` records the resting side (`Buy` or `Sell`). A nonzero ID identifies
  the historical order to decrement. An ID of 0 leaves historical depth unchanged.

[Replay](../src/replay_engine.cpp) processes events in input order and counts
sequence gaps. It rejects time or sequence regressions, duplicate sequence
numbers, missing snapshots, crossed books and invalid field values.

## Binary v1

All multibyte integers are explicitly little endian. No native struct padding.
16-byte header: magic ASCII `MBACK001` (8), u16 version=1, u16 record size=48,
u32 symbol_id=1. Each 48-byte record:

| Offset | Type | Field |
| --- | --- | --- |
| 0 | u64 | timestamp_ns, limited to INT64_MAX |
| 8 | u64 | sequence |
| 16 | u64 | order_id |
| 24 | i64 | price_ticks |
| 32 | i64 | quantity_lots |
| 40 | u8 | type: Snapshot=0, Add=1, Modify=2, Cancel=3, Trade=4 |
| 41 | u8 | side: Buy=0, Sell=1 |
| 42 | u16 | flags=0 |
| 44 | u32 | symbol_id=1 |

Unknown version, record size, flags, symbol, enum and partial final record fail.
EOF at a record boundary is valid. External SHA256 detects whole-record data loss;
framing itself cannot detect removal of an entire trailing record.
`microback-convert input.csv output.mkt` validates the complete replay and writes via
a file inside an exclusively reserved temporary directory, publishing only after successful finish/close. CLI/Python dispatch
`.mkt` to binary, all other suffixes to CSV. Format contains no tick/lot metadata:
retain the dataset manifest, which defines units and provenance.

## Kraken v2 L2

Adapter: `microback.adapters.kraken`, collector: `scripts/collect_kraken.py`.
Uses public `wss://ws.kraken.com/v2`, BTC/USD depth 10, tick USD 0.1 and lot BTC
0.00000001 in this capture. Decode JSON numbers as Decimal; conversion uses exact
integer ratios and rejects misalignment, negative or overflowing units.
Preserve decimal lexemes for CRC32, apply all sequential updates per message,
truncate both sides to subscribed depth and verify every top-10 checksum. Obsolete
levels generate cancellations before replacement additions; stable synthetic IDs
identify aggregate side/price levels. These IDs do not identify exchange orders.

Canonical time is **local UTC receipt ns**, clamped nondecreasing by collector;
raw exchange timestamps remain in JSONL. Local sequence preserves received channel
and message order; Kraken has no cross-channel book/trade sequence. This models the
observed feed, including network delay, rather than claiming perfect matching-engine
time. Trade IDs are checked for duplicates/regressions and gaps counted. No silent
reconnection: errors fail collection/conversion; a new connection needs a fresh snapshot.
Book checksum cannot certify relative ordering of the separate trade channel.
Trades may be received after the matching book decrease; L2 execution consequently
has feed-order uncertainty in addition to queue uncertainty.

The Python adapter writes through a sibling file named by appending `.tmp` to
the output path. Use distinct paths for the raw input, CSV output and temporary
file. If the raw input is the temporary path, the adapter can truncate and then
delete it on failure. The collector's normal `.jsonl` to `.csv` naming keeps
these paths separate.

Official references: [book](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/book),
[trade](https://docs.kraken.com/exchange/api-reference/spot-websocket-v2/trade),
[checksum](https://docs.kraken.com/exchange/guides/websockets/book-checksum-v2).

## Collect a new Kraken sample

The collector overwrites existing files at the chosen path. Reserve
`data/raw/kraken-btc-usd.*` for the frozen research capture. The commands
below use a timestamped name for each new sample. Run them from the repository
root after [creating the virtual environment and Release build](../README.md#build-and-test).

```sh
.venv/bin/python -m pip install '.[data]'
capture="data/raw/kraken-live-$(date -u +%Y%m%dT%H%M%SZ)"
.venv/bin/python scripts/collect_kraken.py "$capture.jsonl" --seconds 120
build/release/microback-convert "$capture.csv" "$capture.mkt"
build/release/microback_cli "$capture.mkt"
```

Each live capture follows a different market path. To reproduce the
[published results](research/report.md#reproduction-and-verification), use the
original CSV and verify its SHA-256 against the [frozen capture manifest](datasets/kraken-btc-usd.json).
Raw captures stay local. Public API access does not establish redistribution
rights. The only venue sample in Git consists of three small book messages for
parser regression tests.

## Generate synthetic data

```sh
python3 scripts/generate.py data/generated/small.csv
python3 scripts/generate.py data/generated/1M.mkt --size 1M
python3 scripts/generate.py data/generated/10M.mkt --size 10M
python3 scripts/generate.py data/generated/100M.mkt --size 100M
```

The deterministic generator streams events to disk and writes a manifest with
the seed and SHA-256 digest. Git ignores generated streams. The 1M and 10M runs were
validated locally. The 100M option is available but has no published timing.
