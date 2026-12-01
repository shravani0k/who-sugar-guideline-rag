# who-sugar-guideline-rag
Medical RAG chatbot that answers questions from a WHO sugar-intake guideline, with page citations and "I don't know" refusals. Python, ChromaDB, Groq, Streamlit.



# WHO Sugar Guideline Assistant (Medical RAG Chatbot)

A chatbot that answers questions using only a trusted WHO guideline
("Guideline: Sugars intake for adults and children", 2015). It cites the PDF
page it used and says "I don't know" when the document has no answer.

> For information only, not medical advice.

## Why I built it
AI models generate likely-sounding answers, not verified ones, which is risky
in healthcare. RAG (Retrieval-Augmented Generation) fixes this by finding the
relevant text first and letting the model answer only from it.

## How it works
1. **Chunk** the PDF into 600-character overlapping pieces (page number kept)
2. **Embed** each piece with `all-MiniLM-L6-v2` (384-dimension vectors)
3. **Store** vectors in ChromaDB
4. **Retrieve** the top 8 closest pieces by cosine similarity
5. **Refuse** if the best match score is below 0.50
6. **Generate** an answer with `openai/gpt-oss-120b` (via Groq), told to use only the retrieved text

## Tech stack
Python, sentence-transformers, ChromaDB, Groq API, pypdf, Streamlit

## Evaluation
I tested on a 10-question set (7 answerable, 3 out-of-scope).
First run scored 7/10; after fixing a flaw in my checker and tuning chunk size
it scored 9/10. The app refused all 3 out-of-scope questions.
This is a small test set, so it is an early result, not proven accuracy.

## Run it
```bash
python -m venv venv
venv\Scripts\activate
pip install chromadb sentence-transformers streamlit python-dotenv pypdf groq
```
1. Put a PDF at `docs/diabetes.pdf`
2. Create a `.env` file: `GROQ_API_KEY=your_key_here`
3. Build the database: `python search.py` (type `quit` when done)
4. Start the app: `python -m streamlit run app.py`
5. Run the tests: `python evaluate.py`

## Files
| File | Purpose |
|---|---|
| `chunker.py` | Reads and splits the PDF |
| `search.py` | Builds the ChromaDB database |
| `rag.py` | Retrieval, refusal check, and the Groq call |
| `app.py` | Streamlit chat interface |
| `evaluate.py` | 10-question test |

## Limitations
- Runs locally, not deployed
- Small test set
- Fixed-length chunking can split sentences
- The document covers sugar intake, not full diabetes care

## Next steps
Sentence-aware chunking, a larger test set, query rewriting, chat memory, deployment.
