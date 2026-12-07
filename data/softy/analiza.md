# Softy: kawa i kakao, analiza z 2026-12-07 03:09 PL

Automat (softy/analiza.py). Bias to suma czynników z jawnymi wagami, nie wyrocznia: agent softów weryfikuje go newsami.

## Kawa (Arabica KC): NEUTRAL 2/5 (suma +1.5)

- Cena 275,00 c/lb (2026-12-04T15:00:00Z UTC). ATR D1 6,23, ATR H1 (sesja) 2,49. 5 sesji -2.1%, 20 sesji -0.8%.
- Reżim: **zakres** (ADX 15, cena w zakresie 10 sesji 265.00-284.00). Zakres 10 sesji 265,00–284,00 (20 sesji 265,00–288,30), EMA20 277,37, EMA50 286,73, SMA200 299,83.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | +0.0 | ADX 15, cena w zakresie 10 sesji 265.00-284.00 |
| COT | +1.0 | fundusze net +4,358, 1. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +0.0 | opad 30 dni 108% normy, prognoza 16 dni 97% normy (średnia ważona regionów) |
| Krzywa | +1.0 | KCZ26.NYB vs KCH27.NYB: +2.82%, 5 dni temu +2.27%, backwardation (ciasno w bieżącej dostawie) |
| Zapasy ICE | +0.0 | 239,748 (2026-10-21), zmiana od 2026-10-13: -2.9% |
| BRL | -0.5 | USD/BRL 5.700, 5 sesji +2.6%: real słabnie, sprzedaż z Brazylii tańsza |
| Sezonowość | +0.0 | kolejne 20 sesji od tej daty w 26 latach: mediana +3.4%, wzrost w 58% lat |

Opory: 275,87 (R1, +0.14 ATR), 276,73 (R2, +0.28 ATR), 280,00 (okrągły poziom, +0.80 ATR), 280,80 (swing D1 ×1, ostatnio 2026-10-29, +0.93 ATR)

