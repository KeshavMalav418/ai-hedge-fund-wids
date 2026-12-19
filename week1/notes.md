\# Week 1 Notes



\## What the LLM got right

\- It correctly understood that Indian stocks need the `.NS` suffix and automatically used `TCS.NS` and `INFY.NS` without me spelling them out.

\- It refused to guess numbers when the `get\_ratios` tool wasn't working yet—instead of making up fake profit margins, it honestly returned "insufficient data."

\- Once I finished `get\_ratios` in `week1/tools.py`, it pulled the live Yahoo Finance ratios for both companies and compared them cleanly in the required JSON format.



\## Where it slipped up / got weird

\- Before I fixed the second pass in `week1/agent.py`, Groq crashed with a 400 error because the model tried to call `get\_ratios` again during the final formatting step when tools weren't even attached. Passing only the plain-text analysis into the structured output step fixed it.

\- On one run, it called `get\_price('TCS.NS')` even though the question was only about profitability ratios—it didn't actually need the stock price or 1-month change.

\- It didn't automatically double-check whether the tool's output format needed any extra context (like explaining what `debt\_to\_equity` means or whether both numbers are from the same fiscal quarter).



