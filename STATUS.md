# Status danych

Aktualizacja: 2026-12-13T13:23:55 (czas UTC runnera CI). Generowane przez `scraper/health.py` po każdym przebiegu; nie edytuj ręcznie.

Zgłoszenie na GitHubie otwiera się, gdy źródło zawiedzie 2 przebiegi z rzędu, i zamyka samo, gdy wróci.

## lubomia

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-13 13:21 | 2 | lubomia.pl (2) |
| Wiadomości | ✅ | 2026-12-13 13:21 | 74 | GOKSiR Lubomia (19), IMGW (2), Radio 90 (23), lubomia.pl (30) |
| Punkty odpadów | ✅ | 2026-12-13 13:21 | 60 | punkty (1), słownik (59) |
| Sport | ✅ | 2026-12-13 13:21 | 94 | naprzod-syrynia (32), silesia-lubomia (32), wypoczynek-bukow (30) |
| Transport | ✅ | 2026-12-13 13:21 | 93 | przystanki (93) |
| Odpady | ✅ | 2026-12-13 13:21 | 9 | rejony (9) |

## rybnik

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ❌ | 2026-12-13 13:23 | 144 | DK Boguszowice (22), DK Chwałowice (3), TZR (24), biletyna.pl (48), iRybnik (47) |
| Wiadomości | ❌ | 2026-12-13 13:23 | 120 | IMGW (2), Radio 90 (27), nowiny.pl (15), rybnik.com.pl (44), rybnik.eu (27), tuRybnik.pl (5) |
| Punkty odpadów | ✅ | 2026-12-13 13:23 | 62 | punkty (3), słownik (59) |
| Sport | ✅ | 2026-12-13 13:23 | 68 | row-1964 (36), row-kobiety (16), row-zuzel (16) |
| Transport | ✅ | 2026-12-13 13:23 | 622 | przystanki (622) |
| Odpady | ✅ | 2026-12-13 13:23 | 98 | rejony (98) |

Problemy:

- `events/DK Niedobczyce` — 17× z rzędu od 2026-12-03T07:10: HTTPError: 404 Client Error: Not Found for url: https://dkniedobczyce.pl/terminarz/
- `news/tuRybnik.pl` — 73× z rzędu od 2026-11-05T19:58: 403 Client Error: Forbidden for url: https://turybnik.pl/feed/

## zory

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-13 13:21 | 6 | biletyna.pl (5), zory.pl (1) |
| Gazeta | ✅ | 2026-12-13 13:21 | 14 | numery (14) |
| Wiadomości | ✅ | 2026-12-13 13:21 | 100 | IMGW (2), Radio 90 (30), zory.pl (68) |
| Godziny otwarcia | ✅ | 2026-12-13 13:21 | 10 | miejsca (10) |
| Punkty odpadów | ✅ | 2026-12-13 13:21 | 320 | punkty (1), słownik (319) |
| Transport | ❌ | 2026-10-26 04:43 | 187 | przystanki (187) |
| Odpady | ✅ | 2026-12-13 13:21 | 164 | rejony (164) |

Problemy:

- `transit/*` — 102× z rzędu od 2026-10-26T22:41: RuntimeError: no link matching 'GTFS(^/)*\\.zip$' on https://www.zory.pl/dla-mieszkancow/bezplatna-komunikacja-miejska

