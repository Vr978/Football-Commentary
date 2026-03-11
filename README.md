# Football-Commentary
```mermaid
graph TD
    User[User or Web Browser] <-->|HTTP| API[Flask API Server]

    subgraph Backend_Core
        API -->|Match id and config| Loader[StatsBomb Loader]
        Loader -->|Events JSON| Pre[Preprocessor and Key Event Selector]
        Pre -->|Key events and metadata| Store[Evidence Store Builder]
        API -->|Generate request| Orch[Pipeline Orchestrator]
    end

    subgraph RAG_System
        Store -->|Event snippets| Chroma[(ChromaDB Vector Store)]
        Orch -->|Query| Ret[Retriever]
        Ret -->|Search| Chroma
        Chroma -->|Retrieved context| Ret
        Ret -->|Context and constraints| LLM[Ollama LLM]
        LLM -->|Draft key moments summary| Orch
    end

    subgraph Attribution_and_Verification
        Orch -->|Split into claims| Claims[Claim Extractor]
        Claims -->|Claim frames| Ver[Verifier]
        Ver -->|Support signals| AG[Attribution Graph Builder]
        AG -->|Claim status| Reason[Reasoner]
        Reason -->|Edit decisions| Rev[Revision Module]
    end

    subgraph Evaluation
        Orch -->|Run baselines| Base[Baselines B0 and B1]
        Reason -->|Metrics| Met[Metrics Support Hallucination Coverage]
        Base -->|Metrics| Met
    end

    Rev -->|Final verified summary and event links| API
    AG -->|Attribution graph JSON| API
    API -->|Response| User
```
