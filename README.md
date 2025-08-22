# Offline AI Smart Mirror — Starter Project

This repo is a **fully offline** starter for your college project:
- Camera-based presence detection
- Offline speech-to-text (Vosk)
- Offline text-to-speech (pyttsx3 / eSpeak)
- Simple rule-based **stylist** for outfit & makeup advice
- Optional AR makeup overlay via MediaPipe FaceMesh
- Mirror UI (camera feed flipped horizontally)

> **Hardware you said you have:** Raspberry Pi, camera, mic, speakers, mirror.  
> This project assumes Raspberry Pi OS (Bookworm/Bullseye) with Python 3.9+.

---

## 1) Install System Dependencies (Raspberry Pi)

```bash
sudo apt update
sudo apt install -y python3-pip python3-opencv portaudio19-dev espeak-ng
# Optional (if pip install opencv-python fails, system package above already provides OpenCV)
# sudo apt install -y python3-opencv
```

## 2) (Optional) Enable Camera
```bash
sudo raspi-config  # Interface Options -> enable camera
```

## 3) Python deps

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

If you see issues with **mediapipe** on ARM, you can comment it out in `requirements.txt` and set `ENABLE_MAKEUP=false` in `config.json`.

## 4) Download Offline Models

### Vosk small model (English example)
Download a small offline model from Vosk releases (e.g., `vosk-model-small-en-us-0.15`) and unzip it to:
```
models/vosk
```
The folder should contain files like `conf/model.conf`, `graph/`, etc.

> You can also use other languages—just place the model folder contents inside `models/vosk`.

### (Optional) MediaPipe FaceMesh
No download needed; it installs via pip. If unavailable on your Pi, disable makeup overlay in `config.json`.

## 5) Run it

```bash
source .venv/bin/activate
python -m smartmirror.main
```

The app will:
- idle until a **face** is detected,
- **greet** you via the speaker,
- listen to your voice **offline** (Vosk),
- infer outfit color from the camera or what you say,
- speak back suggestions offline (pyttsx3 / eSpeak),
- optionally draw **virtual makeup** overlays.

Press `q` while the video window is focused to exit.

---

## 6) Autostart on boot (optional)

Create a systemd service:
```bash
sudo tee /etc/systemd/system/smartmirror.service > /dev/null <<'SERVICE'
[Unit]
Description=Offline Smart Mirror
After=network.target sound.target

[Service]
User=pi
WorkingDirectory=REPLACE_WITH_ABSOLUTE_PATH/offline_smart_mirror
Environment=PYTHONUNBUFFERED=1
ExecStart=REPLACE_WITH_ABSOLUTE_PATH/offline_smart_mirror/.venv/bin/python -m smartmirror.main
Restart=on-failure

[Install]
WantedBy=multi-user.target
SERVICE

sudo systemctl daemon-reload
sudo systemctl enable smartmirror.service
sudo systemctl start smartmirror.service
```

---

## 7) Project Structure
```
offline_smart_mirror/
├── assets/
├── models/
│   └── vosk/              # put vosk model files here
├── smartmirror/
│   ├── __init__.py
│   ├── main.py
│   ├── config.json
│   ├── stt_vosk.py
│   ├── tts_pyttsx3.py
│   ├── vision_presence.py
│   ├── stylist_rules.py
│   └── makeup_overlay.py  # optional
└── requirements.txt
```

---

## 8) Notes
- This is a **starter**; keep the logic simple for a clean demo.  
- You can later swap:
  - Vosk → Whisper.cpp
  - pyttsx3 → Piper TTS (neural, better voice)
  - Rule engine → lightweight local LLM (if you use a stronger PC)

Good luck! 🚀
"# offline_smart_mirror" 
