# Wikipedia RAG Retriever & Vector Store (LangChain + Ollama)

This project demonstrates a simple **Retrieval-Augmented Generation (RAG)** component that retrieves documents from the Wikipedia API using LangChain, generates text embeddings locally using Ollama (`nomic-embed-text`), and stores/queries them using a local Chroma vector database.

---

## 📐 I/O Architecture Diagram

The system operates via two primary pipelines: **Direct Wikipedia Retrieval** and **Local Vector Store Retrieval**. Below is the flow diagram of the Input/Output architecture:

```mermaid
flowchart TD
    subgraph Input ["Inputs"]
        Q["User Query<br>(e.g., 'Shifting from DL to GenAI')"]
        SD["Sample Local Documents"]
    end

    subgraph Processing ["Processing Pipeline"]
        direction TB
        WR["Wikipedia API Retriever<br>(WikipediaRetriever)"]
        
        subgraph VectorStorePipeline ["Vector Store Pipeline"]
            direction TB
            OE["Ollama Embeddings Engine<br>(nomic-embed-text)"]
            CDB[("Chroma Vector Store<br>(Local Database)")]
            
            SD -->|Text Content| OE
            OE -->|Dense Vectors| CDB
        end
        
        Q -->|Search Term| WR
        Q -->|Similarity Query| CDB
    end

    subgraph Output ["Outputs"]
        R1["Wikipedia Articles & Context<br>(Top-K Results)"]
        R2["Semantically Retrieved Documents<br>(Top-K Matches)"]
    end

    WR -->|JSON / Page Content| R1
    CDB -->|Vector Search Matches| R2

    classDef input fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#000;
    classDef process fill:#fff9c4,stroke:#fbc02d,stroke-width:2px,color:#000;
    classDef database fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#000;
    classDef output fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:#000;
    
    class Q,SD input;
    class WR,OE process;
    class CDB database;
    class R1,R2 output;
```

---

## 🚀 Key Features

- **Wikipedia Retrieval:** Query Wikipedia articles directly from code via LangChain's wrapper around the official Wikipedia API.
- **Local Embeddings:** Leverage local LLM tooling with Ollama using the `nomic-embed-text` model, ensuring complete data privacy.
- **Vector Database Storage:** Vectorize documents and store them in an embedded Chroma DB, permitting high-performance semantic searches.
- **Similarity Search:** Query the database using natural language queries to retrieve contextually relevant document segments.

---

## 📁 Repository Structure

```
├── .env                  # Configuration / environment variables file
├── .gitignore            # Git exclusion configuration
├── requirements.txt      # Project library dependencies
└── retriever.ipynb       # Main Jupyter notebook containing execution code
```

---

## 🛠️ Setup & Installation

### 1. Prerequisites
- **Python 3.8 to 3.11** installed on your machine.
- **Ollama** installed and running on your local machine. You can download it from [ollama.com](https://ollama.com/).

### 2. Pull the Embedding Model
Ensure Ollama is running, then open your terminal/command prompt and pull the embedding model:
```bash
ollama pull nomic-embed-text
```

### 3. Create a Virtual Environment
Navigate to the project root directory and run:
```bash
# Create environment
python -m venv .venv

# Activate environment (Windows)
.venv\Scripts\activate

# Activate environment (Mac/Linux)
source .venv/bin/activate
```

### 4. Install Dependencies
Install all required libraries using the provided `requirements.txt`:
```bash
pip install -r requirements.txt
```

---

## 💻 Running the Project

1. Open your terminal, make sure your virtual environment is active, and launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
2. Open `retriever.ipynb`.
3. Run the cells sequentially:
   - Cell 1 installs the packages (optional if done via terminal).
   - Cells 2-7 demonstrate retrieving pages from Wikipedia based on a text query.
   - Cells 8-12 demonstrate embedding text with Ollama, saving it to Chroma DB, and performing vector searches.
