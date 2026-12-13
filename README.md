# SRM-SM Virtual Assistant: a grounded RAG chatbot

A French-language question-answering chatbot for visitors of [srm-sm.ma](https://srm-sm.ma), the website of the Société Régionale Multiservices Souss-Massa (water, electricity and sanitation services in the Souss-Massa region, Morocco).

It answers **only from the official website content**. When it can't find relevant enough information, it says so and directs the user to customer service instead of guessing. Every answer comes with links to the pages it was based on.

Built during my internship at SRM-SM (June–August 2026). The company is considering adopting it.

## How it works

**Indexing** (once, or when the website changes):

```
srm-sm.ma ──► scraper.py ──► data/website/*.txt ──► build_vector_db.py ──► vector_db/
  sitemap      fetch & clean      76 pages            chunk + embed         ChromaDB
```

**Answering a question:**

```
question ──► conversation.py ──► rag.py ──────────────────────────────► answer + sources
              agency lookup      embed question → top 3 chunks
              or general Q&A     → similarity check → GPT-4.1-mini
```

- **Scraping:** walks the site's sitemap, extracts and cleans the text of 76 pages, and stores each one with its URL and title so answers can link back to the source page.
- **Embeddings:** `paraphrase-multilingual-MiniLM-L12-v2` (Sentence-Transformers). It's multilingual, handles the site's French content well, and runs locally without a GPU.
- **Vector search:** ChromaDB with cosine distance, chunks of 1,000 characters with 150 characters of overlap, top 3 results per question.
- **Grounding check:** the best retrieved chunk must reach a similarity of **0.35** before the language model is called at all. The threshold was chosen empirically on this corpus: on-topic questions score about 0.45–0.7, off-topic ones fall below 0.3. Below the threshold, the bot returns a fixed fallback message pointing to customer service.
- **Generation:** GPT-4.1-mini through the OpenAI API, with a system prompt that restricts answers to the retrieved passages.
- **Agency finder:** a separate conversational flow that asks for the user's region and lists the matching SRM-SM agencies (54 agencies, from `data/agencies.json`).

## Project structure

```
app.py                     command-line interface
streamlit_app.py           web interface (Streamlit)
chatbot/
  config.py                settings: models, chunking, retrieval threshold, paths
  conversation.py          routing: agency lookup vs. general questions
  rag.py                   retrieval + similarity check + generation
  agencies.py              agency search by region
  prompts.py               system and user prompts
  scraper.py               sitemap scraping and text cleaning
  build_vector_db.py       chunking, embedding, ChromaDB build
  test_rag.py              retrieval check: shows the chunks returned for a question
data/website/              scraped page text (76 pages)
data/agencies.json         agencies by region
vector_db/                 prebuilt ChromaDB index
wordpress-demo/            local demo of the chatbot embedded in a WordPress page
```

## Run it

Requires Python 3.12 and an OpenAI API key.

```bash
python3.12 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
echo "OPENAI_API_KEY=sk-..." > .env
streamlit run streamlit_app.py
```

The vector database is already built. To refresh it after the website changes:

```bash
python -m chatbot.scraper
python -m chatbot.build_vector_db
```

Full setup, maintenance and troubleshooting notes (in French) are in [GUIDE_INSTALLATION.md](GUIDE_INSTALLATION.md).

## Stack

Python · Sentence-Transformers · ChromaDB · OpenAI API (GPT-4.1-mini) · Streamlit · Requests · BeautifulSoup

---

Mariam Bouja · [LinkedIn](https://linkedin.com/in/mariam-bouja) · maryambouja02@gmail.com
