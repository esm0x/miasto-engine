# Status danych

Aktualizacja: 2026-12-07T08:02:54 (czas UTC runnera CI). Generowane przez `scraper/health.py` po każdym przebiegu; nie edytuj ręcznie.

Zgłoszenie na GitHubie otwiera się, gdy źródło zawiedzie 2 przebiegi z rzędu, i zamyka samo, gdy wróci.

## lubomia

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-07 08:01 | 7 | lubomia.pl (7) |
| Wiadomości | ✅ | 2026-12-07 08:01 | 72 | GOKSiR Lubomia (17), IMGW (2), Radio 90 (22), lubomia.pl (31) |
| Punkty odpadów | ✅ | 2026-12-07 08:01 | 60 | punkty (1), słownik (59) |
| Sport | ✅ | 2026-12-07 08:01 | 94 | naprzod-syrynia (32), silesia-lubomia (32), wypoczynek-bukow (30) |
| Transport | ✅ | 2026-12-07 08:01 | 93 | przystanki (93) |
| Odpady | ✅ | 2026-12-07 08:01 | 9 | rejony (9) |

## rybnik

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ❌ | 2026-12-07 08:02 | 139 | DK Boguszowice (18), DK Chwałowice (4), TZR (27), biletyna.pl (21), iRybnik (69) |
| Wiadomości | ❌ | 2026-12-07 08:02 | 120 | IMGW (2), Radio 90 (30), nowiny.pl (15), rybnik.com.pl (36), rybnik.eu (32), tuRybnik.pl (5) |
| Punkty odpadów | ✅ | 2026-12-07 08:02 | 62 | punkty (3), słownik (59) |
| Sport | ✅ | 2026-12-07 08:02 | 68 | row-1964 (36), row-kobiety (16), row-zuzel (16) |
| Transport | ✅ | 2026-12-07 08:02 | 622 | przystanki (622) |
| Odpady | ✅ | 2026-12-07 08:02 | 98 | rejony (98) |

Źródła zastępcze w użyciu (dane są, ale nie z głównego źródła):

- `news/rybnik.com.pl` przez `google_news` — główne: 403 Client Error: Forbidden for url: https://www.rybnik.com.pl/feed,feed0.html

Problemy:

- `events/DK Niedobczyce` — 8× z rzędu od 2026-12-03T07:10: HTTPError: 404 Client Error: Not Found for url: https://dkniedobczyce.pl/terminarz/
- `news/tuRybnik.pl` — 64× z rzędu od 2026-11-05T19:58: 403 Client Error: Forbidden for url: https://turybnik.pl/feed/

## zory

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-07 08:00 | 5 | biletyna.pl (4), zory.pl (1) |
| Gazeta | ✅ | 2026-12-07 08:00 | 14 | numery (14) |
| Wiadomości | ✅ | 2026-12-07 08:00 | 100 | IMGW (2), Radio 90 (30), zory.pl (68) |
| Godziny otwarcia | ✅ | 2026-12-07 08:00 | 10 | miejsca (10) |
| Punkty odpadów | ✅ | 2026-12-07 08:00 | 320 | punkty (1), słownik (319) |
| Transport | ❌ | 2026-10-26 04:43 | 187 | przystanki (187) |
| Odpady | ✅ | 2026-12-07 08:00 | 164 | rejony (164) |

Problemy:

- `transit/*` — 93× z rzędu od 2026-10-26T22:41: RuntimeError: no link matching 'GTFS(^/)*\\.zip$' on https://www.zory.pl/dla-mieszkancow/bezplatna-komunikacja-miejska

