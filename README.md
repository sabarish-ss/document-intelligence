# Document Intelligence Pipeline

Extract structured, grounded `ContractRecord` JSON from unstructured contracts and measure field-level precision, recall, and token cost.

## Quick Start
- **Notebook:** [`notebook.ipynb`](./notebook.ipynb)
- **Runtime:** CPU (no GPU required)
- **Run Modes:** `QUICK_RUN = True` (3 contracts, fast sanity check) | `QUICK_RUN = False` (20 contracts, benchmark metrics)
- **Model Config:** Set `provider:model` string and API key in Step 0 (`get_usage_metadata_callback` tracks per-model cost)

## Architecture & Decision Flowchart

```text
                        ● Start: notebook.ipynb
                                   │
                                   ▼
                 ┌───────────────────────────────────┐
                 │  Step 0: Setup & Run Mode         │
                 │  • Load API keys & cost callback  │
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
                 │  Step 2-3: Schema & Context       │
                 │  • Pydantic: ContractRecord       │
                 │  • Glossary prompt toggle         │
                 └─────────────────┬─────────────────┘
                                   │
           Text Route ─────────────┴───────────── PDF / Image Route (Step 8)
                │                                        │
                ▼                                        ▼
   ┌─────────────────────────┐              ┌─────────────────────────┐
   │ Step 4: Extractors      │              │ Render page via fitz    │
   │ • Regex baseline        │              │ Multimodal HumanMessage │
   │ • LLM .batch()          │              │ Compare cost / page     │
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
                 │  • Cheap vs Strong +/- Glossary   │
                 └─────────────────┬─────────────────┘
                                   │
         Glossary closes gap? ─────┴───── Strong model needed?
                  │                                │
                  ▼                                ▼
     [ ✔ Ship Cheap + Glossary ]     [ ✔ Ship Frontier Model ]
                  │                                │
                  └────────────────┬───────────────┘
                                   ▼
                 ● Step 9: Record Winner in Decision Log
```

## Key Decisions Captured
- **Context vs. Model Size:** Compare cheap model + glossary against strong model without glossary.
- **Parser Route:** Measure clean text extraction vs. rendered PDF/image multimodal extraction cost per page.
- **Guardrail:** Drop ungrounded hallucinations automatically before scoring precision and recall.
