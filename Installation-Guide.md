# 🚀 Installing Neural Composer

Unlike standard Obsidian plugins, **Neural Composer** is a hybrid system. It has two parts:
1.  **The Brain (Backend):** A Python server running LightRAG that processes your data.
2.  **The Interface (Plugin):** The visual tool inside Obsidian that lets you talk to the Brain.

Follow these 3 steps to build the bridge.

---

## 🏗️ Step 1: The Engine (Python & LightRAG)

You need to install the engine that powers the Knowledge Graph.

### 1. Install Python
Ensure you have **Python 3.10 or higher** installed.
*   **Windows:** Download from [python.org](https://www.python.org/downloads/). *Important: Check "Add Python to PATH" during installation.*
*   **Mac/Linux:** You likely already have it. Check by typing `python3 --version` in your terminal.

### 2. Install LightRAG
Open your terminal (Command Prompt or PowerShell on Windows, Terminal on Mac) and run:

```bash
pip install "lightrag-hku[api]"
```

> **💡 Pro Tip (Virtual Environments):**
> We highly recommend using a virtual environment (`venv`) to keep things clean.
> ```bash
> python -m venv neural-env
> source neural-env/bin/activate  # Mac/Linux
> .\neural-env\Scripts\activate   # Windows
> pip install "lightrag-hku[api]"
> ```

### 3. Find your "Command Path"
You will need the absolute path to the executable to tell the plugin where the brain lives.

#### 🪟 For Windows
1.  **Option A (Fastest):** Run `where lightrag-server` in Command Prompt.
2.  **Option B (Brute Force):** If Option A fails, search your entire drive. Open Command Prompt and run:
    ```cmd
    dir /s /b C:\lightrag-server.exe
    ```
    *   *Note:* This scans the entire C: drive. If you installed Python on another drive (e.g., D:), use `dir /s /b D:\lightrag-server.exe`.
    *   Copy the full path (e.g., `C:\...\Scripts\lightrag-server.exe`).

#### 🐧 For Linux / Mac (Critical for Virtual Envs)
Obsidian often doesn't "see" your virtual environment when it starts.

*   **Scenario A: Global Install (No venv):**
    Run `which lightrag-server` in your terminal and copy the path.

*   **Scenario B: Virtual Environment (Recommended):**
    You must create a small **wrapper script** to help Obsidian activate the environment.
    
    1.  Create a file named `launch_lightrag.sh` (e.g., in your home folder).
    2.  Paste this content (edit the path to match your venv):
        ```bash
        #!/bin/bash
        # Activate your virtual environment
        source /home/YOUR_USER/path/to/neural-env/bin/activate
        
        # Run the server passing all arguments
        lightrag-server "$@"
        ```
    3.  Make it executable: `chmod +x launch_lightrag.sh`
    4.  **Copy the path to this script** (e.g., `/home/user/launch_lightrag.sh`). This is what you will put in the plugin settings.

---

## 🧩 Step 2: The Plugin (Obsidian)

You have two ways to install the plugin. We recommend **Option A** for easier updates.

### Option A: Via BRAT (Recommended)
BRAT is a community plugin that lets you install other plugins directly from GitHub. This is the easiest way to keep Neural Composer updated.

1.  In Obsidian, go to **Settings > Community Plugins** and turn off "Safe Mode".
2.  Browse and install **BRAT** (by TFTHacker). Enable it.
3.  Open the Command Palette (`Ctrl/Cmd + P`) and search for **"BRAT: Add a beta plugin for testing"**.
4.  Paste our repository URL:
    ```
    https://github.com/oscampo/obsidian-neural-composer
    ```
5.  Click **Add Plugin**.
6.  Once installed, go back to **Settings > Community Plugins**, find **Neural Composer**, and toggle it **ON**.

### Option B: Manual Installation
If you prefer not to use BRAT, you can install it manually.

1.  Go to the **[Releases Page](../../releases)** of this repository.
2.  Download the latest `main.js`, `manifest.json`, and `styles.css`.
3.  Navigate to your Obsidian Vault folder on your computer.
4.  Go to `.obsidian` -> `plugins`.
5.  Create a new folder named `obsidian-neural-composer`.
6.  Paste the 3 files inside.
7.  **Reload Obsidian** (or restart it).
8.  Go to **Settings > Community Plugins**, refresh the list, and enable **Neural Composer**.

---

## 🔌 Step 3: Connecting the Wires

1.  Open **Settings > Neural Composer**.
2.  **Providers:** Enter your API Key (Gemini, OpenAI, or Ollama).
3.  **Neural Backend (LightRAG):**
    *   **LightRAG Command Path:** Paste the path from Step 1 (either the `.exe` on Windows or the `.sh` script on Linux).
    *   **Graph Data Directory:** **Leave this blank!** (Recommended).
        *   *By default, the plugin creates a portable `.neural_memory` folder inside your Vault. This keeps your graph synced with your notes.*
    *   **Auto-start:** Toggle this **ON**.
4.  **Summary Language:** Enter your notes' language (e.g., "Spanish", "English").

---

## ✅ Step 4: Ignition!

1.  Scroll to the bottom of the settings.
2.  Click the orange button: **"⚙️ Review .env & Restart"**.
3.  Click **"Save & Restart Server"**.

If everything is correct, you will see a notification:
> `🚀 Starting LightRAG...`
> followed by
> `✅ LightRAG Activated`

**Congratulations! Your second brain now has a cortex.**
👉 Next Step: **[[Your First Ingestion]]** (How to feed data to the graph).
