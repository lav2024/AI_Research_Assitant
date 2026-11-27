# 🔬 AI Multi-Agent Research Assistant

An AI-powered research assistant that automates web research, information summarization, and structured report generation using three specialized AI agents.

The system searches the web for relevant information, analyzes collected findings, and generates a structured research report through a sequential multi-agent workflow. A Gradio interface allows users to interact with the system by entering research topics.

## 🚀 Features

- **Automated Web Research:** Searches the web and collects relevant information, source titles, URLs, and snippets using Tavily.
- **AI-Powered Summarization:** Uses Google Gemini to analyze collected information, identify key findings, themes, applications, and challenges.
- **Structured Report Generation:** Generates professional research reports with organized sections and references.
- **Multi-Agent Architecture:** Integrates three specialized AI agents into a sequential workflow.
- **Interactive Gradio Interface:** Provides a simple interface for submitting research topics and viewing results.
- **Source References:** Displays source URLs to support further reading and verification.

## 🏗️ Architecture

The project uses a sequential multi-agent pipeline.

```text
           User Research Topic
                   |
                   v
        🔎 Agent 1: Research Agent
           (Tavily Web Search)
                   |
                   v
       🧠 Agent 2: Summarizer Agent
             (Google Gemini)
                   |
                   v
        📝 Agent 3: Report Agent
             (Google Gemini)
                   |
                   v
          📊 Generated Report
                   |
                   v
           Gradio Interface
```

### Agent Responsibilities

| Agent | Responsibility | Technology |
|---|---|---|
| 🔎 Research Agent | Searches the web and collects relevant source information | Tavily |
| 🧠 Summarizer Agent | Analyzes search results and summarizes key findings | Google Gemini |
| 📝 Report Generator | Creates a structured research report with references | Google Gemini |

## 🛠️ Tech Stack

- **Python** – Core programming language
- **Google Gemini API** – AI summarization and report generation
- **Tavily Search API** – Web research and information retrieval
- **Gradio** – Interactive user interface
- **Google Colab** – Development and execution environment

## 🔄 Workflow

1. The user enters a research topic through the Gradio interface.
2. The Research Agent searches the web and collects relevant results.
3. The Summarizer Agent analyzes the collected information and extracts key findings.
4. The Report Generator produces a structured report based on the summary and source references.
5. The interface displays the sources, summary, and final report.

## 📑 Report Structure

The generated report includes:

- Title
- Executive Summary
- Introduction
- Key Findings
- Applications and Opportunities
- Challenges and Limitations
- Conclusion
- References

## 💻 Getting Started

### Prerequisites

- Google Colab account
- Google Gemini API key
- Tavily Search API access

### 1. Open the Notebook

Open the project notebook in Google Colab.

### 2. Install Dependencies

```python
!pip install -q google-genai tavily-python gradio python-dotenv
```

### 3. Configure API Key

Configure your Gemini API key through Google Colab Secrets using the secret name:

`GEMINI_API_KEY`

Enable notebook access to the secret.

### 4. Initialize Gemini

```python
from google import genai

client = genai.Client(api_key=GEMINI_API_KEY)

MODEL_NAME = "gemini-3.5-flash-lite"
```

### 5. Run the Notebook

Execute the notebook cells in order to initialize the agents, connect the workflow, and launch the Gradio interface.

### 6. Start Research

Enter a research topic into the Gradio interface and click **Start Research** to generate web sources, an AI summary, and a structured research report.

## ⚠️ Limitations

- Research quality depends on the relevance and reliability of search results.
- The system primarily uses web search snippets rather than extracting full webpage contents.
- AI-generated summaries and reports may contain inaccuracies.
- Generated findings should be verified using the original sources.
- The Gradio share link is temporary when launched through Google Colab.

## 🔮 Future Enhancements

- Full webpage content extraction.
- Export reports as PDF or DOCX.
- Download research reports directly from the interface.
- Research history and saved reports.
- Source credibility assessment.
- Additional agents for fact-checking and report evaluation.

## 🎯 Project Objective

This project demonstrates how multiple AI agents can collaborate in a sequential workflow to automate web research, knowledge summarization, and report generation through an interactive application.

---

**Developed as part of an AI Mini-Project series.**
