---
name: kw-skills
description: Sync/download/upload personal skills
---

# kw-skills

Źródło: `https://github.com/Angael/krzysztof-widacki`, katalog `skills/` (lokalnie zwykle `~/repos/krzysztof-widacki`). Wspólne skille są w `skills/shared/`, prywatne w `skills/private/`.

- `uname -s` = `Darwin` (praca): tylko `shared`. `Linux` (dom): `shared` + `private`.
- Każdy skill leży w `${CODEX_HOME:-~/.codex}/skills/<nazwa>`, a `${CLAUDE_CONFIG_DIR:-~/.claude}/skills/<nazwa>` to symlink do niego. Nic więcej.

Zawsze synchronizuj w obie strony: brakujące skille kopiuj, przy różnicach nowsza wersja (data modyfikacji plików) wygrywa. Gdy obie strony zmieniono albo nie wiadomo, która jest nowsza — pokaż diff i zapytaj. Zmiany do repo commituj i pushuj bez atrybucji AI.

Przy pierwszym pobraniu tego skilla od razu zaproponuj instalację pozostałych skilli dla tej maszyny.
