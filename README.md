# Football-Commentary
```mermaid
graph TD
    User[User / Web Browser] <-->|HTTP| API[Flask API Server]

    subgraph "Backend Core"
        API -->|Match ID / Config| Loader[StatsBomb Loader]
        Loader -->|Events JSON| Pre[Preprocessor<br/>Normalize + Key Event Selector]
        Pre -->|Key Events + Metadata| Store[Evidence Store Builder]
        API -->|Generate Request| Orchestrator[Pipeline Orchestrator]
    end

    subgraph "RAG System"
        Store -->|Event Snippets + Metadata| Chroma[(ChromaDB Vector Store)]
        Orchestrator -->|Query (match + intent)| Retrieve[Retriever<br/>Top-k events / window]
        Retrieve -->|Top-k Evidence| Chroma
        Chroma -->|Retrieved Context| Retrieve
        Retrieve -->|Context + Constraints| LLM["Ollama LLM<br/>(Llama 3.x)"]
        LLM -->|Draft Key-Moments Summary| Orchestrator
    end

    subgraph "Attribution + Verification"
        Orchestrator -->|Split into lines/claims| Claims[Claim Extractor<br/>(bullets or atomic facts)]
        Claims -->|Claim Frames| Verify[Verifier<br/>Rule checks + optional LLM judge]
        Verify -->|supports/refutes/unknown| AG[Attribution Graph Builder<br/>(Claim ↔ EventID)]
        AG -->|Statuses| Reason[Reasoner<br/>SUPPORTED/UNSUPPORTED/CONFLICTED]
        Reason -->|Keep/Flag/Drop| Revise[Revision Module<br/>Rewrite using verified claims]
    end

    subgraph "Evaluation"
        Orchestrator -->|Run Baselines| Base[B0 Plain Gen<br/>B1 Naive Attribution]
        Reason -->|Metrics| Metrics[Metrics<br/>Support rate, Hallucination rate, Coverage]
        Base -->|Metrics| Metrics
    end

    Revise -->|Final Verified Summary + EventID links| API
    API -->|Response JSON + Text| User
    AG -->|Attribution Graph JSON| API
```
