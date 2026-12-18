# Softy: kawa i kakao, analiza z 2026-12-18 14:01 PL

Automat (softy/analiza.py). Bias to suma czynników z jawnymi wagami, nie wyrocznia: agent softów weryfikuje go newsami.

## Kawa (Arabica KC): LONG 4/5 (suma +3.0)

- Cena 288,00 c/lb (2026-12-18T12:30:00Z UTC), sesja w trakcie. ATR D1 3,50, ATR H1 (sesja) 2,86. 5 sesji +3.4%, 20 sesji +2.9%.
- Reżim: **wybicie gora** (zamknięcie/cena nad szczytem 10 sesji 281.00). Zakres 10 sesji 269,00–281,00 (20 sesji 265,00–284,65), EMA20 278,86, EMA50 284,45, SMA200 299,46.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | +1.5 | zamknięcie/cena nad szczytem 10 sesji 281.00 |
| COT | +1.0 | fundusze net +3,142, 1. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +0.0 | opad 30 dni 106% normy, prognoza 16 dni 24% normy (średnia ważona regionów) |
| Krzywa | -0.5 | KCZ26.NYB vs KCH27.NYB: +0.24%, 5 dni temu +1.37%, backwardation (ciasno w bieżącej dostawie) |
| Zapasy ICE | +0.0 | 239,748 (2026-10-21), zmiana od 2026-10-13: -2.9% |
| BRL | +0.5 | USD/BRL 5.683, 5 sesji -1.6%: real mocnieje, rolnicy mniej sprzedają |
| Sezonowość | +0.5 | kolejne 20 sesji od tej daty w 26 latach: mediana +1.8%, wzrost w 73% lat |

Opory: 288,83 (swing D1 ×3, ostatnio 2026-12-17, +0.24 ATR), 289,10 (P, +0.31 ATR), 289,10 (R1, +0.31 ATR), 289,10 (S1, +0.31 ATR)

Wsparcia: 283,68 (swing D1 ×2, ostatnio 2026-11-30, -1.24 ATR), 280,80 (swing D1 ×1, ostatnio 2026-10-29, -2.06 ATR), 280,00 (okrągły poziom, -2.29 ATR), 277,10 (swing D1 ×1, ostatnio 2026-12-03, -3.12 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG | limit: cofnięcie do 283.68 (swing D1 ×2, ostatnio 2026-11-30) | 284,03 | 277,04 | 298,02 / 305,01 | 1.51 | -1.14 ATR | 17 | limit 1.14× ATR D1 od ceny: w 1-2 sesje mało realny, liczy się noga stop; silny poziom 288.83 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.51 < 2.0: według ryzyko.md 10a nie składać |
| LONG | stop: kontynuacja: przebicie szczytu ostatniej sesji 289.10 | 289,45 | 282,46 | 303,44 / 310,43 | 1.51 | +0.41 ATR | 17 | R:R po kosztach 1.51 < 2.0: według ryzyko.md 10a nie składać |
| SHORT (pod prąd) | limit: cofnięcie do 289.10 (P) | 288,75 | 295,74 | 274,76 / 267,77 | 1.51 | +0.21 ATR | 17 | silny poziom 283.68 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.51 < 2.0: według ryzyko.md 10a nie składać |
| SHORT (pod prąd) | stop: kontynuacja: przebicie dołka ostatniej sesji 288.00 | 287,65 | 294,64 | 273,66 / 266,67 | 1.51 | -0.10 ATR | 17 | silny poziom 283.68 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.51 < 2.0: według ryzyko.md 10a nie składać |

## Kakao (NY CC): NEUTRAL 2/5 (suma +1.5)

- Cena 5 500 USD/t (2026-12-18T12:30:00Z UTC), sesja w trakcie. ATR D1 122, ATR H1 (sesja) 59. 5 sesji +4.9%, 20 sesji +11.4%.
- Reżim: **wybicie gora** (zamknięcie/cena nad szczytem 10 sesji 5390.00). Zakres 10 sesji 5 043–5 390 (20 sesji 4 833–5 390), EMA20 5 239, EMA50 5 315, SMA200 4 810.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | +1.5 | zamknięcie/cena nad szczytem 10 sesji 5390.00 |
| COT | +1.0 | fundusze net -15,980, 7. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +0.5 | opad 30 dni 154% normy, prognoza 16 dni 248% normy (średnia ważona regionów); Ekwador bardzo mokro (powodzie) |
| Krzywa | -1.5 | CCZ26.NYB vs CCH27.NYB: -7.30%, 5 dni temu -0.99%, contango (zapasy wystarczają) |
| Zapasy ICE | +0.0 | 3,635,354 (2026-10-21), zmiana od 2026-10-13: +1.6% |
| Sezonowość | +0.0 | kolejne 20 sesji od tej daty w 26 latach: mediana +2.8%, wzrost w 62% lat |

Opory: 5 548 (swing D1 ×2, ostatnio 2026-08-06, +0.39 ATR), 5 565 (R2, +0.53 ATR), 5 595 (swing D1 ×2, ostatnio 2026-11-02, +0.78 ATR), 5 689 (swing D1 ×1, ostatnio 2026-08-24, +1.54 ATR)

Wsparcia: 5 481 (R1, -0.15 ATR), 5 440 (szczyt 5 sesji, -0.49 ATR), 5 436 (swing D1 ×2, ostatnio 2026-12-17, -0.53 ATR), 5 400 (swing D1 ×3, ostatnio 2026-12-07, -0.82 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG | limit: cofnięcie do 5400.00 (swing D1 ×3, ostatnio 2026-12-07) | 5 412 | 5 106 | 6 024 / 6 330 | 1.55 | -0.72 ATR | 7 | silny poziom 5547.5 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.55 < 2.0: według ryzyko.md 10a nie składać |
| LONG | stop: kontynuacja: przebicie szczytu ostatniej sesji 5500.00 | 5 512 | 5 206 | 6 124 / 6 430 | 1.55 | +0.10 ATR | 7 | silny poziom 5547.5 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.55 < 2.0: według ryzyko.md 10a nie składać |
| SHORT (pod prąd) | limit: cofnięcie do 5547.50 (swing D1 ×2, ostatnio 2026-08-06) | 5 535 | 5 841 | 4 923 / 4 618 | 1.55 | +0.29 ATR | 7 | silny poziom 5440.0 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.55 < 2.0: według ryzyko.md 10a nie składać |
| SHORT (pod prąd) | stop: kontynuacja: przebicie dołka ostatniej sesji 5232.00 | 5 220 | 5 526 | 4 608 / 4 302 | 1.55 | -2.29 ATR | 7 | stop 2.29× ATR D1 od ceny: daleko, do przeliczenia po sesji; R:R po kosztach 1.55 < 2.0: według ryzyko.md 10a nie składać |

## Kalendarz (14 dni)

| Data | Godz. PL | Rynek | Wydarzenie | Waga |
|---|---|---|---|---|
| 2026-12-18 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2026-12-21 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-25 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2026-12-28 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-30 |  | oba | Start stosowania EUDR (kakao i kawa wchodzące do UE) | średnia |
| 2027-01-01 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
