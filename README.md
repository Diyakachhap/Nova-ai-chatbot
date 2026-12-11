# NOVA AI

NOVA AI is an interactive AI assistant web application built with **Python**, **Streamlit**, and **LangChain**, powered by **OpenRouter**, and deployed on **Streamlit Community Cloud**. It supports conversational chat, reply language and response style controls, document and image attachments, and PDF chat export.

## Live Demo

* **Live App:** [https://9bydefwtrqmkl2bjhvdqdy.streamlit.app](https://9bydefwtrqmkl2bjhvdqdy.streamlit.app)
* **GitHub Repository:** [https://github.com/Diyakachhap/Nova-ai-chatbot](https://github.com/Diyakachhap/Nova-ai-chatbot)

## Key Features

* **AI Chat & Response Controls:** Conversational assistant powered through OpenRouter with customizable reply language and response style options.
* **File & Image Attachments:** Upload supported files (such as PDF, DOCX, TXT) and images (such as PNG, JPG) to ask questions or get summaries based on their content.
* **PDF Chat Export:** Export chat conversations into downloadable PDF files using `fpdf2`.
* **Cloud-Ready Configuration:** Built to run locally or on Streamlit Community Cloud with `OPENROUTER_API_KEY` managed securely via Streamlit Secrets.

## Tech Stack

* **Language:** Python
* **Web Framework:** Streamlit
* **LLM Framework:** LangChain
* **Model Provider:** OpenRouter API
* **Document & Image Libraries:** `pypdf`, `python-docx`, `pillow`
* **PDF Export:** `fpdf2`

## Project Structure

```text
Nova-ai-chatbot/
├── app.py
├── requirements.txt
├── .gitignore
└── README.md
