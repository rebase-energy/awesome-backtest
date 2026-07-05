# Awesome Backtest [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source backtesting frameworks — with the design ideas behind each, for people who build trading systems (or their own engine).

Most "awesome" lists are link dumps. This one focuses on the *architecture and key insight* behind each backtesting engine — how it models time, orders, and state, and what tradeoff it makes to do so. The goal is that you can learn from how these engines are built, whether you're choosing one or writing your own.

## Contents

- [Comparison](#comparison)
- [Frameworks](#frameworks)
  - [Vectorized](#vectorized)
  - [Hybrid & lightweight](#hybrid--lightweight)
  - [Event-driven & institutional](#event-driven--institutional)
  - [Crypto-focused](#crypto-focused)
- [Design lessons for building your own engine](#-design-lessons-for-building-your-own-engine)
- [Data leakage: what can and cannot be guaranteed](#-data-leakage-what-can-and-cannot-be-guaranteed)
- [Papers](#-papers)
- [Contributing](#contributing)
- [License](#license)

## Comparison

| Framework | Language | Execution model | Core idea | Best for |
|---|---|---|---|---|
| [vectorbt](https://github.com/polakowo/vectorbt) | Python + Numba | Vectorized | Param sweep as an array dimension | Fast signal & parameter exploration |
| [backtesting.py](https://github.com/kernc/backtesting.py) | Python | Hybrid (precomputed indicators + event loop) | Minimal API done well | Single-asset research, learning, plots |
| [backtrader](https://github.com/mementum/backtrader) | Python | Event-driven (Lines storage) | Self-composing Lines abstraction | Classic feature-rich research |
| [zipline-reloaded](https://github.com/stefan-jansen/zipline-reloaded) | Python | Event-driven | Pipeline API for cross-sectional factors | Factor/ranking equity strategies |
| [Nautilus Trader](https://github.com/nautechsystems/nautilus_trader) | Rust + Python | Event-driven (message bus / actors) | Backtest⇄live parity | HFT-grade, production parity |
| [LEAN](https://github.com/QuantConnect/Lean) | C#/.NET + Python | Event-driven (modular) | Algorithm Framework decomposition | Institutional, multi-asset |
| [vnpy](https://github.com/vnpy/vnpy) | Python | Event-driven | Full-stack quant platform | Broad broker/exchange integration (Asia) |
| [Freqtrade](https://github.com/freqtrade/freqtrade) | Python | Event-driven | Crypto bot + hyperopt + ML | Crypto trading with a big community |
| [bt](https://github.com/pmorissette/bt) | Python | Vectorized | Composable Algo/Strategy tree | Portfolio allocation strategies |
| [pysystemtrade](https://github.com/robcarver17/pysystemtrade) | Python | Vectorized / config-driven | Rob Carver's systematic futures | Production futures research |
| [Jesse](https://github.com/jesse-ai/jesse) | Python | Event-driven | Great DX for crypto | Precise multi-timeframe crypto backtests |

## Frameworks

### Vectorized

**[vectorbt](https://github.com/polakowo/vectorbt)** — Backtesting as array operations instead of an event loop.

- **Core architecture**: Price and signal data live in 2D matrices where each column is an independent strategy instance (param combo × asset × time split). Vectorizable steps (indicators, signals) run as broadcast NumPy ops; the inherently sequential part (order fill → cash/position state) runs in Numba JIT loops that iterate once across all columns at C speed. A pandas `.vbt` accessor attaches its methods directly to Series and DataFrames.
- **Key insight**: Invert the loop. Event-driven engines run one strategy across all bars, then repeat per config; vectorbt packs thousands of configs into one matrix and processes them in a single pass — treating a hyperparameter sweep as just another array dimension. Grid search goes from hours to seconds.
- **Tradeoffs**: Path-dependent/stateful logic is awkward (you drop into Numba `order_func` callbacks); high memory use (every combo is materialized); steep learning curve; realism gaps vs true event simulation. Note the split between open-source `vectorbt` (Apache 2.0 + Commons Clause) and the paid `vectorbtpro`.

**[bt](https://github.com/pmorissette/bt)** — Flexible backtesting built on a composable tree of algorithms.

- **Core architecture**: Strategies are trees of small `Algo` components (select assets → weigh → rebalance) evaluated on a schedule, built on the `ffn` financial-functions library. Vectorized under the hood.
- **Key insight**: Portfolio and allocation logic expressed as reusable, composable building blocks rather than an imperative loop — allocation rules become trivially easy to recombine.
- **Tradeoffs**: Aimed at portfolio allocation and rebalancing strategies, not tick-level execution or intrabar order modeling.

**[pysystemtrade](https://github.com/robcarver17/pysystemtrade)** — Rob Carver's systematic-futures framework, from his books.

- **Core architecture**: Config-driven, largely vectorized pipeline for forecasting, position sizing, and risk scaling across a futures portfolio; supports live trading with Interactive Brokers.
- **Key insight**: A production-grade reference implementation of a *complete* systematic trading process — not just signal → order. Capital allocation, risk targeting, and diversification are first-class concerns.
- **Tradeoffs**: Opinionated and futures-centric; a research/production system rather than a quick-experiment library; steeper onboarding.

### Hybrid & lightweight

**[backtesting.py](https://github.com/kernc/backtesting.py)** — Minimal, single-asset backtesting done well.

- **Core architecture**: Two classes — `Strategy` (subclass it, `init()` once + `next()` per bar) and `Backtest` (the orchestrator). Indicators are precomputed vectorized via `self.I(func, ...)`, which wraps any TA library; the decision loop itself is event-driven. A `Broker` simulates fills, commission, margin, and trade state.
- **Key insight**: Deliberate minimalism — the API "fits on a page." It does single-asset backtesting well rather than everything shallowly, and the precompute-then-event-loop split gives speed without look-ahead. A built-in optimizer plus interactive Bokeh plots make it an excellent learning and DX tool.
- **Tradeoffs**: Single-instrument only (no native multi-asset portfolio); bar-level, not tick/HFT; limited order types; AGPL license.

### Event-driven & institutional

**[backtrader](https://github.com/mementum/backtrader)** — The classic, feature-rich Python framework.

- **Core architecture**: Vectorized *storage*, event-driven *execution* — data loads into columnar `Lines`, then a bar-by-bar `next()` loop runs. Everything (feeds, indicators, arithmetic results) is a `Line` with time-relative indexing (`[0]` = now, `[-1]` = previous), so `SMA(close)` and `close[0] > close[-1]` compose naturally. `Cerebro` orchestrates; Strategy/Indicator/Analyzer/Observer are cleanly separated. Minimum-period warm-up (`prenext`/`nextstart`) prevents indexing undefined history.
- **Key insight**: The unified, self-composing `Lines` abstraction plus metaclass-driven boilerplate elimination — ergonomics over raw speed. A rich broker model (Market/Limit/Stop/StopTrail/OCO/bracket orders, slippage, commission schemes) and live-trading adapters (IB/Oanda).
- **Tradeoffs**: Slow (pure-Python single-threaded loop); heavy metaclass magic hurts debuggability; upstream is effectively feature-complete/dormant (the community fork `backtrader2` patches modern-Python compatibility).

**[zipline-reloaded](https://github.com/stefan-jansen/zipline-reloaded)** — The maintained successor to Quantopian's zipline.

- **Core architecture**: Event-driven simulation replaying daily/minute bars; an algorithm is `initialize(context)` + `handle_data(context, data)` with state on `context`. Data is ingested into columnar *data bundles*. The standout is the **Pipeline API**: declare cross-sectional factors, filters, and classifiers over the whole universe, computed efficiently across all assets and dates and delivered as a per-day ranked table.
- **Key insight**: Pipeline cleanly separates *what to compute across the universe* from *how to trade it*, enabling factor/ranking strategies at scale — the design that powered Quantopian. Pluggable slippage/commission models and a trading-calendar abstraction (now the standalone `exchange_calendars`).
- **Tradeoffs**: US-equities-centric assumptions; bar model only (no tick); heavier setup. The original `quantopian/zipline` has been dead since Quantopian shut down in 2020 — use `zipline-reloaded` (Stefan Jansen), which tracks modern NumPy/Pandas.

**[Nautilus Trader](https://github.com/nautechsystems/nautilus_trader)** — HFT-grade event-driven platform with backtest⇄live parity.

- **Core architecture**: Single-threaded deterministic kernel; all components communicate only through a central MessageBus (Pub/Sub + Req/Rep) backed by a shared Cache. Strategies are Actors that subscribe to and emit messages — never calling each other directly. Time is explicit `UnixNanos` and event ordering is deterministic. A Rust core (via PyO3, async Tokio) provides speed; Python is the control plane.
- **Key insight**: Backtest, sandbox, and live all run the *same* kernel and engines (Data/Execution/Risk) — only the edges swap (simulated feed + matching engine vs real venue adapters), a ports-and-adapters design. Because strategies talk to a bus rather than a broker API, identical code deploys to production. The pattern to steal: isolate strategy logic behind a message bus, make data/execution pluggable adapters, drive everything off an explicit clock.
- **Tradeoffs**: Heavy and complex compared with lightweight libraries; steep learning curve; Rust+Python build friction; the message-bus indirection is overkill for simple vectorized research.

**[LEAN](https://github.com/QuantConnect/Lean)** — QuantConnect's institutional-grade open-source engine.

- **Core architecture**: Event-driven C#/.NET engine; a synchronized, time-ordered data feed pushes events through the algorithm. The same core runs backtest, live, and optimization — only pluggable interfaces swap: `IDataFeed`, `ITransactionHandler`, `IBrokerageModel` (per-broker fees/fills/margin). Algorithms in C# or Python. Multi-asset: equities, forex, futures, options, crypto.
- **Key insight**: The **Algorithm Framework** decomposes strategy logic into five swappable modules connected by typed objects: Universe Selection → Alpha (emits `Insight`s, not orders) → Portfolio Construction (`Insight` → `PortfolioTarget`) → Risk Management (adjusts or vetoes targets) → Execution (works targets into orders). The load-bearing idea: signal generation is separated from sizing and from execution via typed intermediates, so each module is independently swappable and reusable.
- **Tradeoffs**: Heavyweight (.NET runtime + Docker, large data conventions); the framework abstraction is overkill for a quick one-off (a simpler "classic" mode exists).

**[vnpy](https://github.com/vnpy/vnpy)** — Full-stack Python quant trading platform.

- **Core architecture**: Event-driven engine with a broad set of gateways to brokers and exchanges, plus a backtesting module; a modular app ecosystem (CTA, spread trading, options, and more).
- **Key insight**: One of the most-starred open-source trading platforms — its strength is breadth of real-world broker/exchange integration (especially Asian markets), not just backtesting.
- **Tradeoffs**: Large surface area; much of the documentation is China-focused; more platform than focused research library.

### Crypto-focused

**[Freqtrade](https://github.com/freqtrade/freqtrade)** — The dominant open-source crypto trading bot.

- **Core architecture**: Event-driven Python bot with integrated backtesting, hyperparameter optimization (hyperopt), and ML (FreqAI); connects to many crypto exchanges via CCXT.
- **Key insight**: A complete free crypto framework — strategy, backtest, optimize, and live-trade in one loop — with a very large active community and Telegram/UI control.
- **Tradeoffs**: Crypto-only; the strategy model is opinionated; live-trading crypto carries obvious risk.

**[Jesse](https://github.com/jesse-ai/jesse)** — Advanced crypto research framework with excellent DX.

- **Core architecture**: Event-driven; strategies as classes with clean lifecycle hooks; precise multi-timeframe and multi-route backtests; simple configuration and readable outputs.
- **Key insight**: Prioritizes developer experience and backtest precision for crypto — accurate fees and candles, and a small, legible API.
- **Tradeoffs**: Crypto-focused; smaller ecosystem than Freqtrade.

## 🧠 Design lessons for building your own engine

Recurring patterns worth stealing, distilled from the frameworks above:

- **Choose your point on the vectorized ↔ event-driven spectrum.** vectorbt's "invert the loop, make the param sweep an array axis" trades path-dependent flexibility for massive speed; true event simulation trades speed for realism. You can blend: backtesting.py precomputes indicators vectorized but decides in an event loop.
- **Get backtest/live parity via ports-and-adapters.** Nautilus and LEAN have the strategy talk to a message bus / typed API, never to a broker directly; only the edges (data feed, execution) swap between sim and live, so the same strategy code ships to production.
- **Separate signal → sizing → risk → execution with typed objects.** LEAN's `Insight → PortfolioTarget → Order` pipeline makes each stage independently swappable; backtrader's Strategy/Indicator/Analyzer/Observer split is the same instinct.
- **Treat cross-sectional computation as its own layer.** zipline's Pipeline declares universe-wide factors separately from the trading loop, so ranking thousands of assets scales.
- **Design against look-ahead bias structurally, not by discipline.** backtrader's minimum-period warm-up (`prenext`/`nextstart`), Nautilus's deterministic nanosecond clock, and `[0]` = now indexing make future data unreachable by construction.
- **Make data ingestion its own concern.** zipline data bundles, Nautilus's data catalog, and backtesting.py's library-agnostic `.I()` indicator wrapper decouple data and indicator sourcing from the engine.
- **Make optimization and determinism first-class.** Built-in optimizers and parameter heatmaps (backtesting.py, vectorbt) and single-threaded deterministic event ordering (Nautilus) give reproducible, explorable results.

## 🛡️ Data leakage: what can and cannot be guaranteed

Can a backtest *guarantee* no look-ahead bias? Within the engine, yes — by construction. For the full research process, no — only mitigation. Leakage lives at three levels, each with a different ceiling on what's provable.

### Level 1 — The engine: provable by construction

Make leakage **unrepresentable** rather than checked:

- **Push/streaming architecture.** The strategy never holds a reference to the full dataset — it receives events one at a time and can only accumulate what it has been given. The future doesn't exist in the strategy's address space, so causality is a property of the architecture, not of programmer discipline. This is the deepest reason event-driven engines (Nautilus's actor model) are trusted more than vectorized ones.
- **A causal operator algebra.** Build indicators from a closed set of causal primitives — `lag`, past-only `rolling`, `ewm`, `asof_join` — and you get a real theorem: *any composition of causal operators is causal*. Leakage becomes inexpressible. The danger of vectorization isn't the arrays, it's free indexing: `(x - x.mean()) / x.std()` silently uses the full-sample mean, i.e. the future.
- **Beware precompute-then-index.** Indexing discipline (backtesting.py's `self.I`) protects you from reading position `t+1`, but not from an indicator whose value *at* `t` was computed on the whole series (full-sample normalization, centered windows, two-sided filters). Structural safety requires indicators to be incremental, or verified causal.

### Level 2 — Verification: a checkable invariant

There's a crisp, testable property:

> **Truncation invariance:** for all `t`, `backtest(data[:t]).decisions == backtest(data).decisions[:t]`

If altering or deleting anything after `t` changes any decision made at or before `t`, you have leakage — by definition. As a CI check: run the full backtest, record the decision log, rerun on data truncated (or randomized) at random cut points, and assert the decision prefix is bit-identical. It's property-based testing, not proof, but it catches the entire class of "somebody indexed the future" bugs — including subtle ones in third-party indicators.

### Level 3 — The data and the researcher: no engine can save you

- **The dataset itself can embed the future.** Back-adjusted prices encode future splits/dividends into past values; survivorship-biased universes select on future knowledge of who survived; restated fundamentals overwrite what was actually known. The fix is **bitemporal data**: every record carries both *event time* (when it happened) and *knowledge time* (when it became known), and the engine delivers by knowledge time — Nautilus's `ts_event` vs `ts_init` split is exactly this. An engine can enforce knowledge-time causality, but only if the vendor recorded it.
- **The researcher is a leakage channel.** Every look at test results followed by a tweak leaks information from the "future" into the design. No runtime check detects this; mitigations are statistical — walk-forward analysis, held-out final periods touched once, purged K-fold with embargo for overlapping ML labels, and deflated Sharpe / PBO to correct for the number of trials (see [Papers](#-papers)). The ultimate arbiter is paper trading: the only backtest where the future is guaranteed absent because it hasn't happened yet.

### The practical stack

Methods to prevent leakage, strongest guarantee first:

| # | Method | Leakage it prevents | Guarantee | Seen in |
|---|---|---|---|---|
| 1 | **Push-based event delivery** — strategies receive events one at a time and never hold a reference to the full dataset | Strategy code reading the future | By construction — the future doesn't exist in the strategy's address space | Nautilus Trader (actors + MessageBus), zipline (`handle_data`) |
| 2 | **Incremental indicators / causal operator DSL** — indicators built only from causal primitives (`lag`, past-only `rolling`, `asof_join`) that update per event | Indicators whose value at `t` was computed on the whole series (full-sample normalization, centered windows) | By construction — composition of causal operators is provably causal | backtrader (Lines + minimum-period warm-up) |
| 3 | **Bitemporal timestamps** — every record carries event time *and* knowledge time; the engine delivers by knowledge time | Dataset-level leakage: restated fundamentals, back-adjusted prices, data known only later | Enforced by the engine — but only if the data vendor recorded knowledge time | Nautilus Trader (`ts_event` vs `ts_init`), point-in-time databases |
| 4 | **Truncation-invariance tests in CI** — assert `backtest(data[:t]).decisions == backtest(data).decisions[:t]` at random cut points | Any code path that indexed the future, including third-party indicators | Detection, not proof — property-based testing over sampled inputs | Roll your own (rare in frameworks; cheap to add) |
| 5 | **Trial-count tracking + deflated Sharpe / PBO** — log every backtest run and correct reported performance for the search that produced it | Researcher-level leakage: overfitting the test set through iteration | Statistical mitigation only — no runtime check can detect it | Deflated Sharpe ratio, CSCV/PBO (see [Papers](#-papers)) |

## 📄 Papers

Foundational papers on backtest overfitting, multiple testing, and leakage — the statistical side of the problem no engine architecture can solve.

| Paper | Authors | Year | Key idea |
|---|---|---|---|
| [The Probability of Backtest Overfitting](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2326253) | Bailey, Borwein, López de Prado, Zhu | 2015 | PBO: estimate the probability that a strategy selected in-sample underperforms out-of-sample, via combinatorially symmetric cross-validation (CSCV) |
| [The Deflated Sharpe Ratio](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2460551) | Bailey, López de Prado | 2014 | Correct the Sharpe ratio for the number of trials, non-normal returns, and track-record length — the "haircut" for having searched |
| [Pseudo-Mathematics and Financial Charlatanism](https://www.ams.org/notices/201405/rnoti-p458.pdf) | Bailey, Borwein, López de Prado, Zhu | 2014 | The readable manifesto: with enough trials, a spectacular backtest is *guaranteed* to exist by chance; minimum backtest length grows with trials |
| […and the Cross-Section of Expected Returns](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2249314) | Harvey, Liu, Zhu | 2016 | After accounting for the multiple testing behind 300+ published factors, the t-stat hurdle for a new discovery should be ~3.0, not 2.0 |
| [Backtesting](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2345489) | Harvey, Liu | 2015 | Practical haircut Sharpe ratios: how much to discount a reported backtest Sharpe given the (often unreported) search that produced it |
| [The Statistics of Sharpe Ratios](https://www.tandfonline.com/doi/abs/10.2469/faj.v58.n4.2453) | Lo | 2002 | Sharpe ratio standard errors depend on return autocorrelation — naive annualization can overstate performance by large factors |
| [Advances in Financial Machine Learning](https://www.wiley.com/en-us/Advances+in+Financial+Machine+Learning-p-9781119482086) | López de Prado | 2018 | Book: purged K-fold CV with embargo for overlapping labels, CPCV, meta-labeling — the standard reference for leakage-safe ML on financial data |

## Contributing

Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) for the inclusion criteria and entry format.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

To the extent possible under law, the contributors to this list have waived all copyright and related or neighboring rights to this work. See [LICENSE](LICENSE) for details.
