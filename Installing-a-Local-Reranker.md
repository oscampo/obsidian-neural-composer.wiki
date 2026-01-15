Ran out of free credits? Or just want 100% privacy? You can run the state-of-the-art **`BAAI/bge-reranker-v2-m3`** model on your own hardware.
> **⚠️ Requirements:**
> *   **NVIDIA GPU:** Highly recommended (4GB+ VRAM).
> *   **CPU:** Possible, but significantly slower (expect 2-5 seconds per query vs milliseconds on GPU).

### Step 1: Environment Setup

We recommend using `uv` (a super-fast Python package manager) to keep things clean, though standard `pip` works too.

**1. Install `uv` (Windows PowerShell Administrator):**
```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**2. Install PyTorch (The Critical Step):**
You must install the version matching your hardware.

*   **⚡ For NVIDIA GPUs (Fast):**
    First, check your CUDA version by running `nvidia-smi` in the terminal. Then install the compatible PyTorch (usually CUDA 12.1):
    ```bash
    pip install torch --index-url https://download.pytorch.org/whl/cu121
    ```

*   **🐢 For CPU (Slow but compatible):**
    If you don't have a dedicated GPU:
    ```bash
    pip install torch --index-url https://download.pytorch.org/whl/cpu
    ```

**3. Install Dependencies:**
```bash
pip install fastapi uvicorn transformers pydantic
```

### Step 2: The Reranking Server

Create a folder on your computer (e.g., `LocalReranker`) and inside it, create a file named `rag_rerank_server.py`.

<details>
<summary> Paste the code provided here into this file. </summary>

```python
import uvicorn
import torch
import os
import time
import json
from fastapi import FastAPI, HTTPException, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from pydantic import BaseModel
from typing import List, Optional, Any, Union
from transformers import AutoModelForSequenceClassification, AutoTokenizer

# --- Configuration ---
MODEL_NAME = "BAAI/bge-reranker-v2-m3"
# Auto-detect GPU. If you have an NVIDIA card, this should say 'cuda'.
device = "cuda" if torch.cuda.is_available() else "cpu"

# BATCH_SIZE: Determines how many document pairs are processed at once.
# If you get "CUDA Out of Memory" errors, lower this to 4 or 2.
# If you have a high-end GPU (24GB+ VRAM), you can increase it to 16 or 32.
BATCH_SIZE = 8 

print(f"🚀 [RERANKER] Hardware: {device} | Batch Size: {BATCH_SIZE}")

# --- Load Model ---
print(f"📥 [RERANKER] Loading model {MODEL_NAME}...")
try:
    tokenizer = AutoTokenizer.from_pretrained(MODEL_NAME)
    model = AutoModelForSequenceClassification.from_pretrained(
        MODEL_NAME, 
        dtype=torch.float16 if device == "cuda" else torch.float32
    )
    model.to(device)
    model.eval() # Set to evaluation mode (not training)
    print("✅ [RERANKER] Model loaded successfully.")
except Exception as e:
    print(f"❌ [RERANKER] Critical Error loading model: {e}")
    exit(1)

app = FastAPI(title="Local BGE Reranker API")

# --- Flexible Schema ---
# We use a loose schema to accept data from various LightRAG versions
class RerankRequest(BaseModel):
    model: Optional[str] = None
    query: Optional[str] = "" 
    documents: Optional[List[Union[str, Any]]] = [] 
    top_n: Optional[int] = None
    
    class ConfigDict:
        extra = "allow" # Ignore extra fields sent by the client

class RerankResponse(BaseModel):
    model: str
    results: List[Any]
    usage: Optional[dict] = None

