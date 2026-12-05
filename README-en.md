# Multivozes BR Engine 🇧🇷

<p align="center">
  <a href="https://samucamg.github.io/multivozes_br_engine/"><img src="assets/brand/hero.webp" alt="MultiVozes BR Engine — turn text into audio" width="820"></a>
</p>

<p align="center">
  <a href="README.md">🇧🇷 Leia em português</a> · <a href="https://samucamg.github.io/multivozes_br_engine/">Project preview</a>
</p>

<p align="center">
  <a href="https://github.com/samucamg/multivozes_br_engine"><img alt="GitHub stars" src="https://img.shields.io/github/stars/samucamg/multivozes_br_engine?style=for-the-badge"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/License-MIT-5a7?style=for-the-badge"></a>
  <a href="https://www.python.org/"><img alt="Python 3.10–3.13" src="https://img.shields.io/badge/Python-3.10--3.13-3776AB?style=for-the-badge&logo=python&logoColor=white"></a>
  <a href="https://github.com/rany2/edge-tts"><img alt="Microsoft Edge TTS" src="https://img.shields.io/badge/TTS-Microsoft%20Edge-0078D4?style=for-the-badge&logo=microsoftedge&logoColor=white"></a>
</p>

<p align="center"><strong>OpenAI-compatible text-to-speech API running on your computer or server.</strong></p>

<p align="center">
  <a href="https://samucamg.github.io/multivozes_br_engine/">Open the interactive preview</a> ·
  <a href="https://github.com/samucamg/multivozes_br_engine">Browse code and docs</a>
</p>

<p align="center">
  <a href="assets/sims/requisicao-tts.svg"><img src="assets/sims/requisicao-tts.svg" alt="TTS request visual" width="31%"></a>
  <a href="assets/sims/vozes-brasileiras.svg"><img src="assets/sims/vozes-brasileiras.svg" alt="Brazilian voices" width="31%"></a>
  <a href="assets/sims/texto-em-audio.svg"><img src="assets/sims/texto-em-audio.svg" alt="Text converted to audio" width="31%"></a>
</p>

<p align="center"><a href="assets/brand/detail.webp"><img src="assets/brand/detail.webp" alt="MultiVozes BR Engine project artwork" width="700"></a></p>

<p align="center">Created by Samuel de Sousa Santos · See also <a href="https://github.com/samucamg/chat-bridge-overdrive">chat-bridge-overdrive</a> and <a href="https://github.com/samucamg/gemini-chat-overdrive">gemini-chat-overdrive</a>.</p>

---

## 🇺🇸 English

