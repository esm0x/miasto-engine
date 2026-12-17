# Status danych

Aktualizacja: 2026-12-17T05:48:07 (czas UTC runnera CI). Generowane przez `scraper/health.py` po każdym przebiegu; nie edytuj ręcznie.

Zgłoszenie na GitHubie otwiera się, gdy źródło zawiedzie 2 przebiegi z rzędu, i zamyka samo, gdy wróci.

## lubomia

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-17 05:47 | 2 | lubomia.pl (2) |
| Wiadomości | ✅ | 2026-12-17 05:47 | 71 | GOKSiR Lubomia (17), IMGW (1), Radio 90 (23), lubomia.pl (30) |
| Punkty odpadów | ✅ | 2026-12-17 05:47 | 60 | punkty (1), słownik (59) |
| Sport | ✅ | 2026-12-17 05:47 | 94 | naprzod-syrynia (32), silesia-lubomia (32), wypoczynek-bukow (30) |
| Transport | ✅ | 2026-12-17 05:47 | 97 | przystanki (97) |
| Odpady | ✅ | 2026-12-17 05:47 | 9 | rejony (9) |

## rybnik

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ❌ | 2026-12-17 05:47 | 115 | DK Boguszowice (22), DK Chwałowice (3), TZR (23), iRybnik (67) |
| Wiadomości | ❌ | 2026-12-17 05:47 | 120 | IMGW (1), Radio 90 (28), nowiny.pl (15), rybnik.com.pl (44), rybnik.eu (27), tuRybnik.pl (5) |
| Punkty odpadów | ❌ | 2026-12-17 00:02 | 62 | punkty (3), słownik (59) |
| Sport | ✅ | 2026-12-17 05:47 | 68 | row-1964 (36), row-kobiety (16), row-zuzel (16) |
| Transport | ✅ | 2026-12-17 05:47 | 622 | przystanki (622) |
| Odpady | ❌ | 2026-12-17 00:02 | 98 | rejony (98) |

Problemy:

- `events/DK Niedobczyce` — 23× z rzędu od 2026-12-03T07:10: HTTPError: 404 Client Error: Not Found for url: https://dkniedobczyce.pl/terminarz/
- `events/biletyna.pl` — 1× z rzędu od 2026-12-17T05:48: HTTPError: 403 Client Error: Forbidden for url: https://biletyna.pl/Rybnik
- `news/rybnik.eu/dla-mieszkancow/aktualnosci` — 1× z rzędu od 2026-12-17T05:48: 415 Client Error: Unsupported Media Type for url: https://www.rybnik.eu/dla-mieszkancow/aktualnosci
- `news/rybnik.eu/dla-mieszkancow/aktualnosci/kategoria/inwestycje` — 1× z rzędu od 2026-12-17T05:48: 415 Client Error: Unsupported Media Type for url: https://www.rybnik.eu/dla-mieszkancow/aktualnosci/kategoria/inwestycje
- `news/rybnik.eu/dla-mieszkancow/aktualnosci/kategoria/komunikacja` — 1× z rzędu od 2026-12-17T05:48: 415 Client Error: Unsupported Media Type for url: https://www.rybnik.eu/dla-mieszkancow/aktualnosci/kategoria/komunikacja
- `news/rybnik.eu/dla-mieszkancow/aktualnosci/kategoria/komunikaty` — 1× z rzędu od 2026-12-17T05:48: 415 Client Error: Unsupported Media Type for url: https://www.rybnik.eu/dla-mieszkancow/aktualnosci/kategoria/komunikaty
- `news/tuRybnik.pl` — 79× z rzędu od 2026-11-05T19:58: 403 Client Error: Forbidden for url: https://turybnik.pl/feed/
- `points/*` — 1× z rzędu od 2026-12-17T05:48: ContractError: waste_points.json: 1 contract violation(s) - gpzon: empty address — worse than no entry at all
- `waste/*` — 1× z rzędu od 2026-12-17T05:48: RuntimeError: waste: no rejony for 2026 (()); keeping the previous file

## zory

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-17 05:47 | 9 | biletyna.pl (5), zory.pl (4) |
| Gazeta | ✅ | 2026-12-17 05:47 | 15 | numery (15) |
| Wiadomości | ✅ | 2026-12-17 05:47 | 100 | IMGW (1), Radio 90 (30), zory.pl (69) |
| Godziny otwarcia | ✅ | 2026-12-17 05:47 | 10 | miejsca (10) |
| Punkty odpadów | ✅ | 2026-12-17 05:47 | 320 | punkty (1), słownik (319) |
| Transport | ❌ | 2026-10-26 04:43 | 187 | przystanki (187) |
| Odpady | ✅ | 2026-12-17 05:47 | 164 | rejony (164) |

Problemy:

- `transit/*` — 108× z rzędu od 2026-10-26T22:41: RuntimeError: no link matching 'GTFS(^/)*\\.zip$' on https://www.zory.pl/dla-mieszkancow/bezplatna-komunikacja-miejska

