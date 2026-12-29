# Day 33 — Handling Mixed Variables

Splitting columns that mix numeric values and categorical labels (such as Titanic `Cabin`, `Ticket`, and `number`) into separate clean features.

## What's Inside

| File | Description |
| --- | --- |
| [day33.ipynb](day33.ipynb) | 14 code cells parsing 3 mixed-format columns |
| `titanic.csv` | Simplified Titanic subset (891 rows: `Cabin`, `Ticket`, `number`, `Survived`) |

## Key Concepts & Walkthrough

- **`number` (either a digit string or a category label):** Separates numeric values with `pd.to_numeric(..., errors='coerce')` and keeps non-numeric labels with `np.where(df['number_numerical'].isnull(), df['number'], np.nan)`.
- **`Cabin` (e.g., `C85`):** Extracts numeric part via regex `df['Cabin'].str.extract('(\d+)')` and letter prefix into `cabin_cat`.
- **`Ticket` (e.g., `A/5 21171` or `LINE`):** Splits off the trailing token as ticket number vs prefix category using `str.isdigit()` + `np.where`.

## Interview Quick-Hits

- **Why split mixed columns instead of one-hot encoding them raw?** Raw values like `C85` vs `C123` explode cardinality and lose the shared deck signal (`C`) and ordinal/spatial room number signal.
- **Gotcha with regex strings in Python 3.12+:** Prefer raw strings `r'(\d+)'` to avoid `SyntaxWarning: invalid escape sequence`.
