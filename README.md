# Jason Sami

AI undergraduate at Aqaba University, working on Arabic NLP, retrieval systems and Python services.

Most of these repositories were built during one concentrated build period in December 2026.

**All twenty projects, with the live demos and the numbers behind them, are on one page: [cleversami9-bit.github.io/Jason-portfolio](https://cleversami9-bit.github.io/Jason-portfolio/)**

## Focus

- Arabic text: normalisation, classification and retrieval built around how people actually write.
- Retrieval and answer grounding: citations, evaluation on a gold set, and the failures written out rather than hidden.
- Python services and front ends: FastAPI, Docker, tests, and plain HTML/CSS/JS with working accessibility.

## Projects

| Project | What it does | Stack | Status |
| --- | --- | --- | --- |
| [arabic-document-assistant](https://github.com/cleversami9-bit/arabic-document-assistant) | Upload Arabic documents, ask a question, get one sentence copied verbatim from the source with its document, chunk and character span, so the system cannot invent an answer | Python, FastAPI, Docker | 36-question gold set: hit@1 0.944, MRR 0.972. Tests, CI, Docker, Makefile |
| [arabic-rag-mini](https://github.com/cleversami9-bit/arabic-rag-mini) | Retrieval over Arabic text with TF-IDF and cosine similarity; answers come from the retrieved passages, an LLM is optional | Python, scikit-learn | Runs offline with no API key. Evaluation script, no unit tests |
| [arabic-news-classifier](https://github.com/cleversami9-bit/arabic-news-classifier) | Seven-way classification of Arabic news on the real SANAD corpus (141,807 articles), with the model exported to run in the browser | Python, scikit-learn, FastAPI, Docker | 94.68% accuracy on 7,091 held-out articles. [Live demo](https://cleversami9-bit.github.io/arabic-news-classifier/), tests |
| [arabic-ticket-classifier](https://github.com/cleversami9-bit/arabic-ticket-classifier) | Sorts a short Arabic support message into billing, question, technical or complaint | Python, scikit-learn | Held-out split, confusion matrix, 5-fold cross-validation. 48 synthetic messages, so the evaluation is the point |
| [arabic-sentiment-api](https://github.com/cleversami9-bit/arabic-sentiment-api) | FastAPI service for short Arabic text, with negation scope and intensifiers | Python, FastAPI | 130-word hand-written lexicon, no model download. Tests and an evaluation script |
| [arabic-bm25-search](https://github.com/cleversami9-bit/arabic-bm25-search) | BM25 ranking over Arabic documents in plain Python: JSONL index, normalisation, stopwords, CLI search | Python, no runtime dependencies | BM25 written from the formula instead of called from a library. Tests |
| [arabic-light-stemmer](https://github.com/cleversami9-bit/arabic-light-stemmer) | Light Arabic stemmer: strips the article and proclitics, then one suffix, with length guards | Python, no runtime dependencies | No root extraction, no dictionaries. Tests |
| [arabic-text-normalizer](https://github.com/cleversami9-bit/arabic-text-normalizer) | Dependency-free Arabic normalisation: tashkeel, tatweel, alef and ya folding, Arabic-Indic digits, punctuation, whitespace | Python, no runtime dependencies | Every step is a separate function, so you can use one or the pipeline. Tests |
| [ir-eval-harness](https://github.com/cleversami9-bit/ir-eval-harness) | Retrieval evaluation from the command line: P@k, R@k, MAP, MRR, nDCG@k | Python, no runtime dependencies | Each metric about ten lines you can check. Tests on hand-computed cases |
| [churn-baseline](https://github.com/cleversami9-bit/churn-baseline) | End-to-end churn service on the real IBM Telco data (7,043 customers): cross-validation, threshold chosen on out-of-fold predictions | Python, scikit-learn, FastAPI, Docker | ROC AUC 0.840 held out. [Live demo](https://cleversami9-bit.github.io/churn-baseline/), tests, model card |
| [movielens-recommender](https://github.com/cleversami9-bit/movielens-recommender) | Three recommender models on real MovieLens under one protocol: the last 10 ratings of every user held out, full catalogue ranked | Python, pandas, scikit-learn, FastAPI, Docker | Recall@10 0.061, about 40% over the popularity baseline. [Live demo](https://cleversami9-bit.github.io/movielens-recommender/), tests |
| [forecast-hourly-temp](https://github.com/cleversami9-bit/forecast-hourly-temp) | Four hourly temperature baselines for Cairo over a full year of real data, backtested from 60 origins | Python, numpy, matplotlib, FastAPI, Docker | Seasonal naive scores 1.17 °C MAE, the baseline to beat. [Live results page](https://cleversami9-bit.github.io/forecast-hourly-temp/), tests |
| [arabic-ocr](https://github.com/cleversami9-bit/arabic-ocr) | Reads handwritten Arabic-Indic digits on the real MADBase dataset with HOG features written by hand | Python, scikit-learn, numpy, FastAPI, Docker | 98.94% accuracy on 9,999 test images. [Live results page](https://cleversami9-bit.github.io/arabic-ocr/) shows the mistakes next to the hits, tests |
| [image-dedupe](https://github.com/cleversami9-bit/image-dedupe) | Finds near-duplicate images with average and difference perceptual hashes | Python, Pillow, numpy | Matches merged into groups with union-find. The test caught a real false positive |
| [python-ray-tracer](https://github.com/cleversami9-bit/python-ray-tracer) | Ray tracer from scratch: spheres, checkered plane, shadow rays, one reflection bounce, fog, supersampling | Python, numpy | 900x600 in about a second. Sample render and test in the repo |
| [ticket-classifier-api](https://github.com/cleversami9-bit/ticket-classifier-api) | Serves the ticket classifier over HTTP | Python, FastAPI, uvicorn | Input validation, 422 on bad input, 503 when the model is missing. Tests |
| [csv-etl-report](https://github.com/cleversami9-bit/csv-etl-report) | Cleans a messy orders CSV into SQLite and writes a report of every cleaning rule it applied | Python, sqlite3 | 9 orders, 6 cleaning rules, each one printed with its reason. Tests |
| [lamsa-satin-roses](https://github.com/cleversami9-bit/lamsa-satin-roses) | Arabic-first storefront for a handmade satin-rose brand, with an English toggle | HTML, CSS, JavaScript | [Live on Pages](https://cleversami9-bit.github.io/lamsa-satin-roses/). 10 mock products, cart in localStorage, no payment |
| [hirfa-leather](https://github.com/cleversami9-bit/hirfa-leather) | Arabic-first storefront for a leather workshop, with its own visual language and an English toggle | HTML, CSS, JavaScript | [Live on Pages](https://cleversami9-bit.github.io/hirfa-leather/). Mock products, cart in localStorage, no payment |
| [shagrathreads](https://github.com/cleversami9-bit/shagrathreads) | Storefront for handmade bags, Arabic and English | HTML, Tailwind CSS | [Live on Pages](https://cleversami9-bit.github.io/shagrathreads/) |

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