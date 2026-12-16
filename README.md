# Jarvis — Python Voice Assistant

A Python-based voice-activated virtual assistant that listens for the wake word **"Jarvis"**, opens websites, plays music from a custom YouTube library, reads top news headlines, and answers general queries using OpenAI's `gpt-3.5-turbo` model.

## Features

- **Wake Word Detection**: Continuously listens via microphone for `"jarvis"`, acknowledges with `"Ya"`, and captures the following voice command using Google Speech Recognition (`SpeechRecognition`).
- **Text-to-Speech (TTS)**: Speaks responses aloud using `gTTS` and `pygame.mixer` (with an alternative offline `pyttsx3` helper `speak_old` included in `main.py`).
- **Quick Web Navigation**: Opens Google, Facebook, YouTube, and LinkedIn in the default browser.
- **Music Playback**: Plays songs mapped in `musicLibrary.py` via YouTube links.
- **News Briefings**: Fetches top Indian headlines from [NewsAPI](https://newsapi.org/) and reads article titles aloud.
- **AI Assistant Fallback**: Sends unrecognized commands to OpenAI (`gpt-3.5-turbo`) for concise spoken responses.

## Project Structure

```text
mega project 1 - jarvis/
├── main.py           # Main voice assistant loop and command router
├── musicLibrary.py   # Dictionary mapping song keywords to YouTube URLs
├── client.py         # Standalone OpenAI chat completion test script
└── .venv/            # Local Python virtual environment (Python 3.14)
```

## Prerequisites

- Python 3.x (configured locally with Python `3.14.6` in `.venv`)
- A working microphone and internet connection (for Google Speech Recognition, `gTTS`, NewsAPI, and OpenAI)
- API keys for:
  - [OpenAI](https://platform.openai.com/) (for general AI responses)
  - [NewsAPI](https://newsapi.org/) (for news headlines)

## Installation

1. **Activate the virtual environment** (or create a new one):

   ```powershell
   # Windows PowerShell
   .\.venv\Scripts\Activate.ps1
   ```

2. **Install required dependencies** (if setting up a fresh environment):

   ```bash
   pip install SpeechRecognition pyttsx3 requests openai gTTS pygame PyAudioWPatch
   ```

   > **Note:** `main.py` imports `pyaudiowpatch` and aliases it to `pyaudio` (`sys.modules["pyaudio"] = pyaudio`) for microphone support on Windows.

## Configuration

Before running, replace the placeholder API keys in `main.py` (and `client.py` if running it standalone):

- In `main.py`:
  - Set `newsapi = "<NEWSAPI_KEY>"` to your NewsAPI key.
  - Set `OpenAI(api_key="<OPENAI_API_KEY>")` inside `aiProcess()` to your OpenAI API key.
- In `client.py`:
  - Set `OpenAI(api_key="<OPENAI_API_KEY>")` to your OpenAI API key.

## Usage

Run the assistant:

```bash
python main.py
```

Wait until Jarvis says **"Initializing Jarvis...."**, then say **"Jarvis"**. Once it responds **"Ya"**, speak one of the supported commands:

| Voice Command | Action |
| :--- | :--- |
| `"open google"` | Opens `https://google.com` |
| `"open facebook"` | Opens `https://facebook.com` |
| `"open youtube"` | Opens `https://youtube.com` |
| `"open linkedin"` | Opens `https://linkedin.com` |
| `"play <song>"` | Plays a track from `musicLibrary.py` (`stealth`, `march`, `skyfall`, `wolf`) |
| `"news"` (any phrase containing `news`) | Fetches and reads top headlines from NewsAPI (`country=in`) |
| *Anything else* | Queries `gpt-3.5-turbo` and speaks the response |

To test the standalone OpenAI script:

```bash
python client.py
```

## Customizing the Music Library

Add or edit entries in `musicLibrary.py` using lowercase single-word keys (since `main.py` extracts `c.lower().split(" ")[1]`):

```python
music = {
    "stealth": "https://www.youtube.com/watch?v=U47Tr9BB_wE",
    "march": "https://www.youtube.com/watch?v=Xqeq4b5u_Xw",
    "skyfall": "https://www.youtube.com/watch?v=DeumyOzKqgI&pp=ygUHc2t5ZmFsbA%3D%3D",
    "wolf": "https://www.youtube.com/watch?v=ThCH0U6aJpU&list=PLnrGi_-oOR6wm0Vi-1OsiLiV5ePSPs9oF&index=21"
}
```
