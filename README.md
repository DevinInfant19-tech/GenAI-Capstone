# GenAI-Capstone
A Generative AI assistant with Gemini, RAG, tools and memory.

# 🤖 Smart AI Agent Assistant

A Generative AI application built using Python and Google's Gemini API. It combines AI-powered conversations, tool calling, document question answering (RAG), and memory.

## 🚀 Features

- **Gemini AI:** Generates intelligent responses.
- **Prompt Engineering:** Uses structured prompts to guide responses.
- **RAG:** Upload PDF documents and ask questions based on their content.
- **AI Tools:** Calculator, greeting, date and time, and word counter.
- **Memory:** Stores and retrieves information using SQLite.
- **Chat Interface:** Interactive chatbot built with Gradio.

## 🛠️ Technologies Used

- Python
- Google Gemini API
- Google GenAI SDK
- Sentence Transformers
- FAISS
- SQLite
- Gradio
- PyPDF

## 🏗️ Project Architecture

User → Gradio Chat Interface → Smart AI Agent → Gemini API

The assistant can also use:
- Tools for calculations and other tasks.
- SQLite for persistent memory.
- PDF processing, embeddings, FAISS retrieval, and Gemini for RAG.

## ⚙️ Installation

```bash
pip install google-genai sentence-transformers faiss-cpu pypdf gradio
```

## 🔑 API Configuration

1. Get a Gemini API key from Google AI Studio.
2. Add it to your Google Colab Secrets as `GEMINI_API_KEY`.
3. Run the notebook.

Never publish your API key.

## ▶️ How to Run

1. Open `Smart_AI_Agent_Assistant.ipynb` in Google Colab.
2. Configure your Gemini API key.
3. Run the notebook cells in order.
4. Upload a PDF document.
5. Ask questions and use the AI tools.

## 📌 Project Objectives

- Integrate a Large Language Model API.
- Demonstrate prompt engineering.
- Implement Retrieval-Augmented Generation.
- Integrate function calling and AI agents.
- Implement memory using SQLite.

## 👨‍💻 Author

Developed as a Generative AI Capstone Project.
