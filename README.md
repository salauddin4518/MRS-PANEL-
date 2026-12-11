# FIRE JISAN — Protected Build

Free Fire TCP Guild Bot & Rank System web application.

**Brand:** FIRE JISAN  
**Protection:** All Python source files are encoded with **FIRE JISAN Dual-Mode Emoji Encoder v6.0 (Runnable Mode)**.  
The source code is locked inside emoji vaults and cannot be easily read or stolen.  
The files remain fully runnable on Railway / Docker / local Python.

**Theme:** Black background + Red accents + White text  
**Features:** Guest account generator (JISAN prefix), live console, dashboard, admin panel.

## Configuration

Set environment variables: `API_SECRET_KEY`, `CLIENT_SECRET`, `ADMIN_PASSWORD`.

## Deploy on Railway / Docker

- Use the included `Dockerfile`, `Procfile`, or `railway.json`.
- Start command remains: `python app.py`
- All `.py` files are already protected. Do **not** edit the emoji vaults or `__FJ_SIG__`.

## Notes

- Templates, JSON data, and assets remain readable (required for runtime).
- Core logic (app.py, br_engine.py, guest_generator.py, message_ids.py, etc.) is fully protected.
- Logo: `/assets/fire_jisan_logo.png`

Protected by 🔥 FIRE JISAN Emoji Vault 🔥
