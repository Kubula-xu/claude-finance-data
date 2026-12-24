# Softy: kawa i kakao, analiza z 2026-12-24 21:16 PL

Automat (softy/analiza.py). Bias to suma czynników z jawnymi wagami, nie wyrocznia: agent softów weryfikuje go newsami.

## Kawa (Arabica KC): LONG 3/5 (suma +2.5)

- Cena 293,15 c/lb (2026-12-24T18:00:00Z UTC). ATR D1 5,72, ATR H1 (sesja) 4,14. 5 sesji +1.4%, 20 sesji +6.3%.
- Reżim: **zakres** (ADX 11, cena w zakresie 10 sesji 275.75-296.00). Zakres 10 sesji 275,75–296,00 (20 sesji 265,00–296,00), EMA20 283,29, EMA50 285,45, SMA200 299,29.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | +0.0 | ADX 11, cena w zakresie 10 sesji 275.75-296.00 |
| COT | +1.0 | fundusze net +7,187, 4. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +0.0 | opad 30 dni 101% normy, prognoza 16 dni 16% normy (średnia ważona regionów) |
| Krzywa | +1.0 | KCH27.NYB vs KCK27.NYB: +3.10%, 5 dni temu +3.24%, backwardation (ciasno w bieżącej dostawie) |
| Zapasy ICE | +0.0 | 239,748 (2026-10-21), zmiana od 2026-10-13: -2.9% |
| BRL | +0.5 | USD/BRL 5.647, 5 sesji -2.0%: real mocnieje, rolnicy mniej sprzedają |
| Sezonowość | +0.0 | kolejne 20 sesji od tej daty w 26 latach: mediana +0.1%, wzrost w 54% lat |

Opory: 296,00 (szczyt 5 sesji, +0.50 ATR), 298,07 (swing D1 ×2, ostatnio 2026-11-03, +0.86 ATR), 300,00 (okrągły poziom, +1.20 ATR), 307,38 (swing D1 ×2, ostatnio 2026-10-07, +2.49 ATR)

Wsparcia: 292,63 (R1, -0.09 ATR), 292,12 (R2, -0.18 ATR), 288,03 (S1, -0.89 ATR), 287,65 (swing D1 ×2, ostatnio 2026-12-24, -0.96 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG | limit: granica zakresu 275.75 (10 sesji), TP1 przed przeciwną granicą | 276,32 | 270,60 | 295,43 / 298,29 | 2.51 | -2.94 ATR | 20 | limit 2.94× ATR D1 od ceny: w 1-2 sesje mało realny, liczy się noga stop |
| LONG | stop: wybicie zakresu za 296.00: zmiana reżimu, wejście z kontynuacji | 296,57 | 285,13 | 319,46 / 330,90 | 1.68 | +0.60 ATR | 11 | silny poziom 298.07 przed TP1: rozważyć częściowe wyjście przed nim |
| SHORT | limit: granica zakresu 296.00 (10 sesji), TP1 przed przeciwną granicą | 295,43 | 301,15 | 276,32 / 273,46 | 2.51 | +0.40 ATR | 20 | silny poziom 287.65 przed TP1: rozważyć częściowe wyjście przed nim |
| SHORT | stop: wybicie zakresu za 275.75: zmiana reżimu, wejście z kontynuacji | 275,18 | 286,62 | 252,29 / 240,85 | 1.68 | -3.14 ATR | 11 | stop 3.14× ATR D1 od ceny: daleko, do przeliczenia po sesji |

## Kakao (NY CC)

Błąd: za mało świec D1

## Alerty

- kawa: reżim wybicie_gora → zakres: przeliczyć plan i wiszące zlecenia

## Kalendarz (14 dni)

| Data | Godz. PL | Rynek | Wydarzenie | Waga |
|---|---|---|---|---|
| 2026-12-25 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2026-12-28 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-30 |  | oba | Start stosowania EUDR (kakao i kawa wchodzące do UE) | średnia |
| 2027-01-01 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2027-01-04 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
