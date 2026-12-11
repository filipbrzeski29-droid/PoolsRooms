# POOLROOMS

> *"Nikogo tu nie ma. Jeszcze."*

Niezależna, multiplatformowa gra eksploracyjna w klimacie *liminal space* / *poolrooms*, tworzona w silniku **Godot** z myślą o **Windows, Linux oraz Android**. Projekt skupia się na atmosferze pustych, kafelkowych przestrzeni, mgle, świetle i wodzie, z naciskiem na płynne działanie nawet na słabszym sprzęcie i urządzeniach mobilnych.

## Wygląd Gry :3
-Menu:
<img width="1282" height="721" alt="Zrzut ekranu_20261211_104750" src="https://github.com/user-attachments/assets/f9ded414-81c4-42a6-9462-4ea8b64e01d7" />
Gra:
<img width="1284" height="718" alt="Zrzut ekranu_20261211_104823" src="https://github.com/user-attachments/assets/81152ea8-bb64-44c4-8fff-c5965566b4a5" />



## O projekcie

Gra przedstawia rozległe, zamglone wnętrza basenowe i korytarze budowane modułowo z użyciem `GridMap` w Godotcie `4.7.2-stable` (renderer `gl_compatibility`). Projekt rozwijany jest z myślą o wysokiej wydajności i stabilnym `60 FPS` zarówno na komputerach ze zintegrowaną grafiką, jak i na smartfonach.

### Najważniejsze elementy (stan na ten moment)
* **Wsparcie wielu platform:** projekt rozwijany na **Windows**, **Linux** oraz **Android**.
* **Klimat Poolrooms:** kafelkowe ściany i posadzki, mgła, miękkie oświetlenie oraz strefy z wodą.
* **System zapisu i ustawień:** zapisywanie postępów (`Zapis gry` / `Wczytaj grę`) oraz menu ustawień obejmujące grafikę, dźwięk, sterowanie, rozgrywkę i informacje systemowe.
* **Optymalizacja:** budowa poziomów w oparciu o `GridMap` oraz renderowanie w `960×540` (`gl_compatibility`), pozwalające utrzymać płynność na słabszych jednostkach.

## Obsługiwane platformy

* **Windows** (PC)
* **Linux** (PC / Chromebook)
* **Android** (urządzenia mobilne)

## Środowisko i testy wydajności

Projekt był testowany i rozwijany m.in. na następującej konfiguracji:
* **Silnik:** Godot `4.7.2-stable (official)` (`gl_compatibility`)
* **Rozdzielczość renderowania:** `960×540` (okno `1920×1080` na PC)
* **Sprzęt testowy:** Acer Chromebook C314 (Intel Celeron N4020, 4 GB RAM, `Mesa Intel(R) UHD Graphics 600`), system uruchamiany z karty microSD 128 GB (Kingston High Endurance A1)

## Plany na rozwój

* [ ] Rozbudowa kolejnych pokoi i stref w `GridMap`
* [ ] Dopracowanie interfejsu i sterowania dotykowego pod Androida
* [ ] Dodanie efektów dźwiękowych i ambientu
* [ ] Dalsze dopracowanie fizyki wody i grafiki :3

