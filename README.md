# Live-Trading-Platform

# Live Trading Platform

A simulated end-to-end trading system built on live cryptocurrency market data. The goal is to replicate the core architecture of an institutional systematic trading platform — market data ingestion, order management, execution simulation, risk controls, and transaction cost analytics — at solo-project scale, using live L2 data from Coinbase.

**Status: early development.** This README is the design spec; components are being built in the order listed in the roadmap below.

## Why crypto data

Live L2 (order-book depth) data for equities is expensive and licensed; Coinbase publishes it free over WebSocket, and the market runs 24/7. The asset class is incidental — the architecture lessons (book reconstruction, order lifecycle management, fill simulation, TCA) are identical to those in equities and fixed income systems.

## Target architecture

```
                    ┌─────────────────────────────────────────────┐
                    │                 MONITORING                  │
                    │   feed health · latency · P&L dashboards    │
                    └─────────────────────────────────────────────┘
                            ▲               ▲              ▲
┌──────────────┐    ┌──────────────┐    ┌─────────┐    ┌──────────────┐
│  MARKET DATA │    │     OMS      │    │  RISK   │    │  EXECUTION   │
│              │    │              │    │         │    │  SIMULATOR   │
│ Coinbase WS  │───▶│ order state  │───▶│pre-trade│───▶│ fill model   │
│ L2 feed      │    │ machine,     │    │ checks, │    │ vs. live     │
│ book recon-  │    │ positions,   │    │ kill    │    │ book, TWAP/  │
│ struction    │    │ P&L          │    │ switch  │    │ VWAP algos   │
└──────┬───────┘    └──────────────┘    └─────────┘    └──────┬───────┘
       │                                                      │
       ▼                                                      ▼
┌──────────────┐                                       ┌──────────────┐
│ TICK STORAGE │                                       │     TCA      │
│ Parquet +    │──────────────────────────────────────▶│ slippage vs. │
│ kdb+         │        replay for backtesting         │ arrival,     │
└──────────────┘                                       │ markouts     │
                                                       └──────────────┘
```

## Components

**Market data ingestion.** Subscribes to Coinbase's WebSocket L2 channel, maintains a locally reconstructed limit order book from incremental updates, and validates integrity (sequence-gap detection, resubscribe-and-resync on gaps). Ticks are persisted to Parquet for replay and to kdb+ for time-series queries.

**Order management (OMS).** Paper-trading order lifecycle: new → acknowledged → partially filled → filled / canceled / rejected, with position keeping and real-time P&L against the live mid.

**Risk.** Pre-trade checks in the order path — max position, max notional, fat-finger price bands — plus a global kill switch.

**Execution simulation.** Fill model against the live observed book: marketable orders fill by walking the book; passive orders track an estimated queue position based on volume trading through their price level. TWAP/VWAP parent-order slicing on top.

**Backtesting.** Replays recorded tick data through the same strategy interface used in live simulation, so strategies run identically in both modes.

**Analytics & monitoring.** Transaction cost analysis (slippage vs. arrival price, markouts at multiple horizons) and operational dashboards (feed health, message rates, end-to-end latency).

## Roadmap

| Phase | Scope | Status |
|-------|-------|--------|
| 1 | WebSocket ingestion, order-book reconstruction, gap detection, tick storage | In progress |
| 2 | Paper-trading OMS: order state machine, positions, P&L, pre-trade risk, kill switch | Planned |
| 3 | Execution simulator: fill model, queue-position estimation, TWAP/VWAP | Planned |
| 4 | Backtester: tick replay through the live strategy API | Planned |
| 5 | TCA reporting and monitoring dashboards; design writeup | Planned |

## Stack

Python · Coinbase Advanced Trade WebSocket API · Parquet (pyarrow) · kdb+/q · Grafana (planned)