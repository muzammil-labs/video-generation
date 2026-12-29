# Video Generator

A Django web app that turns a text prompt into a short narrated video: it generates a story from the prompt, fetches matching images, synthesizes a voiceover, and stitches everything into a captioned video.

Final-year B.E. project ("Deep Learning for Video Generation"), Department of Information Technology, Lords Institute of Engineering and Technology, Hyderabad. Built by a team of three, supervised by Dr. Ayesha Mariam.

## How it works

1. **Story generation** (`story.py`) — generates a short story from a user prompt.
2. **Image search** (`image.py`) — fetches images relevant to the prompt.
3. **Voiceover** (`voice.py`) — converts the story text to speech with gTTS.
4. **Captioning** (`caption.py`) — overlays captions on the video frames.
5. **Video assembly** (`VideoApp/views.py`) — combines images, voiceover, and captions into a final `.mp4` using MoviePy.

## Project structure

- `Video/` — Django project settings, URLs, WSGI entrypoint.
- `VideoApp/` — the main app: views, models, templates, and static assets.
- `story.py`, `image.py`, `voice.py`, `caption.py` — generation pipeline modules.
- `manage.py` — Django management entrypoint.

## Setup

```powershell
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Then open `http://127.0.0.1:8000/` in a browser.

## Requirements

See [requirements.txt](requirements.txt) — key dependencies are Django, MoviePy, PyTorch/Transformers, gTTS, and Pillow.
