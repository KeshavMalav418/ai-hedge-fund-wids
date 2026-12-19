# Week 1 Observations – Finance Agent

## Results from `python week1/agent.py`
- **Question:** Is TCS more profitable than Infosys right now?
- **Tools Called:** `get_ratios({'ticker': 'TCS.NS'})` and `get_ratios({'ticker': 'INFY.NS'})`
- **Verdict:** Yes, TCS is more profitable than Infosys right now.
- **Numbers Used:**
  - `TCS_profit_margin_percent`: `18.22`
  - `Infosys_profit_margin_percent`: `16.22`
- **Reasoning:** TCS's profit margin of 18.22% is about 2 percentage points higher than Infosys's 16.22%, meaning TCS converts a larger share of its revenue into net profit, making it more profitable at present.

## What the LLM Got Right
- **Tool selection & NSE ticker formatting:** Given "TCS" and "Infosys", the agent correctly mapped them to `TCS.NS` and `INFY.NS` and called `get_ratios` directly instead of calling `get_price`.
- **Grounded arithmetic & structured output:** Rather than guessing numbers, it waited for `get_ratios` outputs (`18.22%` vs `16.22%` profit margin), accurately calculated the 2 percentage-point difference, and formatted the final answer strictly into the `Verdict` Pydantic schema.
- **Refused to hallucinate when broken:** Earlier, when `get_ratios` was unavailable, it honestly returned "insufficient data" instead of making up fake profit margins.

## Where It Guessed or Fell Short
- **Single-metric definition of "profitability":** The agent judged profitability solely on net profit margin (`profitMargins`), without considering Return on Equity (ROE) or operating margins—mainly because `get_ratios` doesn't expose those metrics yet.
- **Earlier tool-call / second-pass issue:** Before I decoupled the tool-call history from the second pass in `week1/agent.py`, Groq threw a 400 `BadRequestError` because the model tried to call `get_ratios` again during the final structured-output formatting step when no tools were attached.




