# Day 34 — Handling Date and Time

Parsing string timestamps into pandas `datetime64` and extracting calendar, clock, and elapsed-time features.

## What's Inside

| File | Description |
| --- | --- |
| [day34.ipynb](day34.ipynb) | 43 cells (34 code, 9 markdown) extracting date, time, and timedelta features |
| `orders.csv` | Order timestamps dataset (1,000 rows: `date`, `product_id`, `city_id`, `orders`) |
| `messages.csv` | Message timestamps dataset (1,000 rows: `date`, `msg`) |

## Key Concepts & Walkthrough

- Converts string columns with `pd.to_datetime()`.
- **Date features (`orders.csv`):** `.dt.year`, `.dt.month`, `.dt.month_name()`, `.dt.day`, `.dt.dayofweek`, `.dt.day_name()`, `date_is_weekend` flag, `.dt.isocalendar().week`, `.dt.quarter`, and `semester` via `np.where`.
- **Elapsed dates:** Computes `today - date['date']`, `.dt.days`, and approximate months (`days / 30.44`).
- **Time features (`messages.csv`):** `.dt.hour`, `.dt.minute`, `.dt.second`, `.dt.time`, and time differences in seconds, minutes, and hours using `np.timedelta64`.

## Interview Quick-Hits

- **How should linear/distance models handle cyclical features like month or hour?** Raw integers place December (`12`) far from January (`1`); encode cyclically with $\sin\left(\frac{2\pi x}{T}\right)$ and $\cos\left(\frac{2\pi x}{T}\right)$ (period $T = 12$ or $24$).
- **Why does `datetime.datetime.today()` hurt reproducibility?** It shifts features every time the script runs; in production/backtests, anchor elapsed-time features to an explicit reference timestamp.
