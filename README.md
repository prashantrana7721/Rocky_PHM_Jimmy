<div align="center">

```
██████╗  ██████╗  ██████╗██╗  ██╗██╗   ██╗
██╔══██╗██╔═══██╗██╔════╝██║ ██╔╝╚██╗ ██╔╝
██████╔╝██║   ██║██║     █████╔╝  ╚████╔╝
██╔══██╗██║   ██║██║     ██╔═██╗   ╚██╔╝
██║  ██║╚██████╔╝╚██████╗██║  ██╗   ██║
╚═╝  ╚═╝ ╚═════╝  ╚═════╝╚═╝  ╚═╝   ╚═╝
        P H M   ·   J I M M Y   E D I T I O N
```

# 🛸 Rocky_PHM_Jimmy

### *A voice-first AI friend inspired by Rocky from **Project Hail Mary**.*
### *Say "Hey Rocky." He listens. He thinks. He answers in his own voice. Good good good.*

![Python](https://img.shields.io/badge/python-3.11-blue)
![LLM](https://img.shields.io/badge/brain-Ollama%20(local)-black)
![STT](https://img.shields.io/badge/ears-Whisper%20%2B%20Vosk-green)
![TTS](https://img.shields.io/badge/voice-XTTS%20v2%20%2F%20YourTTS%20%2F%20RVC-orange)
![Search](https://img.shields.io/badge/awareness-live%20web%20search-purple)
![Use](https://img.shields.io/badge/use-personal%20%2F%20non--commercial-red)

**Built by Prashant ("Jimmy")**

</div>

---

## 📡 Table of Contents

1. [What is this?](#-what-is-this)
2. [Features](#-features)
3. [How Rocky works (architecture)](#-how-rocky-works-architecture)
4. [How Rocky talks (dialect rules)](#-how-rocky-talks-dialect-rules)
5. [Project structure](#-project-structure)
6. [Requirements](#-requirements)
7. [Quick start (TL;DR)](#-quick-start-tldr)
8. [Full installation guide](#-full-installation-guide)
9. [Running Rocky](#-running-rocky)
10. [Configuration reference](#-configuration-reference)
11. [Voice models explained](#-voice-models-explained)
12. [Customizing Rocky's personality](#-customizing-rockys-personality)
13. [Emotional awareness (tone detection)](#-emotional-awareness-tone-detection)
14. [Live web search](#-live-web-search)
15. [Tips for the best conversations](#-tips-for-the-best-conversations)
16. [Troubleshooting](#-troubleshooting)
17. [Honest limitations](#-honest-limitations)
18. [Privacy](#-privacy)
19. [Roadmap](#-roadmap)
20. [Credits & acknowledgements](#-credits--acknowledgements)
21. [Legal notice & license](#-legal-notice--license)

---

## 🌌 What is this?

In *Project Hail Mary*, a lone human and a brilliant alien engineer from the planet **Erid** become friends across a language barrier, using nothing but curiosity, science, and stubborn loyalty.

**Rocky_PHM_Jimmy** is my attempt to build that friend for real.

It is a **fully voice-driven conversational assistant** that:

- 👂 waits for you to say **"Hey Rocky"**,
- 🎙️ listens to what you say (and *how* you say it),
- 🧠 thinks using a **local LLM** prompted to be Rocky: a methodical, curious, blunt, loyal alien engineer,
- 🔎 can **search the live web** when he doesn't know something,
- 🗣️ answers out loud in a **cloned Rocky voice**, using Rocky's clipped, article-free, word-tripling speech style.

Everything that matters runs **on your own machine**: the ears, the brain, and the voice. No cloud AI subscription. No per-message cost.

> 🧪 *"Question" isn't a word he says at the end of a sentence. It's how he asks. You'll hear it a lot.*

---

## ✨ Features

| | Feature | Details |
|---|---|---|
| 🎤 | **Always-on wake word** | Offline "Hey Rocky" detection with Vosk (with a configurable list of mishearing variants) |
| ✂️ | **Smart turn-taking** | WebRTC VAD records until you stop talking, then auto-ends your turn |
| 📝 | **Accurate speech-to-text** | `faster-whisper` transcribes locally (int8, CPU-friendly) |
| 🧠 | **Local brain** | Any Ollama chat model (default: `llama3.1`), no API key needed |
| 🎭 | **Deep Rocky persona** | Engineer/chemist from Erid: literal, curious, loyal, safety-minded, dry humor |
| 💬 | **Rocky dialect, guaranteed** | Prompted *and* enforced by a deterministic `rocky_transform()` pass |
| ❤️ | **Tone awareness** | Heuristic read of your wording (VADER sentiment) + voice (pitch/energy) fed to Rocky each turn |
| 🧵 | **Conversation memory** | Rolling context window (default 12 turn-pairs) |
| 🔎 | **Live web search** | Free, keyless DuckDuckGo search via Ollama tool-calling (`ddgs`) |
| 🔊 | **Cloned Rocky voice** | XTTS v2 / YourTTS zero-shot cloning, optional RVC conversion on top |
| ⚡ | **Persistent TTS server** | Keeps XTTS loaded in memory for much faster replies |
| 🔒 | **Private by default** | Audio, transcripts, and the LLM stay on your machine (only web searches leave it) |

---

## 🛰️ How Rocky works (architecture)

```
        ┌────────────────────────────────────────────────────────────┐
        │                         YOU  🧑‍🚀                           │
        │               "Hey Rocky, ...your message..."              │
        └───────────────────────────┬────────────────────────────────┘
                                    │ microphone
                                    ▼
        ┌────────────────────────────────────────────────────────────┐
        │  wake_word.py   Vosk (offline) listens for "Hey Rocky"      │
        └───────────────────────────┬────────────────────────────────┘
                                    │ wake word detected
                                    ▼
        ┌────────────────────────────────────────────────────────────┐
        │  recorder.py    WebRTC VAD records until you go quiet       │
        └───────────────────────────┬────────────────────────────────┘
                                    │ raw audio
                    ┌───────────────┴───────────────┐
                    ▼                               ▼
   ┌─────────────────────────────┐   ┌──────────────────────────────┐
   │ faster-whisper  (speech →   │   │ tone.py  VADER + librosa      │
   │ text, offline)              │   │ (wording + pitch/energy)      │
   └──────────────┬──────────────┘   └───────────────┬──────────────┘
                  │ transcript                       │ "[detected tone: ...]"
                  └───────────────┬──────────────────┘
                                  ▼
        ┌────────────────────────────────────────────────────────────┐
        │  Ollama (local LLM)  +  persona.py  (Rocky's personality)   │
        │        │                                                    │
        │        └──► needs fresh info? ──► search.py (DuckDuckGo)    │
        └───────────────────────────┬────────────────────────────────┘
                                    │ reply text
                                    ▼
        ┌────────────────────────────────────────────────────────────┐
        │  rocky_transform()   enforces the Rocky dialect rules       │
        └───────────────────────────┬────────────────────────────────┘
                                    ▼
        ┌────────────────────────────────────────────────────────────┐
        │  rocky_say.py   XTTS v2 / YourTTS / RVC  →  Rocky's voice   │
        └───────────────────────────┬────────────────────────────────┘
                                    ▼
                          🔊  speakers  →  back to listening
```

**One turn, end to end:** wake word → record → transcribe → read tone → think (maybe search) → apply dialect → synthesize voice → play → listen again.

---

## 🗣️ How Rocky talks (dialect rules)

Rocky's speech is simple, direct, and unmistakable. The model is *prompted* to follow these rules, and `rocky_transform()` then **enforces** them even if the model drifts mid-conversation.

| Rule | Example |
|---|---|
| Drop articles (`a`, `an`, `the`) | "Give me the wrench" → "Give me wrench" |
| Drop mid-sentence helper verbs | "This is a problem" → "This problem" |
| Every question ends with `, question?` | "Are you okay?" → "You okay, question?" |
| Strong feelings are tripled, not intensified | "That's amazing!" → "That very amaze amaze amaze!" |
| Negatives are blunt | "I don't understand" → "No understand." |
| Simple, short, literal sentences | No idioms, no long clauses |

Triple-word emphasis includes: `good good good`, `bad bad bad`, `happy happy happy`, `sad sad sad`, `scared scared scared`, `danger danger danger`, and more (see `EMPHASIS_MAP` in `rocky_say.py`).

---

## 📁 Project structure

```
Rocky_PHM_Jimmy/
├── rocky_assistant.py   # 🚀 Main loop: wake → listen → think → speak
├── rocky_say.py         # 🗣️ Voice cloning + dialect transform (TTS engine + CLI)
├── persona.py           # 🎭 Rocky's system prompt (personality & rules)
├── config.py            # ⚙️ Every tunable setting in one place
├── wake_word.py         # 👂 Offline "Hey Rocky" detector (Vosk)
├── recorder.py          # ✂️ Records one utterance, stops on silence (WebRTC VAD)
├── tone.py              # ❤️ Heuristic tone/emotion hint (VADER + librosa)
├── search.py            # 🔎 Web search tool (DuckDuckGo via ddgs)
├── requirements.txt     # 📦 Python dependencies
├── SETUP.md             # 📘 Condensed setup notes
└── README.md            # 📖 You are here
```

**Files created outside the repo during setup:**

```
~/.rocky_say/
├── venv/                                   # Python virtual environment (TTS + assistant)
├── rocky_training_audio_scrubbed.wav       # Rocky voice reference audio
└── rocky_voice.pth                         # (optional) RVC model

~/.rocky_assistant/
└── vosk-model-small-en-us-0.15/            # Wake-word model

~/Library/Application Support/tts/          # macOS Coqui model cache (Linux: ~/.local/share/tts)
~/.ollama/models/                           # Ollama model storage
```

---

## 🧰 Requirements

**Tested on:** MacBook Air (Apple M2), macOS, Python 3.11, Ollama 0.32.x. Linux should work with the same steps. Windows is untested.

| Need | Details |
|---|---|
| **RAM** | 8 GB minimum, 16 GB recommended (an 8B LLM plus TTS is hungry) |
| **Disk** | ~12 GB free (LLM ≈ 5 GB, XTTS ≈ 2 GB, Whisper/Vosk/venv the rest) |
| **Python** | 3.11 (3.12 works with the `coqui-tts` fork) |
| **Tools** | `ffmpeg`, Homebrew (macOS) or apt (Linux), Ollama |
| **Mic + speakers** | Any working input/output device |
| **Internet** | Needed for the one-time downloads, and for web search while chatting |

---

## ⚡ Quick start (TL;DR)

For people who have done this before. Full explanations are in the next section.

```bash
# 1. System deps
brew install ffmpeg python@3.11 ollama          # macOS
# sudo apt install ffmpeg python3.11 python3.11-venv   # Debian/Ubuntu

# 2. Python env (TTS stack + assistant deps)
python3.11 -m venv ~/.rocky_say/venv
source ~/.rocky_say/venv/bin/activate
pip install coqui-tts 'transformers==4.44.0' 'torch==2.5.1' 'torchaudio==2.5.1'
git clone https://github.com/<your-username>/Rocky_PHM_Jimmy.git && cd Rocky_PHM_Jimmy
pip install -r requirements.txt "setuptools<82"

# 3. Voice reference + wake-word model
mkdir -p ~/.rocky_say ~/.rocky_assistant
curl -L -o ~/.rocky_say/rocky_training_audio_scrubbed.wav \
  https://pedramamini.com/dropbox/rocky_training_audio_scrubbed.wav
curl -L -o /tmp/vosk.zip https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip
unzip /tmp/vosk.zip -d ~/.rocky_assistant/

# 4. Brain
ollama serve &            # skip if Ollama already runs as a service
ollama pull llama3.1

# 5. Run (two terminals, same venv)
python3 rocky_say.py --server start     # terminal A: keeps Rocky's voice warm
python3 rocky_assistant.py              # terminal B: talk to Rocky!
```

Then say **"Hey Rocky"**. 🛸

---

## 🛠️ Full installation guide

### Step 0: Before you begin

You need a terminal and a stable internet connection. **Do not interrupt model downloads** (see [Troubleshooting](#-troubleshooting): an interrupted download is the #1 cause of "model file not found").

### Step 1: Install system dependencies

**macOS**
```bash
brew install ffmpeg python@3.11 ollama
```

**Debian / Ubuntu**
```bash
sudo apt install ffmpeg python3.11 python3.11-venv
curl -fsSL https://ollama.com/install.sh | sh
```

`ffmpeg` is used to speed up Rocky's voice and for audio handling.

### Step 2: Create the virtual environment

Everything (the TTS engine *and* the assistant) lives in one venv so the assistant can import and reuse the voice pipeline directly.

```bash
python3.11 -m venv ~/.rocky_say/venv
source ~/.rocky_say/venv/bin/activate
```

Install the voice stack. Use the community `coqui-tts` fork (the original `TTS` package is unmaintained and pinned to Python < 3.12):

```bash
pip install coqui-tts 'transformers==4.44.0' 'torch==2.5.1' 'torchaudio==2.5.1'
```

### Step 3: Get the project

```bash
git clone https://github.com/<your-username>/Rocky_PHM_Jimmy.git
cd Rocky_PHM_Jimmy
```

> ⚠️ `rocky_say.py` must sit in the **same folder** as `rocky_assistant.py`; the assistant imports from it.

### Step 4: Install the assistant's dependencies

With the venv still active:

```bash
pip install -r requirements.txt
pip install "setuptools<82"
```

What's in `requirements.txt`:

| Package | Purpose |
|---|---|
| `vosk` | Offline wake-word listening |
| `sounddevice` | Microphone input |
| `numpy` | Audio arrays |
| `webrtcvad` | Detects when you start/stop speaking |
| `librosa` | Pitch/energy analysis for tone detection |
| `faster-whisper` | Local speech-to-text |
| `requests` | Talks to the Ollama API |
| `vaderSentiment` | Text sentiment for tone detection |
| `ddgs` | Free web search for Rocky |

> 🧯 **Why `setuptools<82`?** `webrtcvad` still imports `pkg_resources`, which was **removed in setuptools 82**. Pinning below 82 fixes `ModuleNotFoundError: No module named 'pkg_resources'`. If `webrtcvad` fails to *build*, install compilers first: `xcode-select --install` (macOS) or `sudo apt install build-essential python3-dev` (Linux).

### Step 5: Download Rocky's voice reference

```bash
mkdir -p ~/.rocky_say
curl -L -o ~/.rocky_say/rocky_training_audio_scrubbed.wav \
  https://pedramamini.com/dropbox/rocky_training_audio_scrubbed.wav
```

This ~22 MB clip is the reference audio that the cloning models imitate. Verify it exists and isn't empty:

```bash
ls -lh ~/.rocky_say/rocky_training_audio_scrubbed.wav
```

### Step 6: Download the wake-word model

```bash
mkdir -p ~/.rocky_assistant
curl -L -o /tmp/vosk-model.zip \
  https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip
unzip /tmp/vosk-model.zip -d ~/.rocky_assistant/
```

You should now have `~/.rocky_assistant/vosk-model-small-en-us-0.15/`.

### Step 7: Set up Ollama (the brain)

Start the server, if it isn't already running:

```bash
ollama serve &              # or: brew services start ollama
```

> If you see `bind: address already in use`, **great**: Ollama is already running. Don't start a second one.

Pull a model (**must finish completely**, ~4.9 GB for `llama3.1`):

```bash
ollama pull llama3.1
```

Check it landed:

```bash
ollama list
```

The `NAME` column must match `OLLAMA_MODEL` in `config.py` **exactly**.

| Model | Size | Notes |
|---|---|---|
| `llama3.1` | ~4.9 GB | Default. Good all-rounder, supports tools (web search). |
| `llama3.2` | ~2 GB | Lighter, for low-RAM machines. Check it supports tools if you want search. |
| `qwen2.5:7b-instruct` | ~4.7 GB | Often sharper at subtext and reasoning. Supports tools. |

### Step 8: Microphone permission

- **macOS:** System Settings → Privacy & Security → Microphone → allow your terminal app (Terminal / iTerm / VS Code).
- **Linux:** make sure your user is in the `audio` group, and that PulseAudio/PipeWire sees an input device.

### Step 9: First voice test (strongly recommended)

Before running the full assistant, confirm Rocky's voice works on its own. The first run **downloads the model**: give it a few minutes and don't interrupt it.

```bash
python3 rocky_say.py -m xtts "Hello friend. This is test of Rocky voice."
```

You should hear audio. If you do, you're ready.

---

## 🚀 Running Rocky

You'll use up to three terminals (all with the venv activated: `source ~/.rocky_say/venv/bin/activate`).

| Terminal | Command | Notes |
|---|---|---|
| **A** | `ollama serve` | Skip if Ollama already runs as a service/app |
| **B** | `python3 rocky_say.py --server start` | Loads XTTS once → fast replies. Leave running. |
| **C** | `python3 rocky_assistant.py` | The assistant itself |

You'll see:

```
Rocky assistant ready (brain: llama3.1 via Ollama).
Say "Hey Rocky" to begin. Ctrl+C to quit.
```

Now talk:

> **You:** "Hey Rocky." *(short pause)* "I've had a rough day and I don't know what to do this weekend."
> **Rocky:** *(reflects what he heard, asks a direct question, and speaks it aloud in his voice)*

**Stopping everything**

```bash
# Ctrl+C in the assistant terminal, then:
python3 rocky_say.py --server stop
```

### Using `rocky_say` on its own

The original voice tool still works as a CLI:

```bash
python3 rocky_say.py "Hello, how are you doing today?"       # transform + speak
python3 rocky_say.py -s 1.0 "Slower, normal speed"           # speed control
python3 rocky_say.py --raw "Speak exactly this, no transform"
python3 rocky_say.py --transform-only "Just show Rocky-speak"
python3 rocky_say.py -o out.wav "Save audio to a file"
python3 rocky_say.py -m xtts "Pick a voice model"            # yourtts | xtts | rvc | openvoice
echo "some text" | python3 rocky_say.py                      # pipe text in
python3 rocky_say.py --server start|stop|status              # persistent XTTS server
```

---

## ⚙️ Configuration reference

Everything tunable lives in **`config.py`**.

### 🧠 Brain (Ollama)

| Setting | Default | What it does |
|---|---|---|
| `OLLAMA_HOST` | `http://localhost:11434` | Where Ollama listens |
| `OLLAMA_MODEL` | `llama3.1` | Chat model. Must exactly match `ollama list`. |

### 👂 Wake word

| Setting | Default | What it does |
|---|---|---|
| `VOSK_MODEL_PATH` | `~/.rocky_assistant/vosk-model-small-en-us-0.15` | Location of the Vosk model |
| `WAKE_PHRASE_VARIANTS` | `"hey rocky"`, `"hey rocki"`, `"a rocky"`, … | Phrases that trigger Rocky. Add whatever Vosk *actually hears* when you speak. |

### 📝 Speech-to-text

| Setting | Default | What it does |
|---|---|---|
| `WHISPER_MODEL_SIZE` | `small.en` | `base.en` = faster, `medium.en` = more accurate but slower on CPU |

### 🎙️ Audio

| Setting | Default | What it does |
|---|---|---|
| `SAMPLE_RATE` | `16000` | Mic sample rate (keep at 16 kHz for VAD/Vosk) |
| `SILENCE_TIMEOUT` | `1.2` | Seconds of quiet that end your turn. Raise if he cuts you off. |
| `MAX_RECORD_SECONDS` | `20` | Hard cap per turn |

### 🔊 Voice

| Setting | Default | What it does |
|---|---|---|
| `TTS_MODEL` | `xtts` | `yourtts`, `xtts`, or `rvc` (see [Voice models](#-voice-models-explained)) |
| `TTS_SPEED` | `1.3` | Playback speed multiplier. `1.0` = natural, higher = snappier. |
| `APPLY_ROCKY_TEXT_TRANSFORM` | `True` | Enforces dialect rules on top of the LLM's reply |

### 🧵 Memory

| Setting | Default | What it does |
|---|---|---|
| `CONTEXT_TURNS` | `12` | Past user+Rocky turn-pairs sent to the model each time |

---

## 🎚️ Voice models explained

All of them clone Rocky using the reference audio in `~/.rocky_say/`. Switch with `TTS_MODEL` in `config.py` (or `-m` on the CLI).

| Model | Speed | Fidelity | Notes |
|---|---|---|---|
| **`xtts`** (default here) | ⚡⚡⚡ with server, 🐢 without | ⭐⭐⭐⭐ | XTTS v2 zero-shot cloning. Best balance. **Start the persistent server** for ~3 s generation instead of ~20 s+. |
| **`yourtts`** | ⚡⚡ | ⭐⭐ | Fast and light, but has **no persistent server** (reloads the model on every call), and zero-shot identity matching is weaker. It can come out as a generic or accented voice. |
| **`rvc`** | ⚡ | ⭐⭐⭐⭐⭐ | XTTS output converted through a dedicated RVC model trained on Rocky's voice. Best match, **heavier setup**. |
| **`openvoice`** | 🐢🐢 | ⭐⭐⭐ | OpenVoice v2 tone-color transfer. Slowest. CLI only. |

### Is RVC set up on my machine?

```bash
ls -la ~/.rocky_say/rocky_voice.pth
ls -la ~/Downloads/hail_mary_audio/rvc
ls -la ~/Downloads/hail_mary_audio/.venv-rvc
```

- **All three exist** → set `TTS_MODEL = "rvc"` in `config.py`. 🎉
- **Any missing** → stay on `xtts`. RVC needs its own repo and a Python 3.10 venv at those exact paths. It's an optional, advanced upgrade.

The RVC model file is available from the original `rocky_say` author: `https://pedramamini.com/dropbox/rocky_voice.pth` (~55 MB).

### Make the voice faster

1. Use `TTS_MODEL = "xtts"` **and** run `python3 rocky_say.py --server start`.
2. Raise `TTS_SPEED` (try `1.3` to `1.5`).
3. Use a smaller Whisper (`base.en`) and/or a smaller LLM (`llama3.2`).

---

## 🎭 Customizing Rocky's personality

Rocky's entire personality is one plain-text system prompt in **`persona.py`** (`ROCKY_SYSTEM_PROMPT`). Edit it freely. It's organized in sections:

| Section | Controls |
|---|---|
| `WHO YOU ARE` | Core character: engineer/chemist from Erid, loyal, curious, literal, safety-minded |
| `HOW YOU SPEAK` | Dialect rules (no articles, `, question?`, word-tripling) |
| `HOW YOU HANDLE FEELINGS` | Reflect-then-respond, noticing mood shifts across the conversation, using the tone hint |
| `WHAT YOU KNOW AND WHAT YOU DON'T` | Honesty rule: he doesn't bluff about things he can't know |
| `WHEN YOU SEARCH` | When to use web search and how to describe results |
| `STYLE EXAMPLES` | Few-shot examples that anchor the voice |

Ideas: make him more playful, more protective, more scientific, shorter or longer in replies, or add background about *you* so he remembers who you are.

---

## ❤️ Emotional awareness (tone detection)

Each time you speak, `tone.py` builds a short hint that's attached to your message before it reaches Rocky:

```
[detected tone: negative wording, quiet, low-energy voice]
I don't know what to do this weekend...
```

It combines:

1. **Text sentiment**, using VADER (rule-based) to classify your wording as positive / neutral / negative.
2. **Voice prosody**, using librosa pitch tracking and loudness to label your voice as animated, moderate, flat/steady, or quiet/low-energy.

Rocky is instructed to use the hint to calibrate warmth and pace, but to **trust your actual words** if the hint disagrees.

> ⚠️ This is a **rough heuristic**, not a mind-reader and certainly not a clinical tool. It will sometimes be wrong. It exists to make replies feel more attuned, nothing more.

---

## 🔎 Live web search

Rocky isn't limited to what the local model memorized. `search.py` gives the model a `web_search` tool (free, **no API key**, via the `ddgs` package, which replaced `duckduckgo-search`).

How it works:

1. You ask something current ("what's the weather", "what happened in the news today").
2. The model decides it needs fresh info and calls `web_search`.
3. You'll see `(Rocky is searching: …)` in the terminal.
4. Results come back; Rocky summarizes them **in his own voice** rather than reading out raw text.
5. He can chain up to 3 tool calls per turn (`MAX_TOOL_HOPS`).

Notes:

- The model must support **Ollama tool-calling** (`llama3.1` and `qwen2.5` do).
- DuckDuckGo may rate-limit rapid repeated searches. Empty results usually mean "wait a few seconds."
- If replies get cut off or confused during long, search-heavy chats, raise Ollama's context window: `OLLAMA_CONTEXT_LENGTH=8192 ollama serve`.
- Rocky is told to be honest when results conflict or are unclear.

---

## 🧑‍🚀 Tips for the best conversations

- **Say "Hey Rocky" and keep going.** The wake phrase triggers recording immediately. If you pause for a long time after it, your turn may end early and he'll hear only the greeting. Try *"Hey Rocky, … [your question]"* with a natural flow.
- **Speak in complete thoughts.** Pauses longer than `SILENCE_TIMEOUT` end your turn.
- **Quiet room = better everything.** Background noise hurts the wake word, VAD, and Whisper.
- **Give Rocky context.** Tell him about your day, your goals, your friends. He tracks details across the conversation.
- **Ask him to explain things.** Science and engineering are his home turf.
- **Correct him.** If he misunderstands, say so. He's built to ask when confused.

---

## 🩺 Troubleshooting

Every problem below was hit during real setup and has a verified fix.

### `ModuleNotFoundError: No module named 'pkg_resources'`

`webrtcvad` needs `pkg_resources`, which **setuptools removed in v82**. Running `pip install setuptools` does nothing if you already have a newer version.

```bash
pip install "setuptools<82"
```

### `404 Client Error: Not Found for url: http://localhost:11434/api/chat`

Ollama is running but the **model isn't pulled** (or the name doesn't match).

```bash
ollama list                 # does your model appear?
ollama pull llama3.1        # pull it if not, and let it finish
```

Then make sure `OLLAMA_MODEL` in `config.py` equals the `NAME` column **exactly**. You can test outside the assistant:

```bash
curl http://localhost:11434/api/chat -d '{"model":"llama3.1","messages":[{"role":"user","content":"hi"}],"stream":false}'
```

### `Error: listen tcp 127.0.0.1:11434: bind: address already in use`

Not an error that needs fixing. **Ollama is already running.** Skip `ollama serve` and go straight to the next step.

### `(TTS generation failed, skipping playback)`

Rocky can think but can't speak. Surface the real error by running TTS directly:

```bash
source ~/.rocky_say/venv/bin/activate
python3 -c '
from TTS.api import TTS
tts = TTS("tts_models/multilingual/multi-dataset/your_tts")
tts.tts_to_file(text="hello there", speaker_wav="'"$HOME"'/.rocky_say/rocky_training_audio_scrubbed.wav", language="en", file_path="/tmp/test_rocky.wav")
print("SUCCESS")
'
afplay /tmp/test_rocky.wav        # macOS playback
```

> 💡 Tip: make `generate_yourtts()` in `rocky_say.py` print the subprocess's `stderr` on failure so errors are never silent again.

### `ValueError: [!] Model file not found in the output path`

An earlier model download was **interrupted**, leaving a half-empty cache folder. Coqui sees the folder, assumes it's complete, and skips re-downloading. Delete the broken cache and retry:

```bash
# macOS
rm -rf ~/Library/Application\ Support/tts/tts_models--multilingual--multi-dataset--your_tts
rm -rf ~/Library/Application\ Support/tts/tts_models--multilingual--multi-dataset--xtts_v2   # if XTTS is the broken one

# Linux
rm -rf ~/.local/share/tts/tts_models--multilingual--multi-dataset--your_tts
```

Re-run the voice test and **let the download finish**.

### "The voice sounds like the wrong person / has a weird accent"

`yourtts` is a multilingual zero-shot model with weaker identity matching, so it can drift into a generic or accented voice.

1. Switch to `TTS_MODEL = "xtts"` (and start the server).
2. For the closest match, set up RVC and use `TTS_MODEL = "rvc"`.
3. Make sure the reference file is clean and not truncated.

### `"Thanks for watching!"` or other random phrases appear as my transcript

A well-known **Whisper hallucination**: trained on lots of video captions, it invents stock phrases when fed silence or faint noise. It means the recorder captured near-silence. Mitigations: speak closer to the mic, reduce background noise, and consider filtering out clips that are mostly silence before sending them to Whisper.

### `(couldn't transcribe that, try again)`

The recording was empty or too quiet. Check mic permission and input device, speak a little louder, or raise `SILENCE_TIMEOUT`.

### The wake word never triggers (or triggers on nothing)

Vosk's small model sometimes mishears "Hey Rocky." See what it *actually* hears: temporarily add `print(text)` inside `_matches()` in `wake_word.py`, then add those spellings to `WAKE_PHRASE_VARIANTS`.

### My transcript is just "Hey Rocky"

You paused right after the wake phrase and your turn ended. Speak your question right after the wake phrase, or raise `SILENCE_TIMEOUT` to ~1.8.

### `webrtcvad` fails to install / build

```bash
xcode-select --install                                 # macOS
sudo apt install build-essential python3-dev           # Linux
pip install webrtcvad
pip install "setuptools<82"
```

### Replies are slow

A fully local pipeline has real latency (transcribe → think → synthesize). To cut it down:

- Run the **persistent XTTS server** (`python3 rocky_say.py --server start`).
- Use `TTS_MODEL = "xtts"`, not `yourtts`.
- Use `WHISPER_MODEL_SIZE = "base.en"`.
- Use a smaller LLM like `llama3.2`.
- Raise `TTS_SPEED`.

### Rocky's search returns nothing

DuckDuckGo may be rate-limiting. Wait a few seconds and ask again. Make sure `pip install ddgs` succeeded in the **same venv**.

### Rocky's dialect drifts or sounds too "English"

Keep `APPLY_ROCKY_TEXT_TRANSFORM = True`, and strengthen the `HOW YOU SPEAK` and `STYLE EXAMPLES` sections in `persona.py`.

---

## 🧭 Honest limitations

I'd rather you hear it from me:

- **It isn't the film's Rocky.** The voice is a zero-shot / converted clone and won't be identical. The personality is a prompt on an 8B local model, not a script.
- **Tone detection is heuristic.** It's a nudge, not understanding.
- **"Aware of everything" has limits.** Rocky knows what his local model learned, plus whatever web search returns. Small local models can still be wrong or shallow.
- **Latency is real.** Expect a few seconds per turn on a laptop CPU/GPU.
- **Whisper can hallucinate** on silence or noise.
- **Dialect rules are rule-based.** The transform is deterministic and can occasionally produce awkward phrasing.
- **Tested mainly on macOS (Apple Silicon).** Other platforms may need small tweaks.

---

## 🔐 Privacy

- 🎙️ Microphone audio is processed **locally** (Vosk, faster-whisper, librosa).
- 🧠 The LLM runs **locally** through Ollama. Your conversations aren't sent to any AI cloud service.
- 🔊 Voice generation runs **locally**.
- 🌐 The **only** outbound traffic during chat is Rocky's web searches (query text to DuckDuckGo) and one-time model downloads.
- Nothing is logged to disk by this project beyond temporary audio files, which are deleted after use.

---

## 🗺️ Roadmap

- [ ] Silence/energy gate before Whisper to kill hallucinated transcripts
- [ ] Streaming LLM output + sentence-by-sentence speech for lower latency
- [ ] Barge-in: interrupt Rocky mid-sentence
- [ ] Long-term memory of facts about you across sessions
- [ ] Better emotion model (learned classifier instead of heuristics)
- [ ] Custom-trained wake word for "Hey Rocky"
- [ ] One-command installer script
- [ ] Linux and Windows polish
- [ ] Optional local web UI / menu-bar app

Ideas and pull requests are welcome.

---

## 🙏 Credits & acknowledgements

This project stands on the shoulders of some brilliant people and tools:

- **Andy Weir**, author of *Project Hail Mary*, for creating Rocky and the story that inspired this fan project.
- **The `rocky_say` voice-cloning pipeline** (voice extraction, reference audio, text-to-Rocky-speak transform, and TTS wrappers), originally published by **Pedram Amini** via his blog and gist. This repo builds the conversational assistant *on top of* that work and ships a copy of `rocky_say.py` for convenience. Please credit and support the original.
- **[Coqui TTS / coqui-tts](https://github.com/idiap/coqui-ai-TTS)**: XTTS v2 and YourTTS
- **[Ollama](https://ollama.com)** and **Meta's Llama** models: the local brain
- **[faster-whisper](https://github.com/SYSTRAN/faster-whisper)** / OpenAI Whisper: speech-to-text
- **[Vosk](https://alphacephei.com/vosk/)**: offline wake-word recognition
- **[py-webrtcvad](https://github.com/wiseman/py-webrtcvad)**: voice activity detection
- **[librosa](https://librosa.org)** and **[VADER](https://github.com/cjhutto/vaderSentiment)**: tone analysis
- **[ddgs](https://pypi.org/project/ddgs/)**: keyless web search
- **RVC / OpenVoice** projects: optional voice conversion backends

---

## ⚖️ Legal notice & license

### Fan project disclaimer

**Rocky_PHM_Jimmy is an unofficial, non-commercial fan project.** It is not affiliated with, endorsed by, or sponsored by Andy Weir, the publishers of *Project Hail Mary*, the film's studio or production company, or the actors involved. *Project Hail Mary*, the character Rocky, and related names are the property of their respective owners.

### Voice & character: personal use only

- Rocky's voice design and the film's audio are the intellectual property of the film's production company.
- XTTS v2 is released under Coqui's **non-commercial CPML license**.
- Therefore: **use this project for personal, non-commercial purposes only.** Do not sell it, monetize it, or ship it in a product. Do not use the cloned voice to impersonate anyone or to mislead people.

### License for my original code

The original code in this repository (the assistant loop, persona, wake-word/recorder/tone/search modules, configuration, and documentation) is:

**Copyright © 2026 Prashant ("Jimmy"). All rights reserved under the terms below.**

Released under the **MIT License**, **subject to the notice above**: third-party components (including `rocky_say.py`, the voice reference audio, RVC models, Coqui models, and all dependencies) keep their own licenses and terms, and the voice/character restrictions above still apply to any combined use.

<details>
<summary><b>Full MIT License text (for the original code)</b></summary>

```
MIT License

Copyright (c) 2026 Prashant ("Jimmy")

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

---

<div align="center">

### 🛸 *Built with curiosity, stubbornness, and a lot of debugging.*

**Made by Prashant ("Jimmy")**

*Fist my fist, friend.* 👊

⭐ If Rocky made your day, give the repo a star.

</div>
