# NOVA AI

**NOVA AI** is a Streamlit and LangChain (langchain-core, langchain-openrouter) chatbot powered by OpenRouter (openrouter/free), with one-click PDF chat export via pdf2.

## Features & Stability Notes
- Conversational AI chat with custom bright/luxury styling (#f3e5ab accents) and sidebar controls.
- **Download Chat as PDF** in the sidebar using pdf2.
- Experimental image generation (IMAGE STUDIO) was tested and removed after external API 503 and session-rerun glitches so the app stays clean and reliable.

## Run Locally
1. Activate .venv and install equirements.txt.
2. Set OPENROUTER_API_KEY in your environment.
3. Run python -m streamlit run app.py.

## Deploy on Streamlit Community Cloud
1. Push code to GitHub (main branch).
2. Connect the repository in Streamlit Community Cloud with pp.py.
3. Add OPENROUTER_API_KEY in **App settings -> Secrets** and deploy.
