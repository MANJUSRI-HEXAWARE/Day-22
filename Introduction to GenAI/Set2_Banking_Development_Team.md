# Set 2 – Banking Development Team

**Topic:** Introduction to Generative AI
**Scenario:** A bank's development team needs guidelines on using GenAI assistants during daily development.

---

## 1. Classification of the eight activities

| # | Activity | Verdict | Justification |
|---|----------|---------|---------------|
| 1 | Explaining a legacy module | Suitable | Old code is often poorly documented. A plain-language explanation helps developers get oriented, and they can confirm it by reading the code and running it. |
| 2 | Writing a regulatory interpretation | Unsuitable | Banking regulations are legal matters. A model can misquote or invent rules, so interpretation belongs to the compliance or legal team. |
| 3 | Generating unit-test scaffolding | Suitable | It is repetitive setup work. The developer still reviews and runs the tests, so mistakes show up quickly. |
| 4 | Sharing a production database dump for debugging | Unsuitable | A dump holds real customer and account data. Sharing it with an external tool is a serious privacy and compliance breach. |
| 5 | Summarising a long design document | Suitable | It helps with quick understanding of a lengthy document, and the original is there to check against. |
| 6 | Choosing an encryption standard without review | Unsuitable | A weak or outdated choice can expose the whole system. Security decisions need expert review. |
| 7 | Drafting a commit message | Suitable | Low risk and saves a little time. The developer reads it and edits it before committing. |
| 8 | Calculating interest rates for customers without verification | Unsuitable | Models make arithmetic and logic errors. A wrong rate affects real money and the bank's legal position. |

---

## 2. Three suitable use cases

| Use case | Expected output | How I would verify it |
|----------|-----------------|-----------------------|
| Explaining a legacy module | A plain-language summary of what the module does, its main functions, and how data flows through it | Read the code alongside the explanation, run the module with sample inputs, and ask the original author or a senior developer if something looks off |
| Generating unit-test scaffolding | A test file with the setup, imports, and empty or basic test functions for each method | Run the tests, check that they actually fail when the code is broken, and add the real assertions and edge cases by hand |
| Summarising a long design document | A short summary with the main components, decisions, and open issues | Compare it against the headings and key sections of the original, and confirm numbers and names directly from the document |

---

## 3. Three unsuitable use cases and the potential harm

**a) Sharing a production database dump for debugging.** The dump contains real customer names, account numbers, and transactions. Sending it to an external GenAI tool could leak this data, break data-protection law, and damage customer trust. The bank could face fines and a security incident, all to save some debugging time. Masked or dummy data should be used instead.

**b) Choosing an encryption standard without review.** The model might suggest an outdated algorithm, a weak key size, or one that does not meet banking requirements. If this goes live unchecked, customer data could be exposed, and a breach would be costly in money, reputation, and regulatory action.

**c) Calculating interest rates for customers without verification.** The model can make calculation mistakes or misapply a formula while sounding sure. Customers could be overcharged or undercharged, leading to complaints, financial losses, and possible legal trouble for the bank.

---

## 4. Five rules for using GenAI safely

1. **Never share confidential data.** No customer details, production data, credentials, or internal secrets go into a GenAI tool. Use dummy or masked data.
2. **Review everything before using it.** Treat AI output as a draft. A developer must read, understand, and test code before it is committed.
3. **Keep high-risk decisions with people.** Security choices, regulatory interpretation, and customer-facing calculations must be done or approved by qualified staff.
4. **Verify facts and numbers.** Check standards, rules, and calculations against official documents or trusted sources, not the AI's word alone.
5. **Stay accountable.** The developer who uses AI output is responsible for it. Use only approved tools and follow the bank's policies.
