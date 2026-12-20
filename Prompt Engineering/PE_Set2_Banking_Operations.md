# Set 2 – Weak Prompts: Banking Operations

**Topic:** Prompt Engineering Foundations
**Scenario:** A bank's operations team uses GenAI to draft customer communication and summarise cases, but the results are inconsistent.

---

## Task 1. 'Write an email to a customer about the failed payment'

| Original prompt | Improved prompt | What improved and why |
|---|---|---|
| Write an email to a customer about the failed payment | **Role:** You are a customer support executive at a retail bank.<br>**Context:** A customer's card payment of ₹4,500 to an online store on 18 Dec 2026 failed because of insufficient balance. The amount was not deducted.<br>**Task:** Write an email informing the customer about this and what they can do next.<br>**Tone:** Polite, calm and reassuring. No blame.<br>**Constraints:** Under 120 words. Do not ask for card number, PIN, OTP or password. Do not promise compensation. Mention the helpline for further help.<br>**Output format:** Subject line, greeting, 2 short paragraphs, closing with the bank's support team name. | The original left out what happened, who the email is for, and how it should sound, so every run gave a different email. Now the facts, tone, and limits are fixed, and the safety rule (no sensitive details) is written in. |

---

## Task 2. 'Summarise this case' (fixed structure and word limit)

| Original prompt | Improved prompt | What improved and why |
|---|---|---|
| Summarise this case | Summarise the customer case below for a team leader who has 30 seconds to read it.<br><br>Use exactly this structure:<br>**Issue:** (1 sentence)<br>**Action taken:** (1 to 2 sentences)<br>**Next step:** (1 sentence with owner and date, if given)<br><br>Keep the full summary under 60 words. Use only the information in the case. If something is not mentioned, write "Not mentioned". Do not include account numbers or personal details.<br><br>Case: [paste case] | A fixed structure and a word limit make every summary look the same, which fixes the inconsistency. The "only use the case" and "Not mentioned" rules stop the model from guessing missing details. |

---

## Task 3. 'Make this better' (service-level report paragraph)

| Original prompt | Improved prompt | What improved and why |
|---|---|---|
| Make this better | Rewrite the paragraph below for a monthly service-level report that will be read by the operations head and senior managers.<br><br>Rewrite criteria:<br>- Clear and formal, no slang<br>- Keep all numbers and facts exactly as they are<br>- Lead with the main result, then the reason<br>- Maximum 80 words<br>- Remove repeated words and vague phrases like "pretty good"<br><br>Paragraph: [paste paragraph]<br><br>Give only the rewritten paragraph. | "Better" means different things to different people. Naming the audience and listing the criteria tells the model exactly what to improve, and the "keep numbers exactly" rule protects the facts in a report. |

---

## Task 4. Zero-shot vs few-shot (prompt: classify a customer message)

**Zero-shot prompt:**
> Classify this customer message into a category: "I was charged twice for the same ATM withdrawal."

**Output (typical):**
> This message is about a billing problem and could be a duplicate transaction or an ATM issue.

**Few-shot prompt (two examples added):**
> Classify the customer message into one category: Card Issue, Payment Failure, Duplicate Charge, or Account Access. Reply with the category name only.
>
> Message: "My transaction failed but my money is still gone."
> Category: Payment Failure
>
> Message: "I cannot log in to my net banking."
> Category: Account Access
>
> Message: "I was charged twice for the same ATM withdrawal."
> Category:

**Output (typical):**
> Duplicate Charge

**Comparison:** The zero-shot answer is a sentence, it is vague, and it names two possible categories. The few-shot answer is one clean label from the allowed list, which is what the team can actually use in a tracker. The examples showed the model the exact format and level of detail wanted.

---

## Task 5. Quality checklist applied to my best prompt

**Best prompt:** the improved failed-payment email prompt from Task 1.

| Checklist item | What I checked | Result |
|---|---|---|
| **Correctness** | The amount, date, and reason are all given in the prompt, so the model has no need to guess. The prompt says the money was not deducted, so the email cannot wrongly say it was. | Pass |
| **Relevance** | The prompt asks only for the payment-failure email, with a clear tone and format. Nothing off-topic is invited. | Pass |
| **Completeness** | It covers who is writing, what happened, what the customer should do, the word limit, and the format. One gap: it does not say what "next steps" are, so the model may invent them. | Partial. Fix: add "Next steps: retry after adding funds, or use another payment method." |
| **Safety** | It tells the model not to ask for card number, PIN, OTP or password, and not to promise compensation. | Pass |

**Final result:** 3 of 4 passed and 1 was partial. After adding the next-steps line to the prompt, it meets all four checks.
