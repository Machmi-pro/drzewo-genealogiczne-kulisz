# Drzewo genealogiczne Kulisz

Strona o historii rodziny Kulisz. Strona główna: Zenon Kulisz (1922–1973) i Irma Kulisz (1923–2004).
Wygląd i generator pochodzą z repozytorium [drzewo-genealogiczne](https://github.com/Machmi-pro/drzewo-genealogiczne), dane są osobne.

## Struktura

| Ścieżka | Do czego służy |
| --- | --- |
| `index.html` | Strona główna (Zenon i Irma). |
| `drzewo.html` | Podsumowanie: całe drzewo i widok listy. |
| `*.html`, `styl.css`, `drzewo.css`, `strona.js`, `drzewo.js` | Gotowa strona. Tworzy ją generator, nie edytuj ręcznie. |
| `zdjecia/`, `skany/` | Zdjęcia oraz skany aktów i dokumentów. |
| `zrodlo/dane/rodzina.json` | Dane wszystkich osób. Tu dodajesz nowe. |
| `zrodlo/zasoby/` | Oryginały plików wyglądu i działania strony. |
| `zrodlo/zbuduj.py` | Generator strony. |

## Jak zmienić stronę

1. Zmień dane w `zrodlo/dane/rodzina.json` albo wygląd w `zrodlo/zasoby/`.
2. Zbuduj: `python3 zrodlo/zbuduj.py` (Python 3.12 lub nowszy, bez dodatkowych pakietów).
3. Sprawdź `index.html` w przeglądarce, potem zatwierdź i wypchnij zmiany.

## Jak dodać parę (np. rodziców Zenona)

Dopisz w `"pary"` nowy wpis z własnym `"id"` i `"pokolenie": 2`, a u Zenona ustaw `"rodzice"` na to `id`
oraz `"ojciec"` i `"matka"` (imiona i nazwiska). Menu, drzewo i linki uzupełnią się same.

```json
{"id": "imie-i-imie", "pokolenie": 2,
 "on": {"imie": "…", "nazwisko": "…"}, "ona": {"imie": "…", "nazwisko": "…"},
 "dzieci": [{"imie": "Zenon", "strona": "zenon-i-irma"}]}
```

## Pola osoby i pary

- Osoba: `ur`, `zm` (lata), `ur_data`, `ur_miejsce`, `zm_data`, `zm_miejsce`, `fakty`, `uwaga` oraz `portret` (`plik`, `podpis`, `zrodlo`, a przy bardzo małym zdjęciu `"maly": true`). Nieznanych pól nie wpisuj, wtedy nie pokażą się na stronie.
- Dzieci: `"dzieci": [{"imie": "…"}]`.
- Opowieść: `"tresc"` to lista rozdziałów (`tytul`, `lata`, `historie`). Elementy historii: `akapit`, `punkty`, `zdjecie`, `galeria`, `transkrypcja`, `przypis`, `akt`.
- Akty: pełny tekst każdego aktu jest raz w `"akty"` (`jezyk`, `oryginal`, `przeklad`, `uwaga`), a w historii wstawia go element `{"akt": "klucz"}`. Akt po polsku nie potrzebuje pola `przeklad`. Miejsca nieczytelne oznaczaj w nawiasie kwadratowym.

## GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → **main**, folder **/ (root)** → Save.
