# Jason Sami

AI undergraduate at Aqaba University, working on Arabic NLP, retrieval systems and Python services.

**All twenty projects, with the live demos and the numbers behind them, are on one page: [cleversami9-bit.github.io/Jason-portfolio](https://cleversami9-bit.github.io/Jason-portfolio/)**

## Focus

- Arabic text: normalisation, classification and retrieval built around how people actually write.
- Retrieval and answer grounding: citations, evaluation on a gold set, and the failures written out rather than hidden.
- Python services and front ends: FastAPI, Docker, tests, and plain HTML/CSS/JS with working accessibility.

## Projects

| Project | What it does | Stack | Status |
| --- | --- | --- | --- |
| [arabic-document-assistant](https://github.com/cleversami9-bit/arabic-document-assistant) | Upload Arabic documents, ask a question, get one sentence copied from the source with its document, chunk and character span | Python, FastAPI, Docker | Extractive answers with citations, no model free to invent. 14 documents and a 36-question gold set: hit@1 0.944, MRR 0.972, report in the repo. Tests, Docker and Makefile included |
| [arabic-rag-mini](https://github.com/cleversami9-bit/arabic-rag-mini) | Retrieval over Arabic text with TF-IDF and cosine similarity; answers come from the retrieved passages, an LLM is optional | Python, scikit-learn | Runs offline with no API key. Evaluation script, no unit tests |
| [arabic-ticket-classifier](https://github.com/cleversami9-bit/arabic-ticket-classifier) | Sorts a short Arabic support message into billing, question, technical or complaint | Python, scikit-learn | Trains and predicts. Held-out split, confusion matrix, 5-fold cross-validation |
| [ticket-classifier-api](https://github.com/cleversami9-bit/ticket-classifier-api) | Serves that classifier over HTTP | Python, FastAPI, uvicorn | Input validation, 503 when the model is missing, tests in `test_api.py` |
| [csv-etl-report](https://github.com/cleversami9-bit/csv-etl-report) | Cleans a messy orders CSV into SQLite and writes a report of every cleaning rule it applied | Python, sqlite3 | ETL with tests in `test_etl.py` |
| [image-dedupe](https://github.com/cleversami9-bit/image-dedupe) | Finds near-duplicate images with average and difference perceptual hashes | Python, Pillow, numpy | Library with tests in `test_dedupe.py` |
| [python-ray-tracer](https://github.com/cleversami9-bit/python-ray-tracer) | Ray tracer from scratch: spheres, checkered plane, shadow rays, one reflection bounce, fog, supersampling | Python, numpy | 900x600 in about a second. Sample render and test in the repo |
| [lamsa-satin-roses](https://github.com/cleversami9-bit/lamsa-satin-roses) | Arabic-first storefront for a handmade satin-rose brand, with an English toggle | HTML, CSS, JavaScript | Live on Pages. Mock products, cart in localStorage, no payment |
| [hirfa-leather](https://github.com/cleversami9-bit/hirfa-leather) | Arabic-first storefront for a leather workshop, with an English toggle | HTML, CSS, JavaScript | Live on Pages. Mock products, cart in localStorage, no payment |
| [Jason-portfolio](https://github.com/cleversami9-bit/Jason-portfolio) | Personal portfolio page | HTML, CSS | Live on Pages |
| [shagrathreads](https://github.com/cleversami9-bit/shagrathreads) | Storefront for handmade bags, Arabic and English | HTML, Tailwind CSS | Live on Pages |

## Stack

- Languages: Python, JavaScript, HTML, CSS
- NLP and retrieval: scikit-learn (TF-IDF, logistic regression), sentence embeddings, numpy
- Services and tooling: FastAPI, uvicorn, Docker, pytest, ruff, mypy, GitHub Actions
- Front end: plain HTML/CSS/JS, RTL layout, localStorage, accessible components

## Certifications
- HCCDA-AI, Huawei ICT Academy, December 2026 (certificate code ICT20261210000054)
- Operating Systems Basics, Cisco Networking Academy via University of Jordan-IT, December 2026 (credential ID afd9b4d9-c861-4b63-b7af-51ba88a009bc)
- Machine Learning for Beginners, SoloLearn, December 2025 (credential CC-AKKI0G3Q)
- Vibe Coding, SoloLearn, December 2025 (credential CC-E9XDYHYG)

## What is real here

The code is mine and it runs. The evaluation numbers come from held-out splits and checked-in gold sets, not from a lucky single run, and each README says which parts are simplified.

The data is not real. The ticket set, the Arabic documents, the orders CSV and the answer gold set are synthetic samples written to exercise the code, and each README says so. The storefronts are design and front-end work: the brands, products, prices and testimonials are invented, there is no checkout and no payment of any kind. Nothing here claims production traffic or users.

## Links

- Portfolio: https://cleversami9-bit.github.io/Jason-portfolio/
- Email: jason.sami.Tawfik@gmail.com
- Lamsa live site: https://cleversami9-bit.github.io/lamsa-satin-roses/
- Hirfa live site: https://cleversami9-bit.github.io/hirfa-leather/