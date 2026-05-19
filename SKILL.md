---
name: lmstudio-prompt
description: >
  Generate optimized prompts using LM Studio with the appropriate system prompt preset.
  Use when the user asks to generate a prompt for ComfyUI, image generation, video, or
  any task that has a preset in LM Studio. Supports optional reference images.
  Trigger: "genera un prompt", "necesito un prompt para", "/lmstudio-prompt"
---

# LM Studio Prompt Generator

Generates prompts via LM Studio's local API using the appropriate preset system prompt.

## Requirements
- LM Studio running with server active (port 1234)
- Presets at: `C:/Users/rober/.lmstudio/config-presets/`

## Model
Always use `qwen/qwen3.6-35b-a3b` — multimodal, handles both text-only and image reference inputs.

## Workflow

### Step 1 — Identify the right preset
Read the available presets in real-time from disk:

```python
import os
presets_dir = "C:/Users/rober/.lmstudio/config-presets"
presets = [f.replace(".preset.json", "") for f in os.listdir(presets_dir) if f.endswith(".preset.json")]
print(presets)
```

Select the most appropriate preset based on the user's request and the current list.
**Versioning rule**: when multiple versions exist (v3, v4, v5...), always use the highest version number automatically.

### Step 2 — Confirm preset
Before executing, show the selected preset to the user and wait for confirmation:
> "Preset seleccionado: **[nombre]**. ¿Continuamos?"
Only proceed after explicit confirmation.

### Step 3 — Call LM Studio API

#### Text-only:
```python
import json, urllib.request

preset_name = "PRESET_NAME_HERE"
user_input = "USER_INPUT_HERE"

preset_path = f"C:/Users/rober/.lmstudio/config-presets/{preset_name}.preset.json"
with open(preset_path, encoding="utf-8") as f:
    preset = json.load(f)

system_prompt = next(
    field["value"] for field in preset["operation"]["fields"]
    if field["key"] == "llm.prediction.systemPrompt"
)

payload = {
    "model": "qwen/qwen3.6-35b-a3b",
    "messages": [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": user_input}
    ],
    "temperature": 0.7,
    "stream": False
}

req = urllib.request.Request(
    "http://localhost:1234/v1/chat/completions",
    data=json.dumps(payload).encode(),
    headers={"Content-Type": "application/json"}
)
with urllib.request.urlopen(req, timeout=600) as resp:
    result = json.loads(resp.read())
    print(result["choices"][0]["message"]["content"])
```

#### With reference images:
```python
import json, urllib.request, base64, mimetypes

preset_name = "PRESET_NAME_HERE"
user_input = "USER_INPUT_HERE"
image_paths = ["C:/ruta/imagen1.jpg", "C:/ruta/imagen2.png"]  # any paths

preset_path = f"C:/Users/rober/.lmstudio/config-presets/{preset_name}.preset.json"
with open(preset_path, encoding="utf-8") as f:
    preset = json.load(f)

system_prompt = next(
    field["value"] for field in preset["operation"]["fields"]
    if field["key"] == "llm.prediction.systemPrompt"
)

# Build multimodal content
content = []
for i, path in enumerate(image_paths):
    mime = mimetypes.guess_type(path)[0] or "image/jpeg"
    with open(path, "rb") as img:
        b64 = base64.b64encode(img.read()).decode()
    content.append({
        "type": "image_url",
        "image_url": {"url": f"data:{mime};base64,{b64}"}
    })
content.append({"type": "text", "text": user_input})

payload = {
    "model": "qwen/qwen3.6-35b-a3b",
    "messages": [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": content}
    ],
    "temperature": 0.7,
    "stream": False
}

req = urllib.request.Request(
    "http://localhost:1234/v1/chat/completions",
    data=json.dumps(payload).encode(),
    headers={"Content-Type": "application/json"}
)
with urllib.request.urlopen(req, timeout=600) as resp:
    result = json.loads(resp.read())
    print(result["choices"][0]["message"]["content"])
```

### Step 4 — Return result
Show the generated prompt to the user, ready to copy.

## Error handling
- If connection refused → LM Studio no está corriendo o el servidor no está activo
- If model not found → verificar nombre exacto del modelo en LM Studio > Developer
- If timeout → modelo cargando, esperar y reintentar
