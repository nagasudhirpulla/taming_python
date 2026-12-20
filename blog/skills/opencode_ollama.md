# Local coding setup with Ollama and OpenCode

# Setup Ollama

## Installation

### Windows

Run the official PowerShell install script or download the installer from [Ollama](https://ollama.com/download):

```powershell
irm https://ollama.com/install.ps1 | iex
```

![image.png](https://raw.githubusercontent.com/nagasudhirpulla/taming_python/937b667272347cd646e31149667744747cdef0e9/blog/skills/assets/img/ollama%20installed.png)

### Linux

Run the official install script (automatically registers a `systemd` service):

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### Mac

Install via [Homebrew](https://formulae.brew.sh/formula/ollama) or run the official install script:

```bash
brew install ollama
# Or via official script (installs the desktop/menu bar app):
curl -fsSL https://ollama.com/install.sh | sh
```

## Download Ollama language model

Pull a model that supports **tool calling** (required for agentic coding workflows like file edits and terminal execution), such as `qwen3:14b` or `qwen2.5-coder:14b`:

```bash
ollama pull qwen3:14b
```

Verify downloaded models:

```bash
ollama list
```

## Start & Stop Ollama

- **Start server manually** (all platforms):
    
    ```bash
    ollama serve
    ```
    
- **Windows:** Quit via the system tray icon, or stop via PowerShell:
    
    ```powershell
    Stop-Process -Name "ollama" -Force
    ```
    
- **Linux (`systemd`):**
    
    ```bash
    sudo systemctl start ollama
    sudo systemctl stop ollama
    sudo systemctl restart ollama
    ```
    
- **Mac (Homebrew service):**
    
    ```bash
    brew services start ollama
    brew services stop ollama
    ```
    

## Configure Ollama Context window

Ollama defaults to a `4096` token context window on systems with under 24 GiB VRAM, which is too small for multi-file agentic coding. Set `OLLAMA_CONTEXT_LENGTH` to at least `16384` or `32768`:

- **Windows (PowerShell):**
    
    ```powershell
    setx OLLAMA_CONTEXT_LENGTH "16384"
    ```
    
    *(Quit and reopen Ollama or open a new terminal for changes to take effect.)*
    
- **Linux (`systemd` service):**
    
    ```bash
    sudo systemctl edit ollama
    ```
    
    Add under `[Service]`:
    
    ```
    [Service]
    Environment="OLLAMA_CONTEXT_LENGTH=16384"
    ```
    
    Reload and restart:
    
    ```bash
    sudo systemctl daemon-reload && sudo systemctl restart ollama
    ```
    
- **Mac:**
Set **Context length** directly in the Ollama menu bar app **Settings**, or for CLI/Homebrew:
    
    ```bash
    launchctl setenv OLLAMA_CONTEXT_LENGTH "16384"
    brew services restart ollama
    ```
    

## Environment variables for Intel GPUs

On Windows and Linux systems with Intel Arc discrete or integrated GPUs, enable the Vulkan backend and iGPU detection so Ollama offloads to the GPU instead of falling back to CPU:

- **Variables:**
    - `OLLAMA_VULKAN=1` — Enables Vulkan GPU acceleration.
    - `OLLAMA_IGPU_ENABLE=1` — Allows Ollama to detect and use integrated GPUs.
- **Windows (PowerShell):**
    
    ```powershell
    setx OLLAMA_VULKAN "1"
    setx OLLAMA_IGPU_ENABLE "1"
    ```
    
    *(Restart Ollama completely after setting.)*
    
    ![image.png](https://raw.githubusercontent.com/nagasudhirpulla/taming_python/937b667272347cd646e31149667744747cdef0e9/blog/skills/assets/img/ollama%20intel%20gpu%20env%20vars.png)
    
- **Linux (`systemd`):** Add both `Environment=` lines via `sudo systemctl edit ollama` and restart the service.
- **Verify GPU usage:** Run a model and check that the `PROCESSOR` column shows `100% GPU`:
    
    ```bash
    ollama ps
    ```
    

---

# Setup OpenCode

![image.png](https://raw.githubusercontent.com/nagasudhirpulla/taming_python/937b667272347cd646e31149667744747cdef0e9/blog/skills/assets/img/opencode%20in%20cmd.png)

## Install OpenCode

### Windows

Install globally via npm (or download the standalone binary from [OpenCode](https://opencode.ai/docs/)):

```powershell
npm install -g @opencode/cli
```

### Linux

Run the official [OpenCode](https://opencode.ai/docs/) install script:

```bash
curl -fsSL https://opencode.ai/v2/install | bash
```

### Mac

Install via Homebrew or the official install script:

```bash
brew install anomalyco/tap/opencode-v2
# Or via official script:
curl -fsSL https://opencode.ai/v2/install | bash
```

## Use Ollama model in OpenCode

### Option 1: Manual Selection (Zero Config)

- Make sure Ollama is running (`ollama serve`)
- Launch OpenCode directly in your project folder using the command `opencode`:

OpenCode automatically detects local Ollama models (running on `http://127.0.0.1:11434`). Inside the OpenCode TUI, type `/models` and select your pulled model (e.g., `qwen3:14b`).

### Option 2: Persistent Config (`opencode.json`)

- Create an `opencode.json` file in your project root (or globally at `~/.config/opencode/opencode.json`) to set your default model and context limits automatically.
Use `127.0.0.1` instead of `localhost` on Windows to avoid IPv6 latency

```json
{
  "\$schema": "https://opencode.ai",
  "model": "ollama/qwen3:14b",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama",
      "options": {
        "baseURL": "http://127.0.0",
        "apiKey": "ollama"
      },
      "models": {
        "qwen3:14b": {
          "name": "Qwen 3 (14B)",
          "tool_call": true,
          "limit": {
            "context": 16384,
            "output": 4096
          }
        }
      }
    }
  }
}
```

Run `opencode` in your project directory—it will load **Qwen 3 (8B)** automatically on startup.

# Using OpenCode inside VS Code

![image.png](https://raw.githubusercontent.com/nagasudhirpulla/taming_python/937b667272347cd646e31149667744747cdef0e9/blog/skills/assets/img/opencode%20in%20vs%20code.png)

- Open a new terminal and type `opencode` . This will open opencode agent in the project folder
- OpenCode extension can also be used (optional) for convinience

# Hardware & Model Sizing

Leave **2–4 GB** of VRAM/RAM free for your OS, IDE, and the KV cache (`OLLAMA_CONTEXT_LENGTH`). Use this matrix to pick the right model for your hardware:

| Hardware Tier (VRAM / Unified RAM) | Recommended Model (Ollama Tag) | Download Size | Context Window | Best For |
| --- | --- | --- | --- | --- |
| **8 GB** | `qwen3:8b` or `qwen2.5-coder:7b` | ~4.7–5.2 GB | 16K | Single-file edits, shell commands, light agent tasks |
| **12–16 GB** | `gemma4:12b` or `qwen2.5-coder:14b` | ~7.7–9.0 GB | 16K–32K | Everyday coding assistant, debugging, multi-file reads |
| **16 GB (High-Capacity)** | `gpt-oss:20b` or `devstral:24b` | ~14 GB | 32K–64K | Stronger reasoning and multi-step agent loops |
| **24 GB+** | `qwen3-coder:30b` or `qwen3.8:27b` | ~18–19 GB | 64K+ | Full repo refactors, fast MoE tool calling, complex agents |

> **Tip:** Mixture-of-Experts (MoE) models like `qwen3-coder:30b` activate only a fraction of their parameters per token (~3.3B active), giving you near-30B intelligence at much faster token speeds—provided the full model fits in memory.

<!--stackedit_data:
eyJoaXN0b3J5IjpbLTExNjExMTkyOTQsLTEwODQzMTEyOTBdfQ
==
-->