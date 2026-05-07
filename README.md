# VectorDB — Smart Chunking + HNSW + RAG in C++

A fully working **Vector Database** built from scratch in C++ with a web UI.
Implements **HNSW**, **KD-Tree**, and **Brute Force** search algorithms side-by-side, plus a **RAG pipeline** powered by a local LLM via Ollama.

> Built as an educational project showing how production vector databases like Pinecone, Weaviate, and Chroma work under the hood — now with **smart chunking strategies** that fix the naive word-count splitting problem.

---

## What's new in this version

| Improvement | Detail |
|---|---|
| **Sentence-aware chunking** | Splits on `. ! ?` boundaries — no sentence ever cut mid-thought |
| **Paragraph-aware chunking** | Uses blank lines as primary boundaries — paragraphs stay intact |
| **Sentence-level overlap** | Last N sentences of chunk K prepended to chunk K+1 |
| **Strategy selector UI** | Choose strategy per document in the browser |
| **Live chunk preview** | See exactly how your text will be split before embedding |
| **Chunk metadata** | Each stored chunk records its strategy, index, and total count |
| **Strategy shown in context chips** | RAG answer shows which chunking strategy each retrieved chunk used |

---

## How chunking works

### The problem with naive word-count splitting

```
"The mitochondria is the powerhouse of the [CHUNK BOUNDARY] cell.
This organelle produces ATP through..."
```

The sentence is destroyed. The LLM gets half a thought in each chunk and retrieval quality drops.

### The three strategies

**Sentence (default — recommended)**
1. Split text into paragraphs on blank lines
2. Within each paragraph, split on sentence boundaries (`. ` `! ` `? `)
3. Accumulate sentences until the word limit is reached, then close the chunk
4. Prepend the last N sentences of each chunk to the next (overlap)

Result: every sentence stays intact, and boundary context is duplicated.

**Paragraph**
- Uses blank lines as the only boundary
- Entire paragraphs stay together
- Best for structured documents (markdown, reports, textbooks)

**Word (naive — kept for comparison)**
- Original fixed-size word windows with word-level overlap
- Useful to demonstrate why it produces worse retrieval

### Overlap

Overlap copies the last N sentences of chunk K into the start of chunk K+1.
If your document says:

```
[chunk 1] ...sentence A. Sentence B. Sentence C.
[chunk 2] Sentence B. Sentence C. Sentence D. Sentence E...   ← B and C repeated
```

Any question about the idea bridging chunks A→D will now retrieve a chunk containing both sides of the boundary.

---

## How it works

```
Your Text
    │
    ▼
Smart Chunker (sentence/paragraph/word + overlap)
    │
    ▼
Ollama (nomic-embed-text)     ← converts each chunk to a 768D vector
    │
    ▼
HNSW Index (C++)              ← indexes the vector in a multilayer graph
    │
    ▼
Semantic Search               ← finds nearest neighbor chunks for your question
    │
    ▼
Ollama (llama3.2)             ← reads retrieved chunks, generates an answer
    │
    ▼
Answer (with source citations)
```

---

## Features

| Feature | Description |
|---|---|
| **3 Search Algorithms** | HNSW, KD-Tree, Brute Force — compare speed live |
| **3 Distance Metrics** | Cosine, Euclidean, Manhattan |
| **3 Chunking Strategies** | Sentence, Paragraph, Word — switchable per document |
| **Sentence-level Overlap** | Configurable 0–5 sentences |
| **Live Chunk Preview** | See your chunks before embedding |
| **16D Demo Vectors** | 20 pre-loaded semantic vectors across 4 categories |
| **2D PCA Scatter Plot** | Watch semantic clusters form |
| **Real Document Embedding** | Paste any text → Ollama embeds with nomic-embed-text (768D) |
| **RAG Pipeline** | Ask questions → HNSW retrieves context → local LLM answers |
| **Full REST API** | CRUD: insert, delete, search, benchmark, hnsw-info |

---

## REST API

### Document insert (new parameters)

```
POST /doc/insert
{
  "title": "My document",
  "text": "...",
  "strategy": "sentence",       // "sentence" | "paragraph" | "word"
  "maxWords": 250,              // max words per chunk (50–800)
  "overlapSentences": 2         // sentences of overlap between chunks (0–5)
}
```

