agenti-ai -- generative-ai 


                    AI / ML
                       │
          ┌────────────┴────────────┐
          ↓                         ↓
   Generative AI                 AI Agents
          │                         │
          ↓                         ↓
       LLMs                    Tool Calling
          │                         │
          ↓                         ↓
   Local LLM / Ollama          LangChain
          │                    LangGraph
          ↓                         │
      Prompting                    ↓
          │                    AI Agents
          ↓                         │
     Embeddings                    ↓
          │                  Agent Memory
          ↓                         │
        RAG                         ↓
          │                    Multi-Agent
          ↓
    Vector Database
    
    
    
                     LLM Inference
                       │
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
      CUDA          vLLM        TensorRT-LLM
        │              │              │
        ↓              ↓              ↓
   GPU Programming   Serving       Optimized
                    LLMs           Inference
        │              │              │
        └──────────────┼──────────────┘
                       ↓
                GPU Kubernetes
                       │
                       ↓
               NVIDIA Device Plugin
                       │
                       ↓
                NVIDIA GPU Operator
                       │
              ┌────────┴────────┐
              ↓                 ↓
           Ray                Slurm
              │
              ↓
       Distributed Inference
              │
              ↓
       Multi-GPU / Multi-Node
       ========================================================
       
           | Technology               | On your 6 GB GPU laptop                              |
| ------------------------ | ---------------------------------------------------- |
| Generative AI            | ✅                                                    |
| Local LLM                | ✅                                                    |
| Ollama                   | ✅                                                    |
| RAG                      | ✅                                                    |
| LangChain                | ✅                                                    |
| LangGraph                | ✅                                                    |
| AI Agents                | ✅                                                    |
| CUDA                     | ✅ **Learn directly**                                 |
| TensorRT                 | ✅ **Learn/test**                                     |
| TensorRT-LLM             | ⚠️ Learn + limited local testing                     |
| vLLM                     | ⚠️ Learn/test; VRAM limits                           |
| Docker                   | ✅                                                    |
| Kubernetes               | ✅                                                    |
| NVIDIA Device Plugin     | ✅ Lab                                                |
| GPU Operator             | ⚠️ Possible lab, hardware/version dependent          |
| Ray                      | ✅ CPU/local cluster learning                         |
| Distributed inference    | ⚠️ Learn architecture; multi-GPU needs more hardware |
| Multi-node GPU inference | ❌ Not realistically on one 6 GB GPU                  |
       
       
    
    
                        GENERATIVE AI
                         │
          ┌──────────────┴──────────────┐
          ↓                             ↓
        LLMs                         AI Agents
          │                             │
     ┌────┼────┐                    Tools
     ↓    ↓    ↓                      │
   RAG  Fine   Prompting          LangGraph
        tuning                        │
                                      ↓
                                Multi-Agent
                                      │
                                      ↓
                         ─────────────────────
                           LLM INFRASTRUCTURE
                         ─────────────────────
                                      │
                   ┌──────────────────┼──────────────────┐
                   ↓                  ↓                  ↓
                 CUDA                vLLM           TensorRT-LLM
                   │                  │                  │
                   └──────────────────┼──────────────────┘
                                      ↓
                               GPU Kubernetes
                                      │
                         ┌────────────┼────────────┐
                         ↓            ↓            ↓
                    Device Plugin  GPU Operator  Scheduling
                         │
                         ↓
                       Ray
                         │
                         ↓
                Distributed Inference
                         │
                         ↓
                  Multi-GPU / Multi-Node
                         │
                         ↓
                    Production
                    AI Platform
                    
                    


========================================
                    PYTHON
                       │
                       ↓
                Generative AI
                       │
          ┌────────────┴────────────┐
          ↓                         ↓
         LLM                       RAG
          │                         │
          ↓                         ↓
      Ollama                   Embeddings
          │                         │
          ↓                         ↓
     Prompting                Vector DB
          │                         │
          └────────────┬────────────┘
                       ↓
                  AI Agents
                       │
                       ↓
                LangChain
                       │
                       ↓
                  LangGraph
                       │
                       ↓
                  Tool Calling
                       │
                       ↓
              Kubernetes Agent
                       │
                       ↓
              ───────────────
               GPU / LLM INFRA
              ───────────────
                       │
          ┌────────────┼────────────┐
          ↓            ↓            ↓
        CUDA          vLLM       TensorRT-LLM
          │            │            │
          └────────────┼────────────┘
                       ↓
                NVIDIA GPU
                       │
                       ↓
               Kubernetes GPU
                       │
          ┌────────────┼────────────┐
          ↓            ↓            ↓
       Device       Operator      Scheduling
       Plugin
                       │
                       ↓
                     Ray
                       │
                       ↓
              Distributed Inference
              
              
              
              ============================
