# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.20 | 0.20 | 1.00 | 944 | 8435 | live |
| base-tool-few | tool | few | 0.40 | 0.40 | 1.00 | 1917 | 9893 | live |
| base-sql-few | sql | few | 0.32 | 0.20 | 0.72 | 471 | 1594 | live |
| adapted-tool-zero | tool | zero | 1.00 | 1.00 | 1.00 | 1037 | 3052 | live |
| adapted-sql-few | sql | few | 0.47 | 0.45 | 1.00 | 471 | 1094 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.4,
  "adapted": 1.0
 },
 "tokens_per_solved": {
  "base_best": 9893,
  "adapted": 3052
 },
 "regression": {
  "contract": "sql",
  "base": 0.2,
  "adapted": 0.45,
  "delta": 0.25
 }
}
```
