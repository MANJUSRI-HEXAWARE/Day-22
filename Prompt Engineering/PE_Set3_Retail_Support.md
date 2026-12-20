# Set 3 – Weak Prompts: Retail Support

**Topic:** Prompt Engineering Foundations
**Scenario:** A retail support team uses GenAI to draft responses and product descriptions and needs repeatable quality.

---

## Task 1. 'Describe this product' (50 words, audience, tone, prohibited claims)

| Original prompt | Improved prompt | What improved and why |
|---|---|---|
| Describe this product | Write a product description of exactly 50 words (give or take 3) for an online store.<br><br>Product: AquaKeep 750 ml stainless steel water bottle, double-wall insulated, leak-proof lid, available in 4 colours.<br>Audience: college students and young office workers.<br>Tone: friendly and simple.<br>Do not claim: it is the "best" or "No.1", how many hours it keeps drinks hot or cold, health benefits, or anything not listed above.<br>Output: one paragraph, no emojis. | The original gave no product details, length, or audience. Now the facts are supplied, and the prohibited claims stop the model from adding unproven promises, which matters for a store. |

---

## Task 2. 'Answer this customer' (delayed delivery complaint)

| Original prompt | Improved prompt | What improved and why |
|---|---|---|
| Answer this customer | You are a customer support agent for an online retail store. Reply to the complaint below.<br><br>Complaint: "I ordered a mobile cover 9 days ago and it has still not arrived. Where is my order?"<br><br>Policy context: Standard delivery is 3 to 5 working days. If an order is delayed beyond 7 days, the customer can choose a full refund or continue waiting and get a ₹100 voucher. Support can share the courier tracking link.<br><br>Structure of the reply:<br>1. Apology and acknowledgement (1 sentence)<br>2. What we know / what we are doing (1 to 2 sentences)<br>3. The customer's options under the policy<br>4. Polite closing<br><br>Tone: empathetic and professional. Under 100 words. Do not promise a delivery date. | The original did not tell the model what the complaint was or what the company's rules are, so it would invent a policy. With the policy and a fixed structure, the reply is accurate and every agent gets the same quality. |

---

## Task 3. 'Give me test cases' (coupon validation, rules and table format)

| Original prompt | Improved prompt | What improved and why |
|---|---|---|
| Give me test cases | You are a QA engineer. Write test cases for a coupon-validation function.<br><br>Rules:<br>1. Coupon code is `SAVE10`, case-sensitive.<br>2. Gives 10% off, maximum discount ₹200.<br>3. Minimum cart value is ₹500.<br>4. Valid until 31 Dec 2026.<br>5. Each user can use it only once.<br><br>Give 8 to 10 test cases covering valid, invalid, and boundary conditions.<br>Format as a table with columns: ID, Scenario, Input, Expected Result. | The original did not say what is being tested. Supplying the rules means the test cases match them, and the table format makes the output easy to copy into a test sheet. Asking for boundary cases (like exactly ₹500) gets the tests that usually find bugs. |

---

## Task 4. Few-shot prompt: classifying feedback

**Prompt:**
> Classify the customer feedback as Positive, Neutral, or Negative. Reply with one word only.
>
> Feedback: "Delivery was quick and the packaging was great."
> Classification: Positive
>
> Feedback: "The product is okay. Nothing special, but it works."
> Classification: Neutral
>
> Feedback: "The shirt was torn when I opened the box and support has not replied."
> Classification:

**Output (typical):** Negative

**Why it works:** The two examples show the exact format (one word) and what a clear positive and a borderline neutral look like. The instruction itself names the third label, so the model can handle negative feedback it has not seen an example of.

---

## Task 5. Refining one prompt in three steps

Weak prompt used: **"Write a social media post for our sale"**

| Version | Prompt | Change and justification |
|---|---|---|
| Original | Write a social media post for our sale | The model does not know the platform, the offer, or the audience, so the post is generic. |
| Step 1 | Write an Instagram post for our end-of-season sale. 30% off on all clothing, from 24 to 28 Dec 2026. | **Change:** added platform, offer, and dates. **Justification:** the post now contains the real details instead of placeholders. |
| Step 2 | Write an Instagram post for our end-of-season sale. 30% off on all clothing, from 24 to 28 Dec 2026. Audience: women aged 18 to 30. Tone: fun and energetic. Include a call to action to visit the website. | **Change:** added audience, tone, and a call to action. **Justification:** the first version was correct but flat and did not tell people what to do. |
| Step 3 | Write an Instagram post for our end-of-season sale. 30% off on all clothing, from 24 to 28 Dec 2026. Audience: women aged 18 to 30. Tone: fun and energetic. Include a call to action to visit the website. Keep it under 40 words, add 3 relevant hashtags, use at most 2 emojis, and do not mention any discount other than 30%. | **Change:** added length, hashtags, emoji limit, and a no-extra-offers rule. **Justification:** the second version was too long and added a free-shipping offer we do not have. The constraints make the output consistent and safe to post. |

---

## Summary of improvements

| Case | Main improvement |
|---|---|
| Product description | Supplied product facts and banned unprovable claims |
| Delayed delivery reply | Added the policy and a fixed reply structure |
| Coupon test cases | Gave the rules and a table format |
| Feedback classification | Two examples fixed the output format |
| Social media post | Each step added one missing piece of information or limit |
