# Softy: kawa i kakao, analiza z 2026-12-01 23:47 PL

Automat (softy/analiza.py). Bias to suma czynników z jawnymi wagami, nie wyrocznia: agent softów weryfikuje go newsami.

## Kawa (Arabica KC): NEUTRAL 1/5 (suma +0.0)

- Cena 263,80 c/lb (2026-12-01T18:15:00Z UTC). ATR D1 7,33, ATR H1 (sesja) 2,64. 5 sesji -3.9%, 20 sesji -9.7%.
- Reżim: **wybicie dol** (zamknięcie/cena pod dołkiem 10 sesji 265.00). Zakres 10 sesji 265,00–288,30 (20 sesji 265,00–297,35), EMA20 278,32, EMA50 288,26, SMA200 300,01.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | -1.5 | zamknięcie/cena pod dołkiem 10 sesji 265.00 |
| COT | +1.0 | fundusze net +5,690, 1. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +0.0 | opad 30 dni 103% normy, prognoza 16 dni 136% normy (średnia ważona regionów) |
| Krzywa | +0.0 | KCZ26.NYB vs KCH27.NYB: +1.68%, 5 dni temu +2.19%, backwardation (ciasno w bieżącej dostawie) |
| Zapasy ICE | +0.0 | 239,748 (2026-10-21), zmiana od 2026-10-13: -2.9% |
| BRL | +0.5 | USD/BRL 5.560, 5 sesji -6.2%: real mocnieje, rolnicy mniej sprzedają |
| Sezonowość | +0.0 | kolejne 20 sesji od tej daty w 26 latach: mediana +1.2%, wzrost w 58% lat |

Opory: 265,80 (P, +0.27 ATR), 266,70 (swing D1 ×1, ostatnio 2026-11-12, +0.40 ATR), 268,95 (R1, +0.70 ATR), 270,00 (okrągły poziom, +0.85 ATR)

Wsparcia: 262,65 (dołek 5 sesji, -0.16 ATR), 260,65 (S1, -0.43 ATR), 257,50 (S2, -0.86 ATR), 250,00 (okrągły poziom, -1.88 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG (pod prąd) | limit: cofnięcie do 260.65 (S1) | 261,38 | 246,73 | 290,68 / 305,33 | 1.75 | -0.33 ATR | 9 | silny poziom 270.17 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.75 < 2.0: według ryzyko.md 10a nie składać |
| LONG (pod prąd) | stop: kontynuacja: przebicie szczytu ostatniej sesji 270.95 | 271,68 | 257,03 | 300,98 / 315,63 | 1.75 | +1.08 ATR | 9 | stop 1.08× ATR D1 od ceny: daleko, do przeliczenia po sesji; R:R po kosztach 1.75 < 2.0: według ryzyko.md 10a nie składać |
| SHORT | limit: cofnięcie do 270.17 (swing D1 ×3, ostatnio 2026-12-01) | 269,44 | 284,09 | 240,14 / 225,49 | 1.75 | +0.77 ATR | 9 | limit 0.77× ATR D1 od ceny: w 1-2 sesje mało realny, liczy się noga stop; silny poziom 262.65 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.75 < 2.0: według ryzyko.md 10a nie składać |
| SHORT | stop: kontynuacja: przebicie dołka ostatniej sesji 262.65 | 261,92 | 276,57 | 232,62 / 217,97 | 1.75 | -0.26 ATR | 9 | R:R po kosztach 1.75 < 2.0: według ryzyko.md 10a nie składać |

## Kakao (NY CC): NEUTRAL 1/5 (suma +1.0)

- Cena 5 242 USD/t (2026-12-01T18:15:00Z UTC). ATR D1 191, ATR H1 (sesja) 66. 5 sesji +1.1%, 20 sesji -3.5%.
- Reżim: **zakres** (ADX 19, cena w zakresie 10 sesji 4833.00-5385.00). Zakres 10 sesji 4 833–5 385 (20 sesji 4 640–5 600), EMA20 5 211, EMA50 5 353, SMA200 4 676.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | +0.0 | ADX 19, cena w zakresie 10 sesji 4833.00-5385.00 |
| COT | +1.0 | fundusze net -15,974, 6. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +1.0 | opad 30 dni 219% normy, prognoza 16 dni 126% normy (średnia ważona regionów); bardzo mokro: ryzyko czarnej zgnilizy strąków i problemy z suszeniem; Ekwador bardzo mokro (powodzie) |
| Krzywa | -1.0 | CCZ26.NYB vs CCH27.NYB: -2.29%, 5 dni temu -2.65%, contango (zapasy wystarczają) |
| Zapasy ICE | +0.0 | 3,635,354 (2026-10-21), zmiana od 2026-10-13: +1.6% |
| Sezonowość | +0.0 | kolejne 20 sesji od tej daty w 26 latach: mediana +3.0%, wzrost w 58% lat |

Opory: 5 308 (swing D1 ×1, ostatnio 2026-12-01, +0.35 ATR), 5 318 (R1, +0.40 ATR), 5 385 (szczyt 5 sesji, +0.75 ATR), 5 395 (R2, +0.80 ATR)

Wsparcia: 5 232 (P, -0.05 ATR), 5 216 (swing D1 ×1, ostatnio 2026-07-16, -0.14 ATR), 5 171 (swing D1 ×2, ostatnio 2026-12-01, -0.37 ATR), 5 155 (S1, -0.45 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG | limit: granica zakresu 4833.00 (10 sesji), TP1 przed przeciwną granicą | 4 852 | 4 661 | 5 366 / 5 461 | 1.88 | -2.04 ATR | 11 | limit 2.04× ATR D1 od ceny: w 1-2 sesje mało realny, liczy się noga stop |
| LONG | stop: wybicie zakresu za 5385.00: zmiana reżimu, wejście z kontynuacji | 5 404 | 4 927 | 6 359 / 6 836 | 1.70 | +0.85 ATR | 5 | ok |
| SHORT | limit: granica zakresu 5385.00 (10 sesji), TP1 przed przeciwną granicą | 5 366 | 5 557 | 4 852 / 4 757 | 1.88 | +0.65 ATR | 11 | silny poziom 5171.0 przed TP1: rozważyć częściowe wyjście przed nim |
| SHORT | stop: wybicie zakresu za 4833.00: zmiana reżimu, wejście z kontynuacji | 4 814 | 5 291 | 3 859 / 3 382 | 1.70 | -2.24 ATR | 5 | stop 2.24× ATR D1 od ceny: daleko, do przeliczenia po sesji |

## Alerty

- kawa: reżim zakres → wybicie_dol: przeliczyć plan i wiszące zlecenia

## Kalendarz (14 dni)

| Data | Godz. PL | Rynek | Wydarzenie | Waga |
|---|---|---|---|---|
| 2026-12-04 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2026-12-07 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-10 |  | kawa | CONAB: 4. szacunek zbiorów kawy w Brazylii 2026 | wysoka |
| 2026-12-11 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2026-12-14 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
