# microback

microback is a C++20 backtesting engine with a Python interface. It replays an
order book and simulates what happens between a trading decision and an order's
arrival. In one regression test, a buy decision is made when the best ask is
102 ticks. By arrival it has moved to 110. The market buy fills at 110, while a
buy limit at 102 rests.

[Follow the event loop](src/execution.cpp#L290) ·
[Read the latency regression](tests/cpp/test_execution.cpp#L162) ·
[See the benchmark results](docs/benchmarks/optimized/report.md)

## Run the demo

The demo needs Git, Bash, Python 3.10+ and a C++20 compiler (GCC or Clang).
Use a Git clone because the research script records the commit and working
tree status in each experiment manifest. A ZIP download lacks that metadata.

```sh
git clone https://github.com/alanj5/microback.git
cd microback
bash scripts/demo.sh
```

The script builds and installs the Python package in `.venv`, generates synthetic
market data, and writes plots and tables to `output/demo`. It needs no Kraken
capture or credentials. With that synthetic data in place, run
`.venv/bin/python examples/research.py` to see a backtest summary and a four-row
parameter sweep in the terminal. The generated stream exercises actual fills.
The fallback fixture in the example can finish without any fills.

![Recorded Kraken midpoint with simulated buy and sell fills](docs/research/kraken/fills-vs-midpoint.png)

The chart comes from a separate backtest on a roughly two-minute Kraken BTC/USD
capture. The line is the recorded midpoint and the triangles are simulated fills.
See the [research report](docs/research/report.md) for the latency and queue
experiments, and the [data guide](docs/data-format.md) for collection and the
[frozen capture manifest](docs/datasets/kraken-btc-usd.json). The raw capture is
kept locally outside Git.

## How it works

The engine validates and replays CSV or binary events into a historical order
book. Each price level in that book stores orders FIFO, with an index for
cancellation by ID. Simulated orders are tracked separately. The scheduler
applies a configurable delay to submissions and cancellations, then the
execution model handles market and limit orders, partial fills and fees.
Portfolio accounting and submission risk use integer quantities and checked
integer arithmetic.

The event loop, imbalance strategy and market maker run in C++ to avoid a
Python call on every market update. Python configures each run through pybind11
and turns the results into pandas tables for comparing fills, positions and
P&L across parameter sweeps.

Displayed L2 depth gives quantities at each price. The simulator estimates order
positions within that depth and assumes passive fills occur on same-price
historical prints. Kraken events use local receipt time. The
recorded market path stays fixed as simulated orders trade against it.

[Architecture](docs/architecture.md) · [Execution model](docs/execution-model.md) ·
[Accounting and risk](docs/accounting-risk.md) · [Python API](docs/python-api.md) ·
[Model limits](docs/assumptions.md)

## Build and test

The native build commands below require CMake 3.24+ and Ninja on your
`PATH`. The first build fetches Catch2 from GitHub. Run these commands from
the repository root.

```sh
cmake -S . -B build/debug -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build/debug --parallel 4
ctest --test-dir build/debug --output-on-failure

cmake -S . -B build/release -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build/release --parallel 4
ctest --test-dir build/release --output-on-failure

python3 -m venv .venv
.venv/bin/python -m pip install '.[test]'
.venv/bin/python -m pytest tests/python -q
```

After the Debug build, run the opening example on its own:

```sh
./build/debug/microback_tests 'Latency blocks unrealistically favourable stale-book fills'
```

`microback_cli events.csv` reconstructs the historical book.
`microback-convert input.csv output.mkt` validates the stream and writes portable
48-byte binary records. See the [data format](docs/data-format.md#binary-v1).

The native suite has 52 CTest cases and the Python suite has 13 tests.
[GitHub Actions](https://github.com/alanj5/microback/actions/workflows/ci.yml)
runs GCC and Clang Debug/Release, Clang ASan/UBSan, formatting, Python wheel
checks and benchmark smoke. The [engineering log](docs/checkpoints.md) records
the local commands, compiler issues and follow-up fixes.

## Measured results

On an Apple M4 with LLVM Clang 23.1.2 Release, replacing full-depth copies with a
direct price-level lookup reduced median CPU time from **1,164.27 to 60.59
ns/event** in the 1M-event, 100-level execution-update benchmark, across five
repetitions per version. That benchmark excludes strategy execution and result
history. Separately, baseline 10M-event binary replay measured **63.71
ns/event**, compared with **233.70 ns/event** for CSV. [Benchmark protocol and raw data](docs/benchmarking.md)

In the frozen Kraken run, the imbalance strategy made about **$0.017 gross**
and lost **$6.56 net** after the configured fees at zero latency. At 250 µs, it
recorded 357 fills versus 403 at zero latency. These results illustrate how
execution assumptions affect a short backtest. [Research results and reproduction](docs/research/report.md)
