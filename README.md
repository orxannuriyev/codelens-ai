# CodeLens — AI Code-Explanation Assistant

![CodeLens Chat UI](screenshot.png)

**CodeLens** is a focused code-explanation chatbot designed for developers and students who want to understand unfamiliar code quickly. 

Paste any snippet — Python, JavaScript, SQL, Bash, or anything else — and CodeLens walks you through it step by step: what it does, how the data flows, what the key constructs mean, and whether there are any potential bugs. Multi-turn conversation lets you ask follow-up questions ("what does line 3 do?", "why is recursion used here?") without losing context. 

Built for learners who want clarity, not a generic chat-with-AI experience. CodeLens runs **100% locally** on your machine, ensuring complete privacy for your proprietary code.

## 🚀 Features

- **Local & Private:** Powered by [Ollama](https://ollama.ai) and local SLMs (Small Language Models) like `qwen2.5`. No API keys, no quotas, and no data leaves your machine.
- **Context-Aware Follow-ups:** Engage in multi-turn conversations to drill down into specific lines or concepts.
- **Built-in Guardrails:** Robust prompt-injection and scope-filtering prevent the assistant from straying off-topic or executing malicious instructions.
- **Optimized for Code:** Tuned specifically for factual, precise code explanations with customizable temperature settings.

## 🛠️ Getting Started

### Prerequisites

- Python 3.9+
- [Ollama](https://ollama.ai) installed and running locally.

### 1. Set up the Local Model

Pull and start the recommended model (`qwen2.5:0.5b` or `qwen2.5`):

```bash
# Install Ollama (macOS/Linux/Windows), then run:
ollama pull qwen2.5:0.5b  # Optimized for speed and low memory
ollama serve              # Start the local server
```

### 2. Install the App

Clone the repository and install the dependencies:

```bash
git clone https://github.com/yourusername/codelens.git
cd codelens

# Create a virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`

# Install dependencies
pip install -r requirements.txt

# Optional: Set up environment variables
cp .env.example .env
```

### 3. Run CodeLens

Launch the Streamlit interface:

```bash
streamlit run app.py
```

Open `http://localhost:8501` in your browser. Use the sidebar to switch between models, adjust the temperature, or clear the chat history.

## 🛡️ Architecture & Security

- **LLM Engine:** Local inference ensures zero cost and zero privacy concerns. `qwen2.5` is chosen for its strong code-understanding capabilities despite its small parameter footprint.
- **Safety Mitigations:** A regex-based prompt-injection pre-filter intercepts user messages before they reach the model. If an injection or out-of-scope request is detected, the request is short-circuited entirely, saving compute resources and ensuring the assistant remains strictly a coding aid.

## 📂 Project Structure

```text
├── README.md              # Project documentation
├── app.py                 # Streamlit chat UI (streaming, history, sidebar)
├── llm_service.py         # Backend: Ollama integration, state management, safety
├── requirements.txt       # Dependencies
├── .env.example           # Configuration template
├── safety/                # Security and guardrail documentation
└── eval/                  # LLM-as-judge evaluation scripts for testing variants
```

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.
