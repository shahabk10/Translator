# Language Translation Tool

Web-based translation dashboard (CodeAlpha AI internship project) translating text across 100+ languages with automatic source-language detection, powered by Deep Translator (Google Translate engine). Live Streamlit app: https://translatorbyshahab.streamlit.app/

**▶ Try it:** https://nexoraailabs.netlify.app/demos/translator/

Built by [Shahab Ullah Khattak](https://github.com/shahabk10) · [Nexora AI](https://nexoraailabs.netlify.app/)

## Features

- 100+ languages, real-time translation
- Automatic source-language detection
- Clean dashboard UI with custom CSS
- Copy-to-clipboard for translated text

## Tech stack

- Python 3.10+
- Streamlit (web UI)
- See `requirements.txt` for the full dependency list

## Run locally

```bash
git clone https://github.com/shahabk10/Translator.git
cd Translator
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run translator.py
```

## Project structure

```
Translator/
├── translator.py
├── requirements.txt
├── src/
│   └── __init__.py
├── tests/
│   └── test_smoke.py
├── .gitignore
└── README.md
```

## Tests

```bash
pip install pytest
pytest -q
```



## Author

Shahab Ullah Khattak — AI Engineer, Islamabad, Pakistan · [GitHub](https://github.com/shahabk10) · [Nexora AI](https://nexoraailabs.netlify.app/)
