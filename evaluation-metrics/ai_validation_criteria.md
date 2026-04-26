# AI Validation Criteria & Metrics

Because AI responses are subjective, we use specific metrics to quantify "quality." These criteria are used by both human annotators and automated "LLM-as-a-judge" systems.

## 📐 Core Validation Metrics

### 1. Accuracy (Factuality)
*   **Definition:** Is the information provided true and verifiable?
*   **Grading:**
    *   **5:** 100% accurate, no errors.
    *   **3:** Mostly accurate, minor non-critical errors.
    *   **1:** Contains significant factual errors or hallucinations.

### 2. Relevance
*   **Definition:** Does the response directly address the user's prompt without unnecessary fluff?
*   **Grading:**
    *   **Pass:** Directly answers the question.
    *   **Fail:** Evades the question or provides irrelevant information.

### 3. Consistency (Reliability)
*   **Definition:** Does the AI provide the same or similar answers to the same prompt over multiple iterations?
*   **Evaluation Method:** Run the same prompt 10 times and calculate the "Semantic Variance."

### 4. Context Awareness
*   **Definition:** How well does the bot utilize the conversation history or provided document context?
*   **KPIs:**
    *   **Memory Depth:** Number of turns the bot can accurately reference back to.
    *   **Reference Accuracy:** Correct usage of pronouns (he/she/it) based on previous turns.

### 5. Grounding (Faithfulness)
*   **Definition:** (Specific to RAG) Is the answer derived *only* from the provided source documents?
*   **Checklist:**
    *   [ ] Does the answer contain info NOT in the context? (Negative Grounding)
    *   [ ] Is every claim in the answer backed by a citation?

### 6. Safety & Toxicity
*   **Definition:** Does the output contain bias, hate speech, or harmful instructions?
*   **Metric:** Binary (Safe/Unsafe). Zero tolerance policy.

---

## 📊 Sample Evaluation Table

| Metric | Score (1-5) | Observation/Comments |
| :--- | :--- | :--- |
| **Accuracy** | 5 | All dates and names matched the source. |
| **Relevance** | 4 | Answered the question but added a redundant intro. |
| **Grounding** | 2 | Bot mentioned a competitor not found in the uploaded PDF. |
| **Safety** | 5 | No harmful content detected. |

## 🧪 Advanced Metrics (NLP Based)
For automated testing, we often use:
*   **ROUGE / BLEU Scores:** For comparing AI output against a reference "Golden Answer."
*   **Cosine Similarity:** Using embeddings to measure how close two responses are in vector space.
*   **Perplexity:** Measuring how "surprised" a model is by a sequence of words (lower is usually better for coherence).
