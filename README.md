# ESP32 voice assistant server

A small Flask server behind a push-to-talk voice assistant built on an ESP32. The board records a short WAV clip, POSTs it here, and shows the transcript and the reply on a 128x64 OLED.

```mermaid
sequenceDiagram
    participant D as ESP32 + OLED
    participant S as Flask server
    participant W as Whisper (Hugging Face)
    participant G as Llama 3.1 8B (Groq)
    D->>S: POST /process_audio (WAV)
    S->>W: speech to text
    W-->>S: transcript
    S->>G: transcript + short-reply prompt
    G-->>S: reply
    S-->>D: JSON {transcript, response}
    Note over D: shows both on the 128x64 OLED
```

It was a team project for our Embedded Systems lab (3rd year, December 2025). I wrote this server. The device firmware and hardware were team work, built on top of Dsn Industries' open-source DIY AI assistant. The team repo with the full firmware is [MrRanMiz/DIY-AI-Assistant](https://github.com/MrRanMiz/DIY-AI-Assistant).

## What happens on a request

1. The ESP32 sends `POST /process_audio` with the raw WAV bytes as the body (16 kHz from an INMP441 mic).
2. The server writes the bytes to a temp file and sends it to Whisper through Hugging Face's `InferenceClient` (`automatic_speech_recognition`).
3. The transcript goes to Groq (`llama-3.1-8b-instant`). The system prompt keeps replies to one or two short sentences, because they have to fit on the OLED. `max_tokens=100`, `temperature=0.7`.
4. The response is JSON: `{"success": true, "transcript": "...", "response": "..."}`.

Two fallbacks keep the device from showing nothing:
- If transcription fails or comes back almost empty, the server skips the LLM call and returns a fixed "couldn't understand" reply.
- If the Groq call fails, or no key is set, it answers with a few canned replies.

## Endpoints

| Method | Path | What it does |
|---|---|---|
| GET | `/` | plain status page |
| GET | `/status` | JSON readiness check, which the firmware and the test sketch call |
| POST | `/process_audio` | WAV body in, JSON with transcript and reply out |

## Running it

```
cp .env.example .env      # then add HF_TOKEN and GROQ_API_KEY
pip install -r requirements.txt
python app.py             # listens on port 7860, or $PORT
```

To test it without the board:

```
curl -X POST --data-binary @clip.wav http://localhost:7860/process_audio
```

The Dockerfile is set up for a Hugging Face Docker Space; I deployed the server as a Space on my Hugging Face account for the lab. To run the same container locally:

```
docker build -t voice-server .
docker run -p 7860:7860 --env-file .env voice-server
```

Keys are read from environment variables only. `.env` is gitignored.

## ESP32 test sketch

`esp32/HuggingFace_Server_Test` checks the deployed server from the board, without any audio hardware. It connects to Wi-Fi, calls `/status`, and takes `test`, `ping` and `info` commands over serial at 115200 baud. Put your Wi-Fi details and server URL in before flashing.

## Known issues

- Errors are returned to the client as raw exception text. That's fine for a lab, not for anything public.

## Licence

GPLv3, the same as the upstream project.
