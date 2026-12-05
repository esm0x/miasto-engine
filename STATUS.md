# Status danych

Aktualizacja: 2026-12-05T07:43:42 (czas UTC runnera CI). Generowane przez `scraper/health.py` po każdym przebiegu; nie edytuj ręcznie.

Zgłoszenie na GitHubie otwiera się, gdy źródło zawiedzie 2 przebiegi z rzędu, i zamyka samo, gdy wróci.

## lubomia

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ✅ | 2026-12-05 07:41 | 11 | lubomia.pl (11) |
| Wiadomości | ✅ | 2026-12-05 07:41 | 71 | GOKSiR Lubomia (16), IMGW (2), Radio 90 (22), lubomia.pl (31) |
| Punkty odpadów | ✅ | 2026-12-05 07:41 | 60 | punkty (1), słownik (59) |
| Sport | ✅ | 2026-12-05 07:41 | 49 | naprzod-syrynia (17), silesia-lubomia (17), wypoczynek-bukow (15) |
| Transport | ✅ | 2026-12-05 07:41 | 93 | przystanki (93) |
| Odpady | ✅ | 2026-12-05 07:41 | 9 | rejony (9) |

## rybnik

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ❌ | 2026-12-05 07:43 | 182 | DK Boguszowice (19), DK Chwałowice (4), TZR (27), biletyna.pl (36), iRybnik (96) |
| Wiadomości | ❌ | 2026-12-05 07:43 | 120 | IMGW (2), Radio 90 (30), nowiny.pl (15), rybnik.com.pl (34), rybnik.eu (34), tuRybnik.pl (5) |
| Punkty odpadów | ✅ | 2026-12-05 07:43 | 62 | punkty (3), słownik (59) |
| Sport | ✅ | 2026-12-05 07:43 | 60 | row-1964 (36), row-kobiety (8), row-zuzel (16) |
| Transport | ✅ | 2026-12-05 07:43 | 622 | przystanki (622) |
| Odpady | ✅ | 2026-12-05 07:43 | 98 | rejony (98) |

Źródła zastępcze w użyciu (dane są, ale nie z głównego źródła):

- `news/rybnik.com.pl` przez `google_news` — główne: 403 Client Error: Forbidden for url: https://www.rybnik.com.pl/feed,feed0.html

Problemy:

- `events/DK Niedobczyce` — 4× z rzędu od 2026-12-03T07:10: HTTPError: 404 Client Error: Not Found for url: https://dkniedobczyce.pl/terminarz/
- `news/tuRybnik.pl` — 60× z rzędu od 2026-11-05T19:58: 403 Client Error: Forbidden for url: https://turybnik.pl/feed/

## zory

| Moduł | Stan | Ostatni sukces | Pozycji | Źródła (pozycji) |
|---|---|---|---|---|
| Wydarzenia | ⚠️ | 2026-12-05 07:39 | 2 | zory.pl (2) |
| Gazeta | ✅ | 2026-12-05 07:39 | 14 | numery (14) |
| Wiadomości | ✅ | 2026-12-05 07:39 | 100 | IMGW (2), Radio 90 (30), zory.pl (68) |
| Godziny otwarcia | ✅ | 2026-12-05 07:39 | 10 | miejsca (10) |
| Punkty odpadów | ✅ | 2026-12-05 07:39 | 320 | punkty (1), słownik (319) |
| Transport | ❌ | 2026-10-26 04:43 | 187 | przystanki (187) |
| Odpady | ✅ | 2026-12-05 07:39 | 164 | rejony (164) |

Problemy:

- `events/biletyna.pl` — 1× z rzędu od 2026-12-05T07:43: HTTPError: 403 Client Error: Forbidden for url: https://biletyna.pl/Zory
- `transit/*` — 89× z rzędu od 2026-10-26T22:41: RuntimeError: no link matching 'GTFS(^/)*\\.zip$' on https://www.zory.pl/dla-mieszkancow/bezplatna-komunikacja-miejska

