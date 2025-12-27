```markdown
# PDF Text Summarization using LangChain

This project demonstrates **three fundamental text summarization techniques**—**Stuff**, **Map-Reduce**, and **Refine**—applied to PDF documents using **LangChain (v1.x)** and **Groq LLMs**.

Each technique is implemented in a **separate Jupyter Notebook** to clearly illustrate the differences in approach, scalability, and coherence.

---

## 📂 Project Structure

```

.
├── stuff_summarization.ipynb
├── map_reduce_summarization.ipynb
├── refine_summarization.ipynb
├── apjspeech.pdf
├── .env
└── README.md

````

---

## 🧠 Summarization Techniques Covered

### 1️⃣ Stuff Summarization
- All document text is combined and sent to the LLM in a single prompt.
- Simple and fast, but limited by token size.

**Best suited for:**
- Small documents
- Short texts

---

### 2️⃣ Map-Reduce Summarization
- The document is split into chunks.
- Each chunk is summarized independently (**Map phase**).
- Chunk summaries are merged into a final summary (**Reduce phase**).

**Best suited for:**
- Large PDFs
- Token-safe summarization
- Parallel processing scenarios

---

### 3️⃣ Refine Summarization
- An initial summary is generated from the first chunk.
- The summary is incrementally refined using subsequent chunks.
- Produces a coherent and evolving final summary.

**Best suited for:**
- Speeches, narratives, reports
- High coherence requirements
- Strict token rate limits

---

## 🛠️ Tech Stack

- **Python**
- **LangChain (v1.x)**
- **Groq LLM (llama-3.1-8b-instant)**
- **PyPDFLoader**
- **RecursiveCharacterTextSplitter**
- **Jupyter Notebook**

---

## ⚙️ Setup Instructions

1. Clone the repository
   ```bash
   git clone <repo-url>
   cd <repo-folder>
````

2. Create a virtual environment and install dependencies

   ```bash
   pip install -r requirements.txt
   ```

3. Add your Groq API key to a `.env` file

   ```env
   GROQ_API_KEY=your_api_key_here
   ```

4. Run the notebooks individually:

   * `stuff_summarization.ipynb`
   * `map_reduce_summarization.ipynb`
   * `refine_summarization.ipynb`

---

## 📌 Key Highlights

* Uses **modern LangChain Runnable pipelines**
* Avoids deprecated APIs (`load_summarize_chain`)
* Handles **rate-limit constraints**
* Demonstrates real-world summarization strategies
* Clean, interview-ready implementation

---

## 🎯 Learning Outcome

This project helps understand:

* How different summarization strategies work
* When to use Stuff vs Map-Reduce vs Refine
* How to process long documents safely using LLMs
* Modern LangChain architecture (v1.x)

---

## 📄 License

This project is for educational purposes.

```


