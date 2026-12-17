> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# US Stock Data

![Downloads](https://img.shields.io/github/downloads/akane-cooo/us-stock-data/total)

[简体中文](./README.zh.md)

## 1. Introduction

Daily U.S. stock data in [Qlib's](https://github.com/microsoft/qlib) binary format **since 2018-01-02**. Each release is named after the latest trading date in its calendar (`YYYY-MM-DD`). A new release is expected after each trading day.

The list currently contains 500+ stocks: [us_stock_list.csv](./us_stock_list.csv). If you would like specific stocks included, feel free to open an issue.

## 2. Release Data Structure and Fields
Download `us_stock-YYYY-MM-DD.tar.gz` from the release page.

### Released data structure
```text
us_stock/
├── calendars/
│   └── day.txt                  # Trading dates, one per line
├── instruments/
│   └── all.txt                  # Symbol, first date, and last date (tab-separated)
└── features/
    └── <symbol>/                # Lowercase stock symbol, such as aapl
        └── <field>.day.bin      # One binary file per field
```
### Stock data fields:
**Note**: All fields have been adjusted using adjustment factors. Open, high, low, close, and VWAP are multiplied by the adjustment factor, and trading volume is divided by the same factor.
| Field | Description |
| --- | --- |
| `open` | Opening price |
| `high` | Highest price during the trading day |
| `low` | Lowest price during the trading day |
| `close` | Closing price |
| `volume` | Trading volume |
| `vwap` | Volume-weighted average price |
| `factor` | Factor value supplied by the source data |

## 3. How to Use the Data
Install qlib: `pip install pyqlib`

```python
import qlib
from qlib.config import REG_US
from qlib.data import D

# initialize qlib
qlib.init(provider_uri="data/us_stock", region=REG_US, kernels=1)

# read stock data frame
symbols = ["AAPL", "MSFT"]
start, end = "2026-09-01", "2026-11-20"
fields = ["open", "high", "low", "close", "volume"]

bars = D.features(
    symbols,
    ["$" + field for field in fields],
    start_time=start,
    end_time=end,
    freq="day",
)

# filter and rename columns
bars.columns = fields
df = bars.reset_index().rename(columns={"instrument": "symbol"})

print(df.head())
```

## 4. Contributing

You are welcome to open issues for data problems, bug reports, and suggestions. If you report a data problem, please include the release date, stock symbol, and affected trading dates when available.

This project does not accept pull requests.

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