Wsparcia: 272,35 (swing D1 ×1, ostatnio 2026-12-04, -0.43 ATR), 271,48 (P, -0.56 ATR), 270,62 (S1, -0.70 ATR), 269,77 (swing D1 ×2, ostatnio 2026-09-23, -0.84 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG | limit: granica zakresu 265.00 (10 sesji), TP1 przed przeciwną granicą | 265,62 | 259,39 | 283,38 / 286,49 | 2.16 | -1.50 ATR | 19 | limit 1.50× ATR D1 od ceny: w 1-2 sesje mało realny, liczy się noga stop |
| LONG | stop: wybicie zakresu za 284.00: zmiana reżimu, wejście z kontynuacji | 284,62 | 272,16 | 309,55 / 322,02 | 1.71 | +1.54 ATR | 10 | stop 1.54× ATR D1 od ceny: daleko, do przeliczenia po sesji |
| SHORT | limit: granica zakresu 284.00 (10 sesji), TP1 przed przeciwną granicą | 283,38 | 289,61 | 265,62 / 262,51 | 2.16 | +1.34 ATR | 19 | limit 1.34× ATR D1 od ceny: w 1-2 sesje mało realny, liczy się noga stop; silny poziom 269.77 przed TP1: rozważyć częściowe wyjście przed nim |
| SHORT | stop: wybicie zakresu za 265.00: zmiana reżimu, wejście z kontynuacji | 264,38 | 276,84 | 239,45 / 226,98 | 1.71 | -1.70 ATR | 10 | stop 1.70× ATR D1 od ceny: daleko, do przeliczenia po sesji |

## Kakao (NY CC): NEUTRAL 1/5 (suma +1.0)

- Cena 5 305 USD/t (2026-12-04T14:45:00Z UTC). ATR D1 166, ATR H1 (sesja) 64. 5 sesji -1.5%, 20 sesji +2.4%.
- Reżim: **zakres** (ADX 18, cena w zakresie 10 sesji 4890.00-5385.00; nieudane wybicie górą (5495.00 > 5385.00, zamknięcie 5305.00): uwaga na pułapkę albo drugie podejście). Zakres 10 sesji 4 890–5 385 (20 sesji 4 640–5 434), EMA20 5 222, EMA50 5 341, SMA200 4 707.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | +0.0 | ADX 18, cena w zakresie 10 sesji 4890.00-5385.00; nieudane wybicie górą (5495.00 > 5385.00, zamknięcie 5305.00): uwaga na pułapkę albo drugie podejście |
| COT | +1.0 | fundusze net -16,431, 5. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +1.0 | opad 30 dni 195% normy, prognoza 16 dni 118% normy (średnia ważona regionów); bardzo mokro: ryzyko czarnej zgnilizy strąków i problemy z suszeniem; Ekwador bardzo mokro (powodzie) |
| Krzywa | -1.0 | CCZ26.NYB vs CCH27.NYB: -2.82%, 5 dni temu -2.44%, contango (zapasy wystarczają) |
| Zapasy ICE | +0.0 | 3,635,354 (2026-10-21), zmiana od 2026-10-13: +1.6% |
| Sezonowość | +0.0 | kolejne 20 sesji od tej daty w 26 latach: mediana +1.5%, wzrost w 54% lat |

Opory: 5 357 (swing D1 ×2, ostatnio 2026-12-04, +0.31 ATR), 5 376 (P, +0.43 ATR), 5 424 (R1, +0.72 ATR), 5 428 (swing D1 ×2, ostatnio 2026-10-08, +0.74 ATR)

Wsparcia: 5 258 (S1, -0.29 ATR), 5 210 (S2, -0.57 ATR), 5 206 (swing D1 ×2, ostatnio 2026-11-16, -0.59 ATR), 5 111 (swing D1 ×1, ostatnio 2026-09-22, -1.17 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG | limit: granica zakresu 4890.00 (10 sesji), TP1 przed przeciwną granicą | 4 907 | 4 741 | 5 368 / 5 451 | 1.86 | -2.40 ATR | 12 | limit 2.40× ATR D1 od ceny: w 1-2 sesje mało realny, liczy się noga stop; silny poziom 5357.0 przed TP1: rozważyć częściowe wyjście przed nim |
| LONG | stop: wybicie zakresu za 5385.00: zmiana reżimu, wejście z kontynuacji | 5 402 | 4 987 | 6 231 / 6 645 | 1.65 | +0.58 ATR | 6 | silny poziom 5495.0 przed TP1: rozważyć częściowe wyjście przed nim |
| SHORT | limit: granica zakresu 5385.00 (10 sesji), TP1 przed przeciwną granicą | 5 368 | 5 534 | 4 907 / 4 824 | 1.86 | +0.38 ATR | 12 | silny poziom 5206.5 przed TP1: rozważyć częściowe wyjście przed nim |
| SHORT | stop: wybicie zakresu za 4890.00: zmiana reżimu, wejście z kontynuacji | 4 873 | 5 288 | 4 044 / 3 630 | 1.65 | -2.60 ATR | 6 | stop 2.60× ATR D1 od ceny: daleko, do przeliczenia po sesji |

## Alerty

- kawa: bias LONG → NEUTRAL (2/5)
- kakao: nieudane wybicie górą (5495.00 > 5385.00, zamknięcie 5305.00): uwaga na pułapkę albo drugie podejście

## Kalendarz (14 dni)

| Data | Godz. PL | Rynek | Wydarzenie | Waga |
|---|---|---|---|---|
| 2026-12-07 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-10 |  | kawa | CONAB: 4. szacunek zbiorów kawy w Brazylii 2026 | wysoka |
| 2026-12-11 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2026-12-14 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-17 | 18:00 | kawa | USDA FAS: Coffee World Markets and Trade (bilans 2026/27) | wysoka |
| 2026-12-18 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2026-12-21 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
