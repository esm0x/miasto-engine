# Status danych

Aktualizacja: 2026-12-06T20:30:12 (czas UTC runnera CI). Generowane przez `scraper/health.py` po każdym przebiegu; nie edytuj ręcznie.

Zgłoszenie na GitHubie otwiera się, gdy źródło zawiedzie 2 przebiegi z rzędu, i zamyka samo, gdy wróci.

## lubomia

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-06 20:28 | 9 | lubomia.pl (9) |
| Wiadomości | ✅ | 2026-12-06 20:28 | 72 | GOKSiR Lubomia (17), IMGW (2), Radio 90 (22), lubomia.pl (31) |
| Punkty odpadów | ✅ | 2026-12-06 20:28 | 60 | punkty (1), słownik (59) |
| Sport | ✅ | 2026-12-06 20:28 | 64 | naprzod-syrynia (17), silesia-lubomia (32), wypoczynek-bukow (15) |
| Transport | ✅ | 2026-12-06 20:28 | 93 | przystanki (93) |
| Odpady | ✅ | 2026-12-06 20:28 | 9 | rejony (9) |

## rybnik

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ❌ | 2026-12-06 20:29 | 151 | DK Boguszowice (18), DK Chwałowice (3), TZR (24), biletyna.pl (33), iRybnik (73) |
| Wiadomości | ❌ | 2026-12-06 20:29 | 120 | IMGW (2), Radio 90 (30), nowiny.pl (15), rybnik.com.pl (36), rybnik.eu (32), tuRybnik.pl (5) |
| Punkty odpadów | ✅ | 2026-12-06 20:29 | 62 | punkty (3), słownik (59) |
| Sport | ✅ | 2026-12-06 20:29 | 68 | row-1964 (36), row-kobiety (16), row-zuzel (16) |
| Transport | ✅ | 2026-12-06 20:29 | 622 | przystanki (622) |
| Odpady | ✅ | 2026-12-06 20:29 | 98 | rejony (98) |

Źródła zastępcze w użyciu (dane są, ale nie z głównego źródła):

- `news/rybnik.com.pl` przez `google_news` — główne: 403 Client Error: Forbidden for url: https://www.rybnik.com.pl/feed,feed0.html

Problemy:

- `events/DK Niedobczyce` — 7× z rzędu od 2026-12-03T07:10: HTTPError: 404 Client Error: Not Found for url: https://dkniedobczyce.pl/terminarz/
- `news/tuRybnik.pl` — 63× z rzędu od 2026-11-05T19:58: 403 Client Error: Forbidden for url: https://turybnik.pl/feed/

## zory

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ⚠️ | 2026-12-06 20:27 | 1 | zory.pl (1) |
| Gazeta | ✅ | 2026-12-06 20:27 | 14 | numery (14) |
| Wiadomości | ✅ | 2026-12-06 20:27 | 100 | IMGW (2), Radio 90 (30), zory.pl (68) |
| Godziny otwarcia | ✅ | 2026-12-06 20:27 | 10 | miejsca (10) |
| Punkty odpadów | ✅ | 2026-12-06 20:27 | 320 | punkty (1), słownik (319) |
| Transport | ❌ | 2026-10-26 04:43 | 187 | przystanki (187) |
| Odpady | ✅ | 2026-12-06 20:27 | 164 | rejony (164) |

Problemy:

- `events/biletyna.pl` — 1× z rzędu od 2026-12-06T20:30: HTTPError: 403 Client Error: Forbidden for url: https://biletyna.pl/Zory
- `transit/*` — 92× z rzędu od 2026-10-26T22:41: RuntimeError: no link matching 'GTFS(^/)*\\.zip$' on https://www.zory.pl/dla-mieszkancow/bezplatna-komunikacja-miejska

