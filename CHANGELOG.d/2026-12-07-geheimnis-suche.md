# Geheimnis-Suche (gitleaks) eingebaut

Status: umgesetzt 07.12.2026

- `.github/workflows/security-gitleaks.yml` aus repo-template übernommen: Suche nach versehentlich gespeicherten Zugangsdaten bei jedem Pull Request, jedem Push auf den Hauptzweig und täglich.
- Anlass: der Wächter in claude-config (`tools/gitleaks_stand_pruefen.py`) meldete dieses Repo am 07.12.2026 als "ohne Geheimnis-Suche".
