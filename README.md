# Embedding Model and Qdrant Vector Search

## Project Overview
This project demonstrates how to generate text embeddings using Sentence Transformers and store them permanently in Qdrant for semantic similarity search.

It uses the `all-MiniLM-L6-v2` model to convert text into 384-dimensional vectors.

## Technologies Used
- Python
- Sentence Transformers
- all-MiniLM-L6-v2
- Qdrant
- PyTorch

## Features
- Loads a pre-trained embedding model.
- Converts text into numerical embeddings.
- Generates 384-dimensional vectors.
- Stores embeddings in a persistent Qdrant database.
- Performs semantic similarity search.
- Retrieves the most relevant text based on a query.

## Project Structure

```text
embedding_model_test/
│
├── embedding_test.py
├── requirements.txt
├── .gitignore
└── qdrant_data/  (created automatically)
```

## Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project folder:

```bash
cd embedding_model_test
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Run the Project

```bash
python embedding_test.py
```

## Expected Output

- Embedding model loaded successfully.
- Qdrant connected successfully.
- Embeddings stored successfully.
- Embedding dimensions: 384.
- Similarity search results displayed.
- Project completed successfully.

## Qdrant Storage

The project uses local persistent Qdrant storage.

```python
client = QdrantClient(path="./qdrant_data")
```

The `qdrant_data` folder is automatically created when the program runs. It stores the generated vectors locally.

## Conclusion
This project demonstrates text embedding generation, persistent vector storage, and semantic similarity search using Sentence Transformers and Qdrant.
