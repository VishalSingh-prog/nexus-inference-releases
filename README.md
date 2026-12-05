# Nexus Inference

**Run AI models on your own computer, matched to what your hardware can actually do.**

Nexus Inference looks at your machine (processor, memory, graphics chips and the AI runtimes that
work on them), measures how fast models really run, and then picks the model, device and context
size that fit. You chat, transcribe audio and ask questions about images and videos, and it all
stays on your computer unless you deliberately allow a cloud provider.

- Windows 10/11 (64-bit). Linux packages are built in testing; macOS is planned.
- No account and no telemetry. Models and data stay in a folder you control.
- Free and open models from Hugging Face (Qwen, Llama, Gemma, Phi, SmolVLM, Whisper and more), browsable
  in the app from trusted publishers, with only security-scanned files offered for download.

This repository holds the installers and this guide. The source code is private.

---

## Contents

1. [Install](#install)
2. [First-time setup](#first-time-setup)
3. [What it can do](#what-it-can-do)
4. [Everyday use](#everyday-use)
5. [Updates](#updates)
6. [Where your data lives](#where-your-data-lives)
7. [Uninstall](#uninstall)
8. [Privacy and security](#privacy-and-security)
9. [Troubleshooting](#troubleshooting)
10. [Planned upgrades](#planned-upgrades)

---

## Install

### Windows

1. Download **Nexus-Inference-x.y.z-win-x64-setup.exe** from the
   [latest release](https://github.com/VishalSingh-prog/nexus-inference-releases/releases/latest).
2. Optional: check the download against `SHA256SUMS.txt` in the same release:
   ```powershell
   Get-FileHash .\Nexus-Inference-*-win-x64-setup.exe
   ```
3. Run it. Windows SmartScreen may say *"Windows protected your PC"* because the installer is not
   code-signed yet: choose **More info → Run anyway**.
4. It installs for your user only (no administrator rights). Start **Nexus Inference** from the
   Start menu or the desktop shortcut.

The installer includes everything the app needs, including its own Python. You don't need Python,
Node.js or a compiler.

### System requirements

| | Minimum | Better |
|---|---|---|
| Memory | 8 GB RAM | 16 GB or more (larger models, longer conversations) |
| Disk | 2 GB for the app and runtime, plus your models | SSD; models are 0.3–8 GB each |
| Graphics | Not required (runs on the CPU) | A GPU with Vulkan support speeds up most models |

---

## First-time setup

The app opens on **Set up**:

1. **Install the llama.cpp runtime.** One click. The app shows the exact file, where it comes from
   and its size first, then downloads it and checks its published checksum.
2. **Add a model.** Pick a suggested one (a small model such as Qwen2.5-0.5B is a quick start),
   browse more in **Library → Discover**, download one by its Hugging Face name, or import a `.gguf`
   file you already have. Every download is listed with its size, source, licence and security scan
   before anything is downloaded, and is checked against the publisher's checksum.
3. **Chat.** Go to Chat and press **Load**. The planner chooses the device and context size from the
   memory that is free right now.

Optional runtimes, each installed only when you ask: Transformers and ONNX Runtime GenAI (for
Safetensors and ONNX models), faster-whisper (speech recognition), video tools, and the experimental
Nexus native runtime.

---

## What it can do

**Understands your hardware**
- A hardware report: processor and its instruction sets, memory, disks, graphics chips (integrated
  or dedicated, their memory), and which acceleration interfaces really work (Vulkan, OpenCL,
  Level Zero, CUDA, DirectML). Every value says how it was found and how sure it is.

**Plans before it loads**
- For each model and device it projects the memory needed and shows how fast that combination ran
  before on your machine (measured, never guessed), with the reasons for every choice.
- It refuses or warns before a load that would leave your computer short of memory.
- It learns: real speeds from your own chats improve later plans.

**Discover models (new in 0.0.2)**
- **Library → Discover** lists open-weight models from organisations Hugging Face has verified
  (such as unsloth, Microsoft, Google, Mistral AI, NVIDIA and AllenAI), plus a few official lab
  accounts it has not verified (Qwen, ggml-org, Hugging Face's own model team, IBM Granite), which
  are labelled. Individual uploaders and gated models are not listed.
- Each model shows its size, licence, whether it reads images, whether the Nexus native runtime
  can run it, and whether it fits your computer's memory now (an estimate: the app checks again
  when you load it). Filters: fits now, verified publishers only, runs on Nexus native, reads images.
- **Choose file** lists the model's versions with the recommended one first (usually Q4_K_M), each
  with its size, fit and Hugging Face's security scan.

**Chat**
- Streaming replies with live speed, a Stop button, and a master system prompt you can edit.
- Reply length as Low / Medium / High with exact token counts that fit the loaded context, or your
  own number.
- Several runtimes: llama.cpp (CPU and Vulkan GPUs), ONNX Runtime GenAI, Hugging Face Transformers.

**Images, audio and video**
- Attach images to vision models (such as SmolVLM) and see exactly what the model receives.
- Transcribe audio with timestamps (faster-whisper), and export text, SRT or VTT.
- Video: it picks key frames (including at scene changes), transcribes the soundtrack, and answers
  questions about the video.

**Routing (optional)**
- Decides where each request should run (this computer first) and explains why. Cloud providers
  are off by default and need your explicit consent, both in the policy and for each request.

**Its own runtime (experimental)**
- Nexus Inference includes its own inference engine for Qwen2, Qwen3 and Llama models, with
  compiled kernels for modern processors (AVX2 and AVX-512). It matches llama.cpp's output (98–100%
  next-token agreement). On a plugged-in laptop (Intel Core i5, 11th gen) it reads prompts as fast
  as llama.cpp or faster (up to 1.8×), writes answers at 86–112% of llama.cpp's speed depending on
  the model, and uses up to 44% less memory on the larger models. It is never chosen automatically; pick it on the
  Plan page if you're curious.

**Reliable**
- If a model's process crashes, the next message reloads it with the same settings. If the app
  itself stopped unexpectedly, it offers to load your model again.
- A self-check (Diagnostics → Self-check) tests the data folder, disk space, model library,
  runtimes and settings, and says what to fix.

---

## Everyday use

| To | Do |
|---|---|
| Talk to a model | Chat → Load → type. Settings (top right) holds the system prompt, temperature and reply length |
| See why a model or device was chosen | Plan → Preview plan |
| Download or import models | Library |
| Transcribe a recording | Transcribe → choose a file |
| Ask about a video | Video → choose a file → Prepare → ask |
| Check what your hardware supports | Hardware |
| Something seems wrong | Diagnostics → Self-check, and the runtime and API logs |

---

## Updates

New versions are published on this repository's
[Releases page](https://github.com/VishalSingh-prog/nexus-inference-releases/releases). To update,
download the newer installer and run it: it replaces the app and keeps your models, runtimes and
settings. Before anything in your data folder changes, the new version backs up its library and
history. An older version refuses to open a data folder written by a newer one, rather than
damaging it. Automatic updates are planned.

---

## Where your data lives

| What | Where |
|---|---|
| Models, runtimes, library, history, backups | `%LOCALAPPDATA%\NexusInference` |
| Window and chat settings | `%APPDATA%\nexus-inference-desktop` |

To keep models somewhere else (for example on a larger drive), create a file named `.env` in
`%APPDATA%\nexus-inference-desktop` containing:

```text
NEXUS_INFERENCE_DATA_DIR=D:\AI\NexusInference
```

Move the existing folder there first if you want to keep your models.

---

## Uninstall

Settings → Apps → Installed apps → **Nexus Inference** → Uninstall. This removes the app. Your
models and settings are kept on purpose, so a reinstall picks up where you left off. To remove
everything, also delete the two folders listed under
[Where your data lives](#where-your-data-lives).

---

## Privacy and security

- Prompts, replies, images, recordings and videos never leave your computer, unless you enable a
  cloud provider and confirm the request.
- Logs never contain prompts or replies; a filter also removes anything that looks like a key or
  password.
- The app's local service listens only on your own computer (`127.0.0.1`) and refuses requests from
  web pages.
- Downloads happen only after you confirm them, and are checked against their publishers'
  checksums. A model that fails its check is never loaded.
- A model file is downloaded only if Hugging Face's own security scanners (antivirus, Protect AI
  and pickle-import checks) mark it **safe**. Files that are flagged, not yet scanned, or whose scan
  results can't be fetched are refused, with the reason shown. Files that can run code (pickled
  weights, Python files) are never downloaded.
- API keys for cloud providers are never stored by the app; it reads them from environment
  variables you set.

---

## Troubleshooting

| Problem | Try |
|---|---|
| "Windows protected your PC" | More info → Run anyway (the installer is not signed yet) |
| The app opens on "The local API is not reachable" | Diagnostics shows the reason; reinstall if it says the bundled Python is missing |
| A model refuses to load for lack of memory | Close other programs, choose a smaller model, or use a shorter context on the Plan page |
| Replies are slow | Plan → see which device was chosen; a Vulkan-capable GPU or a smaller model helps |
| Anything else | Diagnostics → Self-check, then Export report to share the hardware and software details (no prompts or replies) |

---

## Planned upgrades

- **Automatic updates**, like the Nexus AI Harness has.
- **Code-signed installers** (no SmartScreen warning) and a **macOS** version.
- **Text recognition (OCR)** for screenshots and scanned pages.
- **Speech output (text-to-speech)** with clearly licensed voices.
- **The Nexus native runtime:** faster answers on Llama and Qwen3, more model families (Qwen3.5, Gemma),
  batching, and a Vulkan GPU path.
- **Answer-quality measurements** alongside speed, so the planner can trade speed for quality.
- **Conversation history** and Markdown rendering in Chat.
