# Status danych

Aktualizacja: 2026-11-29T20:30:59 (czas UTC runnera CI). Generowane przez `scraper/health.py` po każdym przebiegu; nie edytuj ręcznie.

Zgłoszenie na GitHubie otwiera się, gdy źródło zawiedzie 2 przebiegi z rzędu, i zamyka samo, gdy wróci.

## lubomia

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-11-29 20:29 | 16 | lubomia.pl (16) |
| Wiadomości | ✅ | 2026-11-29 20:29 | 70 | GOKSiR Lubomia (16), IMGW (1), Radio 90 (22), lubomia.pl (31) |
| Punkty odpadów | ✅ | 2026-11-29 20:29 | 60 | punkty (1), słownik (59) |
| Sport | ✅ | 2026-11-29 20:29 | 49 | naprzod-syrynia (17), silesia-lubomia (17), wypoczynek-bukow (15) |
| Transport | ✅ | 2026-11-29 20:29 | 93 | przystanki (93) |
| Odpady | ✅ | 2026-11-29 20:29 | 9 | rejony (9) |

## rybnik

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-11-29 20:30 | 119 | DK Boguszowice (15), DK Chwałowice (7), TZR (38), biletyna.pl (24), iRybnik (35) |
| Wiadomości | ❌ | 2026-11-29 20:30 | 120 | IMGW (1), Radio 90 (30), nowiny.pl (17), rybnik.com.pl (35), rybnik.eu (32), tuRybnik.pl (5) |
| Punkty odpadów | ✅ | 2026-11-29 20:30 | 62 | punkty (3), słownik (59) |
| Sport | ✅ | 2026-11-29 20:30 | 60 | row-1964 (36), row-kobiety (8), row-zuzel (16) |
| Transport | ✅ | 2026-11-29 20:30 | 622 | przystanki (622) |
| Odpady | ✅ | 2026-11-29 20:30 | 98 | rejony (98) |

Źródła zastępcze w użyciu (dane są, ale nie z głównego źródła):

- `news/rybnik.com.pl` przez `google_news` — główne: 403 Client Error: Forbidden for url: https://www.rybnik.com.pl/feed,feed0.html

Problemy:

- `news/tuRybnik.pl` — 53× z rzędu od 2026-11-05T19:58: 403 Client Error: Forbidden for url: https://turybnik.pl/feed/

## zory

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-11-29 20:29 | 8 | biletyna.pl (4), zory.pl (4) |
| Gazeta | ✅ | 2026-11-29 20:29 | 14 | numery (14) |
| Wiadomości | ✅ | 2026-11-29 20:29 | 100 | IMGW (1), Radio 90 (30), zory.pl (69) |
| Godziny otwarcia | ✅ | 2026-11-29 20:29 | 10 | miejsca (10) |
| Punkty odpadów | ✅ | 2026-11-29 20:29 | 320 | punkty (1), słownik (319) |
| Transport | ❌ | 2026-10-26 04:43 | 187 | przystanki (187) |
| Odpady | ✅ | 2026-11-29 20:29 | 164 | rejony (164) |

Problemy:

- `transit/*` — 82× z rzędu od 2026-10-26T22:41: RuntimeError: no link matching 'GTFS(^/)*\\.zip$' on https://www.zory.pl/dla-mieszkancow/bezplatna-komunikacja-miejska

