[README.md](https://github.com/user-attachments/files/35624642/README.md)
# Ask a PDF

Answers a question from a PDF instead of from the model's memory.

The notebook loads `main.pdf`, splits the text into overlapping chunks, embeds each chunk with `all-MiniLM-L6-v2`, and stores the vectors in FAISS. A question is embedded the same way. The three closest chunks are passed to FLAN-T5 (`google/flan-t5-base`), which writes the answer. The PDF filename is printed with the answer so you can see where the text came from.

No API key. The embedding model and FLAN-T5 run locally.

## Run

Put `main.pdf` in this folder.

```bash
pip install langchain langchain-community faiss-cpu pypdf sentence-transformers transformers tiktoken
jupyter notebook rag_pdf.ipynb
```

Run the cells from top to bottom. The first run downloads the two models.

## What each step does

1. **Load and split.** `PyPDFLoader` reads the PDF. `RecursiveCharacterTextSplitter` cuts it into pieces of about 1,000 characters with 200 characters of overlap.
2. **Embed and index.** MiniLM turns each chunk into a vector. FAISS stores them.
3. **Retrieve.** The question is embedded, and FAISS returns the 3 nearest chunks.
4. **Answer.** FLAN-T5 generates text from those chunks and the question.

## Scope

One PDF, one question, and a small local model. Answers are only as good as the retrieved chunks and FLAN-T5. There is no chat history, no evaluation set, and no deployed API.
