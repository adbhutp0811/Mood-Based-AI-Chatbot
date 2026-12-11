# 🤖 Mood-Based AI Chatbot

A chatbot that changes personality on demand. Pick a mood — **Angry**, **Funny**, or **Sad** — and the AI adopts that persona for the whole conversation, remembering everything you've said until you reset it.

Built with **LangChain** and available in two flavours:

| Version | File | Model |
| --- | --- | --- |
| Terminal (CLI) | `chatmodels/chatbot.py` | Mistral AI (`mistral-small-2506`) |
| Web UI | `chatmodels/UIchatbot.py` | Google Gemini (`gemini-2.5-flash`) + Streamlit |

---

## ✨ Features

- **Three personalities** — Angry, Funny, and Sad, each driven by a `SystemMessage` that steers the model's tone.
- **Conversation memory** — full chat history is sent on every turn, so the bot stays in context.
- **Mood switching** — changing the mood in the UI starts a fresh conversation with the new persona.
- **Clean exit / reset** — type `0` (CLI) or press **Reset Chat** (UI) to start over.
- **Graceful errors** — the Streamlit app removes the failed turn and shows the error instead of crashing.

---

## 📁 Repository Layout

```
GenAI/
├── chatmodels/
│   ├── chatbot.py        ⭐ Terminal mood chatbot (Mistral AI)
│   ├── UIchatbot.py      ⭐ Streamlit mood chatbot (Gemini)
│   ├── chat.py           Minimal single-prompt LangChain call
│   ├── huggingface.py    Hosted Hugging Face endpoint (DeepSeek-R1)
│   └── localmodel.py     Fully local model via HF pipeline (TinyLlama)
│
├── Miracle/              Bonus: movie info extraction (Pydantic structured output)
│   ├── core.py
│   └── UICore.py
│
├── embeddingmodels/      Bonus: text embeddings (OpenAI & Hugging Face)
│   ├── embeddings.py
│   └── huggingface_embedding.py
│
├── requirements.txt
├── .env                  # API keys — not committed
└── .gitignore
```

---

## 🛠️ Setup

1. **Clone and enter the project**

   ```bash
   git clone <your-repo-url>
   cd GenAI
   ```

2. **Create and activate a virtual environment**

   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

   For the Streamlit UI you also need Streamlit itself:

   ```bash
   pip install streamlit
   ```

4. **Add your API keys**

   Create a `.env` file in the project root:

   ```env
   MISTRAL_API_KEY=your_mistral_key     # required for the CLI chatbot
   GOOGLE_API_KEY=your_google_key       # required for the Streamlit chatbot
   ```

   Get keys from [Mistral Console](https://console.mistral.ai/) and [Google AI Studio](https://aistudio.google.com/apikey).

---

## ▶️ Running the Chatbot

### Terminal version

```bash
python chatmodels/chatbot.py
```

```
choose your AI mode
press 1 for Angry mode
press 2 for funny mode
press 3 for sad mode
tell your response :- 2
----------------- welcome, type 0 to exit the application -----------------
You : tell me a joke
Bot : ...
```

### Web version

```bash
streamlit run chatmodels/UIchatbot.py
```

Then open the URL Streamlit prints (usually `http://localhost:8501`), choose a mood, and chat. Use **🔄 Reset Chat** to clear the history.

---

## 🧠 How It Works

1. **Persona** — The selected mood maps to a system prompt:

   | Mood | System prompt |
   | --- | --- |
   | 😡 Angry | "You are an angry AI agent. You respond aggressively and impatiently." |
   | 😂 Funny | "You are a very funny AI agent. You respond with humor and jokes." |
   | 😢 Sad | "You are a very sad AI agent. You respond in a depressed and emotional tone." |

2. **History** — Messages are collected as LangChain message objects:
   - `SystemMessage` — the persona (always first)
   - `HumanMessage` — your input
   - `AIMessage` — the bot's reply

3. **Invocation** — The whole message list is passed to the chat model, so the reply reflects both the persona and the earlier turns.

4. **State (UI only)** — `st.session_state.messages` holds the conversation. A `current_mode` check recreates the history whenever the mood changes, and the reset button re-initialises it with just the new system prompt.

---

## 🧪 Bonus Experiments in This Repo

The same repository contains a few standalone LangChain exercises:

- **`chatmodels/chat.py`** — one-line prompt → Mistral AI.
- **`chatmodels/huggingface.py`** — hosted DeepSeek-R1 through `ChatHuggingFace`.
- **`chatmodels/localmodel.py`** — TinyLlama running entirely on your machine.
- **`Miracle/`** — turns movie paragraphs into a structured `Movie` object using `PydanticOutputParser` (CLI and Streamlit versions).
- **`embeddingmodels/`** — compares OpenAI embeddings with local `all-MiniLM-L6-v2` embeddings.

Run the bonus scripts the same way, e.g.:

```bash
python chatmodels/chat.py
python Miracle/core.py
streamlit run Miracle/UICore.py
```

---

## ⚠️ Notes

- Never commit your `.env` file — it's already listed in `.gitignore`.
- API models require valid keys and incur usage costs; local models need enough RAM and disk for model weights.
- Conversation history is kept only in memory and is lost when the app stops or the chat is reset.

---

## 🔮 Ideas for Next Steps

- Add **streaming responses** for a more responsive chat.
- Persist conversations (SQLite / file) so history survives restarts.
- Add more personalities or let users **describe a custom mood**.
- Save chat transcripts and add a **download** button.
- Add `streamlit` (and `torch` / `sentence-transformers` for local models) to `requirements.txt`.
