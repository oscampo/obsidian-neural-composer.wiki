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

**(Aquí pegaremos el código que me vas a pasar a continuación)**
*Paste the code provided below into this file.*

```python
# [PLACEHOLDER FOR THE PYTHON SCRIPT]
```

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