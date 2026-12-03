# Status danych

Aktualizacja: 2026-12-03T07:10:05 (czas UTC runnera CI). Generowane przez `scraper/health.py` po każdym przebiegu; nie edytuj ręcznie.

Zgłoszenie na GitHubie otwiera się, gdy źródło zawiedzie 2 przebiegi z rzędu, i zamyka samo, gdy wróci.

## lubomia

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-03 07:08 | 16 | lubomia.pl (16) |
| Wiadomości | ✅ | 2026-12-03 07:08 | 70 | GOKSiR Lubomia (15), IMGW (2), Radio 90 (22), lubomia.pl (31) |
| Punkty odpadów | ✅ | 2026-12-03 07:08 | 60 | punkty (1), słownik (59) |
| Sport | ✅ | 2026-12-03 07:08 | 49 | naprzod-syrynia (17), silesia-lubomia (17), wypoczynek-bukow (15) |
| Transport | ✅ | 2026-12-03 07:08 | 93 | przystanki (93) |
| Odpady | ✅ | 2026-12-03 07:08 | 9 | rejony (9) |

## rybnik

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ⚠️ | 2026-12-03 07:09 | 188 | DK Boguszowice (19), DK Chwałowice (6), TZR (32), biletyna.pl (22), iRybnik (109) |
| Wiadomości | ❌ | 2026-12-03 07:09 | 120 | IMGW (2), Radio 90 (30), nowiny.pl (16), rybnik.com.pl (33), rybnik.eu (34), tuRybnik.pl (5) |
| Punkty odpadów | ✅ | 2026-12-03 07:09 | 62 | punkty (3), słownik (59) |
| Sport | ✅ | 2026-12-03 07:09 | 60 | row-1964 (36), row-kobiety (8), row-zuzel (16) |
| Transport | ✅ | 2026-12-03 07:09 | 622 | przystanki (622) |
| Odpady | ✅ | 2026-12-03 07:09 | 98 | rejony (98) |

Źródła zastępcze w użyciu (dane są, ale nie z głównego źródła):

- `news/rybnik.com.pl` przez `google_news` — główne: 403 Client Error: Forbidden for url: https://www.rybnik.com.pl/feed,feed0.html

Problemy:

- `events/DK Niedobczyce` — 1× z rzędu od 2026-12-03T07:10: HTTPError: 404 Client Error: Not Found for url: https://dkniedobczyce.pl/terminarz/
- `news/tuRybnik.pl` — 57× z rzędu od 2026-11-05T19:58: 403 Client Error: Forbidden for url: https://turybnik.pl/feed/

## zory

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-03 07:06 | 6 | biletyna.pl (4), zory.pl (2) |
| Gazeta | ✅ | 2026-12-03 07:06 | 14 | numery (14) |
| Wiadomości | ✅ | 2026-12-03 07:06 | 100 | IMGW (2), Radio 90 (30), zory.pl (68) |
| Godziny otwarcia | ✅ | 2026-12-03 07:06 | 10 | miejsca (10) |
| Punkty odpadów | ✅ | 2026-12-03 07:06 | 320 | punkty (1), słownik (319) |
| Transport | ❌ | 2026-10-26 04:43 | 187 | przystanki (187) |
| Odpady | ✅ | 2026-12-03 07:06 | 164 | rejony (164) |

Problemy:

- `transit/*` — 86× z rzędu od 2026-10-26T22:41: RuntimeError: no link matching 'GTFS(^/)*\\.zip$' on https://www.zory.pl/dla-mieszkancow/bezplatna-komunikacja-miejska

