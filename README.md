# Multivozes BR Engine 🇧🇷

<p align="center">
  <a href="https://samucamg.github.io/multivozes_br_engine/"><img src="assets/brand/hero.webp" alt="MultiVozes BR Engine — texto em áudio" width="820"></a>
</p>

<p align="center">
  <a href="README-en.md">🇺🇸 Read in English</a> · <a href="https://samucamg.github.io/multivozes_br_engine/">Prévia do projeto</a>
</p>

<p align="center">
  <a href="https://github.com/samucamg/multivozes_br_engine"><img alt="GitHub stars" src="https://img.shields.io/github/stars/samucamg/multivozes_br_engine?style=for-the-badge"></a>
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-5a7?style=for-the-badge"></a>
  <a href="https://www.python.org/"><img alt="Python 3.10–3.13" src="https://img.shields.io/badge/Python-3.10--3.13-3776AB?style=for-the-badge&logo=python&logoColor=white"></a>
  <a href="https://github.com/rany2/edge-tts"><img alt="Microsoft Edge TTS" src="https://img.shields.io/badge/TTS-Microsoft%20Edge-0078D4?style=for-the-badge&logo=microsoftedge&logoColor=white"></a>
</p>

<p align="center"><strong>Texto para fala com API compatível com OpenAI, rodando no seu computador ou servidor.</strong></p>

<p align="center">
  <a href="https://samucamg.github.io/multivozes_br_engine/">Abrir a prévia interativa</a> ·
  <a href="https://github.com/samucamg/multivozes_br_engine">Ver código e documentação</a>
</p>

<p align="center">
  <a href="assets/sims/requisicao-tts.svg"><img src="assets/sims/requisicao-tts.svg" alt="Exemplo visual de requisição TTS" width="31%"></a>
  <a href="assets/sims/vozes-brasileiras.svg"><img src="assets/sims/vozes-brasileiras.svg" alt="Vozes brasileiras" width="31%"></a>
  <a href="assets/sims/texto-em-audio.svg"><img src="assets/sims/texto-em-audio.svg" alt="Texto convertido em áudio" width="31%"></a>
</p>

<p align="center"><a href="assets/brand/detail.webp"><img src="assets/brand/detail.webp" alt="Arte do projeto MultiVozes BR Engine" width="700"></a></p>

<p align="center">Criado por Samuel de Sousa Santos · Veja também <a href="https://github.com/samucamg/chat-bridge-overdrive">chat-bridge-overdrive</a> e <a href="https://github.com/samucamg/gemini-chat-overdrive">gemini-chat-overdrive</a>.</p>

---

## 🇧🇷 Português

