# cohere_transcribe
Cohere Transcribe interfejs www.

# Cohere Transcribe 2.0 - Interfejs Flask na CPU

<img width="1370" height="1792" alt="cohere" src="https://github.com/user-attachments/assets/a23f14ad-bd25-425f-8cca-ec20723658ac" />

Model: CohereLabs/cohere-transcribe-2.0 (2B) / Nano (450M)
14 języków: pl, en, de, fr, es, it, pt, nl, el, ar, zh, ja, ko, vi
Funkcje: transkrypcja, autodetekcja języka, verbatim/clean, word-level timestamps.

## 1. Instalacja na CPU (Windows / Linux / Mac)

Wymagania: Python 3.11+ (3.11 lub 3.12), min. 8 GB RAM dla Nano, 16 GB RAM dla 2B.

### Windows (PowerShell)
```
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install "transformers[torch,audio] @ git+https://github.com/huggingface/transformers"
pip install -r requirements.txt
```

### Linux / Mac
```
python3.11 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install "transformers[torch,audio] @ git+https://github.com/huggingface/transformers"
pip install -r requirements.txt
```

### Alternatywa: uv
```
uv venv --python=3.11
source .venv/bin/activate
uv pip install torch --index-url https://download.pytorch.org/whl/cpu
uv pip install "transformers[torch,audio] @ git+https://github.com/huggingface/transformers"
uv pip install -r requirements.txt
```

WAZNE: Nie instaluj `pip install torch` bez --index-url .../cpu - pobierze wersje z CUDA.
Pierwsze uruchomienie pobierze wagi: Nano ~900 MB, 2B ~4 GB.

## 2. Uruchomienie lokalnie
```
# Polecana na CPU:
MODEL_ID=CohereLabs/cohere-transcribe-2.0-nano python app.py
# Windows PowerShell:
# $env:MODEL_ID="CohereLabs/cohere-transcribe-2.0-nano"; python app.py

# Pełna jakość (wolniejsza na CPU):
# MODEL_ID=CohereLabs/cohere-transcribe-2.0 python app.py

# Domyślnie w app.py jest Nano, wiec samo:
python app.py
```
Otworz: http://localhost:5000

## 2b. Wybor modelu + restart na WWW (NOWE)

Na górze strony jest panel **Model** - nie musisz już edytować MODEL_ID ani restartować Flask ręcznie:

- **Wybór modelu:** lista Nano / 2B + przycisk **Przełącz model** - wylądowuje stary, ładuje nowy w tle. Status odświeża się co 2.5 s.
- **Załaduj model:** ładuje aktualnie wybrany model.
- **Restart modelu (miekki):** wyładuj + załaduj ponownie ten sam model. Pomaga gdy model się "zatnie" albo po zmianie plikow.
- **Wyładuj model:** zwalnia RAM, bez zamykania serwera.
- **Restart serwera (twardy):** restart całego procesu Flask przez `os.execv`. Dziala dla `python app.py`. Pod gunicornem zamiast tego zrestartuj serwis / worker.

API (możesz tez wywołać z curl):
```
GET  /api/models          # lista modeli + aktualny
GET  /api/status          # loaded / loading / loading_model / error
POST /api/switch-model    # {"model_id": "CohereLabs/cohere-transcribe-2.0"}
POST /api/restart-model   # = POST /api/restart
POST /api/unload
POST /api/load
POST /api/restart-server
```
Przyklad:
```
curl -X POST http://localhost:5000/api/switch-model -H "Content-Type: application/json" -d '{"model_id":"CohereLabs/cohere-transcribe-2.0"}'
curl http://localhost:5000/api/status
```
Uwaga: w trakcie ładowania przyciski są zablokowane, a transkrypcja zwraca 409 "Model się ląduje". Poczekaj, aż zmieni się na "Załadowany".

## 3. Jak wystawić na WWW

### Opcja A - najszybsza do testów: ngrok / Cloudflare Tunnel
```
ngrok http 5000
# dostaniesz publiczny https://xxxx.ngrok-free.app
# albo:
cloudflared tunnel --url http://localhost:5000
```

### Opcja B - VPS (Hetzner, OVH, Contabo) - produkcja
```
pip install gunicorn
gunicorn -w 1 -b 0.0.0.0:5000 app:app
# + Nginx jako reverse proxy na 80/443 + Certbot na HTTPS
```

### Opcja C - Render / Railway / HF Spaces
Render: New Web Service -> Build: pip install torch --index-url .../cpu && pip install -r requirements.txt -> Start: gunicorn app:app

### Opcja D - tylko siec lokalna
Flask nasłuchuje na 0.0.0.0, wiec z innego komputera: http://IP-TWOJEGO-KOMPUTERA:5000

## 4. Szybkość na CPU
Nano 450M: ~2-3 GB RAM, 1 min audio = 15-40 s na i5/i7
2B: ~6-8 GB RAM, 1 min audio = 60-150 s na i5/i7

## 5. Test z konsoli (bez Flask)
```
from transformers import AutoModelForSpeechSeq2Seq, AutoProcessor
import torch
model_id = "CohereLabs/cohere-transcribe-2.0-nano"
processor = AutoProcessor.from_pretrained(model_id)
model = AutoModelForSpeechSeq2Seq.from_pretrained(model_id, torch_dtype=torch.float32, device_map="cpu")
inputs = processor.apply_transcription_request("test.wav", language="pl").to("cpu", dtype=torch.float32)
outputs = model.generate(**inputs)
print(processor.decode(outputs, skip_special_tokens=True, audio_chunk_index=inputs["audio_chunk_index"])[0])
```
