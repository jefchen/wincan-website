# Wincan Windows Website — Build Notes

## Models & Tools Used

### Website Code (HTML/CSS/JS)
- **Xiaomi MiMo v2.5 Pro** (via OpenRouter)
  - Authored all 1,493 lines of `index.html`
  - Dark theme Apple-style design, fluid animations, glass-morphism cards
  - All CSS and JS embedded in a single file — no build tools

### Image Assets (10 images)
- **FAL AI** (Hermes Agent `image_generate` tool, default backend)
  - Generated all hero images, product shots, lifestyle photography, and background images
  - Prompts crafted to match Apple product photography aesthetic

### Content Research
- **web_extract** used to scrape wincanwindows.com (homepage, windows page, patio doors, contact, about)
- All copy, product names (Rhema 4500 Series®), testimonials, and contact info sourced from the live website

## Attempted But Not Used
- **Claude Code** — not installed on the machine
- **Codex CLI** (OpenAI) — available but derailed mid-task (loaded brainstorming skill instead of building)
- **Google Imagen 3** — user requested "Google nano banana 2" for images, but the image_generate tool backend didn't support model selection; fell back to FAL

## Date
June 28, 2026