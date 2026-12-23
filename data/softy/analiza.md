# Softy: kawa i kakao, analiza z 2026-12-23 21:28 PL

Automat (softy/analiza.py). Bias to suma czynników z jawnymi wagami, nie wyrocznia: agent softów weryfikuje go newsami.

## Kawa (Arabica KC): LONG 5/5 (suma +4.0)

- Cena 293,80 c/lb (2026-12-23T18:15:00Z UTC). ATR D1 4,83, ATR H1 (sesja) 4,14. 5 sesji +4.6%, 20 sesji +9.4%.
- Reżim: **wybicie gora** (zamknięcie/cena nad szczytem 10 sesji 291.00). Zakres 10 sesji 275,75–291,00 (20 sesji 265,00–291,00), EMA20 282,09, EMA50 285,08, SMA200 299,27.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | +1.5 | zamknięcie/cena nad szczytem 10 sesji 291.00 |
| COT | +1.0 | fundusze net +2,052, 1. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +0.0 | opad 30 dni 102% normy, prognoza 16 dni 22% normy (średnia ważona regionów) |
| Krzywa | +1.0 | KCH27.NYB vs KCK27.NYB: +2.93%, 5 dni temu +3.24%, backwardation (ciasno w bieżącej dostawie) |
| Zapasy ICE | +0.0 | 239,748 (2026-10-21), zmiana od 2026-10-13: -2.9% |
| BRL | +0.5 | USD/BRL 5.667, 5 sesji -2.0%: real mocnieje, rolnicy mniej sprzedają |
| Sezonowość | +0.0 | kolejne 20 sesji od tej daty w 26 latach: mediana -0.1%, wzrost w 46% lat |

Opory: 296,00 (szczyt 5 sesji, +0.46 ATR), 296,68 (swing D1 ×2, ostatnio 2026-12-23, +0.60 ATR), 298,80 (swing D1 ×2, ostatnio 2026-09-30, +1.03 ATR), 299,03 (R1, +1.08 ATR)

Wsparcia: 290,77 (P, -0.63 ATR), 288,30 (swing D1 ×1, ostatnio 2026-11-17, -1.14 ATR), 285,53 (S1, -1.71 ATR), 283,28 (swing D1 ×3, ostatnio 2026-12-23, -2.18 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG | limit: cofnięcie do 290.77 (P) | 291,25 | 281,59 | 310,58 / 320,25 | 1.63 | -0.53 ATR | 13 | silny poziom 296.0 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.63 < 2.0: według ryzyko.md 10a nie składać |
| LONG | stop: kontynuacja: przebicie szczytu ostatniej sesji 296.00 | 296,48 | 286,82 | 315,81 / 325,48 | 1.63 | +0.56 ATR | 13 | silny poziom 298.8 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.63 < 2.0: według ryzyko.md 10a nie składać |
| SHORT (pod prąd) | limit: cofnięcie do 296.00 (szczyt 5 sesji) | 295,52 | 305,18 | 276,19 / 266,52 | 1.63 | +0.36 ATR | 13 | silny poziom 283.28 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.63 < 2.0: według ryzyko.md 10a nie składać |
| SHORT (pod prąd) | stop: kontynuacja: przebicie dołka ostatniej sesji 282.50 | 282,02 | 291,68 | 262,69 / 253,02 | 1.63 | -2.44 ATR | 13 | stop 2.44× ATR D1 od ceny: daleko, do przeliczenia po sesji; R:R po kosztach 1.63 < 2.0: według ryzyko.md 10a nie składać |

## Kakao (NY CC)

Błąd: za mało świec D1

## Alerty

- kawa: reżim zakres → wybicie_gora: przeliczyć plan i wiszące zlecenia

## Kalendarz (14 dni)

| Data | Godz. PL | Rynek | Wydarzenie | Waga |
|---|---|---|---|---|
| 2026-12-25 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2026-12-28 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-30 |  | oba | Start stosowania EUDR (kakao i kawa wchodzące do UE) | średnia |
| 2027-01-01 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2027-01-04 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