Turns text into speech (MP3, WAV, Opus...) on **your own computer or server**, using the same endpoint as OpenAI (`/v1/audio/speech`). Works with **n8n**, the [MultiVozes panel](https://multivozes.com/) and any program that talks to the OpenAI speech API. Created by **Samuel de Sousa Santos**, based on [travisvn/openai-edge-tts](https://github.com/travisvn/openai-edge-tts). Voices come from Microsoft Edge's free service through the [edge-tts](https://github.com/rany2/edge-tts) library: no OpenAI account or credit card needed.

> ⚠️ The Edge service is external and Microsoft may change its rules (it has happened: **403** errors). If it stops working, see [Troubleshooting](#troubleshooting).

## 4-step install (recommended: Docker)

**1. Install Docker.** Windows/macOS: [Docker Desktop](https://www.docker.com/products/docker-desktop/). Linux: Docker Engine with Compose.

**2. Get the project.** With Git: `git clone https://github.com/samucamg/multivozes_br_engine.git`. Without Git: green **Code → Download ZIP** button on GitHub, then extract.

**3. Create your password (API key).** Open a terminal **inside the project folder**.

| System | Command |
| --- | --- |
| Windows (PowerShell) | `Copy-Item .env.example .env` |
| Linux / macOS | `cp .env.example .env` |

Open `.env` in a text editor and type a long password after `API_KEY=`, without including the value in this README. You will send it with every request. *(If you have Python, `python scripts/setup.py --configure-only` does this for you with a random password.)*

**4. Start it.**

```sh
docker compose up -d --build
```

The first run takes a few minutes. Done: the service is at `http://localhost:5050`. Stop with `docker compose down`; view logs with `docker compose logs -f --tail=100`.

## Install without Docker (Windows, Linux, macOS)

Needs **Python 3.10–3.13** (3.12 recommended) and, for formats other than MP3, **FFmpeg** (Windows: `winget install Gyan.FFmpeg`; Ubuntu/Debian: `sudo apt install ffmpeg`; macOS: `brew install ffmpeg`).

```sh
git clone https://github.com/samucamg/multivozes_br_engine.git
cd multivozes_br_engine
python scripts/setup.py
```

(Use `python3` on Linux/macOS; on Windows try `py -3.12` if `python` fails.) The installer creates the environment, installs everything and writes `.env` with a random password. To start:

| System | Command |
| --- | --- |
| Windows (PowerShell) | `.\.venv\Scripts\python.exe main.py` |
| Linux / macOS | `.venv/bin/python main.py` |

Keep the window open while using it. For safety the service only accepts connections from **this computer**. If another device on your network needs it, set `HOST=0.0.0.0` in `.env` and protect it with a firewall/HTTPS. Linux autostart: [BEGINNERS_GUIDE.md](BEGINNERS_GUIDE.md).

## Testing with curl

Set `MULTIVOZES_API_KEY` in your terminal to the same value as `API_KEY` in your `.env`, without publishing that value. The examples below use Bash (Linux/macOS/Git Bash); on Windows 10/11 use `curl.exe` and see the [PowerShell example](#on-windows-powershell) below.

**1. Is it running?** (no password needed)

```sh
curl http://localhost:5050/health
# {"status":"ok"}
```

**2. Generate a simple MP3** (`hello.mp3` is created in the current folder):

```sh
curl http://localhost:5050/v1/audio/speech \
  -H "Authorization: Bearer ${MULTIVOZES_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"input": "Hello! My voice service is working."}' \
  --output hello.mp3
```

**3. Choose voice, speed and format:**

```sh
curl http://localhost:5050/v1/audio/speech \
  -H "Authorization: Bearer ${MULTIVOZES_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"input": "Good morning, how are you?", "voice": "coral", "speed": 1.15, "response_format": "wav"}' \
  --output morning.wav
```

**4. Mixed Portuguese and English text** (multilingual voices read both):

```sh
curl http://localhost:5050/v1/audio/speech \
  -H "Authorization: Bearer ${MULTIVOZES_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"input": "Hoje vamos aprender a palavra \"beautiful\" em inglês.", "voice": "pt-BR-ThalitaMultilingualNeural"}' \
  --output mixed.mp3
```

**5. List available voices** (multilingual only; drop `multilingual=true` for all; `locale=en-US` filters by language):

```sh
curl "http://localhost:5050/v1/audio/voices?multilingual=true" -H "Authorization: Bearer ${MULTIVOZES_API_KEY}"
```

#### On Windows (PowerShell)

```powershell
$h = @{ Authorization = "Bearer $env:MULTIVOZES_API_KEY" }
$body = '{"input": "Hello! My voice service is working.", "voice": "coral"}'
Invoke-WebRequest -Uri http://localhost:5050/v1/audio/speech -Method Post -Headers $h `
  -ContentType "application/json; charset=utf-8" -Body ([Text.Encoding]::UTF8.GetBytes($body)) -OutFile hello.mp3
```

You can also test in the browser at [http://localhost:5050/docs](http://localhost:5050/docs) (**Authorize** button, then **Try it out**).

> `/health` only proves the program is running. **Only generating audio proves the connection to Edge works.**

### What you can send

| Field | Required | Values |
| --- | --- | --- |
| `input` | yes | Text, up to 10,000 characters. Emojis and Markdown are stripped before speaking |
| `voice` | no | An alias (table below) or an Edge name such as `en-US-AvaMultilingualNeural`. Default: `pt-BR-ThalitaMultilingualNeural` |
| `response_format` | no | `mp3` (default), `wav`, `opus`, `aac`, `flac`, `pcm`. Everything but MP3 needs FFmpeg (included in Docker) |
| `speed` | no | `0.25` to `2.0` (1.0 = normal) |
| `model` | no | Ignored (accepts `tts-1`, `tts-1-hd` or any name); kept for compatibility only |

### Voice aliases (OpenAI-compatible)

All map to multilingual voices, which read Portuguese and English well. Edit `voices.json` to change them (restart afterwards). Gender and profile are approximations; listen before relying on them.

| Alias | Voice | Alias | Voice |
| --- | --- | --- | --- |
| `alloy` | Thalita (pt-BR, F) | `onyx` | Rémy (fr-FR, M) |
| `ash` | Andrew (en-US, M) | `nova` | Seraphina (de-DE, F) |
| `ballad` | Brian (en-US, M) | `sage` | Vivienne (fr-FR, F) |
| `cedar` | William (en-AU, M) | `shimmer` | Emma (en-US, F) |
| `coral` | Ava (en-US, F) | `marin` | Emma (en-US, F) |
| `echo` | Giuseppe (it-IT, M) | `verse` | Hyunsu (ko-KR, M) |
| `fable` | Giuseppe (it-IT, M) | | |

Full list and details: [VOICES.md](VOICES.md).

## Using it with n8n and other tools

In any tool that asks for OpenAI settings: **Base URL** `http://localhost:5050/v1`, **key** = your `API_KEY`, **model** `tts-1`, **voice** an alias. If n8n runs in Docker, `localhost` means n8n itself: use the service name or an HTTPS address. Details: [N8N-INTEGRATION.md](N8N-INTEGRATION.md) and [API_USAGE_GUIDE.md](API_USAGE_GUIDE.md) (includes Python).

## Internet access (optional)

By default only your computer can reach it (`127.0.0.1`). To use it remotely, put an HTTPS proxy (Nginx, Caddy...) or a **Cloudflare Tunnel** in front. Never leave the port open without a password. The bundled Cloudflare Worker is optional. Step by step: [DEPLOY.md](DEPLOY.md).

## Settings (`.env` file)

| Variable | Purpose | Default |
| --- | --- | --- |
| `API_KEY` | Your password; required | (you set it) |
| `PORT` | Port | `5050` |
| `HOST` | Who can connect (non-Docker) | `127.0.0.1` |
| `DEFAULT_VOICE` / `DEFAULT_RESPONSE_FORMAT` / `DEFAULT_SPEED` | Defaults when a request omits them | Thalita / `mp3` / `1.0` |
| `REMOVE_FILTER` | `True` disables emoji/Markdown cleaning | `False` |
| `MAX_INPUT_CHARS`, `TTS_TIMEOUT_SECONDS`, `MAX_CONCURRENT_TTS` | Text, time and simultaneous-request limits | 10000 / 90 / 4 |
| `PROXY` | **Outgoing** proxy to Microsoft, if your network needs one | empty |

All options are commented in [.env.example](.env.example). Never publish your `.env`.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `401` | Wrong or missing password. Send `Authorization: Bearer ${MULTIVOZES_API_KEY}` using the variable set in your terminal |
| `502` when generating audio | Edge refused or the connection failed (a service **403** = outdated library). Update the project (`git pull`) and rebuild (`docker compose up -d --build`) or run `python scripts/setup.py` |
| `503` | Empty `API_KEY` on the server, or too many simultaneous requests; retry |
| `504` | Took too long; use shorter text or raise `TTS_TIMEOUT_SECONDS` |
| `400` | Invalid request (empty text, bad voice/format/speed). The response says why |
| Non-MP3 format fails | FFmpeg missing (outside Docker) |
| Port in use | Change `PORT` in `.env` |
| `docker compose` complains about API_KEY | Fill in `API_KEY` in `.env` |

More help: [Issues](https://github.com/samucamg/multivozes_br_engine/issues).

## Update

Keep a copy of your `.env` and `voices.json`, then: `git pull` and `docker compose up -d --build` (or `python scripts/setup.py` without Docker). History: [CHANGELOG.md](CHANGELOG.md).

License [MIT](LICENSE).
