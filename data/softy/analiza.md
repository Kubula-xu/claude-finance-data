# Softy: kawa i kakao, analiza z 2026-12-16 07:53 PL

Automat (softy/analiza.py). Bias to suma czynników z jawnymi wagami, nie wyrocznia: agent softów weryfikuje go newsami.

## Kawa (Arabica KC): LONG 5/5 (suma +4.5)

- Cena 270,80 c/lb (2026-12-15T18:15:00Z UTC). ATR D1 3,52, ATR H1 (sesja) 2,69. 5 sesji +2.6%, 20 sesji +0.0%.
- Reżim: **wybicie gora** (zamknięcie/cena nad szczytem 10 sesji 279.70). Zakres 10 sesji 267,25–279,70 (20 sesji 265,00–288,30), EMA20 277,45, EMA50 284,39, SMA200 299,50.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | +1.5 | zamknięcie/cena nad szczytem 10 sesji 279.70 |
| COT | +1.0 | fundusze net +3,239, 1. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +0.0 | opad 30 dni 106% normy, prognoza 16 dni 71% normy (średnia ważona regionów) |
| Krzywa | +1.5 | KCZ26.NYB vs KCH27.NYB: +3.66%, 5 dni temu +1.49%, backwardation (ciasno w bieżącej dostawie) |
| Zapasy ICE | +0.0 | 239,748 (2026-10-21), zmiana od 2026-10-13: -2.9% |
| BRL | +0.0 | USD/BRL 5.783, 5 sesji +1.3% |
| Sezonowość | +0.5 | kolejne 20 sesji od tej daty w 26 latach: mediana +2.4%, wzrost w 69% lat |

Opory: 275,75 (dołek 5 sesji, +1.41 ATR), 277,10 (swing D1 ×1, ostatnio 2026-12-03, +1.79 ATR), 280,00 (okrągły poziom, +2.61 ATR), 280,70 (P, +2.81 ATR)

Wsparcia: 269,52 (swing D1 ×3, ostatnio 2026-12-07, -0.36 ATR), 266,98 (swing D1 ×2, ostatnio 2026-12-01, -1.08 ATR), 265,00 (swing D1 ×1, ostatnio 2026-11-25, -1.65 ATR), 260,00 (okrągły poziom, -3.07 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG | limit: cofnięcie do 269.52 (swing D1 ×3, ostatnio 2026-12-07) | 269,87 | 262,83 | 283,96 / 291,00 | 1.52 | -0.26 ATR | 17 | silny poziom 275.75 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.52 < 2.0: według ryzyko.md 10a nie składać |
| LONG | stop: kontynuacja: przebicie szczytu ostatniej sesji 280.70 | 281,05 | 274,01 | 295,14 / 302,18 | 1.52 | +2.91 ATR | 17 | stop 2.91× ATR D1 od ceny: daleko, do przeliczenia po sesji; R:R po kosztach 1.52 < 2.0: według ryzyko.md 10a nie składać |
| SHORT (pod prąd) | limit: cofnięcie do 275.75 (dołek 5 sesji) | 275,40 | 282,44 | 261,31 / 254,27 | 1.52 | +1.31 ATR | 17 | limit 1.31× ATR D1 od ceny: w 1-2 sesje mało realny, liczy się noga stop; silny poziom 269.52 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.52 < 2.0: według ryzyko.md 10a nie składać |
| SHORT (pod prąd) | stop: kontynuacja: przebicie dołka ostatniej sesji 270.80 | 270,45 | 277,49 | 256,36 / 249,32 | 1.52 | -0.10 ATR | 17 | silny poziom 269.52 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.52 < 2.0: według ryzyko.md 10a nie składać |

## Kakao (NY CC): LONG 3/5 (suma +2.0)

- Cena 5 167 USD/t (2026-12-15T18:15:00Z UTC). ATR D1 100, ATR H1 (sesja) 58. 5 sesji -5.0%, 20 sesji +1.5%.
- Reżim: **zakres** (ADX 14, cena w zakresie 10 sesji 5097.00-5390.00). Zakres 10 sesji 5 097–5 390 (20 sesji 4 833–5 390), EMA20 5 226, EMA50 5 316, SMA200 4 787.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | +0.0 | ADX 14, cena w zakresie 10 sesji 5097.00-5390.00 |
| COT | +1.0 | fundusze net -15,365, 8. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +0.5 | opad 30 dni 152% normy, prognoza 16 dni 200% normy (średnia ważona regionów); Ekwador bardzo mokro (powodzie) |
| Krzywa | +0.5 | CCZ26.NYB vs CCH27.NYB: -0.97%, 5 dni temu -2.78%, contango (zapasy wystarczają) |
| Zapasy ICE | +0.0 | 3,635,354 (2026-10-21), zmiana od 2026-10-13: +1.6% |
| Sezonowość | +0.0 | kolejne 20 sesji od tej daty w 26 latach: mediana +1.1%, wzrost w 58% lat |

Opory: 5 206 (swing D1 ×2, ostatnio 2026-11-16, +0.40 ATR), 5 324 (swing D1 ×1, ostatnio 2026-12-02, +1.58 ATR), 5 349 (szczyt 5 sesji, +1.83 ATR), 5 388 (swing D1 ×2, ostatnio 2026-12-07, +2.21 ATR)

Wsparcia: 5 117 (P, -0.50 ATR), 5 117 (R1, -0.50 ATR), 5 117 (S1, -0.50 ATR), 5 117 (R2, -0.50 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG | limit: granica zakresu 5097.00 (10 sesji), TP1 przed przeciwną granicą | 5 107 | 5 007 | 5 380 / 5 430 | 1.43 | -0.60 ATR | 17 | silny poziom 5206.5 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.43 < 1.5: według ryzyko.md 10a nie składać |
| LONG | stop: wybicie zakresu za 5390.00: zmiana reżimu, wejście z kontynuacji | 5 400 | 5 151 | 5 898 / 6 147 | 1.47 | +2.34 ATR | 9 | stop 2.34× ATR D1 od ceny: daleko, do przeliczenia po sesji; silny poziom 5428.0 przed TP1: rozważyć częściowe wyjście przed nim |
| SHORT | limit: granica zakresu 5390.00 (10 sesji), TP1 przed przeciwną granicą | 5 380 | 5 480 | 5 107 / 5 057 | 1.43 | +2.14 ATR | 17 | limit 2.14× ATR D1 od ceny: w 1-2 sesje mało realny, liczy się noga stop; silny poziom 5110.8 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.43 < 1.5: według ryzyko.md 10a nie składać |
| SHORT | stop: wybicie zakresu za 5097.00: zmiana reżimu, wejście z kontynuacji | 5 087 | 5 336 | 4 589 / 4 340 | 1.47 | -0.80 ATR | 9 | ok |

## Alerty

- kawa: reżim zakres → wybicie_gora: przeliczyć plan i wiszące zlecenia

## Kalendarz (14 dni)

| Data | Godz. PL | Rynek | Wydarzenie | Waga |
|---|---|---|---|---|
| 2026-12-17 | 18:00 | kawa | USDA FAS: Coffee World Markets and Trade (bilans 2026/27) | wysoka |
| 2026-12-18 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2026-12-21 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-25 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2026-12-28 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-30 |  | oba | Start stosowania EUDR (kakao i kawa wchodzące do UE) | średnia |
