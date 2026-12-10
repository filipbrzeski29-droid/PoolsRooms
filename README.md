# POOLROOMS

> *"Nikogo tu nie ma. Jeszcze."*

Niezależna gra eksploracyjna w klimacie *liminal space* / *poolrooms*, tworzona w silniku **Godot**. Projekt skupia się na atmosferze pustych, kafelkowych przestrzeni, mgle, świetle i wodzie, z naciskiem na płynne działanie nawet na słabszym sprzęcie.

## O projekcie

Gra przedstawia rozległe, zamglone wnętrza basenowe i korytarze budowane modułowo z użyciem `GridMap` w Godotcie `4.7.2-stable` (renderer `gl_compatibility`). Projekt rozwijany jest z myślą o wysokiej wydajności i stabilnym `60 FPS` nawet na zintegrowanej grafice oraz ograniczonych zasobach sprzętowych.

### Najważniejsze elementy (stan na ten moment)
* **Klimat Poolrooms:** kafelkowe ściany i posadzki, mgła, miękkie oświetlenie oraz strefy z wodą.
* **System zapisu i ustawień:** zapisywanie postępów (`Zapis gry` / `Wczytaj grę`) oraz menu ustawień obejmujące m.in. grafikę, dźwięk, sterowanie, rozgrywkę i informacje systemowe.
* **Optymalizacja:** budowa poziomów w oparciu o `GridMap` oraz renderowanie w `960×540` (`gl_compatibility`), pozwalające utrzymać płynność na słabszych jednostkach.

## Środowisko i testy wydajności

Projekt był testowany i rozwijany m.in. na następującej konfiguracji:
* **Silnik:** Godot `4.7.2-stable (official)` (`gl_compatibility`)
* **Rozdzielczość renderowania:** `960×540` (okno `1920×1080`)
* **Sprzęt testowy:** Acer Chromebook C314 (Intel Celeron N4020, 4 GB RAM, `Mesa Intel(R) UHD Graphics 600`), system uruchamiany z karty microSD 128 GB (Kingston High Endurance A1)

## Sterowanie

* [WPISZ STEROWANIE, NP. `WASD` / strzałki – ruch]
* [WPISZ STEROWANIE, NP. `Mysz` – rozglądanie się]
* [WPISZ STEROWANIE, NP. `Shift` – bieg]
* [WPISZ STEROWANIE, NP. `Esc` – pauza / ustawienia]

## Plany na rozwój

* [ ] Rozbudowa kolejnych pokoi i stref w `GridMap`
* [ ] Dodanie efektów dźwiękowych i ambientu
* [ ] Dalsze dopracowanie fizyki wody i oświetlenia
* [ ] [WPISZ WŁASNY POMYSŁ, NP. sekrety / cel eksploracji]

## Uruchomienie projektu

1. Pobierz i zainstaluj **Godot Engine** w wersji `4.7.2-stable` (lub kompatybilnej).
2. Sklonuj repozytorium:
   ```bash
   git clone [LINK_DO_TWOJEGO_REPOZYTORIUM]
