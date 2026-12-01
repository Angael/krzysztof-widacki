---
name: kw-skills
description: Ręczna synchronizacja osobistych skilli między repozytorium i globalnym Codexem oraz utrzymywanie odwołań w globalnym Claude.
---

# kw-skills

Uruchamiaj wyłącznie po jawnym wywołaniu `$kw-skills` lub `/kw-skills`. Bez podanej operacji pokaż status. Obsługuj `status`, `pull [skill…]` i `push [skill…]`.

## Profil maszyny

Przy każdym uruchomieniu sprawdź `uname -s` i pokaż wykryty profil w wyniku.

| Wynik | Profil | Skille |
|---|---|---|
| `Darwin` | work (MacBook) | `grill-me`, `great`, `adhd` |
| `Linux` | home (prywatny) | `grill-me`, `great`, `adhd`, `analytics`, `dokploy` |

`kw-skills` należy do obu profili, żeby można było aktualizować sam mechanizm synchronizacji. Przy innym wyniku zakończ przed zmianą plików lub repozytorium.

Brak nazw oznacza wszystkie skille profilu. Sprawdź wszystkie podane nazwy przed wykonaniem jakiejkolwiek części operacji. Na MacBooku pomiń prywatną kolekcję także przy odczycie statusu i odrzuć polecenia wskazujące prywatny skill. Jeżeli prywatne skille już są lokalnie, zgłoś je bez automatycznego usuwania.

## Źródła

- Źródło to `https://github.com/Angael/krzysztof-widacki`, gałąź `main`, lokalnie `~/repos/krzysztof-widacki`. Na nowej maszynie sklonuj repozytorium, jeżeli checkout jeszcze nie istnieje. Wspólne skille trzymaj w `skills/shared/<nazwa>`, a `analytics` i `dokploy` w `skills/home/<nazwa>`. Repozytorium jest publiczne. Podział określa zakres synchronizacji na danej maszynie; zwykły klon zawiera oba katalogi.
- Synchronizuj wyłącznie katalogi dopuszczone przez profil, każdy z własnym `SKILL.md`. Zachowaj zasoby skilla i względne ścieżki w jego obrębie. Przy przenoszeniu skilla z projektu sprawdź zależności od projektu i lokalnych ścieżek przed instalacją oraz publikacją.
- Globalne pliki trzymaj w `${CODEX_HOME:-$HOME/.codex}/skills/<nazwa>`. W `${CLAUDE_CONFIG_DIR:-$HOME/.claude}/skills` utrzymuj dowiązania do tych katalogów. Dla `kw-skills` użyj małego odsyłacza Claude’a z `disable-model-invocation: true`, aby zachować ręczne wywołanie. Odtwórz go według sekcji poniżej.

## Operacje

1. **status** — sprawdź katalogi i stan Git. Porównaj pliki dla każdego wybranego skilla, w tym zasoby, oraz cele odwołań Claude’a. Zgłoś braki i różnice.
2. **pull** — pobierz zmiany z uzgodnionej gałęzi przez `git pull --ff-only` w czystym checkoutcie. Pokaż różnice przed zastąpieniem istniejących plików. Jeżeli różnice mogą zawierać lokalne edycje, zachowaj kopię lub uzgodnij ich scalenie przed zastąpieniem. Skopiuj kompletne katalogi z repo do globalnego Codexa i utwórz odwołania w globalnym Claude. Jeżeli Claude ma własną kopię o tej nazwie, porównaj ją przed migracją. Zweryfikuj zgodność kopii oraz przejście każdego odwołania do właściwego `SKILL.md`.
3. **push** — zacznij od czystego checkoutu i aktualnej gałęzi, tak jak przy `pull`. Porównaj zawartość globalnego Codexa z repo. Rozwiąż różnice wynikające z równoległych edycji przed publikacją. Skopiuj wskazane katalogi do kolekcji, przejrzyj diff, dodaj do commita wyłącznie pliki tych skilli, następnie zrób zwykły `git push`. Przy odrzuconym pushu przejrzyj aktualizacje zdalne przed ponowieniem. Bez force push i bez atrybucji AI.
4. Sama nieobecność skilla po jednej stronie nie oznacza usunięcia. Obie strony mogą zawierać zmiany, więc przy niejasnym pochodzeniu różnicy pokaż diff i ustal z użytkownikiem wersję. Przed skopiowaniem sprawdź dowiązania w katalogu skilla i zależności spoza niego, żeby nie kopiować przypadkowych lokalnych danych.

## Ręczny odsyłacz w Claude

Utwórz `skills/kw-skills/SKILL.md` w katalogu konfiguracyjnym Claude z poniższą treścią:

```markdown
---
name: kw-skills
description: Ręczna synchronizacja osobistych skilli.
disable-model-invocation: true
---

Odczytaj ${CODEX_HOME:-$HOME/.codex}/skills/kw-skills/SKILL.md i wykonaj ręcznie wywołaną operację z argumentów /kw-skills.
```
