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

# Rocky_PHM_Jimmy

### A voice-first AI friend inspired by Rocky from *Project Hail Mary*.
### Say "Hey Rocky." He listens. He thinks. He answers in his own voice. Good good good.

![Python](https://img.shields.io/badge/python-3.11-blue)
![LLM](https://img.shields.io/badge/brain-Ollama%20(local)-black)
![STT](https://img.shields.io/badge/ears-Whisper%20%2B%20Vosk-green)
![TTS](https://img.shields.io/badge/voice-XTTS%20v2%20%2F%20YourTTS%20%2F%20RVC-orange)
![Search](https://img.shields.io/badge/awareness-live%20web%20search-purple)
![Use](https://img.shields.io/badge/use-personal%20%2F%20non--commercial-red)

**Built by Prashant ("Jimmy")**

</div>

---

## Overview

In *Project Hail Mary*, a lone human and a brilliant alien engineer from the planet Erid become friends across a language barrier, using nothing but curiosity, science, and stubborn loyalty.

**Rocky_PHM_Jimmy** is an attempt to build that friend for real.

It is a fully voice-driven conversational assistant that:

- waits for you to say **"Hey Rocky"**,
- listens to what you say, and how you say it,
- thinks using a **local LLM** prompted to be Rocky: a methodical, curious, blunt, loyal alien engineer,
- can **search the live web** when he does not know something,
- answers out loud in a **cloned Rocky voice**, using his clipped, article-free, word-tripling speech style.

The ears, the brain, and the voice all run on your own machine. There is no cloud AI subscription and no per-message cost.

---

## Table of Contents

1. [Features](#features)
2. [Architecture](#architecture)
3. [Dialect Rules](#dialect-rules)
4. [Project Structure](#project-structure)
5. [Requirements](#requirements)
6. [Quick Start](#quick-start)
7. [Installation Guide](#installation-guide)
8. [Running the Assistant](#running-the-assistant)
9. [Configuration Reference](#configuration-reference)
10. [Voice Models](#voice-models)
11. [Customizing the Persona](#customizing-the-persona)
12. [Tone Detection](#tone-detection)
13. [Live Web Search](#live-web-search)
14. [Usage Tips](#usage-tips)
15. [Troubleshooting](#troubleshooting)
16. [Limitations](#limitations)
17. [Privacy](#privacy)
18. [Roadmap](#roadmap)
19. [Credits and Acknowledgements](#credits-and-acknowledgements)
20. [Legal Notice and License](#legal-notice-and-license)

---

## Features

| Feature | Details |
|---|---|
| Always-on wake word | Offline "Hey Rocky" detection with Vosk, with a configurable list of mishearing variants |
| Turn-taking | WebRTC VAD records until you stop talking, then ends your turn automatically |
| Speech-to-text | `faster-whisper` transcribes locally (int8, CPU-friendly) |
| Local brain | Any Ollama chat model (default: `llama3.1`), no API key needed |
| Rocky persona | Engineer and chemist from Erid: literal, curious, loyal, safety-minded, dry humor |
| Dialect enforcement | Prompted by the persona and enforced by a deterministic `rocky_transform()` pass |
| Tone awareness | Heuristic read of your wording (VADER) and voice (pitch/energy), passed to Rocky each turn |
| Conversation memory | Rolling context window (default: 12 turn-pairs) |
| Live web search | Free, keyless DuckDuckGo search via Ollama tool-calling (`ddgs`) |
| Cloned voice | XTTS v2 or YourTTS zero-shot cloning, with optional RVC conversion |
| Persistent TTS server | Keeps XTTS loaded in memory for much faster replies |
| Local by default | Audio, transcripts, and the LLM stay on your machine; only web searches leave it |

---

## Architecture

```
        +------------------------------------------------------------+
        |                            USER                            |
        |               "Hey Rocky, ...your message..."              |
        +----------------------------+-------------------------------+
                                     | microphone
                                     v
        +------------------------------------------------------------+
        |  wake_word.py   Vosk (offline) listens for "Hey Rocky"     |
        +----------------------------+-------------------------------+
                                     | wake word detected
                                     v
        +------------------------------------------------------------+
        |  recorder.py    WebRTC VAD records until you go quiet      |
        +----------------------------+-------------------------------+
                                     | raw audio
                     +---------------+---------------+
                     v                               v
   +-----------------------------+   +------------------------------+
   | faster-whisper              |   | tone.py  VADER + librosa     |
   | (speech to text, offline)   |   | (wording + pitch/energy)     |
   +--------------+--------------+   +---------------+--------------+
                  | transcript                       | "[detected tone: ...]"
                  +---------------+------------------+
                                  v
        +------------------------------------------------------------+
        |  Ollama (local LLM)  +  persona.py  (Rocky's personality)  |
        |        |                                                   |
        |        +--> needs fresh info? --> search.py (DuckDuckGo)   |
        +----------------------------+-------------------------------+
                                     | reply text
                                     v
        +------------------------------------------------------------+
        |  rocky_transform()   enforces the Rocky dialect rules      |
        +----------------------------+-------------------------------+
                                     v
        +------------------------------------------------------------+
        |  rocky_say.py   XTTS v2 / YourTTS / RVC  ->  Rocky's voice |
        +----------------------------+-------------------------------+
                                     v
                          speakers, then back to listening
```

A single turn runs as follows: wake word, record, transcribe, read tone, think (optionally search), apply dialect, synthesize voice, play, and return to listening.

---

## Dialect Rules

Rocky's speech is simple, direct, and consistent. The model is prompted to follow these rules, and `rocky_transform()` then enforces them even if the model drifts during a long conversation.

| Rule | Example |
|---|---|
| Drop articles (`a`, `an`, `the`) | "Give me the wrench" becomes "Give me wrench" |
| Drop mid-sentence helper verbs | "This is a problem" becomes "This problem" |
| Every question ends with `, question?` | "Are you okay?" becomes "You okay, question?" |
| Strong feelings are tripled instead of intensified | "That's amazing!" becomes "That very amaze amaze amaze!" |
| Negatives are blunt | "I don't understand" becomes "No understand." |
| Short, literal sentences | No idioms, no long clauses |

Tripled emphasis words include `good good good`, `bad bad bad`, `happy happy happy`, `sad sad sad`, `scared scared scared`, and `danger danger danger`. The full list is `EMPHASIS_MAP` in `rocky_say.py`.

---

## Project Structure

```
Rocky_PHM_Jimmy/
├── rocky_assistant.py   # Main loop: wake, listen, think, speak
├── rocky_say.py         # Voice cloning and dialect transform (TTS engine and CLI)
├── persona.py           # Rocky's system prompt (personality and rules)
├── config.py            # All tunable settings
├── wake_word.py         # Offline "Hey Rocky" detector (Vosk)
├── recorder.py          # Records one utterance, stops on silence (WebRTC VAD)
├── tone.py              # Heuristic tone hint (VADER and librosa)
├── search.py            # Web search tool (DuckDuckGo via ddgs)
├── requirements.txt     # Python dependencies
├── SETUP.md             # Condensed setup notes
└── README.md            # This file
```

Files and folders created outside the repository during setup:

```
~/.rocky_say/
├── venv/                                   # Python virtual environment
├── rocky_training_audio_scrubbed.wav       # Rocky voice reference audio
└── rocky_voice.pth                         # (optional) RVC model

~/.rocky_assistant/
└── vosk-model-small-en-us-0.15/            # Wake-word model

~/Library/Application Support/tts/          # macOS Coqui model cache (Linux: ~/.local/share/tts)
~/.ollama/models/                           # Ollama model storage
```

---

## Requirements

**Tested on:** MacBook Air (Apple M2), macOS, Python 3.11, Ollama 0.32.x. Linux should work with the same steps. Windows is untested.

| Requirement | Details |
|---|---|
| RAM | 8 GB minimum, 16 GB recommended |
| Disk | About 12 GB free (LLM ~5 GB, XTTS ~2 GB, plus Whisper, Vosk, and the venv) |
| Python | 3.11 (3.12 works with the `coqui-tts` fork) |
| Tools | `ffmpeg`, Homebrew (macOS) or apt (Linux), Ollama |
| Audio hardware | A working microphone and speakers |
| Internet | Required for one-time downloads and for web search during chat |

---

## Quick Start

For readers who have set up similar projects before. Detailed explanations follow in the next section.

```bash
# 1. System dependencies
brew install ffmpeg python@3.11 ollama                  # macOS
# sudo apt install ffmpeg python3.11 python3.11-venv    # Debian/Ubuntu

# 2. Python environment (TTS stack and assistant dependencies)
python3.11 -m venv ~/.rocky_say/venv
source ~/.rocky_say/venv/bin/activate
pip install coqui-tts 'transformers==4.44.0' 'torch==2.5.1' 'torchaudio==2.5.1'
git clone https://github.com/<your-username>/Rocky_PHM_Jimmy.git && cd Rocky_PHM_Jimmy
pip install -r requirements.txt "setuptools<82"

# 3. Voice reference and wake-word model
mkdir -p ~/.rocky_say ~/.rocky_assistant
curl -L -o ~/.rocky_say/rocky_training_audio_scrubbed.wav \
  https://pedramamini.com/dropbox/rocky_training_audio_scrubbed.wav
curl -L -o /tmp/vosk.zip https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip
unzip /tmp/vosk.zip -d ~/.rocky_assistant/

# 4. Language model
ollama serve &            # skip if Ollama already runs as a service
ollama pull llama3.1

# 5. Run (two terminals, same venv)
python3 rocky_say.py --server start     # terminal A: keeps Rocky's voice loaded
python3 rocky_assistant.py              # terminal B: talk to Rocky
```

Then say "Hey Rocky."

---

## Installation Guide

### Step 0: Before you begin

You need a terminal and a stable internet connection. Do not interrupt model downloads. An interrupted download is the most common cause of "model file not found" errors (see [Troubleshooting](#troubleshooting)).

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

`ffmpeg` is used for speed adjustment and audio handling.

### Step 2: Create the virtual environment

The TTS engine and the assistant share one virtual environment so the assistant can import and reuse the voice pipeline directly.

```bash
python3.11 -m venv ~/.rocky_say/venv
source ~/.rocky_say/venv/bin/activate
```

Install the voice stack. Use the community `coqui-tts` fork, because the original `TTS` package is unmaintained and limited to Python versions below 3.12:

```bash
pip install coqui-tts 'transformers==4.44.0' 'torch==2.5.1' 'torchaudio==2.5.1'
```

### Step 3: Get the project

```bash
git clone https://github.com/<your-username>/Rocky_PHM_Jimmy.git
cd Rocky_PHM_Jimmy
```

> **Note:** `rocky_say.py` must be in the same folder as `rocky_assistant.py`. The assistant imports from it.

### Step 4: Install the assistant's dependencies

With the virtual environment active:

```bash
pip install -r requirements.txt
pip install "setuptools<82"
```

| Package | Purpose |
|---|---|
| `vosk` | Offline wake-word listening |
| `sounddevice` | Microphone input |
| `numpy` | Audio arrays |
| `webrtcvad` | Detects when you start and stop speaking |
| `librosa` | Pitch and energy analysis for tone detection |
| `faster-whisper` | Local speech-to-text |
| `requests` | Communicates with the Ollama API |
| `vaderSentiment` | Text sentiment for tone detection |
| `ddgs` | Free web search |

> **Why `setuptools<82`?** `webrtcvad` still imports `pkg_resources`, which was removed in setuptools 82. Pinning below 82 resolves `ModuleNotFoundError: No module named 'pkg_resources'`. If `webrtcvad` fails to build, install compilers first: `xcode-select --install` (macOS) or `sudo apt install build-essential python3-dev` (Linux).

### Step 5: Download the voice reference

```bash
mkdir -p ~/.rocky_say
curl -L -o ~/.rocky_say/rocky_training_audio_scrubbed.wav \
  https://pedramamini.com/dropbox/rocky_training_audio_scrubbed.wav
```

This roughly 22 MB clip is the reference audio that the cloning models imitate. Verify that it exists and is not empty:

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

### Step 7: Set up Ollama

Start the server if it is not already running:

```bash
ollama serve &              # or: brew services start ollama
```

> If you see `bind: address already in use`, Ollama is already running. Do not start a second instance.

Pull a model. The download must complete fully (about 4.9 GB for `llama3.1`):

```bash
ollama pull llama3.1
ollama list
```

The `NAME` column must match `OLLAMA_MODEL` in `config.py` exactly.

| Model | Size | Notes |
|---|---|---|
| `llama3.1` | ~4.9 GB | Default. Good all-rounder, supports tool calling (web search). |
| `llama3.2` | ~2 GB | Lighter option for low-RAM machines. Confirm tool-calling support if you want search. |
| `qwen2.5:7b-instruct` | ~4.7 GB | Often stronger at reasoning and subtext. Supports tool calling. |

### Step 8: Grant microphone permission

- **macOS:** System Settings, Privacy & Security, Microphone. Allow your terminal application.
- **Linux:** Ensure your user is in the `audio` group and that PulseAudio or PipeWire exposes an input device.

### Step 9: Run a voice test

Before launching the full assistant, confirm that the voice works on its own. The first run downloads the model, so allow a few minutes and do not interrupt it.

```bash
python3 rocky_say.py -m xtts "Hello friend. This is test of Rocky voice."
```

If you hear audio, setup is complete.

---

## Running the Assistant

Use up to three terminals, each with the virtual environment activated (`source ~/.rocky_say/venv/bin/activate`).

| Terminal | Command | Notes |
|---|---|---|
| A | `ollama serve` | Skip if Ollama already runs as a service or app |
| B | `python3 rocky_say.py --server start` | Loads XTTS once for fast replies. Leave running. |
| C | `python3 rocky_assistant.py` | The assistant |

Expected startup output:

```
Rocky assistant ready (brain: llama3.1 via Ollama).
Say "Hey Rocky" to begin. Ctrl+C to quit.
```

To stop everything:

```bash
# Ctrl+C in the assistant terminal, then:
python3 rocky_say.py --server stop
```

### Using `rocky_say` on its own

The original voice tool also works as a command-line utility:

```bash
python3 rocky_say.py "Hello, how are you doing today?"       # transform and speak
python3 rocky_say.py -s 1.0 "Slower, normal speed"           # speed control
python3 rocky_say.py --raw "Speak exactly this, no transform"
python3 rocky_say.py --transform-only "Just show Rocky-speak"
python3 rocky_say.py -o out.wav "Save audio to a file"
python3 rocky_say.py -m xtts "Select a voice model"          # yourtts | xtts | rvc | openvoice
echo "some text" | python3 rocky_say.py                      # pipe text in
python3 rocky_say.py --server start|stop|status              # persistent XTTS server
```

---

## Configuration Reference

All tunable settings are in `config.py`.

### Language model (Ollama)

| Setting | Default | Description |
|---|---|---|
| `OLLAMA_HOST` | `http://localhost:11434` | Address where Ollama listens |
| `OLLAMA_MODEL` | `llama3.1` | Chat model. Must exactly match `ollama list`. |

### Wake word

| Setting | Default | Description |
|---|---|---|
| `VOSK_MODEL_PATH` | `~/.rocky_assistant/vosk-model-small-en-us-0.15` | Location of the Vosk model |
| `WAKE_PHRASE_VARIANTS` | `"hey rocky"`, `"hey rocki"`, `"a rocky"`, ... | Phrases that trigger Rocky. Add what Vosk actually hears when you speak. |

### Speech-to-text

| Setting | Default | Description |
|---|---|---|
| `WHISPER_MODEL_SIZE` | `small.en` | `base.en` is faster; `medium.en` is more accurate but slower on CPU |

### Audio

| Setting | Default | Description |
|---|---|---|
| `SAMPLE_RATE` | `16000` | Microphone sample rate (keep at 16 kHz for VAD and Vosk) |
| `SILENCE_TIMEOUT` | `1.2` | Seconds of silence that end your turn. Increase if you are cut off. |
| `MAX_RECORD_SECONDS` | `20` | Hard cap on a single turn |

### Voice

| Setting | Default | Description |
|---|---|---|
| `TTS_MODEL` | `xtts` | `yourtts`, `xtts`, or `rvc` (see [Voice Models](#voice-models)) |
| `TTS_SPEED` | `1.3` | Playback speed multiplier. `1.0` is natural; higher is faster. |
| `APPLY_ROCKY_TEXT_TRANSFORM` | `True` | Enforces dialect rules on top of the LLM's reply |

### Memory

| Setting | Default | Description |
|---|---|---|
| `CONTEXT_TURNS` | `12` | Number of past user and Rocky turn-pairs sent to the model each time |

---

## Voice Models

All models clone Rocky from the reference audio in `~/.rocky_say/`. Select one with `TTS_MODEL` in `config.py`, or with `-m` on the command line.

| Model | Speed | Fidelity | Notes |
|---|---|---|---|
| `xtts` (default) | Fast with server, slow without | High | XTTS v2 zero-shot cloning. Best balance. Run the persistent server for roughly 3 s generation instead of 20 s or more. |
| `yourtts` | Moderate | Lower | Light, but has no persistent server (it reloads the model on every call), and identity matching is weaker. It can produce a generic or accented voice. |
| `rvc` | Slower | Highest | XTTS output converted through a dedicated RVC model trained on Rocky's voice. Best match, but heavier setup. |
| `openvoice` | Slowest | Medium | OpenVoice v2 tone-color transfer. Command-line only. |

### Checking for an RVC setup

```bash
ls -la ~/.rocky_say/rocky_voice.pth
ls -la ~/Downloads/hail_mary_audio/rvc
ls -la ~/Downloads/hail_mary_audio/.venv-rvc
```

- If all three exist, set `TTS_MODEL = "rvc"` in `config.py`.
- If any are missing, stay on `xtts`. RVC requires its own repository and a Python 3.10 environment at those exact paths, and is an optional advanced upgrade.

The RVC model file is available from the original `rocky_say` author at `https://pedramamini.com/dropbox/rocky_voice.pth` (about 55 MB).

### Improving speed

1. Use `TTS_MODEL = "xtts"` and run `python3 rocky_say.py --server start`.
2. Raise `TTS_SPEED` (try `1.3` to `1.5`).
3. Use a smaller Whisper model (`base.en`) or a smaller LLM (`llama3.2`).

---

## Customizing the Persona

Rocky's personality is a single plain-text system prompt in `persona.py` (`ROCKY_SYSTEM_PROMPT`). It is organized into sections:

| Section | Controls |
|---|---|
| `WHO YOU ARE` | Core character: engineer and chemist from Erid, loyal, curious, literal, safety-minded |
| `HOW YOU SPEAK` | Dialect rules (no articles, `, question?`, word-tripling) |
| `HOW YOU HANDLE FEELINGS` | Reflect-then-respond behavior, noticing mood shifts, using the tone hint |
| `WHAT YOU KNOW AND WHAT YOU DON'T` | Honesty rule: he does not bluff about things he cannot know |
| `WHEN YOU SEARCH` | When to use web search and how to describe results |
| `STYLE EXAMPLES` | Few-shot examples that anchor the voice |

Common adjustments include making him more playful or more protective, changing reply length, or adding background about yourself so he can refer to it.

---

## Tone Detection

Each time you speak, `tone.py` builds a short hint that is attached to your message before it reaches Rocky:

```
[detected tone: negative wording, quiet, low-energy voice]
I don't know what to do this weekend...
```

The hint combines two signals:

1. **Text sentiment:** VADER classifies your wording as positive, neutral, or negative.
2. **Voice prosody:** librosa pitch tracking and loudness label your voice as animated, moderate, flat/steady, or quiet/low-energy.

Rocky is instructed to use the hint to calibrate warmth and pace, but to trust your actual words if the two disagree.

> **Note:** This is a rough heuristic, not a clinical tool. It will sometimes be wrong. Its purpose is to make replies feel more attuned, nothing more.

---

## Live Web Search

`search.py` gives the model a `web_search` tool, using the free, keyless `ddgs` package (the successor to `duckduckgo-search`).

How it works:

1. You ask something that requires current information, such as the weather or recent news.
2. The model decides it needs fresh data and calls `web_search`.
3. The terminal prints `(Rocky is searching: ...)`.
4. Results are returned, and Rocky summarizes them in his own voice rather than reading raw text.
5. Up to three tool calls can be chained per turn (`MAX_TOOL_HOPS` in `rocky_assistant.py`).

Notes:

- The model must support Ollama tool calling (`llama3.1` and `qwen2.5` do).
- DuckDuckGo may rate-limit rapid repeated searches. Empty results usually resolve after a few seconds.
- If replies are cut off or confused during long, search-heavy conversations, increase Ollama's context window: `OLLAMA_CONTEXT_LENGTH=8192 ollama serve`.

---

## Usage Tips

- **Continue after the wake phrase.** Recording begins immediately after "Hey Rocky." A long pause can end your turn early, leaving only the greeting. Speak naturally, for example "Hey Rocky, what should I do this weekend?"
- **Speak in complete thoughts.** Pauses longer than `SILENCE_TIMEOUT` end your turn.
- **Use a quiet room.** Background noise affects the wake word, VAD, and Whisper.
- **Provide context.** Rocky tracks details across the conversation.
- **Correct misunderstandings.** He is designed to ask for clarification when confused.

---

## Troubleshooting

Each issue below was encountered during real setup and has a verified fix.

### `ModuleNotFoundError: No module named 'pkg_resources'`

`webrtcvad` requires `pkg_resources`, which was removed in setuptools 82. Installing `setuptools` again has no effect if a newer version is already present.

```bash
pip install "setuptools<82"
```

### `404 Client Error: Not Found for url: http://localhost:11434/api/chat`

Ollama is running, but the model is not pulled or the name does not match.

```bash
ollama list                 # does your model appear?
ollama pull llama3.1        # pull it if not, and let it finish
```

Confirm that `OLLAMA_MODEL` in `config.py` matches the `NAME` column exactly. To test outside the assistant:

```bash
curl http://localhost:11434/api/chat -d '{"model":"llama3.1","messages":[{"role":"user","content":"hi"}],"stream":false}'
```

### `Error: listen tcp 127.0.0.1:11434: bind: address already in use`

Ollama is already running. Skip `ollama serve` and continue.

### `(TTS generation failed, skipping playback)`

The assistant can generate replies but cannot synthesize speech. To see the real error, run TTS directly:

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

> **Tip:** Modify `generate_yourtts()` in `rocky_say.py` to print the subprocess's `stderr` on failure so errors are never silent.

### `ValueError: [!] Model file not found in the output path`

An earlier model download was interrupted and left an incomplete cache folder. Coqui detects the folder, assumes the download is complete, and skips re-downloading. Delete the broken cache and retry:

```bash
# macOS
rm -rf ~/Library/Application\ Support/tts/tts_models--multilingual--multi-dataset--your_tts
rm -rf ~/Library/Application\ Support/tts/tts_models--multilingual--multi-dataset--xtts_v2   # if XTTS is the affected model

# Linux
rm -rf ~/.local/share/tts/tts_models--multilingual--multi-dataset--your_tts
```

Re-run the voice test and allow the download to finish.

### The voice sounds like a different person or has an unexpected accent

`yourtts` is a multilingual zero-shot model with weaker identity matching, so it can produce a generic or accented voice.

1. Switch to `TTS_MODEL = "xtts"` and start the server.
2. For the closest match, set up RVC and use `TTS_MODEL = "rvc"`.
3. Confirm that the reference file is complete and not truncated.

### Random phrases such as "Thanks for watching!" appear as the transcript

This is a known Whisper behavior. Whisper was trained on large amounts of video captions and can invent stock phrases when given silence or faint noise, which means the recorder captured near-silence. Speak closer to the microphone, reduce background noise, and consider filtering out mostly silent clips before they reach Whisper.

### `(couldn't transcribe that, try again)`

The recording was empty or too quiet. Check microphone permission and input device, speak a little louder, or raise `SILENCE_TIMEOUT`.

### The wake word never triggers, or triggers on nothing

Vosk's small model sometimes mishears "Hey Rocky." To see what it actually hears, temporarily add `print(text)` inside `_matches()` in `wake_word.py`, then add those spellings to `WAKE_PHRASE_VARIANTS`.

### The transcript is only "Hey Rocky"

You paused after the wake phrase and your turn ended. Continue speaking immediately after the wake phrase, or raise `SILENCE_TIMEOUT` to about 1.8.

### `webrtcvad` fails to install or build

```bash
xcode-select --install                                 # macOS
sudo apt install build-essential python3-dev           # Linux
pip install webrtcvad
pip install "setuptools<82"
```

### Replies are slow

A fully local pipeline has real latency (transcribe, think, synthesize). To reduce it:

- Run the persistent XTTS server (`python3 rocky_say.py --server start`).
- Use `TTS_MODEL = "xtts"` rather than `yourtts`.
- Use `WHISPER_MODEL_SIZE = "base.en"`.
- Use a smaller LLM such as `llama3.2`.
- Raise `TTS_SPEED`.

### Web search returns nothing

DuckDuckGo may be rate-limiting. Wait a few seconds and try again. Confirm that `pip install ddgs` succeeded in the same virtual environment.

### Rocky's dialect drifts or sounds too standard

Keep `APPLY_ROCKY_TEXT_TRANSFORM = True`, and strengthen the `HOW YOU SPEAK` and `STYLE EXAMPLES` sections in `persona.py`.

---

## Limitations

- **Not the film's Rocky.** The voice is a zero-shot or converted clone and will not be identical. The personality is a prompt running on a local 8B-class model, not a script.
- **Tone detection is heuristic.** It is a nudge, not true understanding.
- **Knowledge is bounded.** Rocky knows what his local model learned plus what web search returns. Small local models can be wrong or shallow.
- **Latency.** Expect a few seconds per turn on a laptop.
- **Whisper can hallucinate** on silence or noise.
- **Dialect rules are rule-based.** The transform is deterministic and can occasionally produce awkward phrasing.
- **Platform coverage.** Tested mainly on macOS with Apple Silicon. Other platforms may need small adjustments.

---

## Privacy

- Microphone audio is processed locally (Vosk, faster-whisper, librosa).
- The LLM runs locally through Ollama. Conversations are not sent to any AI cloud service.
- Voice generation runs locally.
- The only outbound traffic during chat is web search queries to DuckDuckGo. One-time model downloads also use the network.
- The project does not log conversations to disk. Temporary audio files are deleted after use.

---

## Roadmap

- [ ] Silence/energy gate before Whisper to prevent hallucinated transcripts
- [ ] Streaming LLM output with sentence-by-sentence speech for lower latency
- [ ] Barge-in: interrupt Rocky mid-sentence
- [ ] Long-term memory of facts about the user across sessions
- [ ] Learned emotion classifier in place of heuristics
- [ ] Custom-trained "Hey Rocky" wake word
- [ ] One-command installer script
- [ ] Linux and Windows support improvements
- [ ] Optional local web UI or menu-bar app

Suggestions and pull requests are welcome.

---

## Credits and Acknowledgements

- **Andy Weir**, author of *Project Hail Mary*, for creating Rocky and the story that inspired this project.
- **The `rocky_say` voice-cloning pipeline** (voice extraction, reference audio, text-to-Rocky-speak transform, and TTS wrappers), originally published by **Pedram Amini** through his blog and gist. This repository builds the conversational assistant on top of that work and includes a copy of `rocky_say.py` for convenience. Please credit and support the original.
- [Coqui TTS (`coqui-tts`)](https://github.com/idiap/coqui-ai-TTS): XTTS v2 and YourTTS
- [Ollama](https://ollama.com) and Meta's Llama models: the local language model
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) and OpenAI Whisper: speech-to-text
- [Vosk](https://alphacephei.com/vosk/): offline wake-word recognition
- [py-webrtcvad](https://github.com/wiseman/py-webrtcvad): voice activity detection
- [librosa](https://librosa.org) and [VADER](https://github.com/cjhutto/vaderSentiment): tone analysis
- [ddgs](https://pypi.org/project/ddgs/): keyless web search
- RVC and OpenVoice projects: optional voice conversion backends

---

## Legal Notice and License

### Fan project disclaimer

Rocky_PHM_Jimmy is an unofficial, non-commercial fan project. It is not affiliated with, endorsed by, or sponsored by Andy Weir, the publishers of *Project Hail Mary*, the film's studio or production company, or the actors involved. *Project Hail Mary*, the character Rocky, and related names are the property of their respective owners.

### Voice and character: personal use only

- Rocky's voice design and the film's audio are the intellectual property of the film's production company.
- XTTS v2 is released under Coqui's non-commercial CPML license.
- This project is therefore for **personal, non-commercial use only**. Do not sell it, monetize it, or ship it in a product. Do not use the cloned voice to impersonate anyone or to mislead people.

### License for original code

The original code in this repository (the assistant loop, persona, wake-word, recorder, tone and search modules, configuration, and documentation) is:

**Copyright (c) 2026 Prashant ("Jimmy").**

It is released under the **MIT License**, subject to the notice above. Third-party components, including `rocky_say.py`, the voice reference audio, RVC models, Coqui models, and all dependencies, retain their own licenses and terms, and the voice and character restrictions above apply to any combined use.

<details>
<summary>Full MIT License text (original code)</summary>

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

**Made by Prashant ("Jimmy")**

If this project was useful, consider giving the repository a star.

</div>
