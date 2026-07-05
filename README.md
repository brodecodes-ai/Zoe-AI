🤖 Zoe // Local-First OS Agent
"Alt + Space to command. Zero-latency. 100% Private."
Zoe is a secure, high-performance, local-first AI assistant designed to control your operating system. Unlike simple chat interfaces, Zoe is built to manage files, execute terminal scripts, search project directory spaces, and run actions on your machine using natural language and voice commands.
With a hybrid model orchestrator, Zoe leverages local LLMs (via Ollama) for fast, private intent classification and offline system tasks, while safely routing complex reasoning tasks to secured cloud engines (Claude 3.5 Sonnet, GPT-4o, Gemini 1.5 Pro) if cleared.
⚡ Core Features
🛡️ Secure Native Sandbox: A strictly guarded Tauri v2 execution pipeline that screens every natural language command and requires explicit user consent before executing destructive system actions.
🔊 Local Audio Pipeline: Real-time, ultra-low-latency speech recognition running directly at the OS level (zero cloud leak).
💾 Embedded Semantic Memory: Powered by native C-bindings with sqlite-vec. Zoe remembers project contents, system variables, and previous execution states locally using vector indexing.
🔐 OS Key Vault Integration: Sensitive cloud API keys (Anthropic, OpenAI, Gemini) are stored natively inside macOS Keychain, Windows Credential Manager, or Linux libsecret via secure hardware-backed enclaves.
⚡ Spotlight Summoner: Pinned globally to Alt + Space (or Option + Space on macOS) to instantly overlay and toggle app visibility with a zero-latency fade animation.
📊 Ambient Terminal Stream: Real-time visualization of raw stdout, stderr, and execution state parameters directly underneath the AI response window.
🛠️ The Architecture
Zoe is engineered with a Rust-Mediated Sidecar Architecture to bypass the resource bloat of legacy Electron applications.
                  +-----------------------------------------+
                  |           React 19 / Vite 6             | (HTML/CSS/JS Viewports)
                  |     - Custom Tailwind Glassmorphic      |
                  +-----------------------------------------+
                                       |
                            Tauri v2 IPC Bridging
                                       v
                  +-----------------------------------------+
                  |         Rust Native Orchestrator        | (lib.rs / main.rs)
                  |     - Global Shortcut Handlers          |
                  |     - Secure Enclave Retrieval          |
                  +-----------------------------------------+
                    /                  |                  \
                   /                   |                   \
                  v                    v                    v
      +-----------------+      +---------------+      +-------------------+
      | Local Vector DB |      |   OS Runner   |      | LLM Route Matrix  |
      |   (sqlite-vec)  |      | (PowerShell / |      |  (Ollama Local /  |
      |                 |      |  Bash Shell)  |      |   Secured Cloud)  |
      +-----------------+      +---------------+      +-------------------+


Frontend: React 19, TypeScript, Tailwind CSS, Vite 6.
Backend Orchestrator: Rust (Tauri v2).
Local Model Brain: Ollama (llama3.1:8b).
Memory Engine: Statically linked SQLite Vector search (sqlite-vec).
🚀 Getting Started
1. System Checkup
Verify that you have Node.js and Rust installed on your machine. You can do this by running our automated diagnosis script:
# Clone the repository
git clone [https://github.com/your-username/zoe.git](https://github.com/your-username/zoe.git)
cd zoe

# Run the doctor script (Linux/macOS)
chmod +x scripts/doctor.sh
./scripts/doctor.sh


2. Fast-Start Local Installation
# Install frontend packages
npm install

# Build & launch the native development window environment
npm run tauri dev


🎛️ Local vs. Cloud Performance Mapping
Zoe distributes execution prompts across three structural performance tiers:
Execution Level
Suggested Model
Scope
Latency
Data Privacy
Tier 1 (Internal)
Llama 3.1 (8B)
Direct filesystem traversal, terminal commands, execution intent classification.
<250ms
100% Offline
Tier 2 (Balanced)
GPT-4o-mini
Conversational history tracking and basic text operations.
<1.2s
API Bound
Tier 3 (Deep Logic)
Claude 3.5 Sonnet
Codebase refactoring, directory structural architecture generation.
<2.5s
API Bound

🧱 Production Build & Deployment Pipeline
This repository includes a multi-platform release builder (.github/workflows/release.yml) that triggers on tag sequences. It builds and signs universal production distributions automatically across environments:
macOS: Native Universal App Bundle (.dmg wrapper for ARM64 and Intel).
Windows: Microsoft Installer Package (.msi / .exe setup via NSIS).
Linux: Standard Debian Package (.deb) and standalone Portable App (.AppImage).
To compile a native standalone executable installer locally on your host machine:
npm run tauri build


🤝 Contributing
We welcome contributions from system developers, AI researchers, and UI designers alike. To get involved:
Fork this repository.
Create a new topic branch: git checkout -b feature/awesome-addition.
Commit your changes and open a Pull Request.
Zoe is distributed under the MIT License. Control your system. Own your data.
