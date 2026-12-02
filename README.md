DocuSense

DocuSense is a Streamlit application for asking questions about PDF documents. It retrieves relevant passages from a document index, generates answers grounded in those passages, and shows source documents and page references.

**Live app:** ([https://notebookdepi.streamlit.app/](https://finalprojectdepi.streamlit.app/))

## Features

- Upload one or more PDFs and process them during the current session.
- Search the indexed document collection and uploaded PDFs with semantic retrieval.
- Generate answers with an OpenAI-compatible provider or Anthropic.
- Show citations with document names and page numbers; abstain when retrieved evidence is insufficient.
- Keep uploaded PDFs and their embeddings in session memory. They are cleared when the session ends or the user clears the uploaded documents.

## How it works

1. PyMuPDF extracts page text and basic quality information from uploaded PDFs.
2. The chunking module splits the text into overlapping passages.
3. Sentence Transformers creates embeddings with `BAAI/bge-small-en-v1.5`.
4. FAISS retrieves passages from the bundled index and combines them with passages from the current session's uploads.
5. The answer-generation package calls the configured language model and validates citations.

The bundled FAISS index and `metadata.jsonl` are required for retrieval. The embedding model is downloaded the first time the app starts.

## Run locally

Use Python 3.12. From the project directory, create and activate a virtual environment, then install the dependencies:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
streamlit run app.py
```

macOS/Linux:

```bash
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## Configure the language model

Set the provider configuration as environment variables, or use the local `.env` file. For an OpenAI-compatible endpoint, for example:

```env
LLM_PROVIDER=openai
LLM_MODEL=your-provider-model
LLM_BASE_URL=https://api.example.com/v1
LLM_API_KEY=your-api-key
RAG_TOP_K=3
RAG_MIN_TOP_SCORE=0.673
LLM_MAX_OUTPUT_TOKENS=1500
```

For Anthropic, set `LLM_PROVIDER=anthropic` and provide `LLM_API_KEY` or `ANTHROPIC_API_KEY`.

For Streamlit Community Cloud, add these values in the app's **Settings → Secrets**. Keep real API keys out of GitHub, `.env.example`, screenshots, and shared messages. The app's `app.py` loads Streamlit secrets into environment variables before importing the RAG integration.

## Deploy on Streamlit Community Cloud

1. Push the project to GitHub.
2. In Streamlit Community Cloud, create an app from the repository.
3. Select branch `main` and main file `app.py`.
4. Select Python 3.12 in Advanced settings.
5. Add the language-model settings in **Secrets**, then deploy.

## Project layout

```text
app.py                              Streamlit interface
integration.py                      RAG integration and uploaded-PDF path
member1_processing.py               PDF extraction and page quality fields
requirements.txt                    Python dependencies
team_components/member2/            Text chunking
team_components/member3/            FAISS retrieval, index, and metadata
team_components/member4/rag_llm/     Answer generation and citation validation
```

## Notes

- Image-only PDF pages need OCR; OCR is optional and requires Tesseract to be installed on the host.
- The app needs a valid language-model API key and network access to the selected provider to generate answers.
- Uploaded documents are temporary and are not stored permanently by the app.
