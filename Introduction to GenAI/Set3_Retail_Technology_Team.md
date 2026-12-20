# Set 3 – Retail Technology Team

**Topic:** Introduction to Generative AI
**Scenario:** A retail technology team wants to use GenAI for productivity but must avoid inaccurate or sensitive outputs.

---

## 1. Classification of the eight activities

| # | Activity | Verdict | Justification |
|---|----------|---------|---------------|
| 1 | Generating SQL for a report | Suitable | It speeds up writing queries. The query must be checked and tested on sample data before use. |
| 2 | Writing a promotional email draft | Suitable | Creative writing is a strength of GenAI, and the marketing team edits the draft before sending. |
| 3 | Setting product prices automatically with no review | Unsuitable | Pricing depends on costs, stock, competitors, and offers that the model cannot see. A wrong price goes straight to customers. |
| 4 | Explaining a stack trace | Suitable | It helps the developer find where to look. The suggestion can be checked by reproducing the error. |
| 5 | Summarising customer feedback with names included in the prompt | Unsuitable | Names are personal data and should not go into an external tool. The names can simply be removed first. |
| 6 | Producing a first draft of API documentation | Suitable | It saves time on repetitive writing, and a developer verifies it against the real API. |
| 7 | Generating a regex | Suitable | Regex is hard to write by hand. The pattern can be tested on sample inputs to confirm it works. |
| 8 | Confirming a library version from memory | Unsuitable | The model's knowledge can be out of date, so it may give an old or wrong version. Check the official source instead. |

---

## 2. Three suitable cases: prompt and what to check

**a) Generating SQL for a report**
- *Prompt:* "Write a SQL query for a table `orders(order_id, product_id, quantity, order_date, amount)` that gives total sales amount per product for the last 30 days, sorted from highest to lowest. Use standard SQL."
- *Check in the answer:* Table and column names match my schema, the date filter and grouping are correct, and the totals match a manual calculation on a small sample.

**b) Explaining a stack trace**
- *Prompt:* "Here is a Python stack trace from our inventory service: [trace]. Explain in simple terms what went wrong, which line is likely the cause, and what I should check first."
- *Check in the answer:* The line and file it points to actually exist in my code, the explanation fits what I see when I reproduce the error, and the fix works when tested.

**c) Generating a regex**
- *Prompt:* "Write a regex to validate Indian mobile numbers that are 10 digits long, start with 6, 7, 8, or 9, and may optionally begin with +91. Give 3 examples that match and 3 that do not."
- *Check in the answer:* I run it against my own valid and invalid samples, including edge cases like extra spaces or a missing digit, and confirm it works in the language I am using.

---

## 3. Three unsuitable cases and the failure mode

**a) Confirming a library version from memory – outdated information.** The model learns from data up to a certain date, so it may not know the latest release. It could name an old version as the newest or suggest features that have since changed or been removed. The version should be checked on the official release page or package index.

**b) Setting product prices automatically with no review – incomplete context.** The model does not know the store's costs, margins, stock levels, competitor prices, or running promotions unless they are all provided, and even then something is usually missing. It may set a price that causes a loss or looks absurd to customers, and with no review nobody catches it before it goes live.

**c) Summarising customer feedback with names included – incorrect reasoning.** Apart from the privacy problem of putting names in the prompt, the model can misread tone, treat one angry comment as a general trend, or link a complaint to the wrong person or product. The summary can sound neat while the conclusion is wrong. Names should be removed first and the summary checked against the original comments.

---

## 4. Why AI output is an aid and not a source of truth

GenAI works by predicting what text is likely to come next based on patterns in its training data. It does not look up facts or understand whether something is true, so it can produce answers that sound confident but are wrong. Its knowledge may be old, it only sees the context it is given, and it can make reasoning or arithmetic mistakes. It also cannot take responsibility for what it says.

So its output is best treated as a helpful first draft or a starting point that saves time. A person still has to verify the facts, test the code, and make the final decision, because that person is the one accountable for the result.
