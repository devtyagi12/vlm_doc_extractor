# Dataset Schema & Evaluation Metrics

Target task: receipt image → structured JSON extraction (CORD-v2).

## Target schema

All values are strings — the model emits text, so we evaluate exactly what it
produces and handle any numeric normalization explicitly in scoring (see below).

```json
{
  "merchant_name": "string",
  "date": "string",
  "line_items": [
    { "name": "string", "quantity": "string", "price": "string" }
  ],
  "subtotal": "string",
  "tax": "string",
  "total": "string"
}
```

Six top-level fields. `line_items` is the one nested list (it has to be — a
receipt has a variable number of items). Everything else is flat to keep
scoring clean.

### Why all-strings

The model's raw output is text; `"12.50"` and `12.50` are both just decoder
tokens. Typing fields as numbers would force a cast step that can fail for
reasons unrelated to whether the model read the receipt correctly (e.g. a
trailing space or a `$`). Strings let us score the model's actual output and
keep normalization visible and controlled in `eval.py`.

## Evaluation metrics

Run normalization first, then compare per field.

| Field group | Fields | Scoring rule |
|---|---|---|
| String fields | `merchant_name`, `date` | normalize case + whitespace, then exact match |
| Numeric fields | `subtotal`, `tax`, `total` | strip currency symbols / whitespace / thousands separators, parse to float, compare within a small tolerance |
| Line items (v1, loose) | `line_items` | correct item count + correct names (loose match); quantity/price checked but not headline |

### Headline metrics

- **Field accuracy** — fraction of the flat fields (merchant, date, subtotal,
  tax, total) extracted correctly across the test split.
- **Total-amount accuracy** — fraction of receipts where `total` matches within
  tolerance. This is the single most business-relevant number.

### Normalization notes (for `eval.py`)

- Numeric: remove `$ , ` and whitespace; `"12.50"`, `"12.5"`, `"$12.50"`,
  `"12,50"` (if comma is decimal in the data) should compare equal where they
  mean the same value. Compare as floats with a small epsilon.
- Strings: lowercase + collapse internal whitespace before exact match.

### Deferred to "future work"

- Strict line-item matching (every item's name + quantity + price must match,
  with alignment between predicted and ground-truth item lists). Noted
  deliberately as a tradeoff: loose line-item scoring gives a clean v1 number
  without heavy matching logic; strict scoring is the natural next iteration.

## Ground-truth mapping

CORD-v2 stores fields under its own names (e.g. `menu.nm`, `menu.cnt`,
`menu.price`, `sub_total.subtotal_price`, `total.total_price`). Build a small
mapping from CORD's field names to the readable schema above when converting
ground truth (Day 6).
