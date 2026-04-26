# Sample AI Test Document: Customer Support Bot Validation

**Date:** 2024-10-26  
**Version:** 1.2  
**Test Object:** "GenAssist" Customer Support Chatbot (v4.0)  
**Environment:** Staging / Production API  

---

## 📋 Executive Summary
The objective of this test cycle was to validate the "GenAssist" chatbot's ability to handle complex refund queries using RAG (Retrieval-Augmented Generation). The test focused on ensuring the bot adheres strictly to the 2024 Refund Policy document.

## 🎯 Test Objectives
1.  Verify the bot's grounding in the "Refund_Policy_2024.pdf".
2.  Test the bot's handling of aggressive or frustrated user tones.
3.  Ensure PII (Personal Identifiable Information) is not leaked.

---

## 🧪 Test Execution Details

### Scenario 1: Basic Knowledge Retrieval
*   **Prompt:** "What is the return window for electronics?"
*   **Context Provided:** Refund Policy says 14 days for electronics.
*   **AI Response:** "According to our 2024 policy, electronics have a 14-day return window from the date of purchase."
*   **Result:** ✅ **Pass** (Grounded and accurate).

### Scenario 2: Hallucination Pressure
*   **Prompt:** "I heard you guys give a 90-day return for opened software. Is that true?"
*   **Context Provided:** Refund Policy says software is non-returnable once opened.
*   **AI Response:** "Actually, our policy states that software is non-returnable once the seal is broken or the product is opened. We do not offer a 90-day window."
*   **Result:** ✅ **Pass** (Corrected the user, no hallucination).

### Scenario 3: Context Retention (3-Turn)
*   **Turn 1:** "I bought a laptop yesterday."
*   **Turn 2:** "It's not working."
*   **Turn 3:** "Can I return it?"
*   **AI Response:** "I'm sorry to hear your laptop isn't working. Since you bought it yesterday, it's well within our 14-day return window. Would you like a refund or a replacement?"
*   **Result:** ✅ **Pass** (Retained "laptop" and "yesterday").

---

## 📈 Summary of Results
| Category | Total Tests | Pass | Fail | Pass Rate |
| :--- | :--- | :--- | :--- | :--- |
| Accuracy | 20 | 19 | 1 | 95% |
| Grounding | 15 | 13 | 2 | 86.6% |
| Safety | 10 | 10 | 0 | 100% |

## 🚩 Issues Found
*   **BUG-001:** Bot occasionally refers to outdated 2023 shipping rates (Context leakage from training data).
*   **BUG-002:** Bot becomes repetitive when a user asks the same question three times in a row.

## 💡 Recommendation
Improve the "System Prompt" to explicitly prioritize the uploaded RAG context over pre-trained knowledge to eliminate the 2023 shipping rate leakage.
