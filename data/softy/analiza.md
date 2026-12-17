# Softy: kawa i kakao, analiza z 2026-12-17 12:16 PL

Automat (softy/analiza.py). Bias to suma czynników z jawnymi wagami, nie wyrocznia: agent softów weryfikuje go newsami.

## Kawa (Arabica KC): LONG 5/5 (suma +4.5)

- Cena 277,20 c/lb (2026-12-17T10:45:00Z UTC), sesja w trakcie. ATR D1 3,29, ATR H1 (sesja) 2,76. 5 sesji +0.8%, 20 sesji -1.9%.
- Reżim: **wybicie gora** (zamknięcie/cena nad szczytem 10 sesji 280.70). Zakres 10 sesji 269,00–280,70 (20 sesji 265,00–288,30), EMA20 277,79, EMA50 284,26, SMA200 299,47.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | +1.5 | zamknięcie/cena nad szczytem 10 sesji 280.70 |
| COT | +1.0 | fundusze net +3,142, 1. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +0.0 | opad 30 dni 106% normy, prognoza 16 dni 59% normy (średnia ważona regionów) |
| Krzywa | +1.5 | KCZ26.NYB vs KCH27.NYB: +2.65%, 5 dni temu +1.37%, backwardation (ciasno w bieżącej dostawie) |
| Zapasy ICE | +0.0 | 239,748 (2026-10-21), zmiana od 2026-10-13: -2.9% |
| BRL | +0.0 | USD/BRL 5.762, 5 sesji +0.9% |
| Sezonowość | +0.5 | kolejne 20 sesji od tej daty w 26 latach: mediana +3.2%, wzrost w 77% lat |

Opory: 280,93 (swing D1 ×3, ostatnio 2026-12-16, +1.13 ATR), 281,00 (P, +1.16 ATR), 281,00 (R1, +1.16 ATR), 281,00 (S1, +1.16 ATR)

Wsparcia: 275,75 (swing D1 ×1, ostatnio 2026-12-14, -0.44 ATR), 275,75 (dołek 5 sesji, -0.44 ATR), 270,00 (okrągły poziom, -2.19 ATR), 269,52 (swing D1 ×3, ostatnio 2026-12-07, -2.33 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG | limit: cofnięcie do 275.75 (dołek 5 sesji) | 276,08 | 269,50 | 289,24 / 295,81 | 1.49 | -0.34 ATR | 18 | silny poziom 280.93 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.49 < 2.0: według ryzyko.md 10a nie składać |
| LONG | stop: kontynuacja: przebicie szczytu ostatniej sesji 281.00 | 281,33 | 274,75 | 294,49 / 301,06 | 1.49 | +1.26 ATR | 18 | stop 1.26× ATR D1 od ceny: daleko, do przeliczenia po sesji; R:R po kosztach 1.49 < 2.0: według ryzyko.md 10a nie składać |
| SHORT (pod prąd) | limit: cofnięcie do 280.93 (swing D1 ×3, ostatnio 2026-12-16) | 280,60 | 287,18 | 267,44 / 260,87 | 1.49 | +1.03 ATR | 18 | limit 1.03× ATR D1 od ceny: w 1-2 sesje mało realny, liczy się noga stop; silny poziom 275.75 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.49 < 2.0: według ryzyko.md 10a nie składać |
| SHORT (pod prąd) | stop: kontynuacja: przebicie dołka ostatniej sesji 277.20 | 276,87 | 283,45 | 263,71 / 257,14 | 1.49 | -0.10 ATR | 18 | silny poziom 275.75 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.49 < 2.0: według ryzyko.md 10a nie składać |

## Kakao (NY CC): LONG 3/5 (suma +2.5)

- Cena 5 337 USD/t (2026-12-17T10:45:00Z UTC), sesja w trakcie. ATR D1 111, ATR H1 (sesja) 60. 5 sesji -2.9%, 20 sesji +3.3%.
- Reżim: **zakres** (ADX 14, cena w zakresie 10 sesji 5109.00-5390.00; nieudane wybicie dołem (5043.00 < 5109.00, zamknięcie 5195.00)). Zakres 10 sesji 5 109–5 390 (20 sesji 4 833–5 390), EMA20 5 223, EMA50 5 312, SMA200 4 798.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | +0.0 | ADX 14, cena w zakresie 10 sesji 5109.00-5390.00; nieudane wybicie dołem (5043.00 < 5109.00, zamknięcie 5195.00) |
| COT | +1.0 | fundusze net -15,980, 7. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +0.5 | opad 30 dni 152% normy, prognoza 16 dni 182% normy (średnia ważona regionów); Ekwador bardzo mokro (powodzie) |
| Krzywa | +0.5 | CCZ26.NYB vs CCH27.NYB: -1.35%, 5 dni temu -2.60%, contango (zapasy wystarczają) |
| Zapasy ICE | +0.0 | 3,635,354 (2026-10-21), zmiana od 2026-10-13: +1.6% |
| Sezonowość | +0.5 | kolejne 20 sesji od tej daty w 26 latach: mediana +2.6%, wzrost w 65% lat |

Opory: 5 388 (swing D1 ×2, ostatnio 2026-12-07, +0.46 ATR), 5 428 (swing D1 ×2, ostatnio 2026-10-08, +0.82 ATR), 5 500 (okrągły poziom, +1.47 ATR), 5 548 (swing D1 ×2, ostatnio 2026-08-06, +1.90 ATR)

Wsparcia: 5 331 (R2, -0.05 ATR), 5 324 (swing D1 ×1, ostatnio 2026-12-02, -0.12 ATR), 5 263 (R1, -0.67 ATR), 5 231 (szczyt 5 sesji, -0.96 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG | limit: granica zakresu 5109.00 (10 sesji), TP1 przed przeciwną granicą | 5 120 | 5 009 | 5 379 / 5 452 | 1.24 | -1.96 ATR | 16 | limit 1.96× ATR D1 od ceny: w 1-2 sesje mało realny, liczy się noga stop; R:R po kosztach 1.24 < 1.5: według ryzyko.md 10a nie składać |
| LONG | stop: wybicie zakresu za 5390.00: zmiana reżimu, wejście z kontynuacji | 5 401 | 5 124 | 5 955 / 6 232 | 1.51 | +0.58 ATR | 8 | silny poziom 5428.0 przed TP1: rozważyć częściowe wyjście przed nim |
| SHORT | limit: granica zakresu 5390.00 (10 sesji), TP1 przed przeciwną granicą | 5 379 | 5 490 | 5 120 / 5 047 | 1.24 | +0.38 ATR | 16 | silny poziom 5231.0 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.24 < 1.5: według ryzyko.md 10a nie składać |
| SHORT | stop: wybicie zakresu za 5109.00: zmiana reżimu, wejście z kontynuacji | 5 098 | 5 375 | 4 544 / 4 267 | 1.51 | -2.16 ATR | 8 | stop 2.16× ATR D1 od ceny: daleko, do przeliczenia po sesji |

## Alerty

- kawa: reżim zakres → wybicie_gora: przeliczyć plan i wiszące zlecenia
- kakao: nieudane wybicie dołem (5043.00 < 5109.00, zamknięcie 5195.00)

## Kalendarz (14 dni)

| Data | Godz. PL | Rynek | Wydarzenie | Waga |
|---|---|---|---|---|
| 2026-12-17 | 18:00 | kawa | USDA FAS: Coffee World Markets and Trade (bilans 2026/27) | wysoka |
| 2026-12-18 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2026-12-21 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-25 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2026-12-28 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-30 |  | oba | Start stosowania EUDR (kakao i kawa wchodzące do UE) | średnia |
