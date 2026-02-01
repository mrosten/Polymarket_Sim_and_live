```markdown
# Live Linear Simulator: Strong Uptrend Detection Strategy

## Overview

This Python script simulates a "Strong Uptrend Detection" strategy in real-time using live data from Polymarket and Binance (or fallback to other sources). It's designed to mimic a trading bot that continuously scans prices and executes a trade when a strong uptrend is detected within a defined timeframe.

**Key Features:**

*   **Real-Time Data Fetching:** Retrieves price data from Polymarket (for market prices) and Binance/Coinbase/CoinGecko (for BTC prices).
*   **Robust Opening Price Logic:**  Implements a reliable mechanism for determining the opening price of each 15-minute window.
*   **Continuous Sampling:** Scans prices every 5 seconds from minutes 5 to 9 of each 15-minute window.
*   **Strong Uptrend Detection:** Utilizes a momentum-based strategy to identify strong uptrends.
*   **Dynamic Position Sizing:** Offers the option to use Bollinger Bands (BB) to adjust the position size based on volatility. Fixed sizing is also supported.
*   **Global Price Cap:** Includes a price cap to limit exposure to high-priced trades.
*   **Detailed Logging:** Logs trade executions, market data, and strategy decisions to a text file and a CSV file.

## Strategy

The simulator implements a strategy based on detecting a "Strong Uptrend" within a 15-minute window on Polymarket's BTC Up/Down market. The core logic involves:

1.  **Window Definition:**  The simulation operates within 15-minute windows (e.g., 0:00-0:15, 0:15-0:30, etc.).
2.  **Sampling:** From T+5:00 to T+9:00 (elapsed seconds 300-540), the script samples the "leader price" (the price of the asset that's higher than the opening price) every 5 seconds and stores it as checkpoints.
3.  **Uptrend Detection:**  It analyzes these checkpoints to identify an uptrend based on:
    *   **Strong Momentum:** The price increased by at least 0.10 (10 cents)
    *   **Consistency:**  At least 2 consecutive rising samples
    *   **Velocity:** Maintaining or accelerating (or neutral, if insufficient history)
4.  **High Confidence Entry:** If the price reaches 0.88+ and is rising, it triggers a trade with a smaller position size.
5.  **Bollinger Band Adjustment:** If enabled, the position size will be weighted using metrics from a Bollinger Band calculation.
6.  **Fallback Trade:** If no uptrend is detected by T+9:00 (540 seconds), a fallback trade is executed if certain conditions are met, based on where the price is with respect to the calculated Bollinger Bands.
7.  **Trade Execution:** Upon detecting an uptrend, the script executes a trade on the "UP" side of the Polymarket market.
8.  **Settlement:** At the end of the window, the simulator settles the trade based on whether the BTC price at the end of the window is higher or lower than the opening price.

## Requirements

*   Python 3.6+
*   `requests`
*   `asyncio`
*   `datetime`
*   `json`
*   `csv`
*   `os`
*   `sys`

To install the required packages, run:

```bash
pip install requests
```

## Usage

1.  **Clone the repository:**

    ```bash
    git clone <repository_url>
    cd <repository_directory>
    ```

2.  **Run the script:**

    ```bash
    python your_script_name.py
    ```

3.  **Configuration:**

    *   The script will prompt you to enter a starting balance. Default is 50.0.
    *   You'll also be asked to select position sizing mode: BB-weighted (Bollinger Bands) or fixed size.

## Configuration Details

*   **`DRIFT_THRESHOLD`:** A minimal percentage difference required between current BTC price and the window's open price to consider placing a trade. (Default: `0.0004` which is 0.04%).
*   **`STATE_FILE`:** (Not used in this version, but reserved for future persistent state).
*   **`LOG_FILE`:** Path to the log file (dynamically created with a timestamp).
*   **`csv_filename`:** Path to the csv file for logging detailed trade information.

## Simulator Parameters and Options

*   **`-b` or `--balance [VALUE]`:** Sets the initial balance of the simulation.
*   **`--fixed-size`:** Executes trades with fixed position sizing, ignoring Bollinger Band metrics.
*   **`--bb-size`:** (Default) Executes trades with position sizing weighted by Bollinger Band metrics.

## Logging

The simulator provides comprehensive logging:

*   **Console Output:** Real-time status updates are printed to the console.
*   **Text Log File:** A detailed text log file (`sim_live_v2_log_[timestamp].txt`) captures all trades, status messages, and strategy decisions.
*   **CSV Log File:** A CSV file (`sim_live_v2_detailed_[timestamp].csv`) stores detailed checkpoint data, including market prices, drift, Bollinger Band metrics, and trade information.  This CSV is useful for post-simulation analysis.

## Important Considerations

*   **Real-World vs. Simulation:** This script is a **simulation**. It does *not* execute real trades. It simulates trades based on live data.
*   **API Limits:** Be mindful of API request limits for Polymarket, Binance, Coinbase, and CoinGecko. Excessive requests may lead to temporary blocking.  The code includes throttling with asyncio sleeps.
*   **Market Volatility:** The simulated strategy is highly dependent on market volatility and can be affected by unexpected price swings.
*   **Error Handling:** The code includes error handling, but it may not cover all possible scenarios.  Review the logs for detailed information.
*   **Dependencies:**  Ensure all dependencies are installed before running the script.
*   **Offset Calibration:** The `btc_offset` value is important for aligning Binance prices with CoinGecko/Polymarket. The simulator tries to calibrate this offset, but it's advisable to monitor and adjust it as needed.

## Bollinger Bands

The simulator can use Bollinger Bands (BB) to adjust the position size of trades. The following metrics are calculated:

*   **SMA:** Simple Moving Average of recent prices.
*   **Upper Band:** SMA + 2 \* Standard Deviation.
*   **Lower Band:** SMA - 2 \* Standard Deviation.
*   **Band Width:** The difference between the upper and lower bands.
*   **Position:** The current price's position within the band (0.0 = lower band, 1.0 = upper band).
*   **Size Multiplier:** A multiplier applied to the base position size, ranging from 0.5x (at the edges of the bands) to 1.5x (at the middle of the band).

## Disclaimer

This simulator is provided for educational and informational purposes only.  It should not be considered financial advice.  Trading cryptocurrencies is inherently risky, and you could lose money.  Use this simulator at your own risk.
```
