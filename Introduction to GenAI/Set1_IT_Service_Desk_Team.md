# Set 1 – IT Service Desk Team

**Topic:** Introduction to Generative AI
**Scenario:** A software support team wants to know where GenAI can help the engineers who handle incidents and release notes.

---

## 1. Classification of the eight activities

| # | Activity | Verdict | Justification |
|---|----------|---------|---------------|
| 1 | Summarising an incident ticket | Suitable | Long ticket threads are slow to read. A summary saves time, and the engineer can check it against the original ticket. |
| 2 | Drafting release notes | Suitable | It is a writing task built from facts the team already has. The model gives a first draft and the team fixes the details. |
| 3 | Deciding who receives a production access grant | Unsuitable | This is a security decision that needs someone accountable. A model cannot be held responsible if access goes to the wrong person. |
| 4 | Explaining an unfamiliar error message | Suitable | It gives a quick starting point for debugging. The engineer still confirms the cause by testing. |
| 5 | Approving a code change without review | Unsuitable | The model can miss bugs or security holes and sound confident about it. Review needs a human who owns the result. |
| 6 | Generating test-case ideas | Suitable | Extra ideas, especially edge cases, are useful. Wrong or useless ones are easy to drop. |
| 7 | Pasting customer data to get a faster answer | Unsuitable | Customer data is private, and pasting it into an external tool can break privacy rules and company policy. |
| 8 | Drafting user documentation | Suitable | The model produces a readable first draft quickly. A person checks the steps and product details before it is published. |

---

## 2. Three suitable use cases

**a) Summarising an incident ticket**
- *Benefit:* Engineers get the key points of a long ticket in under a minute, which helps during handovers and busy shifts.
- *Risk:* The summary may leave out an important detail or get the timeline wrong.
- *Human check:* The engineer compares the summary with the original ticket before acting on it.

**b) Explaining an unfamiliar error message**
- *Benefit:* It saves time searching through forums and documentation, especially for errors from tools the engineer hasn't used before.
- *Risk:* The explanation may sound correct but point to the wrong cause, or suggest a fix that does not apply to this system.
- *Human check:* The engineer reproduces the error and tests the suggested fix in a safe environment before applying it.

**c) Generating test-case ideas**
- *Benefit:* It brings up edge cases and negative scenarios that a tired tester might skip.
- *Risk:* Some cases may be irrelevant, duplicated, or based on wrong assumptions about how the feature works.
- *Human check:* A tester reviews the list against the requirements, removes weak cases, and writes the final tests.

---

## 3. Three unsuitable use cases

**a) Deciding who receives a production access grant.** Access decisions depend on a person's role, the approval trail, and company policy, and a model knows none of this unless it is told, and even then it can get it wrong. It may also invent a reason that sounds sensible but has no basis (hallucination). The bigger problem is accountability: if access goes to the wrong person and something breaks, nobody can hold the AI responsible. This decision should stay with a manager or the security team.

**b) Approving a code change without review.** A model can read code and say "looks good" while missing a logic bug, a security flaw, or a side effect on another module. It does not run the code and does not understand the full system, so its confidence can be misleading (hallucination). If a faulty change reaches production, the team is still responsible, not the tool. Code review needs a human reviewer who signs off on the change.

**c) Pasting customer data to get a faster answer.** Customer records contain personal details, and sending them to an external GenAI tool is a privacy risk. The data may be stored, logged, or used outside the company's control, which can break data-protection rules and customer trust. The team stays accountable for the leak even if the intention was only to save time. If help is needed, the data should be anonymised or replaced with dummy values first.

---

## 4. Traditional AI vs Generative AI

Traditional AI is built to analyse existing data and make a decision or prediction, such as classifying something or predicting a value. It works within a fixed task it was trained for. *Example:* a spam filter that reads an incoming email and labels it spam or not spam.

Generative AI is built to create new content, such as text, code, or images, based on patterns it learned from a large amount of data. It responds to open-ended instructions rather than one fixed task. *Example:* asking a tool like ChatGPT to write a first draft of release notes from a list of fixes.

In short, traditional AI mostly tells you something about the data it is given, while generative AI produces something new from it.
