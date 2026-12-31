# DeveloperKnowledgeAPI — baza wiedzy SEO & GEO

Prywatne repozytorium do pracy z oficjalną dokumentacją Google przez serwer MCP **`google-developer-knowledge`** oraz do backupu notatek `.md` z zakresu SEO, GEO i Google Search Central.

## Struktura projektu
- `AGENTS.md` — stała reguła asystenta SEO & GEO (automatycznie ładowana w Antigravity).
- `mcp_config.example.json` — bezpieczny szablon konfiguracji MCP **bez prawdziwego klucza API**.
- `.gitignore` — blokuje commity z kluczami API, plikami `.env` oraz lokalnym `mcp_config.json`.
- `notes/` — backup notatek `.md` tworzonych na bazie rozmów i oficjalnych źródeł.

## Konfiguracja MCP (bezpieczna)
1. Klucz API do **Developer Knowledge API** przechowuj w menedżerze haseł.
2. Skopiuj szablon `mcp_config.example.json` do globalnej konfiguracji `~/.gemini/config/mcp_config.json` (lub lokalnego `.agents/mcp_config.json`, który jest ignorowany przez Git).
3. Podmień `YOUR_API_KEY` na swój klucz i zrestartuj serwer `google-developer-knowledge` w zakładce **Plugins**.

## Backup notatek na GitHub
Po utworzeniu nowej notatki w `notes/`:
```bash
git status
git add .
git commit -m "Dodano notatkę: ..."
git push
```
