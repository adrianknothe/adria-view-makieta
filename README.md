# Adria View – interaktywna makieta

Podgląd: https://adrianknothe.github.io/adria-view-makieta/

Zwykła strona statyczna: bez instalacji, bez kompilacji i bez bazy danych.

## Uruchomienie

- Na serwerze: wgrać całą zawartość folderu, plik startowy to `index.html`.
- Na komputerze: w folderze uruchomić `python3 -m http.server` i otworzyć http://localhost:8000
  (otwarcie pliku dwuklikiem nie wystarczy, bo przeglądarka blokuje wtedy wczytywanie filmów i danych).

## Struktura

```
index.html      cała aplikacja: wygląd, logika i dane mieszkań (window.DATA)
data.json       te same dane mieszkań jako osobny plik
f5/day, night   klatki obrotu budynku, dzień i noc (JPG)
v/              filmy przejść między widokami oraz film startowy (MP4)
s/              obrazy widoków budynku, dzień i noc
r/              rzuty mieszkań: MXX.webp (miniatura) i MXX_full.webp (duży)
i/              zdjęcia do galerii
```

## Zmiana statusu mieszkania

W danych mieszkania pole `s`: `a` – wolne, `r` – zarezerwowane, `s` – sprzedane.
Zmienić je w `index.html` (window.DATA) i tak samo w `data.json`.

Karty PDF mieszkań otwierają się z serwera budstol-invest.pl. Czcionki wczytują się z Google Fonts.
