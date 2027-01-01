# AI Trade Pro — Android Version 2.0

An **offline educational paper-trading app** built with Kotlin and Jetpack Compose.

## Version 2.0 features

- Dark dashboard with Dashboard, Signals, Portfolio, and History sections.
- Four selectable demonstration instruments: EUR/USD, GBP/USD, USD/JPY, and XAU/USD.
- Locally generated synthetic candles with selectable 15M / 1H / 4H / 1D aggregation. Tap **Generate Next Demo Candle** to advance the sample market; no network connection is used.
- EMA 9, EMA 21, and Wilder-style RSI 14 calculations from the generated close prices.
- Transparent rule-based Bullish / Bearish / Neutral signal labels.
- Virtual Buy/Long and Sell/Short positions.
- Configurable position size, stop-loss percentage, and take-profit percentage.
- Unrealized and realized P/L, position close controls, automatic stop/target checks after a generated candle, and closed-trade history.
- Risk limits: up to 10% of virtual balance per position, 30% combined open notional exposure, and five simultaneous positions.
- Confirmed reset control for the local demo account.

## Build the Android app

1. Install Android Studio with Android SDK Platform 35.
2. Open the `AITradePro` folder as an existing Android Gradle project.
3. Use JDK 17 and allow Gradle sync to finish.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. The debug APK is normally created at `app/build/outputs/apk/debug/app-debug.apk`.

Project configuration: Android Gradle Plugin 8.7.3, Kotlin 2.0.21, `minSdk` 26, `targetSdk` 35, version name 2.0.

## Important limitations

This is a local learning simulator, not an investment or trading product. Market prices and account results are synthetic examples, not live prices. The app has **no broker/MT5 connection, no real order execution, no live market data, and no machine-learning/AI prediction service**. A rule-based signal is not a trading recommendation. Do not use the displayed values to make real-money decisions.
