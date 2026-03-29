# 🤖 Sidekick AI – Personal Co-Worker

Sidekick is an **AI-powered autonomous assistant** built using **LangGraph, Gradio, and Playwright**.
It can perform tasks, use tools, browse the web, manage files, and iteratively improve its responses using an evaluator loop.

---

## 🚀 Features

* 🧠 **Agentic AI Workflow (LangGraph)**
* 🔁 **Self-improving loop (Worker + Evaluator)**
* 🌐 **Web browsing with Playwright**
* 🔍 **Search integration (Google Serper)**
* 📂 **File management tools**
* 📖 **Wikipedia integration**
* 📲 **Push notifications (Pushover)**
* 💬 **Interactive UI with Gradio**

---

## 🏗️ Architecture

* **Worker Agent**

  * Executes tasks using tools
* **Tool Node**

  * Handles tool calls (browser, search, files)
* **Evaluator Agent**

  * Checks if task meets success criteria
* **LangGraph**

  * Controls flow: Worker → Tools → Evaluator → Loop

---

## 📁 Project Structure

```
.
├── app.py               # Gradio UI
├── sidekick.py         # Core LangGraph logic
├── sidekick_tools.py   # Tools (Playwright, search, etc.)
├── .env                # API keys (not pushed)
```

---

## ⚙️ Setup

### 1️⃣ Clone repo

```bash
git clone https://github.com/your-username/sidekick-ai.git
cd sidekick-ai
```

### 2️⃣ Create virtual environment

```bash
python -m venv .venv
.\.venv\Scripts\activate
```

### 3️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create `.env` file:

```env
GEMINI_API_KEY=your_key
SERPER_API_KEY=your_key
PUSHOVER_TOKEN=your_token
PUSHOVER_USER=your_user
```

---

## ▶️ Run the App

```bash
uv run app.py
```

Open:

```
http://127.0.0.1:7860
```

---

## 🧪 Example Use Cases

* Research a topic and summarize
* Browse websites and extract data
* Automate tasks using tools
* Save files and manage data
* Multi-step reasoning tasks

---

## ⚠️ Limitations

* Free API limits (Gemini quota)
* Multiple LLM calls per request
* Browser automation may be slow

---

## 🔄 Future Improvements

* Use Groq/OpenRouter for better performance
* Add memory persistence (DB)
* Improve UI (chat streaming)
* Add authentication

---

## 🛠️ Tech Stack

* **LangGraph**
* **LangChain**
* **Gradio**
* **Playwright**
* **Python**

---

## 👨‍💻 Author

Rutvik Bansode

---

## ⭐ If you like this project, give it a star!
