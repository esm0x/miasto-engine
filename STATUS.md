# Status danych

Aktualizacja: 2026-12-06T07:29:34 (czas UTC runnera CI). Generowane przez `scraper/health.py` po każdym przebiegu; nie edytuj ręcznie.

Zgłoszenie na GitHubie otwiera się, gdy źródło zawiedzie 2 przebiegi z rzędu, i zamyka samo, gdy wróci.

## lubomia

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-06 07:27 | 9 | lubomia.pl (9) |
| Wiadomości | ✅ | 2026-12-06 07:27 | 72 | GOKSiR Lubomia (17), IMGW (2), Radio 90 (22), lubomia.pl (31) |
| Punkty odpadów | ✅ | 2026-12-06 07:27 | 60 | punkty (1), słownik (59) |
| Sport | ✅ | 2026-12-06 07:27 | 49 | naprzod-syrynia (17), silesia-lubomia (17), wypoczynek-bukow (15) |
| Transport | ✅ | 2026-12-06 07:27 | 93 | przystanki (93) |
| Odpady | ✅ | 2026-12-06 07:27 | 9 | rejony (9) |

## rybnik

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ❌ | 2026-12-06 07:29 | 152 | DK Boguszowice (19), DK Chwałowice (4), TZR (29), biletyna.pl (20), iRybnik (80) |
| Wiadomości | ❌ | 2026-12-06 07:29 | 120 | IMGW (2), Radio 90 (30), nowiny.pl (15), rybnik.com.pl (42), rybnik.eu (26), tuRybnik.pl (5) |
| Punkty odpadów | ✅ | 2026-12-06 07:29 | 62 | punkty (3), słownik (59) |
| Sport | ✅ | 2026-12-06 07:29 | 68 | row-1964 (36), row-kobiety (16), row-zuzel (16) |
| Transport | ✅ | 2026-12-06 07:29 | 622 | przystanki (622) |
| Odpady | ✅ | 2026-12-06 07:29 | 98 | rejony (98) |

Problemy:

- `events/DK Niedobczyce` — 6× z rzędu od 2026-12-03T07:10: HTTPError: 404 Client Error: Not Found for url: https://dkniedobczyce.pl/terminarz/
- `news/tuRybnik.pl` — 62× z rzędu od 2026-11-05T19:58: 403 Client Error: Forbidden for url: https://turybnik.pl/feed/

## zory

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-06 07:26 | 6 | biletyna.pl (4), zory.pl (2) |
| Gazeta | ✅ | 2026-12-06 07:26 | 14 | numery (14) |
| Wiadomości | ✅ | 2026-12-06 07:26 | 100 | IMGW (2), Radio 90 (30), zory.pl (68) |
| Godziny otwarcia | ✅ | 2026-12-06 07:26 | 10 | miejsca (10) |
| Punkty odpadów | ✅ | 2026-12-06 07:26 | 320 | punkty (1), słownik (319) |
| Transport | ❌ | 2026-10-26 04:43 | 187 | przystanki (187) |
| Odpady | ✅ | 2026-12-06 07:26 | 164 | rejony (164) |

Problemy:

- `transit/*` — 91× z rzędu od 2026-10-26T22:41: RuntimeError: no link matching 'GTFS(^/)*\\.zip$' on https://www.zory.pl/dla-mieszkancow/bezplatna-komunikacja-miejska

