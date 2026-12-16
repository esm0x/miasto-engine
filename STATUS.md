# Status danych

Aktualizacja: 2026-12-16T05:58:57 (czas UTC runnera CI). Generowane przez `scraper/health.py` po każdym przebiegu; nie edytuj ręcznie.

Zgłoszenie na GitHubie otwiera się, gdy źródło zawiedzie 2 przebiegi z rzędu, i zamyka samo, gdy wróci.

## lubomia

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-16 05:55 | 2 | lubomia.pl (2) |
| Wiadomości | ✅ | 2026-12-16 05:55 | 71 | GOKSiR Lubomia (17), IMGW (1), Radio 90 (23), lubomia.pl (30) |
| Punkty odpadów | ✅ | 2026-12-16 05:55 | 60 | punkty (1), słownik (59) |
| Sport | ✅ | 2026-12-16 05:55 | 94 | naprzod-syrynia (32), silesia-lubomia (32), wypoczynek-bukow (30) |
| Transport | ✅ | 2026-12-16 05:55 | 93 | przystanki (93) |
| Odpady | ✅ | 2026-12-16 05:55 | 9 | rejony (9) |

## rybnik

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ❌ | 2026-12-16 05:58 | 145 | DK Boguszowice (22), DK Chwałowice (2), TZR (18), biletyna.pl (33), iRybnik (70) |
| Wiadomości | ❌ | 2026-12-16 05:58 | 120 | IMGW (1), Radio 90 (30), nowiny.pl (15), rybnik.com.pl (35), rybnik.eu (34), tuRybnik.pl (5) |
| Punkty odpadów | ✅ | 2026-12-16 05:58 | 62 | punkty (3), słownik (59) |
| Sport | ✅ | 2026-12-16 05:58 | 68 | row-1964 (36), row-kobiety (16), row-zuzel (16) |
| Transport | ✅ | 2026-12-16 05:58 | 622 | przystanki (622) |
| Odpady | ✅ | 2026-12-16 05:58 | 98 | rejony (98) |

Źródła zastępcze w użyciu (dane są, ale nie z głównego źródła):

- `news/rybnik.com.pl` przez `google_news` — główne: 403 Client Error: Forbidden for url: https://www.rybnik.com.pl/feed,feed0.html

Problemy:

- `events/DK Niedobczyce` — 20× z rzędu od 2026-12-03T07:10: HTTPError: 404 Client Error: Not Found for url: https://dkniedobczyce.pl/terminarz/
- `news/tuRybnik.pl` — 76× z rzędu od 2026-11-05T19:58: 403 Client Error: Forbidden for url: https://turybnik.pl/feed/

## zory

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-16 05:55 | 9 | biletyna.pl (5), zory.pl (4) |
| Gazeta | ✅ | 2026-12-16 05:55 | 15 | numery (15) |
| Wiadomości | ✅ | 2026-12-16 05:55 | 100 | IMGW (1), Radio 90 (30), zory.pl (69) |
| Godziny otwarcia | ✅ | 2026-12-16 05:55 | 10 | miejsca (10) |
| Punkty odpadów | ✅ | 2026-12-16 05:55 | 320 | punkty (1), słownik (319) |
| Transport | ❌ | 2026-10-26 04:43 | 187 | przystanki (187) |
| Odpady | ✅ | 2026-12-16 05:55 | 164 | rejony (164) |

Problemy:

- `transit/*` — 105× z rzędu od 2026-10-26T22:41: RuntimeError: no link matching 'GTFS(^/)*\\.zip$' on https://www.zory.pl/dla-mieszkancow/bezplatna-komunikacja-miejska

