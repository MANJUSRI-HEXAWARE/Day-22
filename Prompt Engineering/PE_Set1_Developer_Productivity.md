# Set 1 – Weak Prompts: Developer Productivity

**Topic:** Prompt Engineering Foundations
**Scenario:** A team lead collected three weak prompts used by junior developers and wants them rewritten.

---

## Task 1. 'Write code for login' (Role, Context, Task, Constraints, Expected Output)

| Original prompt | Improved prompt | What improved and why |
|---|---|---|
| Write code for login | **Role:** You are a senior backend developer.<br>**Context:** I am building a Flask web app with a PostgreSQL database. Users sign up with email and password.<br>**Task:** Write a login endpoint that checks the email and password and returns a session token.<br>**Constraints:** Use Flask and SQLAlchemy. Hash passwords with bcrypt. Do not store plain-text passwords. Return clear error messages without revealing whether the email or the password was wrong. Keep it under 50 lines.<br>**Expected output:** One Python code block with short comments, followed by a 3-line note on how to test it. | The original did not say the language, framework, or what "login" meant, so the answer could be anything. The role sets the level of the answer, the context fixes the stack, the constraints cover security and length, and the expected output makes the answer easy to use. |

---

## Task 2. 'Fix my SQL' (duplicate rows)

| Original prompt | Improved prompt | What improved and why |
|---|---|---|
| Fix my SQL | I am using PostgreSQL. My report query returns duplicate orders and I want one row per order.<br><br>**Schema:**<br>`orders(order_id, customer_id, order_date, amount)`<br>`order_items(item_id, order_id, product, qty)`<br><br>**Sample data:**<br>orders: (1, 101, 2026-12-01, 500), (2, 102, 2026-12-02, 300)<br>order_items: (1, 1, 'Pen', 2), (2, 1, 'Book', 1), (3, 2, 'Bag', 1)<br><br>**My query:**<br>`SELECT o.order_id, o.customer_id, o.amount FROM orders o JOIN order_items i ON o.order_id = i.order_id;`<br><br>**Current result:** order 1 appears twice, order 2 once.<br>**Expected result:** (1, 101, 500) and (2, 102, 300), one row each.<br><br>Explain why the duplicates happen and give the corrected query. | The original gave the model nothing to work with. Now it has the schema, the data, the broken query, and the exact result I want, so it can find the real cause (the join to `order_items` repeats each order once per item) and suggest a fix such as `SELECT DISTINCT` or using `EXISTS`. |

---

## Task 3. 'Explain this error' (audience and format)

| Original prompt | Improved prompt | What improved and why |
|---|---|---|
| Explain this error | Explain the error below to a fresher who knows basic Python but is new to Flask.<br><br>```<br>Traceback (most recent call last):<br>  File "app.py", line 42, in get_profile<br>    user_id = request.json["user_id"]<br>KeyError: 'user_id'<br>```<br><br>Context: this happens when I call `GET /profile` from Postman.<br><br>Answer in this format:<br>1. What the error means (2 sentences)<br>2. Why it happened in my case<br>3. How to fix it (with the corrected line)<br>4. One tip to avoid it next time | The audience tells the model how simple to keep things, and the format makes the answer short and in a fixed order. Including the stack trace and the call that triggered it lets the answer be specific to my code. |

---

## Task 4. Zero-shot vs few-shot (prompt: write a commit message)

**Zero-shot prompt:**
> Write a commit message for this change: added a null check in the payment handler.

**Output (typical):**
> Added null check in payment handler to prevent crash when payment data is missing.

**Few-shot prompt:**
> Write a commit message in the style of the examples.
>
> Change: added email validation to signup form
> Commit: `feat(auth): validate email format on signup`
>
> Change: fixed wrong total in cart when coupon applied
> Commit: `fix(cart): correct total calculation with coupon`
>
> Change: added a null check in the payment handler
> Commit:

**Output (typical):**
> `fix(payment): add null check to prevent crash on missing data`

**Comparison:** The zero-shot answer is correct but is a loose sentence in a style I did not ask for. The few-shot answer copies the format of the examples (type, scope, short message), so it matches the team's convention without extra explanation. Examples control the format much better than instructions alone.

---

## Task 5. Refining one prompt in three iterations

Weak prompt used: **"Write a README for my project"**

| Version | Prompt | What changed | Why |
|---|---|---|---|
| Original | Write a README for my project | Nothing yet | The model has no idea what the project is, so the README is generic filler. |
| Iteration 1 | Write a README for my project. It is a Flask expense tracker that lets users upload receipts and see monthly totals. | Added what the project is and does | The output now talks about the real project instead of a made-up one. |
| Iteration 2 | You are a technical writer. Write a README for a Flask expense tracker that lets users upload receipts and see monthly totals. Include: overview, features, tech stack (Flask, PostgreSQL), installation steps, and usage. | Added a role and the sections to include | The first version was still missing things like setup steps. Listing sections made the README complete. |
| Iteration 3 | You are a technical writer. Write a README for a Flask expense tracker (Flask, PostgreSQL) that lets users upload receipts and see monthly totals. Sections: overview, features, tech stack, installation, usage, contributing. Keep it under 300 words, use Markdown headings, write installation as numbered steps, and do not invent features that are not listed. | Added length limit, formatting, and a no-invention rule | The second version was long and added features that do not exist. The constraints fixed the length, the layout, and the made-up content. |
