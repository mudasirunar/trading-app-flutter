# Trading App — Real-Time Paper Trading & Market Terminal

A cross-platform Flutter paper-trading and stock market terminal powered by a Geometric Brownian Motion (GBM) market simulation engine, custom Canvas financial charts, multi-BLoC reactive state management, and native iOS UIKit bridges.

---

## Key Features

### Market Data & Custom Financial Charting
- **Stochastic Market Engine (`SimulatedExchangeDataSource`)**: Streams live market ticks every 1.5 seconds using Geometric Brownian Motion with Box-Muller Gaussian variates, sector volatility, mean-reverting drift toward `openPrice`, and institutional bid/ask spreads (0.02%–0.04%).
- **Live OHLCV & Sparklines**: Maintains 25-point sliding sparklines and live mutating OHLCV candles across 5 timeframes (`1D`, `1W`, `1M`, `3M`, `1Y`).
- **Zero-Package Financial Chart (`InteractiveFinancialChart`)**: Custom `CustomPaint` (`_FinancialChartPainter`) rendering Candlestick and Line/Area charts, volume histograms, and haptic touch-scrubbing crosshair tooltips.
- **Watchlists & Real-Time Price Alerts**: Curated watchlists and tick-evaluated target-price alerts that trigger a root-overlay `InAppAlertBanner`.

### Paper Trading Engine & Portfolio Ledger
- **Order Execution (`TradingBloc`)**: Supports **Market** (instant fill), **Limit**, and **Stop-Loss** Buy/Sell orders with buying-power and share-balance validation and a $1.00 simulated fee.
- **Escrow & Cost-Basis Accounting**: Reserves cash on pending Buy orders, issues price-improvement refunds on favorable Limit fills, refunds cash on order cancellation, and tracks weighted average cost basis with live mark-to-market P&L.
- **Transaction Ledger & Local Persistence**: Full execution ledger (`TransactionModel`) with local persistence for auth, portfolio, watchlist, alerts, and theme preferences via `SharedPreferences`.

### Cross-Platform UI & Native Controls
- **Native iOS Swift PlatformViews**: Integrates native UIKit tab bars and segmented controls via `UiKitView` (`NativeTabBarFactory`, `NativeSegmentedControlFactory`, `NativeSegmentedTabsFactory`).
- **Spring-Physics Android Navigation**: Custom draggable `LiquidGlassBottomBar` powered by dual `SpringSimulation` physics.
- **Theming & Haptics**: Dedicated `SettingsScreen`, `ThemeCubit` light/dark switching, and centralized `AppHaptics`.

---

## Architecture

Layered **BLoC architecture** with interface-driven repositories and decoupled cross-BLoC stream pipelines:

```text
lib/
├── blocs/          # AuthBloc, MarketBloc, TradingBloc, WatchlistBloc, AlertsBloc, ThemeCubit, AppBlocObserver
├── core/           # Theme, widgets (LiquidGlassBottomBar), haptics, formatting utilities
├── models/         # Instruments, OHLCV candles, orders, holdings, transactions, alerts
├── repositories/   # Interface contracts (IAuth, IMarket, ITrading, IWatchlist, IAlerts) & implementations
├── services/       # SimulatedExchangeDataSource (GBM engine), LocalStorageService (SharedPreferences)
├── views/          # dashboard, discovery, instrument_detail, portfolio, trading, watchlist, alerts, auth, settings
└── main.dart       # App bootstrap & MarketBloc.stream -> TradingBloc / AlertsBloc reactive wiring
```

- **Cross-BLoC Reactive Pipeline**: `MarketBloc.stream` feeds live price ticks directly into `TradingBloc` (order matching and live mark-to-market P&L) and `AlertsBloc` (target-price evaluation) without tight coupling.
- **Deterministic Testing**: `SimulatedExchangeDataSource` accepts an injectable `randomSeed` for reproducible unit and BLoC tests.

---

## Tech Stack

- **Framework**: Flutter & Dart 3 (Android, iOS)
- **State Management**: `flutter_bloc` (`^8.1.6`), `equatable` (`^2.0.7`)
- **Persistence**: `shared_preferences` (`^2.3.2`)
- **Graphics & Native UI**: Flutter `CustomPaint` (Canvas), `SpringSimulation`, Swift UIKit `UiKitView` PlatformViews
- **Testing & Linting**: `flutter_test`, `bloc_test` (`^9.1.7`), `flutter_lints` (`^6.0.0`)

---

## Getting Started

### Prerequisites
- Flutter SDK installed and configured for Android and/or iOS.

### Run Locally
```bash
flutter pub get
flutter run
```

### Build Release APK
```bash
flutter build apk --release
```

### Run Test Suite
The repository includes **19 automated test files (~115 unit, BLoC, and widget test cases)** covering trading math, GBM market simulation, custom chart rendering, order tickets, and platform controls:
```bash
flutter test
```
