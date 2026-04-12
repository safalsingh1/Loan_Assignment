# 🌟 Talk-to-Data AI Assistant
> Multimodal RAG that answers questions across CSVs, PDFs, audio, websites, and dashboard images — all from a single chat interface.

---

## 🎥 Demo Video

<!-- TODO: Replace the line below with your actual video embed or GIF once recorded -->
[![Watch the demo](https://placehold.co/860x480?text=Demo+Video+Thumbnail)](https://your-demo-video-link-here)

> *Click the thumbnail above to watch a 90-second walkthrough of all three core use cases.*

---

## 📸 Screenshots
 
<table>
  <tr>
    <td align="center">
      <img src="assets/Screenshot_2026-04-12_141710.png" alt="Explorer view showing interactive Revenue Over Time line chart with 50 rows loaded" width="420"/>
      <br/><sub><b>Explorer dashboard</b> — interactive chart explorer with auto-detected comparisons, distributions, and compositions</sub>
    </td>
    <td align="center">
      <img src="assets/Screenshot_2026-04-12_141831.png" alt="Chat interface showing a comprehensive data summary query with auto-generated multi-metric bar chart" width="420"/>
      <br/><sub><b>Structured CSV querying</b> — natural language summary with auto-generated multi-metric chart</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="assets/Screenshot_2026-04-12_142028.png" alt="AI correcting user's wrong assumption about revenue dropping, showing actual 8% increase with comparison chart" width="420"/>
      <br/><sub><b>Intelligent assumption correction</b> — AI detects and corrects a wrong premise, then proves it with a comparison chart</sub>
    </td>
    <td align="center">
      <img src="assets/Screenshot_2026-04-12_142204.png" alt="PDF uploaded and RAG pipeline answering questions about the document contents" width="420"/>
      <br/><sub><b>Unstructured RAG (PDF)</b> — PDF indexed into FAISS in 5 chunks, queried instantly via natural language</sub>
    </td>
  </tr>
</table>

---

## i. Overview

**Talk-to-Data Assistant** (formerly MultiRAG) is a multimodal Retrieval-Augmented Generation application that intelligently answers questions across distinct data formats. It solves the massive problem of disparate corporate data silos by seamlessly handling both structured data (like CSV spreadsheets) and unstructured data (like audio, text, PDFs, and images) simultaneously within an accessible ChatGPT-like interface.

The intended users are data analysts, researchers, and enterprise workers who need rapid, explainable insights from vast knowledge sources — without writing custom SQL or complex Python pipelines.

---

## ii. Features

- **Conversational Chat Interface** — A fluid, conversational UI allowing direct QA querying onto uploaded data.
- **Natural Language to Pandas Engine** — Automatically converts natural language questions directly to secure Pandas computation strings evaluated natively in Python.
- **Intelligent Query Router** — Automatically disambiguates if a user's prompt is meant to target tabular structured spreadsheet data, or unstructured text/resume embeddings.
- **Strict Semantic Dictionary** — Injects dataset-specific metric definitions into the execution prompt, ensuring that ambiguous terms like "Active Users" or "Net Revenue" are calculated with mathematical consistency every single time, preventing LLM hallucination in data operations.
- **Trust Layer and Explainability** — Displays the generated Python code, verbatim RAG context chunks fetched, and visual dataframe previews to ensure full transparency on the AI's logic paths.
- **Pre-emptive Auto-Charting** — Understands charting intents (e.g. "plot the distribution") and automatically renders native `matplotlib` graphs representing the isolated dataframe.
- **Chart & Dashboard Analyzer (Vision LLM)** — Use the chat's native paperclip feature to upload static BI dashboard screenshots or charts. The AI bypasses structured frameworks via its Llama-3.2 Vision node to natively "read" graphs directly.
- **Multimodal Upload Logic** — Imports CSVs, Websites natively through scrapers, PDFs, Audio files via Whisper transcription, and visual queries via OpenAI CLIP.

---

## iii. Architecture

### Query Routing Flow

<!-- TODO: Replace with the exported flowchart image (query_routing_flow diagram) -->
<img src="assets/Picture2.png" alt="Flowchart showing how a user query is routed through the intent router to three parallel paths: Pandas engine for structured data, FAISS RAG for unstructured data, and Llama Vision for images, before being merged through the Trust Layer into a final response" width="100%"/>

### System Components

<!-- TODO: Replace with the exported tech stack overview image -->
<img src="assets/Picture1.png" alt="Tech stack overview showing Streamlit frontend, LLM engine, sandbox execution layer, FAISS vector store, Groq Cloud inference, and multimodal AI models (CLIP, Whisper, SentenceTransformers)" width="100%"/>


### Module Breakdown

| Module | Role |
|---|---|
| `app.py` | Streamlit frontend — state management, sidebar, Trust Layer visual blocks |
| `llm_engine.py` | Intent router, Semantic Dictionary engine, hallucination-prevention NLP |
| `visualize.py` | Isolated eval sandbox — blocks injection attacks, runs matplotlib rendering |
| `vectordb.py` / `utils.py` | FAISS index setup, embedding pipelines, and query utilities |

---

## iv. Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Python 3.11+ |
| **Frontend** | Streamlit |
| **Data processing** | Pandas, Matplotlib |
| **Vector database** | FAISS (local) |
| **Cloud inference** | Groq Cloud |
| **LLM — routing & logic** | `llama-3.3-70b-versatile` via Groq |
| **LLM — vision** | `llama-3.2` Vision via Groq |
| **Image embeddings** | OpenAI CLIP |
| **Audio transcription** | OpenAI Whisper |
| **Text embeddings** | SentenceTransformers (`all-MiniLM-L6-v2`) |

---

## v. Install and Run

> **Prerequisite:** Python 3.11+ must be installed on your system.

**1. Clone the repository**
```bash
git clone https://github.com/safalsingh1/MultiRAG.git
cd MultiRAG
```

**2. Create and activate a virtual environment** *(recommended)*
```bash
python -m venv venv

# Windows:
venv\Scripts\activate

# Linux / Mac:
source venv/bin/activate
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Set up environment variables**

Copy the example env file and insert your `GROQ_API_KEY`:
```bash
cp .env.example .env
```

**5. Run the application**
```bash
python -m streamlit run app.py
```

The app will open automatically at `http://localhost:8501`.

---

## vi. Usage Examples

### Example 1 — Analyzing a CSV spreadsheet
1. Use the left sidebar to upload any CSV file (e.g. `sales_records.csv`).
2. In the chat, type: *"What is the sum of total profits grouped by item type? Plot it as a chart."*
3. The system translates this into a `.groupby()` Pandas operation, executes it safely, renders a chart, and returns a conversational answer — with the generated code visible in the Trust Layer.

### Example 2 — Querying unstructured text via RAG
1. In the sidebar's "Unstructured Data" dropdown, select **Website Link** and paste a Wikipedia URL.
2. In the chat, type: *"Summarize the early life of the person in this article."*
3. The intent router bypasses the Pandas engine and queries the FAISS vector index instead, returning a grounded answer with source chunks displayed.

### Example 3 — Visual chart and dashboard analysis
1. Click the **paperclip icon** in the chat input to attach a screenshot of a BI dashboard or revenue graph.
2. Ask: *"What trend is causing this sudden spike in Q2?"*
3. The Llama-3.2 Vision backend decodes the visual layout, colors, and data points directly, returning a detailed natural-language explanation.

---

## vii. Design Decisions

### Context window management
To handle large datasets without exceeding context limits, the CSV schema passed to Groq is tightly bounded. The system maps dataset shape via `columns` constraints and passes exactly `.head(3)` as a representative JSON sample. The LLM never ingests the full dataset — it constructs operations purely from schema metadata.

### Secure execution sandbox
The `visualize.py` module enforces strict one-liner execution constraints (e.g. `.query()`, `.sort_values()`), preventing multi-line code injection via `eval()`. System-level access is fully blocked within the sandbox.

### Hallucination prevention via Semantic Dictionary
Ambiguous business metrics (e.g. "Active Users", "Net Revenue") are resolved before any LLM call by injecting dataset-specific definitions into the prompt. This ensures mathematical consistency across all queries on the same dataset.

---

## viii. Limitations

- Multi-line spreadsheet calculations are not supported due to sandbox security restrictions — only safe single-expression operations are permitted.
- Very wide CSVs (many columns) are truncated at the schema-mapping stage to stay within model context limits.

---

## ix. Future Improvements

- Migrate from local FAISS to a cloud-hosted vector store (e.g. Pinecone) for concurrent horizontal scaling.
- Build a native SQL adapter for querying large-scale relational databases beyond CSV files.
- Add support for multi-turn memory within a session for follow-up analytical questions.