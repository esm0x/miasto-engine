# Status danych

Aktualizacja: 2026-12-12T05:53:07 (czas UTC runnera CI). Generowane przez `scraper/health.py` po każdym przebiegu; nie edytuj ręcznie.

Zgłoszenie na GitHubie otwiera się, gdy źródło zawiedzie 2 przebiegi z rzędu, i zamyka samo, gdy wróci.

## lubomia

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-12 05:50 | 3 | lubomia.pl (3) |
| Wiadomości | ✅ | 2026-12-12 05:50 | 56 | IMGW (2), Radio 90 (23), lubomia.pl (31) |
| Punkty odpadów | ✅ | 2026-12-12 05:50 | 60 | punkty (1), słownik (59) |
| Sport | ✅ | 2026-12-12 05:50 | 94 | naprzod-syrynia (32), silesia-lubomia (32), wypoczynek-bukow (30) |
| Transport | ✅ | 2026-12-12 05:50 | 93 | przystanki (93) |
| Odpady | ✅ | 2026-12-12 05:50 | 9 | rejony (9) |

## rybnik

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ❌ | 2026-12-12 05:52 | 143 | DK Boguszowice (23), DK Chwałowice (3), TZR (23), biletyna.pl (36), iRybnik (58) |
| Wiadomości | ❌ | 2026-12-12 05:52 | 120 | IMGW (2), Radio 90 (30), nowiny.pl (15), rybnik.com.pl (35), rybnik.eu (33), tuRybnik.pl (5) |
| Punkty odpadów | ✅ | 2026-12-12 05:52 | 62 | punkty (3), słownik (59) |
| Sport | ✅ | 2026-12-12 05:52 | 68 | row-1964 (36), row-kobiety (16), row-zuzel (16) |
| Transport | ✅ | 2026-12-12 05:52 | 622 | przystanki (622) |
| Odpady | ✅ | 2026-12-12 05:52 | 98 | rejony (98) |

Źródła zastępcze w użyciu (dane są, ale nie z głównego źródła):

- `news/rybnik.com.pl` przez `google_news` — główne: 403 Client Error: Forbidden for url: https://www.rybnik.com.pl/feed,feed0.html

Problemy:

- `events/DK Niedobczyce` — 15× z rzędu od 2026-12-03T07:10: HTTPError: 404 Client Error: Not Found for url: https://dkniedobczyce.pl/terminarz/
- `news/tuRybnik.pl` — 71× z rzędu od 2026-11-05T19:58: 403 Client Error: Forbidden for url: https://turybnik.pl/feed/

## zory

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-12 05:50 | 6 | biletyna.pl (5), zory.pl (1) |
| Gazeta | ✅ | 2026-12-12 05:50 | 14 | numery (14) |
| Wiadomości | ✅ | 2026-12-12 05:50 | 100 | IMGW (2), Radio 90 (30), zory.pl (68) |
| Godziny otwarcia | ✅ | 2026-12-12 05:50 | 10 | miejsca (10) |
| Punkty odpadów | ✅ | 2026-12-12 05:50 | 320 | punkty (1), słownik (319) |
| Transport | ❌ | 2026-10-26 04:43 | 187 | przystanki (187) |
| Odpady | ✅ | 2026-12-12 05:50 | 164 | rejony (164) |

Problemy:

- `transit/*` — 100× z rzędu od 2026-10-26T22:41: RuntimeError: no link matching 'GTFS(^/)*\\.zip$' on https://www.zory.pl/dla-mieszkancow/bezplatna-komunikacja-miejska

