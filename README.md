# Intelligent Assistant for Developer Hub Evaluation

This branch contains the evaluation resources for **Intelligent Assistant for Developer Hub 2.1**, including the source RAG documentation, the generated datasets, and the performance results across multiple LLMs.

## 📂 Repository Structure


| Path                                                           | Description                                                                                                          |
| -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **[📂 rhdh-product-docs](./rhdh-product-docs-2.1-Dec09-2026)** | The Red Hat Developer Hub (RHDH) product documentation (v2.1) used as the source knowledge base for this evaluation. |
| **[📂 dataset](./dataset)**                                    | Contains raw and processed Q&A pairs, formatted specifically for the `lightspeed-evaluation` tool.                   |
| **[📂 evaluation-result](./evaluation-result)**                | Detailed metrics and outcome reports from the model evaluations.                                                     |
| **[📄 categories_rhdh.yaml](categories_rhdh.yaml)**            | Manually defined topic groups used to classify and organize the Q&A pairs.                                           |


---

## 🧪 Evaluation Overview

For the Intelligent Assistant for Developer Hub 2.1 release, we ran evaluation against eight distinct models.

**Models Evaluated:**

- **Gemini:** `gemini-3.1-pro-preview`, `gemini-3.8-flash`, `gemini-3.5-flash-lite`
- **GPT:** `gpt-5.6-sol`, `gpt-5.6-luna`, `gpt-5.5`, `gpt-5.4-mini`
- **Llama:** `meta-llama-31-8b-quantizedw4a16`

**Judge Models:** `gemini-3.8-flash`, `gpt-5.4-mini` (aggregation: max)

> ⚠️ **Notes:**
> - `gemini-3.8-flash` and `gpt-5.4-mini` were both judges and evaluated models, so their results include self-judged scores.
> - For `llama-31-8b-w4a16`, one question could not be answered because the retrieved context exceeded the model's 113,000-token context window. Its response is recorded as a failure message and scored as a failure.

> 📊 **View Results:** For a deep dive into the performance metrics, please refer to the **[Evaluation Results](./evaluation-result)** directory.

---

## ⚙️ Methodology & Generation

The dataset in this repository was constructed using a synthetic generation pipeline to ensure comprehensive coverage of the documentation.

- **Source Material:** The dataset is derived entirely from the [RHDH 2.1 Product Docs](./rhdh-product-docs-2.1-Dec09-2026).
- **Generation Tool:** We used **[Ragas](https://docs.ragas.io/en/stable/concepts/test_data_generation/rag/)** (Testset Generation for RAG) to generate diverse Q&A pairs.
- **Evaluation Tool:** The evaluation was executed using the **[lightspeed-evaluation](https://github.com/lightspeed-core/lightspeed-evaluation)** tool, which consumes the dataset and calculates performance metrics.

