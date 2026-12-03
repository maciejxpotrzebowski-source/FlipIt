---
spec: <ścieżka do specyfikacji>
galaz: zadanie/RRRR-MM-DD-temat
proba: 1
werdykt: zaliczone       # zaliczone | do poprawy | blokada
---

# Werdykt weryfikatora: <tytuł zadania>

## Werdykt

<Jedno zdanie: zaliczone / do poprawy / blokada i główny powód.>

## Kryteria

| # | Wynik | Dowód |
| --- | --- | --- |
| K1 | zaliczone | <fragment wyniku komendy, kod wyjścia> |
| K2 | zaliczone | <lista plików z git diff --name-only> |
| K3 | zaliczone | <wynik skanu lub opis przeglądu diffu> |
| K4 | niezaliczone | <co wyszło zamiast oczekiwanego wyniku> |
| K5 | ręczne | <co ocenić; zrzut ekranu lub przejście kroków przygotuje orkiestrator> |

## Kontrola nienaruszalności

Wypełnia orkiestrator `/wykonaj`.

- `HEAD` przed / po weryfikacji: <hash> / <hash>
- `git status --porcelain --untracked-files=no` przed / po: <wynik> / <wynik>
- Zgodne: tak / nie (różnica unieważnia werdykt)

## Problemy do poprawy

Tylko przy werdykcie „do poprawy”. Od najważniejszego.

1. **<krótka nazwa>** – <co jest nie tak, gdzie, którego kryterium dotyczy>

## Uwagi poza kryteriami

<Rzeczy zauważone przy przeglądzie diffu, które nie blokują zaliczenia. Opcjonalnie.>
