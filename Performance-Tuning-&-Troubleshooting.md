# ⚙️ Tuning the Engine (Performance)

Neural Composer runs a powerful server (`LightRAG`) on your machine. Depending on your hardware and your API provider (Gemini, OpenAI), you might need to adjust the speed to avoid crashes or rate limits.

Here is how to take control.

## 🐢 "I'm getting Rate Limit errors (429)"

If you see errors like `Quota exceeded` or `Rate limit reached`, it means the plugin is trying to read too fast for your API plan (especially common with free tiers like Gemini).

**The Fix: Slow it down.**

1.  Go to **Settings > Neural Composer**.
2.  Scroll down to the orange box and click **"⚙️ Review .env & Restart"**.
3.  Look for these lines at the top:
    ```ini
    MAX_ASYNC=4
    MAX_PARALLEL_INSERT=2
    ```
4.  **Change them to:**
    ```ini
    MAX_ASYNC=1
    MAX_PARALLEL_INSERT=1
    ```
5.  Click **Save & Restart**.

> **What does this do?** It forces the brain to process one thought at a time. It will be slower, but stable.

---

## 🐘 "I'm ingesting huge files (PDFs > 500 pages)"

Ingesting a massive book is heavy work. The Knowledge Graph has to extract entities from every single page.

*   **Don't panic if it takes time:** It can take several minutes (or even hours for thousands of pages).
*   **Do NOT close Obsidian:** The server lives inside Obsidian. If you close the app, the process dies. You can minimize the window, but keep it open.
*   **Batch it:** If you have 10 large PDFs, try ingesting them one by one (using the "Ingest current file" command) instead of the whole folder at once.

---

# 🔧 Troubleshooting Common Issues

## 🔴 "Connection Refused" in Console
If you open the Developer Console (`Ctrl+Shift+I`) and see a red error `GET http://localhost:9621/health net::ERR_CONNECTION_REFUSED` **when you start Obsidian**, don't worry.

*   **Status:** ✅ Normal behavior.
*   **Why:** The plugin checks if the server is alive. If it's dead (refused), the plugin automatically starts it. You should see a green "🚀 Starting LightRAG" notification shortly after.

## ⬛ "The Graph View is Black/Empty"
If you open the Graph Manager and see nothing but darkness:

1.  **Check Data:** Did you ingest any files yet? If the database is empty, the universe is empty.
2.  **Hit Reload:** Click the `🔄` button in the top-left toolbar of the graph view.
3.  **Check the Server:** Go to Settings and make sure the server is running (Click "Restart Server" if unsure).

## ⚠️ "Reranking Error: Invalid API Key"
If you see this notification when chatting:

1.  Go to **Settings > Reranking**.
2.  Make sure you selected a Provider (e.g., Jina/Cohere).
3.  **Crucial:** Enter the API Key for *that specific provider*. (Your OpenAI key won't work for Jina).
4.  If you ran out of free credits, switch the Provider to **"None"** to disable reranking and continue using the standard hybrid search.
