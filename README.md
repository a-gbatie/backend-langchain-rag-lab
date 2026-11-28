# Lab: Refactor a Flask RAG API with LangChain

## Overview

This project implements a Retrieval-Augmented Generation (RAG) backend using Flask, LangChain, Chroma, and Ollama.

The application answers reliability and incident response questions using approved runbook documents. It returns an answer, source metadata, and LangChain debugging information.

## Technologies Used

- Python 3.10
- Flask
- LangChain
- ChromaDB
- Ollama
- EmbeddingGemma
- Llama 3.2
- Pytest

## RAG Workflow

1. Receive a question through the Flask API.
2. Validate and clean the question.
3. Retrieve relevant runbook chunks from Chroma.
4. Format the retrieved documents into context.
5. Pass the context and question into the LangChain pipeline.
6. Generate an answer using the local Ollama chat model.
7. Return the answer, sources, and debugging metadata.

The LangChain pipeline uses the following runnable sequence:

```python
ChatPromptTemplate | ChatOllama | StrOutputParser
```

## Project Structure

```text
backend-langchain-rag-lab/
├── data/
│   └── runbook_chunks.json
├── lib/
│   ├── __init__.py
│   ├── config.py
│   ├── documents.py
│   ├── langchain_rag_service.py
│   ├── prompt_templates.py
│   ├── response_formatter.py
│   ├── validation.py
│   └── vector_store.py
├── tests/
├── app.py
├── seed_chroma.py
├── try_langchain_rag.py
├── planning_notes.md
├── requirements.txt
├── Pipfile
└── README.md
```

## Installation and Setup

Clone the repository:

```bash
git clone git@github.com:a-gbatie/backend-langchain-rag-lab.git
cd backend-langchain-rag-lab
```

Install the project dependencies and activate the virtual environment:

```bash
pipenv install --python 3.10
pipenv shell
```

Download the required Ollama models:

```bash
ollama pull embeddinggemma
ollama pull llama3.2
```

Make sure Ollama is running before using the application.

Seed the Chroma vector store:

```bash
python seed_chroma.py
```

## Running the Application

Start the Flask server:

```bash
python app.py
```

The application runs at:

```text
http://127.0.0.1:5000
```

## API Endpoint

### POST /api/ask

Accepts a JSON object containing a question.

Example request:

```json
{
  "question": "What should I do if checkout API errors spike?"
}
```

Test the endpoint using curl:

```bash
curl -X POST http://127.0.0.1:5000/api/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "What should I do if checkout API errors spike?"}'
```

### Response Structure

A successful response contains:

- `answer`: The generated answer.
- `sources`: Metadata from the retrieved runbook documents.
- `langchain`: Debugging information about the RAG workflow.

Source metadata includes the source ID, title, category, section, chunk ID, and retrieval distance.

The retrieval score represents Chroma distance. Lower distances usually indicate closer matches in this configuration.

## Request Validation

The API validates incoming requests before calling the RAG service.

Questions must:

- Be provided in a JSON object.
- Include a `question` field.
- Be a string.
- Contain non-whitespace characters.
- Be between 3 and 500 characters after trimming whitespace.

## Error Handling

| Status Code | Description |
|-------------|-------------|
| 200 | Successful response or safe fallback |
| 400 | Invalid request or question |
| 502 | LangChain service failure |

When no usable context is retrieved, the application returns:

> I do not have enough approved runbook context to answer that reliably.

The fallback response contains an empty source list and does not invoke the chat model.

## Command-Line Testing

The RAG service can also be tested without starting the Flask server:

```bash
python try_langchain_rag.py "When should we roll back a release?"
```

## Automated Testing

Run the test suite:

```bash
pytest -v
```

## Screenshot of Completed Tests

![All 33 Automated Tests Passing](image.png)
