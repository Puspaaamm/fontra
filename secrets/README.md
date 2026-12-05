# Secrets Folder (`secrets/`)

This folder is listed in `.gitignore` so sensitive values are **not** committed to GitHub.

## How to use safely:
1. Keep real tokens, API keys, or admin passcodes inside `secrets/config.local.json` (never push `secrets/`).
2. For GitHub Actions / CI / CD, add your secrets in **GitHub Repository -> Settings -> Secrets and variables -> Actions**.
3. Never put private keys or secret tokens inside client-side HTML/JS files that are served publicly.
