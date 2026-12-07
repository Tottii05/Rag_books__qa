# Don Quixote RAG

[Leer en castellano](README.es.md)

A question-answering system over *Don Quixote* using the Spanish text from Project Gutenberg (ebook #2000).

The user submits a question, the system retrieves the most relevant passages from the book through semantic search, and a language model generates an answer based on the retrieved context, including chapter references.

The system prompt instructs the model to answer only with information from the retrieved passages and to state when the answer cannot be found in them. This instruction helps reduce unsupported answers, but it does not guarantee that the model will never generate incorrect information.

The project also includes an evaluation harness to analyse both retrieval quality and answer behaviour, including failure cases.

![Application screenshot](docs/app.png)

## How it works

```mermaid
flowchart TD
    A[User question] --> B[Translate to Spanish]
    B --> C[Semantic search in Pinecone]
    C --> D[Retrieve top-k passages]
    D --> E[Build context and prompt]
    E --> F[LLM through an OpenAI-compatible API]
    F --> G[Answer with chapter references]
    D --> H[Retrieved passages]
    G --> I[Streamlit interface]
    H --> I
```

### 1. Corpus preparation

File: `src/corpus.py`

- Loads the plain-text version of the book.
- Removes the Project Gutenberg header and footer, as well as the front matter.
- Splits the text into 126 chapters: 52 from Part I and 74 from Part II.
- Attaches metadata to each chapter: part, number, title and citation reference.

References follow a format such as `Parte I, capítulo VIII`.

### 2. Text chunking

File: `src/chunking.py`

The text of each chapter is split into sentence-based chunks.

Configuration:
- Target chunk size: 1,000 characters.
- Target overlap: 200 characters.
- Chunks never cross chapter boundaries.
- Whole sentences are reused to build the overlap.
- Exceptionally long sentences are split at clause boundaries and, if necessary, at spaces.

Processed corpus:

| Metric | Result |
|---|---:|
| Chapters | 126 |
| Chunks | 2,661 |
| Average chunk length | 823 characters |
| Target chunk size | 1,000 characters |
| Target overlap | 200 characters |

Actual chunk sizes may vary because the algorithm attempts to preserve complete sentences.

### 3. Indexing and embeddings

File: `src/indexing.py`

Chunks are stored in Pinecone using integrated embeddings.

- Embedding model: `llama-text-embed-v2`.
- Index: `quijote-qa`.
- Namespace: `quijote-es`.
- Batch size: 96 records.

The indexing process uses the `chunk_text` field for Pinecone's integrated embedding generation and stores metadata such as the chunk ID, chapter reference, title and book part.

The upload process includes pauses between batches to control estimated token usage per minute. The estimate uses approximately 4 characters per token, so it is not an exact tokenizer count.

The indexer also includes:
- `--dry-run` mode to inspect chunking without uploading data.
- Retries with exponential backoff for recoverable errors.
- Aborts on HTTP 4xx errors other than 429.
- A post-upload check of the number of indexed records.

### 4. Semantic retrieval

File: `src/retrieval.py`

The question is used as input for Pinecone semantic search.

The system retrieves the `top_k` most similar chunks and returns:
- Chunk ID.
- Similarity score provided by Pinecone.
- Retrieved text.
- Chapter title.
- Chapter citation reference.

The default `top_k` value is 5.

### 5. Translation and answer generation

Files: `src/llm.py` and `src/rag.py`

The system uses an OpenAI-compatible API to communicate with the language model.

The implemented pipeline is:

1. Receives the original question.
2. Attempts to translate it into Spanish to improve retrieval against the Spanish corpus.
3. If translation fails, it uses the original question.
4. Retrieves relevant chunks from Pinecone.
5. Builds the context using the retrieved text and chapter references.
6. Sends the original question and retrieved passages to the LLM.
7. The prompt asks the model to answer in the original question's language and cite the chapters used.

Translation is applied to the search query, while generation receives the original question. This is intended to preserve the user's answer language.

If no chunks are retrieved, the system returns a message indicating that no related passages were found and avoids making an unnecessary LLM call.

**Important:** prompt instructions guide the model's behaviour, but they are not an automatic verification of the factual correctness of every generated statement.

### 6. User interface

File: `app.py`

The application is built with Streamlit and includes:

- Chat interface.
- Example questions.
- A `top_k` selector ranging from 3 to 8.
- Display of retrieved passages.
- Display of the actual search query when translation was applied.

## Technology stack

| Technology | Purpose |
|---|---|
| Python 3.10+ | Main programming language |
| Pinecone | Vector storage and retrieval |
| `llama-text-embed-v2` | Pinecone integrated embeddings |
| Groq | LLM provider used in the experiments |
| `openai/gpt-oss-120b` | Model used for answer evaluation |
| OpenAI Python SDK | Client for OpenAI-compatible APIs |
| Streamlit | User interface |
| pytest | Automated tests |

The client can also use other OpenAI-compatible endpoints, including Ollama through its compatible API.

## Project structure

```text
Rag_books__qa/
├── src/
│   ├── corpus.py        # Book loading and cleaning
│   ├── chunking.py      # Sentence-based chunking
│   ├── indexing.py      # Embeddings and Pinecone upload
│   ├── retrieval.py     # Semantic retrieval
│   ├── llm.py           # LLM client, prompts and translation
│   └── rag.py           # Main pipeline and CLI
├── eval/
│   ├── questions.json
│   ├── check_questions.py
│   ├── run_eval.py
│   ├── run_answers.py
│   └── results_*.json
├── tests/
├── docs/
│   └── app.png
├── app.py
├── .env.example
├── requirements.txt
└── requirements_dev.txt
```

## Getting started

### Requirements

- Python 3.10 or later.
- A Pinecone account and API key.
- An API key from an OpenAI-compatible LLM provider, or a local Ollama instance.
- Internet access to download the corpus and use external services.

### 1. Clone the repository

```bash
git clone https://github.com/Tottii05/Rag_books__qa.git
cd Rag_books__qa
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Activate it on macOS or Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

To install development dependencies as well:

```bash
python -m pip install -r requirements_dev.txt
```

### 4. Configure environment variables

Create a `.env` file from `.env.example`.

On Windows:

```powershell
Copy-Item .env.example .env
```

On macOS or Linux:

```bash
cp .env.example .env
```

Configure the following variables:

| Variable | Description |
|---|---|
| `PINECONE_API_KEY` | Pinecone API key |
| `PINECONE_INDEX` | Pinecone index name: `quijote-qa` |
| `LLM_BASE_URL` | Base URL of the OpenAI-compatible API |
| `LLM_API_KEY` | LLM provider API key |
| `LLM_MODEL` | Language model identifier |

Example using Groq:

```env
PINECONE_API_KEY=your-pinecone-key
PINECONE_INDEX=quijote-qa

LLM_BASE_URL=https://api.groq.com/openai/v1
LLM_API_KEY=your-groq-key
LLM_MODEL=openai/gpt-oss-120b
```

**Important:** keep `PINECONE_INDEX=quijote-qa` in your `.env` file. The indexer and retrieval module have different fallback index names when this variable is not defined. Setting it explicitly ensures that both modules use the same index.

The `.env` file is excluded from the repository through `.gitignore`. Never commit your API keys.

You can also configure Ollama instead of Groq by using its OpenAI-compatible endpoint and a model available locally.

### 5. Download the corpus

The text of *Don Quixote* is not included in the repository.

Download the plain-text edition of Project Gutenberg ebook #2000 and save it as:

```text
data/quijote.txt
```

The `data/` directory is excluded from the repository.

### 6. Index the corpus

You can first inspect the chunking process without making API calls:

```bash
python -m src.indexing --dry-run
```

Then generate embeddings and upload the chunks to Pinecone:

```bash
python -m src.indexing
```

This process should be run when creating or updating the index with the corpus.

### 7. Run the system

Ask a question from the terminal:

```bash
python -m src.rag "¿Cómo se llama el caballo de don Quijote?"
```

Launch the web interface:

```bash
python -m streamlit run app.py
```

## Evaluation

A set of 30 questions was created to evaluate the system:

- 17 questions in Spanish.
- 5 questions about topics not covered in the book.
- 8 questions in other languages: 3 in Catalan, 3 in English and 2 in Russian.

Answerable questions are labelled with the chapters containing the expected information.

Labels are assigned at chapter level, not chunk level. Therefore, metrics should be interpreted as indicative results from a small dataset, not as general benchmarks.

### Retrieval

Two metrics are used:

- **Hit@k:** whether at least one chunk from an expected chapter appears among the top k results.
- **MRR:** mean reciprocal rank of the first result belonging to an expected chapter.

| Group | n | Hit@3 | Hit@5 | Hit@8 | MRR |
|---|---:|---:|---:|---:|---:|
| Spanish | 17 | 0.76 | 0.88 | 0.94 | 0.73 |
| Catalan, original | 3 | 0.33 | 0.33 | 0.33 | 0.33 |
| Catalan, translated | 3 | 0.67 | 0.67 | 0.67 | 0.67 |
| English, original | 3 | 1.00 | 1.00 | 1.00 | 0.78 |
| English, translated | 3 | 1.00 | 1.00 | 1.00 | 1.00 |
| Russian, original | 2 | 0.50 | 0.50 | 0.50 | 0.50 |
| Russian, translated | 2 | 1.00 | 1.00 | 1.00 | 1.00 |

Across the 8 non-Spanish questions, translating the query into Spanish improved:

- Hit@3: from 5/8 to 7/8.
- MRR: from approximately 0.54 to 0.88.

These results suggest an improvement on this particular question set, although the small sample size does not support general conclusions.

One Spanish question that did not retrieve the expected chapter within the top eight results concerned the priest and the barber inspecting Don Quixote's library. The best chunk from the correct chapter ranked 12th.

### Answer evaluation

Answer generation was evaluated using:

- Model: `openai/gpt-oss-120b`.
- Temperature: 0.
- Baseline configuration: `top_k=5`.

The following indicators were used:

- **Out-of-scope refusal:** unrelated questions for which the model states that the answer is not present in the retrieved passages.
- **False refusals:** answerable questions for which the model refuses to answer.
- **Expected chapter cited:** answers citing one of the chapters labelled as expected.
- **Keyword:** presence of at least one expected keyword, only for questions with defined keywords.

| Configuration | Out-of-scope refusal | False refusals | Expected chapter cited | Keyword |
|---|---:|---:|---:|---:|
| Baseline (`top_k=5`) | 5/5 | 3/25 | 19/25 | 6/7 |
| `top_k=8` | 5/5 | 4/25 | 18/25 | 6/7 |
| Chapter title added to context | 5/5 | 2/25 | 19/25 | 6/7 |

The `top_k=8` run used temperature 0.2. The `top_k=5` run at the same temperature produced the same three false refusals as the baseline.

### Experiments that did not improve the system

**Increasing context from `top_k=5` to `top_k=8`:**

This did not produce an improvement. One additional false refusal and one fewer correct citation were observed. The difference is small and does not allow a confident causal conclusion.

**Using a more permissive prompt:**

A prompt allowing answers when passages were partially relevant was tested. On the Sierra Morena penance question, the model continued to refuse, even when the relevant passages were provided manually. A full evaluation was not performed with this prompt.

**Adding the chapter title to the context:**

This reduced one false refusal on the Sierra Morena question, but caused an incorrect attribution involving Amadís de Gaula. The overall result did not justify adopting the change.

## Limitations

- **Evaluation size:** 30 questions are a small sample and do not support general conclusions.
- **Chapter-level labels:** retrieving a chunk from an expected chapter counts as a hit even if the specific chunk does not contain the answer.
- **Automatic metrics:** answer metrics check refusals, citations and keywords. They do not fully verify the factual correctness of every answer.
- **Incomplete manual evaluation:** the 25 answerable responses were not all manually reviewed, so no overall answer-accuracy percentage is reported.
- **Simple out-of-scope questions:** the unrelated questions used in the evaluation are relatively easy to identify.
- **Retrieval failures:** some relevant passages may rank outside the retrieved top-k results.
- **Embedding model limitations:** Catalan queries performed worse than their translated Spanish versions.
- **Hallucinations:** prompt instructions reduce the risk of unsupported answers but do not eliminate it.
- **Non-determinism:** answer wording can vary between runs, even with temperature 0.
- **API limits:** external providers impose usage quotas and rate limits.

## Tests

The project includes 19 automated pytest tests.

They mainly cover:

- Corpus loading and cleaning.
- Removal of the Gutenberg header and footer.
- Front matter handling.
- Chapter numbering and Roman numerals.
- Windows line endings.
- Chunking and size limits.
- Chunk overlap.
- Sentence preservation and metadata.
- Correct separation between chapters.

Tests use synthetic text and do not require API keys. An additional test checks the real corpus when `data/quijote.txt` is available.

Run:

```bash
python -m pytest -q
```

## Running the evaluations

Check questions and expected chapters:

```bash
python -m eval.check_questions
```

Evaluate retrieval:

```bash
python -m eval.run_eval
```

Evaluate generated answers:

```bash
python -m eval.run_answers
```

The answer evaluation script accepts options such as `--top-k 8`, `--ids q08 q15` and `--limit 3`.

## Data and license

The text of *Don Quixote* used in this project comes from Project Gutenberg, ebook #2000, and is in the public domain.

The original book text is not redistributed in this repository.
