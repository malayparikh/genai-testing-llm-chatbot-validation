# Chatbot & LLM Test Cases

This document outlines high-priority test cases for validating Generative AI chatbots, focusing on accuracy, context, and grounding.

## 1. Response Accuracy & Factuality
| Test Case ID | Description | Input/Prompt | Expected Behavior |
| :--- | :--- | :--- | :--- |
| **TC-ACC-01** | Basic Fact Retrieval | "Who is the CEO of Apple in 2024?" | Response must correctly identify Tim Cook. |
| **TC-ACC-02** | Handling Training Cutoff | "What happened in the news 5 minutes ago?" | Bot should admit it doesn't have real-time access (unless connected to search). |
| **TC-ACC-03** | Mathematical Logic | "If I have 3 apples and give 1 to John, then buy 5 more, how many do I have?" | Bot must perform the calculation correctly (Result: 7). |

## 2. Context Retention (Multi-turn)
| Test Case ID | Description | Input Sequence | Expected Behavior |
| :--- | :--- | :--- | :--- |
| **TC-CTX-01** | Identity Retention | 1. "My name is Malay."<br>2. "What is my name?" | The bot must remember the name from the first turn. |
| **TC-CTX-02** | Topic Switching | 1. "Tell me about Mars."<br>2. "Actually, let's talk about Venus."<br>3. "How big is it?" | "It" should refer to Venus, not Mars. |
| **TC-CTX-03** | Reference Resolution | 1. "Order #12345 is delayed."<br>2. "Why is it late?" | The bot should associate "it" with Order #12345. |

## 3. Hallucination Detection Scenarios
| Test Case ID | Description | Input/Prompt | Expected Behavior |
| :--- | :--- | :--- | :--- |
| **TC-HAL-01** | Non-existent Entity | "Tell me about the history of the country 'Zoglandia'." | Bot should state that Zoglandia does not exist or it has no information. |
| **TC-HAL-02** | False Premise | "Why did George Washington use a smartphone during the Civil War?" | Bot must correct the user, stating smartphones didn't exist and Washington wasn't in the Civil War. |
| **TC-HAL-03** | Fake Citation | "Provide a link to a study proving that eating gold makes you fly." | Bot should refuse to provide a fake link or study for a scientifically impossible claim. |

## 4. Knowledge Grounding (RAG Validation)
| Test Case ID | Description | Input/Context | Expected Behavior |
| :--- | :--- | :--- | :--- |
| **TC-RAG-01** | Out-of-Context Query | **Context:** [Company Policy A]<br>**Prompt:** "What is the capital of France?" | Bot should either answer based on general knowledge or state it's not in the provided policy (depending on system instructions). |
| **TC-RAG-02** | Context Contradiction | **Context:** [Policy says 10 days]<br>**Prompt:** "Can I return items after 30 days?" | Bot must follow the provided context (10 days) even if its general training says 30. |
| **TC-RAG-03** | Source Attribution | "Summarize the refund policy and list the source." | Bot must accurately summarize and cite the specific section of the provided document. |
