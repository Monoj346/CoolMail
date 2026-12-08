# 📧 AI-Powered Cold Email Generator

An AI-powered cold email generation tool built using **Python, Groq, LangChain, ChromaDB, and Streamlit**.

The application helps business development professionals generate personalized cold emails by analyzing job openings listed on company career pages. It extracts relevant job descriptions, identifies potential opportunities, and generates tailored outreach emails with relevant portfolio links retrieved from a vector database.

## 💡 Use Case

Consider a software development company looking to offer its engineering services to a large organization.

The organization has multiple technical job openings and requires additional engineering resources. A business development executive wants to reach out with a personalized proposal.

Instead of manually researching job openings and drafting emails, this application automates the process by analyzing the company's careers page and generating relevant cold emails based on available job opportunities and portfolio information.

## 🖥️ Application Preview

![Application Preview](imgs/img.png)

## 🏗️ System Architecture

The application follows an LLM-powered workflow combining web scraping, prompt engineering, vector search, and personalized email generation.

![System Architecture](imgs/architecture.png)

## ⚙️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Streamlit | User interface |
| Groq | LLM inference |
| LangChain | LLM orchestration |
| ChromaDB | Vector database |
| Embeddings | Semantic similarity search |

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd <repository-folder>
```

### 2. Configure API credentials

Obtain a Groq API key from [Groq Console](https://console.groq.com/keys).

Create or update the `.env` file inside the `app/` directory:

```env
GROQ_API_KEY=your_groq_api_key
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
streamlit run app/main.py
```

Open the local URL displayed in your terminal to access the application.

## 🔄 Application Workflow

1. **URL Input:** Provide the URL of a company's careers page.
2. **Web Scraping:** Extract job listings and relevant descriptions.
3. **Job Analysis:** Process job requirements using the language model.
4. **Portfolio Retrieval:** Retrieve relevant portfolio links through vector similarity search.
5. **Email Generation:** Generate personalized cold emails incorporating relevant portfolio references.
