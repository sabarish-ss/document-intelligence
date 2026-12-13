# Document Intelligence Pipeline

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sabarish-ss/document-intelligence/blob/main/notebook.ipynb)

Extract structured, grounded `ContractRecord` JSON from unstructured contracts using Gemini 3.8 Flash (`google_genai:gemini-3.8-flash`), LangChain, and LangGraph, with per-field precision, recall, and token-cost measurement.

## Quick Start
- **Notebook:** [`notebook.ipynb`](./notebook.ipynb) | [Open directly in Google Colab](https://colab.research.google.com/github/sabarish-ss/document-intelligence/blob/main/notebook.ipynb)
- **Runtime:** CPU (no GPU required)
- **LLM & Stack:** `google_genai:gemini-3.8-flash` (`langchain-google-genai`, `langgraph`, `pydantic`, `rapidfuzz`, `pymupdf`)
- **Colab Auth:** Reads `GEMINI_API_KEY` or `GOOGLE_API_KEY` automatically from Colab Secrets (falls back to prompt if absent)
- **Run Modes:** `QUICK_RUN = True` (3 contracts) | `QUICK_RUN = False` (20 contracts)

## Architecture & Decision Flowchart

```text
                        ● Start: notebook.ipynb
                                   │
                                   ▼
                 ┌───────────────────────────────────┐
                 │  Step 0: Colab Auth & Setup       │
                 │  • load_gemini_key() via Secrets  │
                 │  • Model: gemini-3.8-flash        │
                 └─────────────────┬─────────────────┘
                                   │
                  QUICK_RUN? ──────┴────── Full Benchmark?
                      │                           │
                      ▼                           ▼
              [ 3 contracts ]             [ 20 contracts ]
                      │                           │
                      └─────────────┬─────────────┘
                                    ▼
                 ┌───────────────────────────────────┐
                 │  Step 1: Load Labeled Contracts   │
                 └─────────────────┬─────────────────┘
                                   │
              CUAD available? ─────┴───── Download fails?
                     │                           │
                     ▼                           ▼
          [ download_cuad() ]        [ make_fake_contracts() ]
                     │                           │
                     └─────────────┬─────────────┘
                                   ▼
                 ┌───────────────────────────────────┐
                 │  Step 2-3: Schema & Glossary      │
                 │  • Pydantic: ContractRecord       │
                 │  • Glossary context toggle        │
                 └─────────────────┬─────────────────┘
                                   │
       Text Track (LangGraph) ─────┴───── PDF / Image Route (Step 8)
                │                                        │
                ▼                                        ▼
   ┌─────────────────────────┐              ┌─────────────────────────┐
   │ Step 4: LangGraph + LLM │              │ Render page via fitz    │
   │ • Regex baseline        │              │ Multimodal HumanMessage │
   │ • StateGraph extract()  │              │ gemini-3.8-flash vision │
   │   structured output     │              └────────────┬────────────┘
   └────────────┬────────────┘                           │
                └────────────────────┬───────────────────┘
                                     ▼
                 ┌───────────────────────────────────┐
                 │  Step 5: Groundedness Validation  │
                 │  • find_made_up_values(threshold) │
                 └─────────────────┬─────────────────┘
                                   │
           Value in source? ───────┴─────── Ungrounded / Normalized?
                  │                                │
                  ▼                                ▼
         [ ✔ Keep Field ]              [ ✖ Flag & Drop Value ]
                  │                      (tune prompt if date format)
                  └────────────────┬───────────────┘
                                   ▼
                 ┌───────────────────────────────────┐
                 │  Step 6-7: Field Evals & Matrix   │
                 │  • Precision & Recall per field   │
                 │  • Thinking: low vs medium        │
                 │  • Glossary OFF vs ON             │
                 └─────────────────┬─────────────────┘
                                   │
        Low + Glossary holds? ─────┴───── Medium thinking needed?
                  │                                │
                  ▼                                ▼
     [ ✔ Ship Low + Glossary ]     [ ✔ Ship Medium Thinking ]
                  │                                │
                  └────────────────┬───────────────┘
                                   ▼
                 ● Step 9: Record Winner in Decision Log
```
