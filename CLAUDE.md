# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**sfweath** is a Clojure application that fetches the National Weather Service Area Forecast Discussion (AFD) for the San Francisco Bay Area. It has OpenAI summarize it in plain language and create a realistic, photo-style image of the main weather story, then posts the picture with the summary as its caption to Telegram. It runs daily via GitHub Actions.

## Development Commands

### Running the Application
```bash
lein run sfweath.core
```

### Interactive Development
Start a REPL:
```bash
lein repl
```

The REPL namespace is initialized to `sfweath.core`; the `:repl` profile adds cider-nrepl. `(comment ...)` blocks at the bottom of `core.clj` and `openai.clj` hold manual experiments.

### Environment Variables
- `OPENAI_API_KEY` - OpenAI API authentication (required)
- `TELEGRAM_BOT_TOKEN` - Telegram bot token (required; checked at startup even when nothing is posted)
- `TELEGRAM_CH` - Telegram channel ID (optional; when unset, nothing is posted)
- `SEND_PROBABILITY` - Float 0.0-1.0, chance of posting (optional, default: 1.0)

## Architecture

### Data Flow
```
afd (previous AFD) ──┐
NWS AFD page ────────┴→ summary ──→ afd.sum
                          └→ image prompt → image → Telegram photo (summary as caption)
```

1. **Read previous**: `-main` slurps the `afd` file, which the last run committed
2. **Fetch**: `core.clj` fetches the current AFD from `forecast.weather.gov` and extracts it with enlive
3. **Summarize**: `prep-body` sends `setup.txt` as the system message and `prompt.txt` + current and previous AFD (with `&&` removed) as the user message
4. **Image prompt**: `prep-image-prompt-body` sends `image-setup.txt` as the system message and the summary + full AFD as the user message
5. **Image**: `generate-image` calls `/v1/images/generations` and gets back a base64 PNG
6. **Distribute**: writes `afd` and `afd.sum`, then posts via `send-photo` (subject to `TELEGRAM_CH` and `SEND_PROBABILITY`)
7. **Commit**: GitHub Actions commits `afd` and `afd.sum` back to the repository

### Module Organization

**`src/sfweath/core.clj`**: Main orchestration
- Top-level `def`s only read environment variables; all network calls happen inside `-main`
- `-main` runs the steps above in one `let`, then writes files and posts

**`src/sfweath/openai.clj`**: OpenAI integration (Chat Completions + Images)
- `model` (`gpt-6.1-terra`) is shared by the summary and image-prompt requests
- The image model (`gpt-image-2.6-sunburst`) is a literal inside `generate-image`
- No sampling parameters (`temperature` etc.) are sent
- `request` prints the API status and body on failure, then rethrows

**`src/sfweath/telegram.clj`**: Telegram Bot API wrapper
- `send-photo` (multipart upload with optional caption) is what `-main` uses
- `send-message` posts plain text; `get-udates` helps find a chat ID

### Automated Execution

GitHub Actions workflow (`.github/workflows/update.yaml`):
- **Schedule**: Daily at 5:03 PM UTC (9:03 AM PST) via cron
- **Manual trigger**: Available via `workflow_dispatch`
- **Process**: Runs `lein run`, commits `afd` and `afd.sum` files, pushes to main branch
- **Bot commits**: Uses github-actions bot identity for automated commits

## Key Implementation Details

### HTML Parsing with Enlive
The application uses Enlive's selector syntax to extract AFD text:
```clojure
(html/texts (html/select page [:pre.glossaryProduct]))
```

### Prompt Files
Prompts live in text files at the repo root, loaded with `slurp` when `sfweath.openai` loads:
- `setup.txt` - summary rules: plain, friendly language, ~40 words, rain timing, hazards, changes since the previous discussion, and the Russian phrase "Чую, что скоро развергнутся хляби небесные!" when rain is forecast. A second "✈️" line (~20 words) summarizes the AFD's AVIATION section for local VFR pilots, in local time. Both go into one Telegram photo caption, which is capped at 1024 characters
- `image-setup.txt` - rules for writing the image prompt: one photorealistic scene at a recognizable Bay Area place showing the single main weather story, natural light, no cartoon look or jokes, no text in the image except the Russian rain phrase (when the summary has it) as part of the scene, reply with only the prompt
- `prompt.txt` - prefix for the summary's user message (currently empty)

### Probabilistic Telegram Sending
The `SEND_PROBABILITY` environment variable enables testing and controlled notification frequency:
```clojure
(if (and (some? telegram-channel)
         (<= (rand) send-probability))
  (send-photo ...))
```

## Dependencies

- **enlive** (1.1.6) - HTML parsing and CSS selector-based extraction
- **clj-http** (3.12.3) - HTTP client for API requests
- **cheshire** (5.11.0) - JSON encoding/decoding for OpenAI API
- **org.clojure/tools.reader** (1.3.6) - Clojure reader utilities

## Regional Configuration

The application is specifically configured for San Francisco Bay Area weather:
- NWS site: MTR (San Francisco/Monterey Weather Forecast Office)
- AFD product type focuses on detailed meteorological discussions for this region

To adapt for different regions, modify `base-url` in `core.clj` with appropriate NWS site code.
