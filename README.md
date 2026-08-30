# AI Engineer Demo Task — GraphOne/FrontierAtlas

Scoped proof-of-concept pipeline demonstrating the core architecture 
requested in the assignment, built within the trial time window.

## What this does
1. Extracts AI research papers from the Arxiv API (feedparser)
2. Matches papers to real GitHub repositories via GitHub Search API 
   and pulls live star counts
3. Uses an LLM (Groq - openai/gpt-oss-20b) to structure raw data into 
   the canonical JSON schema, with rate-limit delays to avoid 429 errors
4. Performs entity resolution (fuzzy matching via rapidfuzz) to 
   canonicalize company names (e.g. "OpenAI, Inc." -> "OpenAI")

## How to run
1. Open the .ipynb notebook in Google Colab
2. Add your own Groq API key as a Colab secret
3. Run all cells top to bottom

## Scope & scaling notes
This demo processes 30 papers as a proof-of-concept. The same approach 
scales to 500,000+ records by:
- Running the scraper as parallel async workers (asyncio + aiohttp)
- Queuing LLM extraction calls through a job queue (e.g. Celery + Redis) 
  to manage concurrency and retries
- Storing progress/checkpoints so crawlers never reprocess the same URL
- Swapping the single LLM call for a fallback chain (Gemini -> Groq -> DeepSeek) 
  when rate limits are hit

Full architecture reasoning is in architecture.pdf.

## Data integrity
All records trace back to real, verifiable source URLs 
(Arxiv abstracts, live GitHub API responses). No fields were hallucinated.
