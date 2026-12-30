# Programowanie funkcyjne — Haskell

Materiały do nauki podstaw Haskella oraz interaktywne quizy do wykładów 1–6.

- [Spis notatek](Notatki/README.md)
- [Wykład 1](Notatki/w1/README.md)
- [Wykład 2](Notatki/w2/README.md)
- [Wykład 3](Notatki/w3/README.md)
- [Instrukcja quizów](Notatki/quizy/README.md)

[Materiały do nauki online](https://cinek477.github.io/Prog-Funk/Notatki/materialy/index.html) — pełne rozdziały z wykładów 1–6, przykłady i zadania z odsłanianymi odpowiedziami.

## Quizy

[Quiz z wykładu 6 — monady](https://cinek477.github.io/Prog-Funk/Notatki/quizy/index.html?wyklad=6) — 100 zadań, w tym 20 z lukami w kodzie.

[Uruchom quiz online](https://cinek477.github.io/Prog-Funk/Notatki/quizy/index.html) — bez pobierania plików, także na telefonie.

Po pobraniu repozytorium otwórz `Notatki/quizy/index.html` w przeglądarce. Quiz działa lokalnie bez internetu; nie wymaga instalacji zależności. Podgląd pliku HTML w serwisie GitHub pokazuje kod źródłowy, więc plik należy najpierw pobrać.

Baza zawiera 638 pytań, tryb nauki i kartkówki, filtrowanie tematów oraz powtórki błędnych odpowiedzi.

## Przykłady Haskella

Do uruchomienia kodu potrzebny jest GHC, np.:

```text
runghc Lab1.hs
runghc Notatki/w3/Przyklady.hs
```

Notatki są opracowaniem edukacyjnym z dodatkowymi objaśnieniami i ćwiczeniami. Fragmenty w rozdziałach są niezależnymi przykładami; nie wszystkie należy łączyć w jeden moduł.


Po zmianie źródłowych notatek Markdown przebuduj podręcznik poleceniem "python scripts/build-study.py".
