# 🎯 Precision Reranking: The Quality Filter

Standard AI search (Vector Search) is incredibly fast, but sometimes it grabs "noisy" or irrelevant notes just because they share similar keywords.

**Reranking** adds a second step: A smarter AI model (The Judge) reviews the top results found by the fast search and re-orders them by true relevance, discarding the junk before sending the context to the LLM.

> **Analogy:**
> *   **Vector Search:** Run to the library shelf and grab 50 books that have "Biology" in the title. (Fast, but messy).
> *   **Reranking:** Read the table of contents of those 50 books and pick the **Top 5** that actually answer your specific question. (Precise).

---

## ☁️ The Easy Way: Cloud Providers (Free Tiers)

You don't need a powerful GPU to use Reranking. You can **Jina AI** or **Cohere**, both of which offer generous **Free Tiers** for developers.

### Step 1: Get an API Key

Choose one provider (you only need one).

*   **Option A: Jina AI**
    1.  Go to [jina.ai/reranker](https://jina.ai/reranker/).
    2.  Sign up/Log in.
    3.  Get your **API Key**. (They usually offer 1M free tokens for trial).

*   **Option B: Cohere**
    1.  Go to [dashboard.cohere.com](https://dashboard.cohere.com/welcome/register).
    2.  Sign up.
    3.  Go to "API Keys" and create a **Trial Key**. This trial key ofer 10 req / min

### Step 2: Configure Neural Composer

1.  Open Obsidian and go to **Settings > Neural Composer**.
2.  Scroll down to the **🎯 Reranking (Precision)** section.
3.  **Rerank Provider:** Select `Jina AI` or `Cohere`.
4.  **Rerank API Key:** Paste the key you got in Step 1.
5.  **Rerank Model:** e.g., `jina-reranker-v3` for Jina, or `rerank-v4.0-pro` for Cohere, but you can change it for other models from provider.

### Step 3: Activate

1.  Scroll to the bottom of the settings.
2.  Click **"⚙️ Review .env & Restart"**.
3.  Click **"Save & Restart Server"**.

Wait for the `✅ LightRAG Activated` notification.

---

## 🕵️‍♀️ How to know if it's working?

When you ask a question in the "Vault Chat", the plugin will now perform a two-step process. You won't see it, but you will feel it:

1.  **Cleaner Answers:** The AI is less likely to get confused by unrelated notes.
2.  **Logs (Optional):** If you open the Developer Console (`Ctrl+Shift+I`), you might see logs indicating that chunks were re-ordered.

### ⚠️ Common Errors

*   **"Invalid API Key":** Double-check you didn't paste your OpenAI key into the Jina field. Each provider needs its own key.

*   **"Quota Exceeded":** The free tiers are generous but not infinite. If you see this error, you have three options:
    1.  Add credits to your Jina account. For Cohere, wait for a while if you exceeded 10 req/min.
    2.  Go to Settings, set Rerank Provider to **"None"**, and restart. The plugin will revert to standard Hybrid Search (which is still very good!).
    3.  [Install a local reranker (Unlimited & Private)](https://github.com/oscampo/obsidian-neural-composer/wiki/Installing-a-Local-Reranker)


