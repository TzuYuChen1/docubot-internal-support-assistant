# DocuBot | Internal Support & Knowledge Assistant

A citation-grounded RAG prototype for SaaS support teams, with a dashboard for spotting recurring issues and documentation gaps.

📍 University of Minnesota · Carlson School of Management · MSBA 6461 · Individual project  
## Demo

https://github.com/user-attachments/assets/fa356a94-75a5-4033-ab64-e1c2f66c5155

[Download the MP4](demo/DocuBot_Streamlit_Demo.mp4?raw=true)

---

## Project Overview

Support agents need to verify policies and procedures before replying to customers. DocuBot searches internal documentation, shows the passages behind an answer, and flags questions it cannot answer from the available evidence. The analytics view helps support teams decide which documentation to update first.

## What I Built

- **Knowledge retrieval:** Ingests Markdown and PDFs, keeps section and page metadata, and retrieves relevant passages with sentence-transformers and FAISS.
- **Answer and escalation workflow:** Checks evidence before generation, validates citations afterward, and routes unsupported questions to a configurable escalation path. The Zendesk handoff is simulated locally.
- **Support analytics:** Uses SQLite to log interactions and feedback. The Streamlit dashboard summarizes CSV or Excel cases by topic, handling time, satisfaction, and escalation rate, and links recurring issues to potential documentation gaps. An ROI calculator models scenarios; it does not report realized savings.

## Evaluation

The recorded acceptance test used **20 curated questions** across payments, checkout, and webhooks: 15 answerable and five intentionally unsupported. Retrieval found the expected source in its top four results for **15/15 answerable questions**. In the final generation-enabled run, **20/20 answer-or-escalate decisions** matched the expected behavior, and **15/15 answerable responses** were judged grounded and correct in manual review. These results describe a small demo set, not production performance. See the [evaluation notes and limitations](acceptance/README.md).

## Tools & Technologies

| Layer | Technology |
| --- | --- |
| App and dashboard | Python · Streamlit |
| Embeddings and search | sentence-transformers (all-MiniLM-L6-v2) · FAISS |
| Answer generation | OpenAI API |
| Local storage | SQLite |

## Repository Structure

| Path | Contents |
| --- | --- |
| [app.py](app.py) · [docubot/](docubot/) | Streamlit app and core modules |
| [demo/](demo/) · [demo_corpus/](demo_corpus/) | Walkthrough video and demo documents with source notes |
| [demo_support_cases.csv](demo_support_cases.csv) · [demo_support_operations.csv](demo_support_operations.csv) | Synthetic support cases |
| [tests/](tests/) · [acceptance/](acceptance/) · [scripts/run_acceptance.py](scripts/run_acceptance.py) | Unit tests, evaluation inputs and results, and the evaluation runner |

## Run Locally

From the repository root:

~~~bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
~~~

Add your OpenAI API key to .env, then run:

~~~bash
streamlit run app.py
~~~

In **Admin**, select **Load bundled demo corpus**. The first indexing run downloads the embedding model. In **Support analytics**, select **Load demo support data** to try the synthetic cases. Uploaded documents, the generated index, and the SQLite database stay local and are not included in the repository.

~~~bash
python -m unittest discover -s tests -v
python scripts/run_acceptance.py
~~~

The acceptance runner defaults to retrieval-only evaluation. Add --with-generation to evaluate generated answers with your API key.
