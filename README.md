# 🤖 Zoe // Local-First OS Agent

> "Alt + Space to command. Zero-latency. 100% Private."

Zoe is a secure, high-performance, local-first AI assistant designed to control your operating system. Unlike simple chat interfaces, Zoe is built to manage files, execute terminal scripts, search project directory spaces, and run actions on your machine using natural language and voice commands.

With a hybrid model orchestrator, Zoe leverages local LLMs (via Ollama) for fast, private intent classification and offline system tasks, while safely routing complex reasoning tasks to secured cloud engines (Claude 3.5 Sonnet, GPT-4o, Gemini 1.5 Pro) if cleared.

---

## ⚡ Core Features

*   **🛡️ Secure Native Sandbox:** A strictly guarded Tauri v2 execution pipeline that screens every natural language command and requires explicit user consent before executing destructive system actions.
*   **🔊 Local Audio Pipeline:** Real-time, ultra-low-latency speech recognition running directly at the OS level (zero cloud leak).
*   **💾 Embedded Semantic Memory:** Powered by native C-bindings with `sqlite-vec`. Zoe remembers project contents, system variables, and previous execution states locally using vector indexing.
*   **🔐 OS Key Vault Integration:** Sensitive cloud API keys (Anthropic, OpenAI, Gemini) are stored natively inside macOS Keychain, Windows Credential Manager, or Linux libsecret via secure hardware-backed enclaves.
*   **⚡ Spotlight Summoner:** Pinned globally to `Alt + Space` (or `Option + Space` on macOS) to instantly overlay and toggle app visibility with a zero-latency fade animation.
*   **📊 Ambient Terminal Stream:** Real-time visualization of raw stdout, stderr, and execution state parameters directly underneath the AI response window.

---

## 🛠️ The Architecture

Zoe is engineered with a **Rust-Mediated Sidecar Architecture** to bypass the resource bloat of legacy Electron applications.

```text
+-----------------------------------------+
|           React 19 / Vite 6             | (HTML/CSS/JS Viewports)
|     - Custom Tailwind Glassmorphic      |
+-----------------------------------------+
| Tauri v2 IPC Bridging                   |
+-----------------------------------------+
|         Rust Native Orchestrator        | (lib.rs / main.rs)
|     - Global Shortcut Handlers          |
|     - Secure Enclave Retrieval          |
+-----------------------------------------+
                  |
         ---------+---------
        /         |         \
+-----------------+ +---------------+ +-------------------+
| Local Vector DB | |   OS Runner   | | LLM Route Matrix  |
|   (sqlite-vec)  | | (Bash / PS)   | |  (Ollama/Cloud)   |
+-----------------+ +---------------+ +-------------------+
```

### Technical Stack
* **Frontend:** React 19, TypeScript, Tailwind CSS, Vite 6.
* **Backend Orchestrator:** Rust (Tauri v2).
* **Local Model Brain:** Ollama (`llama3.1:8b`).
* **Memory Engine:** Statically linked SQLite Vector search (`sqlite-vec`).

---

---
### 🌌 Why Zoe?
Because your OS should work for you, not the other way around. Zoe is built for the **privacy-first power user** who demands speed, local control, and a seamless interface. 

**Ready to start?** Clone the repo, run `cargo tauri dev`, and reclaim your workflow.

---
### 🤝 Join the Rebellion
Zoe is under active development. If you're passionate about local-first AI, open-source tooling, or Rust development, we'd love your help:

*   **Star the repo** to show your support.
*   **Open an issue** to request a feature or report a bug.
*   **Submit a PR** to help shape the future of OS interaction.

*Let's build the future of computing, together.*