Transforma texto em voz (MP3, WAV, Opus...) no **seu próprio computador ou servidor**, com a mesma "porta de entrada" da OpenAI (`/v1/audio/speech`). Funciona com **n8n**, com o [Painel MultiVozes](https://multivozes.com/) e com qualquer programa que fale com a API de voz da OpenAI. Feito por **Samuel de Sousa Santos**, baseado em [travisvn/openai-edge-tts](https://github.com/travisvn/openai-edge-tts). A voz vem do serviço gratuito do Microsoft Edge através da biblioteca [edge-tts](https://github.com/rany2/edge-tts); não precisa de conta OpenAI nem de cartão.

> ⚠️ O serviço do Edge é externo e a Microsoft pode mudar as regras (já aconteceu: erro **403**). Se parar de funcionar, veja [Problemas comuns](#problemas-comuns).

## Instalação em 4 passos (recomendado: Docker)

**1. Instale o Docker.** Windows/macOS: [Docker Desktop](https://www.docker.com/products/docker-desktop/). Linux: Docker Engine com Compose.

**2. Baixe o projeto.** Com Git: `git clone https://github.com/samucamg/multivozes_br_engine.git`. Sem Git: botão verde **Code → Download ZIP** no GitHub e extraia a pasta.

**3. Crie sua senha (chave de API).** Abra um terminal **dentro da pasta** do projeto.

| Sistema | Comando |
| --- | --- |
| Windows (PowerShell) | `Copy-Item .env.example .env` |
| Linux / macOS | `cp .env.example .env` |

Abra o arquivo `.env` no Bloco de Notas e escreva uma senha longa depois de `API_KEY=`, sem incluir o valor no README. Você usará essa senha nos pedidos. *(Se você tem Python, `python scripts/setup.py --configure-only` faz isso sozinho e gera uma senha aleatória.)*

**4. Ligue o serviço.**

```sh
docker compose up -d --build
```

A primeira vez demora alguns minutos. Pronto: o serviço está em `http://localhost:5050`. Para desligar: `docker compose down`. Para ver mensagens: `docker compose logs -f --tail=100`.

## Instalação sem Docker (Windows, Linux, macOS)

Precisa de **Python 3.10 a 3.13** (recomendado 3.12) e, para formatos diferentes de MP3, do **FFmpeg** (Windows: `winget install Gyan.FFmpeg`; Ubuntu/Debian: `sudo apt install ffmpeg`; macOS: `brew install ffmpeg`).

```sh
git clone https://github.com/samucamg/multivozes_br_engine.git
cd multivozes_br_engine
python scripts/setup.py
```

(No Linux/macOS use `python3`. No Windows, se `python` não funcionar, tente `py -3.12`.) O instalador cria o ambiente, instala tudo e gera o `.env` com uma senha aleatória. Depois, para ligar:

| Sistema | Comando |
| --- | --- |
| Windows (PowerShell) | `.\.venv\Scripts\python.exe main.py` |
| Linux / macOS | `.venv/bin/python main.py` |

Deixe a janela aberta enquanto usa. Por segurança o serviço só aceita acessos **deste computador**. Se outro aparelho da rede precisar usar, coloque `HOST=0.0.0.0` no `.env` e proteja com firewall/HTTPS. Início automático no Linux: [BEGINNERS_GUIDE.md](BEGINNERS_GUIDE.md).

## Testando com curl

Defina `MULTIVOZES_API_KEY` no terminal com o mesmo valor de `API_KEY` do seu `.env`, sem publicar esse valor. Os exemplos abaixo usam Bash (Linux/macOS/Git Bash); no Windows 10/11 use `curl.exe` e, no PowerShell, siga o [exemplo logo depois](#no-windows-powershell).

**1. O serviço está ligado?** (não precisa de senha)

```sh
curl http://localhost:5050/health
# {"status":"ok"}
```

**2. Gerar um MP3 simples** (o arquivo `ola.mp3` aparece na pasta atual):

```sh
curl http://localhost:5050/v1/audio/speech \
  -H "Authorization: Bearer ${MULTIVOZES_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"input": "Olá! Meu serviço de voz está funcionando."}' \
  --output ola.mp3
```

**3. Escolher voz, velocidade e formato:**

```sh
curl http://localhost:5050/v1/audio/speech \
  -H "Authorization: Bearer ${MULTIVOZES_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"input": "Bom dia, tudo bem?", "voice": "alloy", "speed": 1.15, "response_format": "wav"}' \
  --output bomdia.wav
```

**4. Texto misturando português e inglês** (as vozes multilíngues leem os dois):

```sh
curl http://localhost:5050/v1/audio/speech \
  -H "Authorization: Bearer ${MULTIVOZES_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"input": "Hoje vamos aprender a palavra \"beautiful\" em inglês.", "voice": "pt-BR-ThalitaMultilingualNeural"}' \
  --output misto.mp3
```

**5. Listar vozes disponíveis** (só as multilíngues; tire `multilingual=true` para ver todas; `locale=pt-BR` filtra por idioma):

```sh
curl "http://localhost:5050/v1/audio/voices?multilingual=true" -H "Authorization: Bearer ${MULTIVOZES_API_KEY}"
```

#### No Windows (PowerShell)

```powershell
$h = @{ Authorization = "Bearer $env:MULTIVOZES_API_KEY" }
$corpo = '{"input": "Olá! Meu serviço de voz está funcionando.", "voice": "alloy"}'
Invoke-WebRequest -Uri http://localhost:5050/v1/audio/speech -Method Post -Headers $h `
  -ContentType "application/json; charset=utf-8" -Body ([Text.Encoding]::UTF8.GetBytes($corpo)) -OutFile ola.mp3
```

Também dá para testar pelo navegador em [http://localhost:5050/docs](http://localhost:5050/docs) (botão **Authorize**, depois **Try it out**).

> `/health` só prova que o programa está ligado. **Só gerar um áudio prova que a conexão com o Edge funciona.**

### O que você pode enviar

| Campo | Obrigatório | Valores |
| --- | --- | --- |
| `input` | sim | Texto, até 10.000 caracteres. Emojis e Markdown são removidos antes de falar |
| `voice` | não | Apelido (tabela abaixo) ou nome do Edge, como `pt-BR-FranciscaNeural`. Padrão: `pt-BR-ThalitaMultilingualNeural` |
| `response_format` | não | `mp3` (padrão), `wav`, `opus`, `aac`, `flac`, `pcm`. Fora o MP3, precisam de FFmpeg (já vem no Docker) |
| `speed` | não | De `0.25` a `2.0` (1.0 = normal) |
| `model` | não | Ignorado (aceita `tts-1`, `tts-1-hd` ou qualquer nome); existe só por compatibilidade |

### Apelidos de voz (compatíveis com a OpenAI)

Todos usam vozes multilíngues, que leem bem português e inglês. Edite `voices.json` para trocar (reinicie depois). Gênero e perfil são aproximações; confira o som no seu caso.

| Apelido | Voz | Apelido | Voz |
| --- | --- | --- | --- |
| `alloy` | Thalita (pt-BR, F) | `onyx` | Rémy (fr-FR, M) |
| `ash` | Andrew (en-US, M) | `nova` | Seraphina (de-DE, F) |
| `ballad` | Brian (en-US, M) | `sage` | Vivienne (fr-FR, F) |
| `cedar` | William (en-AU, M) | `shimmer` | Emma (en-US, F) |
| `coral` | Ava (en-US, F) | `marin` | Emma (en-US, F) |
| `echo` | Giuseppe (it-IT, M) | `verse` | Hyunsu (ko-KR, M) |
| `fable` | Giuseppe (it-IT, M) | | |

Lista completa e detalhes: [VOICES.md](VOICES.md).

## Usando no n8n e em outros programas

Em qualquer programa que peça dados da OpenAI: **Base URL** `http://localhost:5050/v1`, **chave** = sua `API_KEY`, **modelo** `tts-1`, **voz** um apelido. Se o n8n roda em Docker, `localhost` é o próprio n8n: use o nome do serviço ou um endereço HTTPS. Detalhes: [N8N-INTEGRATION.md](N8N-INTEGRATION.md) e [API_USAGE_GUIDE.md](API_USAGE_GUIDE.md) (inclui Python).

## Acesso pela internet (opcional)

Por padrão só o seu computador acessa (`127.0.0.1`). Para usar de fora, coloque na frente um proxy HTTPS (Nginx, Caddy...) ou um **Cloudflare Tunnel**. Nunca deixe a porta aberta sem senha. O Cloudflare Worker incluído é opcional. Passo a passo: [DEPLOY.md](DEPLOY.md).

## Configuração (arquivo `.env`)

| Variável | Para que serve | Padrão |
| --- | --- | --- |
| `API_KEY` | Sua senha; obrigatória | (você define) |
| `PORT` | Porta | `5050` |
| `HOST` | Quem acessa (sem Docker) | `127.0.0.1` |
| `DEFAULT_VOICE` / `DEFAULT_RESPONSE_FORMAT` / `DEFAULT_SPEED` | Padrões quando o pedido não informa | Thalita / `mp3` / `1.0` |
| `REMOVE_FILTER` | `True` desliga a limpeza de emojis e Markdown | `False` |
| `MAX_INPUT_CHARS`, `TTS_TIMEOUT_SECONDS`, `MAX_CONCURRENT_TTS` | Limites de texto, tempo e pedidos simultâneos | 10000 / 90 / 4 |
| `PROXY` | Proxy de **saída** até a Microsoft, se sua rede exigir | vazio |

Todas as opções estão comentadas em [.env.example](.env.example). Nunca publique seu `.env`.

## Problemas comuns

| Sintoma | Causa e solução |
| --- | --- |
| `401` | Senha errada ou ausente. Use `Authorization: Bearer ${MULTIVOZES_API_KEY}` usando a variável definida no terminal |
| `502` ao gerar áudio | O Edge recusou ou a conexão falhou (erro **403** do serviço = biblioteca desatualizada). Atualize o projeto (`git pull`) e reconstrua (`docker compose up -d --build`) ou rode `python scripts/setup.py` |
| `503` | `API_KEY` vazia no servidor, ou muitos pedidos ao mesmo tempo; tente de novo |
| `504` | Demorou demais; texto menor ou aumente `TTS_TIMEOUT_SECONDS` |
| `400` | Pedido inválido (texto vazio, voz/formato/velocidade inválidos). A resposta diz o motivo |
| Formato ≠ MP3 falha | FFmpeg não instalado (fora do Docker) |
| Porta ocupada | Troque `PORT` no `.env` |
| `docker compose` reclama de API_KEY | Falta preencher `API_KEY` no `.env` |

Mais ajuda: [Issues](https://github.com/samucamg/multivozes_br_engine/issues).

## Atualizar

Guarde uma cópia do seu `.env` e `voices.json`, depois: `git pull` e `docker compose up -d --build` (ou `python scripts/setup.py` sem Docker). Histórico: [CHANGELOG.md](CHANGELOG.md).

Licença [MIT](LICENSE).

---
