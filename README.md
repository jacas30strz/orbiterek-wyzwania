# Grabnik Wyzwania — Orbitrek i Rower (PWA)

Aplikacja internetowa (Progressive Web App) do śledzenia wirtualnych wyzwań treningowych dla **2 osób**, przystosowana do instalacji na ekranie głównym telefonu (Android i iOS) oraz pracy w trybie offline.

## Dostępne trasy

| Trasa | Dyscyplina | Dystans całkowity | Liczba etapów | Przebieg |
| :--- | :--- | :---: | :---: | :--- |
| **Grabnik – Kraków** | Orbitrek | **552 km** | 109 etapów (~5 km) | Grabnik → Ełk → Łomża → Warszawa → Radom → Kielce → Kraków |
| **Grabnik – Ateny** | Rower | **2 380 km** | 140 etapów (~17 km) | Polska → Słowacja → Węgry → Serbia → Macedonia Płn. → Grecja |

## Główne funkcje
- **Tryb dla 2 uczestników** — niezależne liczniki kilometrów, edycja imion oraz dwa znaczniki na wspólnej mapie trasy.
- **Zapis lokalny + eksport/import** — automatyczny zapis w pamięci przeglądarki (`localStorage`) oraz możliwość przenoszenia wyników między urządzeniami za pomocą krótkiego kodu lub pliku `.json`.
- **Tryb offline (PWA)** — po pierwszym uruchomieniu aplikacja działa bez dostępu do internetu dzięki `sw.js`.
- **Dyplom ukończenia** — automatyczne odblokowanie dyplomu po osiągnięciu 100% dystansu na wybranej trasie.

## Zawartość paczki
- `index.html` — główny interfejs i logika aplikacji
- `manifest.json` — konfiguracja instalacji PWA
- `sw.js` — Service Worker obsługujący pamięć podręczną offline
- `icon-192.png` / `icon-512.png` — ikony aplikacji na ekran główny telefonu
- `README.md` — dokumentacja repozytorium

## Szybkie wdrożenie na GitHub Pages
1. Utwórz nowe publiczne repozytorium na GitHubie (np. `grabnik-wyzwania`).
2. Wgraj wszystkie pliki z paczki do głównego katalogu repozytorium.
3. Wejdź w **Settings → Pages**, jako źródło wybierz gałąź `main` oraz folder `/ (root)` i kliknij **Save**.
4. Otwórz wygenerowany link `https://TWOJ_LOGIN.github.io/grabnik-wyzwania/` w telefonie i wybierz **Dodaj do ekranu głównego**.
