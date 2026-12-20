# Jason Sami

AI undergraduate at Aqaba University. I work on Arabic NLP and retrieval, Python services, and front-end.

Most of what is here started as one question I could not answer, and then became a small, finished thing: a classifier that reads Arabic the way people actually write it, a ray tracer in numpy, a storefront with a real focus trap and a cart that survives a reload.

| Project | What it is | Stack | Status |
| --- | --- | --- | --- |
| [arabic-rag-mini](https://github.com/cleversami9-bit/arabic-rag-mini) | Retrieval over Arabic text with TF-IDF and cosine similarity; answers are drawn from the retrieved passages, with an LLM optional | Python, scikit-learn | Runs offline with no API key. Evaluation script included, no unit tests |
| [arabic-ticket-classifier](https://github.com/cleversami9-bit/arabic-ticket-classifier) | Sorts a short Arabic support message into billing, question, technical or complaint | Python, scikit-learn | Trains and predicts. Held-out split, confusion matrix, 5-fold cross-validation |
| [ticket-classifier-api](https://github.com/cleversami9-bit/ticket-classifier-api) | Serves that classifier over HTTP | Python, FastAPI, uvicorn | API with input validation, 503 when the model is missing, tests in `test_api.py` |
| [csv-etl-report](https://github.com/cleversami9-bit/csv-etl-report) | Cleans a deliberately messy orders CSV into SQLite and writes a markdown report of every rule it applied | Python, sqlite3 | ETL with tests in `test_etl.py` |
| [image-dedupe](https://github.com/cleversami9-bit/image-dedupe) | Finds near-duplicate images with average and difference perceptual hashes | Python, Pillow, numpy | Library with tests in `test_dedupe.py` |
| [python-ray-tracer](https://github.com/cleversami9-bit/python-ray-tracer) | Ray tracer from scratch: spheres, checkered plane, shadow rays, one reflection bounce, fog, 2x2 supersampling | Python, numpy | Renders 900x600 in about a second. Sample render and test in the repo |
| [lamsa-satin-roses](https://github.com/cleversami9-bit/lamsa-satin-roses) | Arabic-first storefront for a handmade satin-rose brand, with an English toggle | HTML, CSS, JavaScript | Static site, live on Pages. Mock products, cart in localStorage, no payment |
| [hirfa-leather](https://github.com/cleversami9-bit/hirfa-leather) | Arabic-first storefront for a leather workshop, with an English toggle | HTML, CSS, JavaScript | Static site, live on Pages. Mock products, cart in localStorage, no payment |
| [Jason-portfolio](https://github.com/cleversami9-bit/Jason-portfolio) | Personal portfolio page | HTML, CSS | Static page, live on Pages |
| [shagrathreads](https://github.com/cleversami9-bit/shagrathreads) | Storefront for handmade bags, Arabic and English | HTML, Tailwind CSS | Static site, live on Pages |

Live sites: [lamsa-satin-roses](https://cleversami9-bit.github.io/lamsa-satin-roses/) and [hirfa-leather](https://cleversami9-bit.github.io/hirfa-leather/).

## What is real here

The code is mine and it runs. The evaluation numbers come from held-out splits, not from a lucky single run, and each README says which parts are simplified.

The data is not real. The ticket set, the Arabic documents and the orders CSV are synthetic samples written to exercise the code, and each README says so. The two storefronts are design and front-end work: the brands, products, prices and testimonials are invented, there is no checkout and no payment of any kind, and nothing here has production traffic or users.

## Elsewhere

Portfolio: https://cleversami9-bit.github.io/Jason-portfolio/