# --- Debugger: 422 Error Handler ---
# This helps diagnose if the plugin sends data in an unexpected format
@app.exception_handler(RequestValidationError)
async def validation_exception_handler(request: Request, exc: RequestValidationError):
    body = await request.body()
    try:
        body_str = body.decode('utf-8')
    except:
        body_str = str(body)
        
    print(f"\n❌ [RERANKER ERROR 422] Invalid data received:")
    print(f"   --> Payload: {body_str[:500]}...") # Print first 500 chars
    print(f"   --> Error: {exc.errors()}")
    
    return JSONResponse(
        status_code=422,
        content={"detail": exc.errors(), "body_received": body_str},
    )

# --- Main Endpoint ---
@app.post("/v1/rerank", response_model=RerankResponse)
async def rerank(request: RerankRequest):
    start_time = time.time()
    
    # 1. Validation & Safety Checks
    if not request.query:
        request.query = "" 
        
    if not request.documents:
        # Return empty list if no documents provided (fixes LightRAG edge cases)
        return {"model": MODEL_NAME, "results": [], "usage": {}}

    # 2. Document Normalization
    # Ensures we handle both strings and objects (some clients send dicts)
    docs_text = []
    for d in request.documents:
        if isinstance(d, str):
            docs_text.append(d)
        elif isinstance(d, dict) and 'text' in d:
            docs_text.append(d['text'])
        else:
            docs_text.append(str(d))

    print(f"📨 [RERANKER] Query: '{request.query[:30]}...' | Candidates: {len(docs_text)}")

    try:
        pairs = [[request.query, doc] for doc in docs_text]
        all_scores = []

        # 3. Batch Processing (Prevents OOM)
        for i in range(0, len(pairs), BATCH_SIZE):
            batch_pairs = pairs[i : i + BATCH_SIZE]
            
            # Clear GPU cache to be safe
            if device == "cuda":
                torch.cuda.empty_cache()
            
            with torch.no_grad():
                inputs = tokenizer(
                    batch_pairs,
                    padding=True,
                    truncation=True,
                    return_tensors='pt',
                    max_length=512
                ).to(device)

                outputs = model(**inputs, return_dict=True)
                logits = outputs.logits.view(-1).float()
                # Normalize scores to 0-1 range using Sigmoid
                scores = torch.sigmoid(logits)
                all_scores.extend(scores.cpu().numpy().tolist())

        # 4. Construct Results
        results = []
        for i, score in enumerate(all_scores):
            results.append({
                "index": i,
                "relevance_score": score,
                # Optional: return text snippet for debugging
                "document": {"text": docs_text[i][:100]} 
            })

        # Sort by relevance (highest first)
        results.sort(key=lambda x: x["relevance_score"], reverse=True)
        
        if request.top_n:
            results = results[:request.top_n]

        duration = time.time() - start_time
        print(f"✅ [RERANKER] Success in {duration:.2f}s")
        
        return {
            "model": MODEL_NAME,
            "results": results,
            "usage": {"total_tokens": 0}
        }

    except Exception as e:
        print(f"🔥 Internal Error: {e}")
        raise HTTPException(status_code=500, detail=str(e))

if __name__ == "__main__":
    # We use port 8182 to avoid conflicts with LightRAG (9621) or Ollama (11434)
    uvicorn.run(app, host="0.0.0.0", port=8182)
```
</details>

### Step 3: Launch & Connect

1.  **Start the Server:**
    Open a terminal in that folder and run:
    ```bash
    python rag_rerank_server.py
    ```
    *Wait until you see "Application startup complete". The first run will download the model (approx 1-2 GB).*

2.  **Configure Obsidian:**
    *   Go to **Settings > Neural Composer > Reranking**.
    *   **Provider:** `Custom / Local`.
    *   **Rerank Model:** `BAAI/bge-reranker-v2-m3` (Cosmetic).
    *   **Rerank API key:** left this blank.
    *   **Local/Custom Host URL:** `http://localhost:8182/v1/rerank` (Note the port 8182).
    *   **Binding Type:** `cohere` (Crucial: this tells LightRAG how to talk to our script).

3.  **Restart Server:** Click the orange button at the bottom of settings.