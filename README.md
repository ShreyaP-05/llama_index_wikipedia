# 🔎 RAG-Powered Web Q&A using Groq Llama3

## 📌 Project Overview

This project is a **Retrieval-Augmented Generation (RAG) application** that extracts information from a webpage and allows users to ask questions about that content.

The system uses **Groq’s Llama 3 model**, **LlamaIndex**, and **Hugging Face embeddings** to provide accurate answers based on the webpage context.

The application interface is built using **Streamlit**.

---

# 🚀 Features

- Extracts textual content directly from a webpage
- Allows users to ask questions about webpage content
- Uses **RAG (Retrieval Augmented Generation)** architecture
- Generates embeddings using **HuggingFace Sentence Transformers**
- Retrieves relevant context using **LlamaIndex**
- Uses **Groq Llama3** for generating answers
- Interactive UI with **Streamlit**

---

# 🧠 Technology Stack

## Programming Language
- Python

## Frameworks & Libraries
- Streamlit
- LlamaIndex
- LangChain
- HuggingFace Sentence Transformers

## AI Model
- Groq Llama3

## Data Processing
- BeautifulSoup
- Requests

---

# 📂 Project Structure


llama_index_wikipedia

│

├── llama.py

├── requirements.txt

├── README.md

├── image.jpeg

├── video.mp4

│

├── assets

│ ├── screenshots

│ └── demo

│

└── .env


---

# ⚙️ Installation

## 1️⃣ Clone Repository


git clone https://github.com/your-username/llama_index_wikipedia.git

cd llama_index_wikipedia


---

## 2️⃣ Install Dependencies


pip install -r requirements.txt


---

## 3️⃣ Setup Environment Variables

Create a `.env` file and add your Groq API key.


GROQ_API_KEY=your_api_key_here


---

# ▶️ Run the Application


streamlit run llama.py


After running the command, the Streamlit application will start in your browser.

---

# 🔄 Application Workflow

## Step 1 — User Input
User enters a **webpage URL**.

## Step 2 — Content Extraction
The system extracts paragraph text using **BeautifulSoup**.

## Step 3 — Embedding Generation
Text is converted into vector embeddings using **HuggingFace models**.

## Step 4 — Vector Storage
Embeddings are stored using **LlamaIndex**.

## Step 5 — Query Processing
User asks a question related to the webpage.

## Step 6 — Retrieval
Relevant content is retrieved using the **Retriever Query Engine**.

## Step 7 — Response Generation
**Groq Llama3** generates the final answer.

---

# 📊 Architecture


User Question

│

▼

Streamlit Interface

│

▼

Web Content Extraction

│

▼

Text Embedding

│

▼

Vector Index (LlamaIndex)

│

▼

Retriever Query Engine

│

▼

Groq Llama3 Model

│

▼

Generated Answer
