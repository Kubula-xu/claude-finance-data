# Softy: kawa i kakao, analiza z 2026-12-17 22:25 PL

Automat (softy/analiza.py). Bias to suma czynników z jawnymi wagami, nie wyrocznia: agent softów weryfikuje go newsami.

## Kawa (Arabica KC): LONG 4/5 (suma +3.0)

- Cena 282,60 c/lb (2026-12-17T18:15:00Z UTC). ATR D1 3,69, ATR H1 (sesja) 2,85. 5 sesji +1.1%, 20 sesji +0.6%.
- Reżim: **wybicie gora** (zamknięcie/cena nad szczytem 10 sesji 281.00). Zakres 10 sesji 269,00–281,00 (20 sesji 265,00–284,65), EMA20 278,25, EMA50 284,20, SMA200 299,43.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | +1.5 | zamknięcie/cena nad szczytem 10 sesji 281.00 |
| COT | +1.0 | fundusze net +3,142, 1. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +0.0 | opad 30 dni 105% normy, prognoza 16 dni 49% normy (średnia ważona regionów) |
| Krzywa | +0.0 | KCZ26.NYB vs KCH27.NYB: +1.17%, 5 dni temu +1.37%, backwardation (ciasno w bieżącej dostawie) |
| Zapasy ICE | +0.0 | 239,748 (2026-10-21), zmiana od 2026-10-13: -2.9% |
| BRL | +0.0 | USD/BRL 5.715, 5 sesji +0.7% |
| Sezonowość | +0.5 | kolejne 20 sesji od tej daty w 26 latach: mediana +3.2%, wzrost w 77% lat |

Opory: 283,72 (swing D1 ×3, ostatnio 2026-12-17, +0.30 ATR), 283,80 (szczyt 5 sesji, +0.33 ATR), 286,60 (R1, +1.08 ATR), 288,30 (swing D1 ×1, ostatnio 2026-11-17, +1.55 ATR)

Wsparcia: 280,80 (swing D1 ×1, ostatnio 2026-10-29, -0.49 ATR), 279,80 (P, -0.76 ATR), 277,10 (swing D1 ×1, ostatnio 2026-12-03, -1.49 ATR), 275,80 (S1, -1.84 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG | limit: cofnięcie do 280.80 (swing D1 ×1, ostatnio 2026-10-29) | 281,17 | 273,79 | 295,93 / 303,30 | 1.54 | -0.39 ATR | 16 | silny poziom 283.72 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.54 < 2.0: według ryzyko.md 10a nie składać |
| LONG | stop: kontynuacja: przebicie szczytu ostatniej sesji 283.80 | 284,17 | 276,79 | 298,93 / 306,30 | 1.54 | +0.43 ATR | 16 | R:R po kosztach 1.54 < 2.0: według ryzyko.md 10a nie składać |
| SHORT (pod prąd) | limit: cofnięcie do 283.72 (swing D1 ×3, ostatnio 2026-12-17) | 283,35 | 290,73 | 268,59 / 261,22 | 1.54 | +0.20 ATR | 16 | R:R po kosztach 1.54 < 2.0: według ryzyko.md 10a nie składać |
| SHORT (pod prąd) | stop: kontynuacja: przebicie dołka ostatniej sesji 273.00 | 272,63 | 280,01 | 257,87 / 250,50 | 1.54 | -2.70 ATR | 16 | stop 2.70× ATR D1 od ceny: daleko, do przeliczenia po sesji; R:R po kosztach 1.54 < 2.0: według ryzyko.md 10a nie składać |

## Kakao (NY CC): LONG 3/5 (suma +2.0)

- Cena 5 420 USD/t (2026-12-17T18:15:00Z UTC). ATR D1 122, ATR H1 (sesja) 59. 5 sesji +5.3%, 20 sesji +11.8%.
- Reżim: **wybicie gora** (zamknięcie/cena nad szczytem 10 sesji 5390.00). Zakres 10 sesji 5 043–5 390 (20 sesji 4 833–5 390), EMA20 5 241, EMA50 5 316, SMA200 4 811.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | +1.5 | zamknięcie/cena nad szczytem 10 sesji 5390.00 |
| COT | +1.0 | fundusze net -15,980, 7. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +0.5 | opad 30 dni 153% normy, prognoza 16 dni 227% normy (średnia ważona regionów); Ekwador bardzo mokro (powodzie) |
| Krzywa | -1.5 | CCZ26.NYB vs CCH27.NYB: -3.98%, 5 dni temu -2.60%, contango (zapasy wystarczają) |
| Zapasy ICE | +0.0 | 3,635,354 (2026-10-21), zmiana od 2026-10-13: +1.6% |
| Sezonowość | +0.5 | kolejne 20 sesji od tej daty w 26 latach: mediana +2.6%, wzrost w 65% lat |

Opory: 5 436 (swing D1 ×2, ostatnio 2026-12-17, +0.13 ATR), 5 440 (szczyt 5 sesji, +0.16 ATR), 5 496 (R1, +0.62 ATR), 5 548 (swing D1 ×2, ostatnio 2026-08-06, +1.04 ATR)

Wsparcia: 5 400 (swing D1 ×3, ostatnio 2026-12-07, -0.16 ATR), 5 364 (P, -0.46 ATR), 5 324 (swing D1 ×1, ostatnio 2026-12-02, -0.78 ATR), 5 288 (S1, -1.08 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG | limit: cofnięcie do 5364.00 (P) | 5 376 | 5 070 | 5 988 / 6 294 | 1.55 | -0.36 ATR | 7 | silny poziom 5435.5 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.55 < 2.0: według ryzyko.md 10a nie składać |
| LONG | stop: kontynuacja: przebicie szczytu ostatniej sesji 5440.00 | 5 452 | 5 146 | 6 064 / 6 370 | 1.55 | +0.26 ATR | 7 | silny poziom 5547.5 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.55 < 2.0: według ryzyko.md 10a nie składać |
| SHORT (pod prąd) | limit: cofnięcie do 5547.50 (swing D1 ×2, ostatnio 2026-08-06) | 5 535 | 5 841 | 4 923 / 4 618 | 1.55 | +0.94 ATR | 7 | limit 0.94× ATR D1 od ceny: w 1-2 sesje mało realny, liczy się noga stop; silny poziom 5400.0 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.55 < 2.0: według ryzyko.md 10a nie składać |
| SHORT (pod prąd) | stop: kontynuacja: przebicie dołka ostatniej sesji 5232.00 | 5 220 | 5 526 | 4 608 / 4 302 | 1.55 | -1.64 ATR | 7 | stop 1.64× ATR D1 od ceny: daleko, do przeliczenia po sesji; R:R po kosztach 1.55 < 2.0: według ryzyko.md 10a nie składać |

## Alerty

- kakao: reżim zakres → wybicie_gora: przeliczyć plan i wiszące zlecenia
- kakao: bias NEUTRAL → LONG (3/5)

## Kalendarz (14 dni)

| Data | Godz. PL | Rynek | Wydarzenie | Waga |
|---|---|---|---|---|
| 2026-12-17 | 18:00 | kawa | USDA FAS: Coffee World Markets and Trade (bilans 2026/27) | wysoka |
| 2026-12-18 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2026-12-21 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-25 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2026-12-28 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-30 |  | oba | Start stosowania EUDR (kakao i kawa wchodzące do UE) | średnia |
