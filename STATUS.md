# Status danych

Aktualizacja: 2026-12-04T20:48:56 (czas UTC runnera CI). Generowane przez `scraper/health.py` po każdym przebiegu; nie edytuj ręcznie.

Zgłoszenie na GitHubie otwiera się, gdy źródło zawiedzie 2 przebiegi z rzędu, i zamyka samo, gdy wróci.

## lubomia

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-04 20:46 | 16 | lubomia.pl (16) |
| Wiadomości | ✅ | 2026-12-04 20:46 | 70 | GOKSiR Lubomia (15), IMGW (2), Radio 90 (22), lubomia.pl (31) |
| Punkty odpadów | ✅ | 2026-12-04 20:46 | 60 | punkty (1), słownik (59) |
| Sport | ✅ | 2026-12-04 20:46 | 49 | naprzod-syrynia (17), silesia-lubomia (17), wypoczynek-bukow (15) |
| Transport | ✅ | 2026-12-04 20:46 | 93 | przystanki (93) |
| Odpady | ✅ | 2026-12-04 20:46 | 9 | rejony (9) |

## rybnik

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ❌ | 2026-12-04 20:48 | 201 | DK Boguszowice (19), DK Chwałowice (5), TZR (31), biletyna.pl (46), iRybnik (100) |
| Wiadomości | ❌ | 2026-12-04 20:48 | 120 | IMGW (2), Radio 90 (30), nowiny.pl (15), rybnik.com.pl (34), rybnik.eu (34), tuRybnik.pl (5) |
| Punkty odpadów | ✅ | 2026-12-04 20:48 | 62 | punkty (3), słownik (59) |
| Sport | ✅ | 2026-12-04 20:48 | 60 | row-1964 (36), row-kobiety (8), row-zuzel (16) |
| Transport | ✅ | 2026-12-04 20:48 | 622 | przystanki (622) |
| Odpady | ✅ | 2026-12-04 20:48 | 98 | rejony (98) |

Źródła zastępcze w użyciu (dane są, ale nie z głównego źródła):

- `news/rybnik.com.pl` przez `google_news` — główne: 403 Client Error: Forbidden for url: https://www.rybnik.com.pl/feed,feed0.html

Problemy:

- `events/DK Niedobczyce` — 3× z rzędu od 2026-12-03T07:10: HTTPError: 404 Client Error: Not Found for url: https://dkniedobczyce.pl/terminarz/
- `news/tuRybnik.pl` — 59× z rzędu od 2026-11-05T19:58: 403 Client Error: Forbidden for url: https://turybnik.pl/feed/

## zory

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-04 20:46 | 6 | biletyna.pl (4), zory.pl (2) |
| Gazeta | ✅ | 2026-12-04 20:46 | 14 | numery (14) |
| Wiadomości | ✅ | 2026-12-04 20:46 | 100 | IMGW (2), Radio 90 (30), zory.pl (68) |
| Godziny otwarcia | ✅ | 2026-12-04 20:46 | 10 | miejsca (10) |
| Punkty odpadów | ✅ | 2026-12-04 20:46 | 320 | punkty (1), słownik (319) |
| Transport | ❌ | 2026-10-26 04:43 | 187 | przystanki (187) |
| Odpady | ✅ | 2026-12-04 20:46 | 164 | rejony (164) |

Problemy:

- `transit/*` — 88× z rzędu od 2026-10-26T22:41: RuntimeError: no link matching 'GTFS(^/)*\\.zip$' on https://www.zory.pl/dla-mieszkancow/bezplatna-komunikacja-miejska

