# Softy: kawa i kakao, analiza z 2026-12-21 19:05 PL

Automat (softy/analiza.py). Bias to suma czynników z jawnymi wagami, nie wyrocznia: agent softów weryfikuje go newsami.

## Kawa (Arabica KC): LONG 3/5 (suma +2.5)

- Cena 286,05 c/lb (2026-12-21T17:45:00Z UTC). ATR D1 3,58, ATR H1 (sesja) 3,34. 5 sesji +2.7%, 20 sesji +4.1%.
- Reżim: **zakres** (ADX 11, cena w zakresie 10 sesji 269.00-289.70). Zakres 10 sesji 269,00–289,70 (20 sesji 265,00–289,70), EMA20 280,89, EMA50 284,89, SMA200 299,41.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | +0.0 | ADX 11, cena w zakresie 10 sesji 269.00-289.70 |
| COT | +1.0 | fundusze net +2,052, 1. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +0.0 | opad 30 dni 106% normy, prognoza 16 dni 21% normy (średnia ważona regionów) |
| Krzywa | +1.5 | KCZ26.NYB vs KCH27.NYB: +3.25%, 5 dni temu +1.45%, backwardation (ciasno w bieżącej dostawie) |
| Zapasy ICE | +0.0 | 239,748 (2026-10-21), zmiana od 2026-10-13: -2.9% |
| BRL | +0.0 | USD/BRL 5.688, 5 sesji -1.0% |
| Sezonowość | +0.0 | kolejne 20 sesji od tej daty w 26 latach: mediana +0.1%, wzrost w 50% lat |

Opory: 288,88 (swing D1 ×2, ostatnio 2026-12-21, +0.79 ATR), 289,70 (szczyt 5 sesji, +1.02 ATR), 289,98 (R1, +1.10 ATR), 293,77 (R2, +2.16 ATR)

Wsparcia: 285,67 (P, -0.11 ATR), 283,68 (swing D1 ×2, ostatnio 2026-11-30, -0.66 ATR), 281,88 (S1, -1.16 ATR), 281,07 (swing D1 ×2, ostatnio 2026-12-21, -1.39 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG | limit: granica zakresu 269.00 (10 sesji), TP1 przed przeciwną granicą | 269,36 | 265,78 | 289,34 / 291,13 | 3.78 | -4.66 ATR | 28 | limit 4.66× ATR D1 od ceny: w 1-2 sesje mało realny, liczy się noga stop; silny poziom 288.88 przed TP1: rozważyć częściowe wyjście przed nim |
| LONG | stop: wybicie zakresu za 289.70: zmiana reżimu, wejście z kontynuacji | 290,06 | 282,89 | 304,39 / 311,55 | 1.52 | +1.12 ATR | 16 | stop 1.12× ATR D1 od ceny: daleko, do przeliczenia po sesji; silny poziom 298.8 przed TP1: rozważyć częściowe wyjście przed nim |
| SHORT | limit: granica zakresu 289.70 (10 sesji), TP1 przed przeciwną granicą | 289,34 | 292,92 | 269,36 / 267,57 | 3.78 | +0.92 ATR | 28 | limit 0.92× ATR D1 od ceny: w 1-2 sesje mało realny, liczy się noga stop; silny poziom 283.68 przed TP1: rozważyć częściowe wyjście przed nim |
| SHORT | stop: wybicie zakresu za 269.00: zmiana reżimu, wejście z kontynuacji | 268,64 | 275,81 | 254,31 / 247,15 | 1.52 | -4.86 ATR | 16 | stop 4.86× ATR D1 od ceny: daleko, do przeliczenia po sesji |

## Kakao (NY CC)

Błąd: za mało świec D1

## Alerty

- kawa: reżim wybicie_gora → zakres: przeliczyć plan i wiszące zlecenia

## Kalendarz (14 dni)

| Data | Godz. PL | Rynek | Wydarzenie | Waga |
|---|---|---|---|---|
| 2026-12-21 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-25 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2026-12-28 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-30 |  | oba | Start stosowania EUDR (kakao i kawa wchodzące do UE) | średnia |
| 2027-01-01 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2027-01-04 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
