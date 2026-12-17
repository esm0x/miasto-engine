# Status danych

Aktualizacja: 2026-12-17T22:03:51 (czas UTC runnera CI). Generowane przez `scraper/health.py` po każdym przebiegu; nie edytuj ręcznie.

Zgłoszenie na GitHubie otwiera się, gdy źródło zawiedzie 2 przebiegi z rzędu, i zamyka samo, gdy wróci.

## lubomia

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-17 22:02 | 2 | lubomia.pl (2) |
| Wiadomości | ✅ | 2026-12-17 22:02 | 71 | GOKSiR Lubomia (17), IMGW (1), Radio 90 (23), lubomia.pl (30) |
| Punkty odpadów | ✅ | 2026-12-17 22:02 | 60 | punkty (1), słownik (59) |
| Sport | ✅ | 2026-12-17 22:02 | 94 | naprzod-syrynia (32), silesia-lubomia (32), wypoczynek-bukow (30) |
| Transport | ✅ | 2026-12-17 22:02 | 97 | przystanki (97) |
| Odpady | ✅ | 2026-12-17 22:02 | 9 | rejony (9) |

## rybnik

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ❌ | 2026-12-17 22:03 | 141 | DK Boguszowice (23), DK Chwałowice (2), TZR (19), biletyna.pl (32), iRybnik (65) |
| Wiadomości | ❌ | 2026-12-17 22:03 | 120 | IMGW (1), Radio 90 (30), nowiny.pl (15), rybnik.com.pl (35), rybnik.eu (34), tuRybnik.pl (5) |
| Punkty odpadów | ✅ | 2026-12-17 22:03 | 62 | punkty (3), słownik (59) |
| Sport | ✅ | 2026-12-17 22:03 | 68 | row-1964 (36), row-kobiety (16), row-zuzel (16) |
| Transport | ✅ | 2026-12-17 22:03 | 622 | przystanki (622) |
| Odpady | ✅ | 2026-12-17 22:03 | 98 | rejony (98) |

Źródła zastępcze w użyciu (dane są, ale nie z głównego źródła):

- `news/rybnik.com.pl` przez `google_news` — główne: 403 Client Error: Forbidden for url: https://www.rybnik.com.pl/feed,feed0.html

Problemy:

- `events/DK Niedobczyce` — 25× z rzędu od 2026-12-03T07:10: HTTPError: 404 Client Error: Not Found for url: https://dkniedobczyce.pl/terminarz/
- `news/tuRybnik.pl` — 81× z rzędu od 2026-11-05T19:58: 403 Client Error: Forbidden for url: https://turybnik.pl/feed/

## zory

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-17 22:01 | 9 | biletyna.pl (5), zory.pl (4) |
| Gazeta | ✅ | 2026-12-17 22:01 | 15 | numery (15) |
| Wiadomości | ✅ | 2026-12-17 22:01 | 100 | IMGW (1), Radio 90 (30), zory.pl (69) |
| Godziny otwarcia | ✅ | 2026-12-17 22:01 | 10 | miejsca (10) |
| Punkty odpadów | ✅ | 2026-12-17 22:01 | 320 | punkty (1), słownik (319) |
| Transport | ❌ | 2026-10-26 04:43 | 187 | przystanki (187) |
| Odpady | ✅ | 2026-12-17 22:01 | 164 | rejony (164) |

Problemy:

- `transit/*` — 110× z rzędu od 2026-10-26T22:41: RuntimeError: no link matching 'GTFS(^/)*\\.zip$' on https://www.zory.pl/dla-mieszkancow/bezplatna-komunikacja-miejska

