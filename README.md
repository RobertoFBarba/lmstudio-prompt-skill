# lmstudio-prompt — Claude Code Skill

A Claude Code skill that generates optimized image/video prompts by calling your **local LM Studio API**, using your own preset system prompts.

## What it does

- Reads your LM Studio presets from disk (`~/.lmstudio/config-presets/`)
- Selects the right preset based on your target tool (Flux, Wan, Kling, LTX, etc.)
- Confirms the selected preset before executing
- Calls LM Studio's OpenAI-compatible API with the system prompt
- Returns a production-ready prompt

Supports both **text descriptions** and **reference images** (base64 encoded).

---

## Requirements

- [Claude Code](https://claude.ai/code) installed
- [LM Studio](https://lmstudio.ai/) running locally with the server active (port 1234)
- A multimodal model loaded (tested with `qwen/qwen3.6-35b-a3b`)
- Your LM Studio presets in `~/.lmstudio/config-presets/`

---

## Installation

```bash
cp -r lmstudio-prompt ~/.claude/skills/
```

Or clone directly:

```bash
git clone https://github.com/RobertoFBarba/lmstudio-prompt-skill.git
cp -r lmstudio-prompt-skill/lmstudio-prompt ~/.claude/skills/
```

---

## Usage

In any Claude Code session:

```
/lmstudio-prompt necesito un prompt para Flux2, un cessna colgado de un paracaídas
```

```
/lmstudio-prompt genera un prompt para Wan2, una ciudad futurista al atardecer
```

**With reference images:**

```
/lmstudio-prompt genera un prompt para Flux2 usando esta imagen como referencia: C:/mis-proyectos/ref.jpg
```

Claude will:
1. Select the most appropriate preset (always the latest version)
2. Ask for confirmation before running
3. Call LM Studio and return the result

---

## Preset structure

The skill reads `.preset.json` files from `~/.lmstudio/config-presets/`. Each file must contain:

```json
{
  "operation": {
    "fields": [
      {
        "key": "llm.prediction.systemPrompt",
        "value": "Your system prompt here..."
      }
    ]
  }
}
```

This is the standard format exported by LM Studio.

---

## Configuration

Edit `SKILL.md` to:
- Change the model (`qwen/qwen3.6-35b-a3b` by default)
- Adjust the timeout (default: 600s)
- Update the preset list if you add new ones

---

## Supported preset categories

| Category | Examples |
|----------|---------|
| Flux image | Flux2 dev, Flux1 Canny, Flux Kontext |
| Video Wan | Wan2 2, Wan2 1 Vace |
| Video Kling | Kling, Kling3 |
| Video LTX | LTX2 3 |
| Other video | Capybara, Humo, Seedance |
| Other image | XL, Qwen Image, StyleTransfer |
| Audio | ACE Step |
| Writing | Scriptwriting Expert, NotebookLM |

---

## Notes

- LM Studio must be running with the server enabled before invoking the skill
- The skill always selects the latest version when multiple versions exist (v3, v4, v5 → picks v5)
- Timeout is set to 600s to handle slow generations on large models
