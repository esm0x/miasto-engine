# Status danych

Aktualizacja: 2026-12-09T03:47:37 (czas UTC runnera CI). Generowane przez `scraper/health.py` po każdym przebiegu; nie edytuj ręcznie.

Zgłoszenie na GitHubie otwiera się, gdy źródło zawiedzie 2 przebiegi z rzędu, i zamyka samo, gdy wróci.

## lubomia

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-09 03:44 | 3 | lubomia.pl (3) |
| Wiadomości | ✅ | 2026-12-09 03:44 | 74 | GOKSiR Lubomia (19), IMGW (2), Radio 90 (23), lubomia.pl (30) |
| Punkty odpadów | ✅ | 2026-12-09 03:44 | 60 | punkty (1), słownik (59) |
| Sport | ✅ | 2026-12-09 03:44 | 94 | naprzod-syrynia (32), silesia-lubomia (32), wypoczynek-bukow (30) |
| Transport | ✅ | 2026-12-09 03:44 | 93 | przystanki (93) |
| Odpady | ✅ | 2026-12-09 03:44 | 9 | rejony (9) |

## rybnik

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ❌ | 2026-12-09 03:47 | 116 | DK Boguszowice (20), DK Chwałowice (6), TZR (30), biletyna.pl (60) |
| Wiadomości | ❌ | 2026-12-09 03:47 | 120 | IMGW (2), Radio 90 (30), nowiny.pl (15), rybnik.com.pl (35), rybnik.eu (33), tuRybnik.pl (5) |
| Punkty odpadów | ✅ | 2026-12-09 03:47 | 62 | punkty (3), słownik (59) |
| Sport | ✅ | 2026-12-09 03:47 | 68 | row-1964 (36), row-kobiety (16), row-zuzel (16) |
| Transport | ✅ | 2026-12-09 03:47 | 622 | przystanki (622) |
| Odpady | ✅ | 2026-12-09 03:47 | 26 | rejony (26) |

Źródła zastępcze w użyciu (dane są, ale nie z głównego źródła):

- `news/rybnik.com.pl` przez `google_news` — główne: 403 Client Error: Forbidden for url: https://www.rybnik.com.pl/feed,feed0.html

Problemy:

- `events/DK Niedobczyce` — 11× z rzędu od 2026-12-03T07:10: HTTPError: 404 Client Error: Not Found for url: https://dkniedobczyce.pl/terminarz/
- `events/iRybnik` — 3× z rzędu od 2026-12-08T01:58: HTTPError: 403 Client Error: Forbidden for url: https://irybnik.pl/wydarzenie/
- `news/tuRybnik.pl` — 67× z rzędu od 2026-11-05T19:58: 403 Client Error: Forbidden for url: https://turybnik.pl/feed/

## zory

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ⚠️ | 2026-12-09 03:44 | 1 | zory.pl (1) |
| Gazeta | ✅ | 2026-12-09 03:44 | 14 | numery (14) |
| Wiadomości | ✅ | 2026-12-09 03:44 | 100 | IMGW (2), Radio 90 (30), zory.pl (68) |
| Godziny otwarcia | ✅ | 2026-12-09 03:44 | 10 | miejsca (10) |
| Punkty odpadów | ✅ | 2026-12-09 03:44 | 320 | punkty (1), słownik (319) |
| Transport | ❌ | 2026-10-26 04:43 | 187 | przystanki (187) |
| Odpady | ✅ | 2026-12-09 03:44 | 164 | rejony (164) |

Problemy:

- `events/biletyna.pl` — 1× z rzędu od 2026-12-09T03:47: HTTPError: 403 Client Error: Forbidden for url: https://biletyna.pl/Zory
- `transit/*` — 96× z rzędu od 2026-10-26T22:41: RuntimeError: no link matching 'GTFS(^/)*\\.zip$' on https://www.zory.pl/dla-mieszkancow/bezplatna-komunikacja-miejska

