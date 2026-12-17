# Status danych

Aktualizacja: 2026-12-17T13:00:58 (czas UTC runnera CI). Generowane przez `scraper/health.py` po każdym przebiegu; nie edytuj ręcznie.

Zgłoszenie na GitHubie otwiera się, gdy źródło zawiedzie 2 przebiegi z rzędu, i zamyka samo, gdy wróci.

## lubomia

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-17 12:57 | 2 | lubomia.pl (2) |
| Wiadomości | ✅ | 2026-12-17 12:57 | 71 | GOKSiR Lubomia (17), IMGW (1), Radio 90 (23), lubomia.pl (30) |
| Punkty odpadów | ✅ | 2026-12-17 12:57 | 60 | punkty (1), słownik (59) |
| Sport | ✅ | 2026-12-17 12:57 | 94 | naprzod-syrynia (32), silesia-lubomia (32), wypoczynek-bukow (30) |
| Transport | ✅ | 2026-12-17 12:57 | 97 | przystanki (97) |
| Odpady | ✅ | 2026-12-17 12:57 | 9 | rejony (9) |

## rybnik

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ❌ | 2026-12-17 13:00 | 133 | DK Boguszowice (23), DK Chwałowice (2), TZR (21), biletyna.pl (20), iRybnik (67) |
| Wiadomości | ❌ | 2026-12-17 13:00 | 120 | IMGW (1), Radio 90 (27), nowiny.pl (16), rybnik.com.pl (44), rybnik.eu (27), tuRybnik.pl (5) |
| Punkty odpadów | ✅ | 2026-12-17 13:00 | 62 | punkty (3), słownik (59) |
| Sport | ✅ | 2026-12-17 13:00 | 68 | row-1964 (36), row-kobiety (16), row-zuzel (16) |
| Transport | ✅ | 2026-12-17 13:00 | 622 | przystanki (622) |
| Odpady | ✅ | 2026-12-17 13:00 | 98 | rejony (98) |

Problemy:

- `events/DK Niedobczyce` — 24× z rzędu od 2026-12-03T07:10: HTTPError: 404 Client Error: Not Found for url: https://dkniedobczyce.pl/terminarz/
- `news/tuRybnik.pl` — 80× z rzędu od 2026-11-05T19:58: 403 Client Error: Forbidden for url: https://turybnik.pl/feed/

## zory

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-17 12:57 | 9 | biletyna.pl (5), zory.pl (4) |
| Gazeta | ✅ | 2026-12-17 12:57 | 15 | numery (15) |
| Wiadomości | ✅ | 2026-12-17 12:57 | 100 | IMGW (1), Radio 90 (30), zory.pl (69) |
| Godziny otwarcia | ✅ | 2026-12-17 12:57 | 10 | miejsca (10) |
| Punkty odpadów | ✅ | 2026-12-17 12:57 | 320 | punkty (1), słownik (319) |
| Transport | ❌ | 2026-10-26 04:43 | 187 | przystanki (187) |
| Odpady | ✅ | 2026-12-17 12:57 | 164 | rejony (164) |

Problemy:

- `transit/*` — 109× z rzędu od 2026-10-26T22:41: RuntimeError: no link matching 'GTFS(^/)*\\.zip$' on https://www.zory.pl/dla-mieszkancow/bezplatna-komunikacja-miejska

