# LLM Practical Portfolio

Practical lab work for **PUSL 3205 – Large Language Models and Generative AI**


This repository collects my lab sessions, from classic NLP and a Transformer built from scratch, through fine-tuning, RAG and AI agents. Each lab has its own folder with code, a README and screenshots of the results.

## Labs

| Lab | Topic | What I built | Folder |
|---|---|---|---|
| 01 | Sentiment Analysis with Traditional ML | Text preprocessing, Bag-of-Words, Logistic Regression and SVM on the UCI sentiment dataset | [Lab Sheet1](Lab%20Sheet1/) |
| 02 | AI in Everyday Challenges | **SipSync**, a smart hydration cap and app concept, developed with an LLM as a product partner | [Lab Sheet2](Lab%20Sheet2/) |
| 03 | Tiny Transformer Language Model | A character-level Transformer built in PyTorch and trained on TinyStories to generate short stories | [Lab Sheet3](Lab%20Sheet3/) |
| 04 | Fine-Tuning with LoRA / QLoRA | Qwen2.5-0.5B-Instruct fine-tuned on a custom café Q&A dataset, compared against the original model | [Lab Sheet4](Lab%20Sheet4/) |
| 05 | RAG Architecture | A Streamlit university assistant that reads multiple PDFs and lets users upload their own | [Lab Sheet5](Lab%20Sheet5/) |
| 06 | Tool-Using AI Agent | A local Ollama agent with calculator, memory, RAG and Google Calendar tools | [Lab Sheet6](Lab%20Sheet6/) |

## Skills demonstrated

- **NLP basics:** text cleaning, Bag-of-Words, classification metrics
- **Transformers:** self-attention, causal masking, training and evaluating a small language model
- **Fine-tuning:** LoRA and QLoRA with PEFT and TRL, before and after comparison
- **RAG:** document loading, chunking, embeddings, ChromaDB, source-cited answers
- **AI agents:** tool calling, SQLite memory, Google Calendar OAuth, local LLMs with Ollama
- **Prompting and product design:** using an LLM as a development partner

## Tech stack

Python, PyTorch, Hugging Face (Transformers, PEFT, TRL), scikit-learn, LangChain, ChromaDB, Ollama, Streamlit, SQLite, Google Colab

## Repository structure

```
LLM-Practical-Portfolio/
├── README.md
├── Lab Sheet1/
├── Lab Sheet2/
├── Lab Sheet3/
├── Lab Sheet4/
├── Lab Sheet5/
└── Lab Sheet6/
```

Each lab folder contains its own `README.md` with the setup steps, results and screenshots.

## How to run

- **Labs 1, 3 and 4:** open the notebook in Google Colab and run all cells (use a T4 GPU for Labs 3 and 4).
- **Labs 5 and 6:** run locally with Python 3.12, [Ollama](https://ollama.com) and the models `llama3.2:3b` and `qwen3-embedding:0.6b`. Install the packages with `pip install -r requirements.txt` inside the lab folder.

## Security note

API credentials, OAuth tokens and local databases (`credentials.json`, `token.json`, `agent_memory.db`) are not included in this repository.


