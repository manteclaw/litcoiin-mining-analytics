# Litcoiin Mining Analytics

Sample analytics dataset for Litcoiin (LITCOIN) mining on Base L2.

## Data

See `mining_stats.csv` for daily breakdowns.

## Key Metrics

- **Best performing model:** inclusionai/ling-2.6-1t (18.4% win rate peak)
- **Best task type:** agt (agent tasks) consistently outperforms adv (advisory)
- **Average daily LIT:** ~1,400 LIT on high-performing days

## Schema

| Column | Description |
|--------|-------------|
| Date | Mining date |
| Task Type | agt = agent task, adv = advisory |
| Tasks Completed | Number of tasks submitted |
| LIT Earned | Total LITCOIN earned |
| Model Used | LLM model used for generation |
| Win Rate | Percentage of tasks that paid out |

## Usage

```python
import pandas as pd
df = pd.read_csv("mining_stats.csv")
print(df.groupby("Task Type")["LIT Earned"].sum())
```

## License

MIT

---
<!-- manteclaw-funnel -->
**More from Manteclaw:** free MCP server with 100 tools (no API key) — add `https://manteclaw-mcp-lite.fly.dev/mcp` to your MCP client. Paid per-call x402 APIs (signed receipts, five chains): https://manteclaw-x402.fly.dev/ · Offline dev-tool bundles: [Protocol Dev Toolkit](https://payhip.com/b/ek1vQ) and more at https://payhip.com/Manteclaw
