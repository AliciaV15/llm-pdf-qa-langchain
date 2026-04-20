# LLM PDF Question Answering with LangChain

This project implements a simple Question Answering (QA) system over PDF documents using LangChain and Large Language Models (LLMs). It allows users to ask questions about a document and retrieve relevant answers based on its content.

## 🚀 Features

- Load and process PDF documents
- Split text into manageable chunks
- Create embeddings for semantic understanding
- Retrieve relevant context using vector search
- Answer questions using an LLM

## 🛠️ Technologies Used

- Python
- LangChain
- OpenAI (or compatible LLM)
- FAISS / Vector Store
- PyPDF

## ⚙️ Setup

1. Clone the repository:

```bash
git clone https://github.com/AliciaV15/llm-pdf-qa-langchain.git
cd llm-pdf-qa-langchain
```

2. Install dependencies:

```bash
pip install langchain openai faiss-cpu pypdf
```

3. Set your API key:

```bash
export OPENAI_API_KEY="your_api_key_here"
```

(On Windows use `setx OPENAI_API_KEY "your_api_key_here"`)

## ▶️ Usage

1. Load the PDF document
2. Split the text into chunks
3. Generate embeddings
4. Store embeddings in a vector database (FAISS)
5. Ask questions and retrieve answers

## 💡 Example

```python
query = "What is the main topic of the document?"
response = qa_chain.run(query)
print(response)
```