Response:
```json
{
  "ids": [1, 2, 3],
  "chunks": 3,
  "strategy": "sentence",
  "overlapSentences": 2,
  "maxWords": 250,
  "dims": 768
}
```

### Other endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/search?v=...&k=5&metric=cosine&algo=hnsw` | K-NN search |
| `POST` | `/insert` | Insert demo vector |
| `DELETE` | `/delete/:id` | Delete by ID |
| `GET` | `/items` | List all demo vectors |
| `GET` | `/benchmark?v=...&k=5` | Compare all 3 algorithms |
| `GET` | `/hnsw-info` | HNSW graph structure |
| `GET` | `/stats` | Database statistics |
| `POST` | `/doc/ask` | RAG: retrieve + generate |
| `GET` | `/doc/list` | List all document chunks |
| `DELETE` | `/doc/delete/:id` | Delete document chunk |
| `GET` | `/status` | Ollama status |

---

## Prerequisites

1. **MSYS2** (g++ compiler) — https://www.msys2.org
2. **Git** — https://git-scm.com/download/win
3. **Ollama** — https://ollama.com

---

## Setup

### Step 1 — Install MSYS2

1. Download from https://www.msys2.org and run the installer (default path `C:\msys64`)
2. Open **MSYS2 UCRT64** and run:
```
pacman -Syu
pacman -S mingw-w64-ucrt-x86_64-gcc
```
3. Add `C:\msys64\ucrt64\bin` to your Windows PATH
4. Verify: `g++ --version`

### Step 2 — Install Ollama

1. Download from https://ollama.com
2. Pull the two required models:
```
ollama pull nomic-embed-text
ollama pull llama3.2
```

### Step 3 — Clone and build

```
git clone https://github.com/YOUR_USERNAME/VectorDB.git
cd VectorDB
g++ -std=c++17 -O2 main.cpp -o db -lws2_32
```

### Step 4 — Run

```
# Terminal 1 (if Ollama isn't already running in the tray)
ollama serve

# Terminal 2
./db
```

Open http://localhost:8080

---

## Using the app

### Tab 1: Search (Demo Vectors)
Search the 20 pre-loaded 16D semantic vectors across CS, Math, Food, Sports.
Switch between HNSW / KD-Tree / Brute Force and compare latency live.

### Tab 2: Documents (Real Embeddings)
1. Paste any text
2. Choose a chunking strategy (Sentence recommended)
3. Adjust max words per chunk and overlap
4. Watch the live chunk preview to see exactly what the chunker will produce
5. Click **Embed & Insert**

### Tab 3: Ask AI (RAG)
Ask questions about your indexed documents.
The context chips show which chunks were retrieved and which strategy produced them.

---

## Project structure

```
VectorDB/
├── main.cpp     ← C++ backend: HNSW, KD-Tree, BruteForce, smart chunker, REST API, RAG
├── httplib.h    ← Single-header HTTP server library (cpp-httplib)
├── index.html   ← Frontend: scatter plot, chunking UI, chat
└── README.md
```

---

## Architecture

```
BruteForce      O(N·d)    Exact, baseline
KDTree          O(log N)  Exact, axis-aligned partitioning (degrades >20D)
HNSW            O(log N)  Approximate, multilayer small-world graph

SmartChunker    Three strategies: sentence | paragraph | word
                Configurable max words and sentence-level overlap

VectorDB        Unified 16D demo index (all 3 algorithms)
DocumentDB      HNSW-only index for real Ollama embeddings (768D)
OllamaClient    HTTP → /api/embeddings + /api/generate
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `Ollama: OFFLINE` | Run `ollama serve` |
| Embedding slow | First run downloads the model — wait 2 min |
| `g++: command not found` | Add `C:\msys64\ucrt64\bin` to PATH |
| Port 8080 in use | `netstat -ano | findstr 8080` then `taskkill /PID <pid> /F` |
| LLM answers slow | Switch to smaller model: `ollama pull llama3.2:1b` and change `genModel` in main.cpp |

---

## License

MIT — use this however you want.
