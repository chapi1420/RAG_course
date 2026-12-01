# RAG with LangChain and IBM watsonx

Coursework from an IBM Skills Network course on retrieval-augmented generation (RAG): answering questions about a company policy document with an LLM.

## What it does

1. Downloads a company policies document
2. Splits it into 1,000-character chunks with LangChain
3. Embeds the chunks with Hugging Face embeddings and stores them in **Chroma**
4. Answers questions with **FLAN-T5-XL** on **IBM watsonx.ai**, using the retrieved chunks as context

[gradio/gradio_gdemo.py](gradio/gradio_gdemo.py) is a first **Gradio** interface, used to learn how to put a web UI in front of a model.

## Run it

```bash
pip install -r requirements.txt      # or: python dependency_install.py
jupyter notebook notebooks/init.ipynb
```

The notebook reads your watsonx API key from `WATSONX_API_KEY` in a `.env` file in the repo root.

## Tech

Python · LangChain · Chroma · Hugging Face · IBM watsonx.ai · Gradio

## Author

Nahom Temesgen Nadew · [GitHub](https://github.com/chapi1420) · [LinkedIn](https://www.linkedin.com/in/nahom-temesgen-nadew-8b504534b)
