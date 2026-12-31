# Softy: kawa i kakao, analiza z 2026-12-31 15:48 PL

Automat (softy/analiza.py). Bias to suma czynników z jawnymi wagami, nie wyrocznia: agent softów weryfikuje go newsami.

## Kawa (Arabica KC): LONG 5/5 (suma +3.5)

- Cena 283,60 c/lb (2026-12-31T14:15:00Z UTC), sesja w trakcie. ATR D1 6,10, ATR H1 (sesja) 3,35. 5 sesji +1.2%, 20 sesji +6.2%.
- Reżim: **zakres** (ADX 10, cena w zakresie 10 sesji 279.65-297.50; nieudane wybicie dołem (279.00 < 279.65, zamknięcie 283.75)). Zakres 10 sesji 279,65–297,50 (20 sesji 267,25–297,50), EMA20 283,65, EMA50 285,37, SMA200 299,13.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | +0.0 | ADX 10, cena w zakresie 10 sesji 279.65-297.50; nieudane wybicie dołem (279.00 < 279.65, zamknięcie 283.75) |
| COT | +1.0 | fundusze net +6,610, 4. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +1.0 | opad 30 dni 55% normy, prognoza 16 dni 151% normy (średnia ważona regionów); sucho w czasie nalewania ziarna |
| Krzywa | +1.0 | KCH27.NYB vs KCK27.NYB: +2.98%, 5 dni temu +2.84%, backwardation (ciasno w bieżącej dostawie) |
| Zapasy ICE | +0.0 | 239,748 (2026-10-21), zmiana od 2026-10-13: -2.9% |
| BRL | +0.0 | USD/BRL 5.705, 5 sesji +0.8% |
| Sezonowość | +0.5 | kolejne 20 sesji od tej daty w 18 latach: mediana +2.7%, wzrost w 67% lat |

Opory: 285,43 (R1, +0.30 ATR), 287,12 (R2, +0.58 ATR), 288,30 (swing D1 ×1, ostatnio 2026-11-17, +0.77 ATR), 290,00 (okrągły poziom, +1.05 ATR)

Wsparcia: 282,22 (P, -0.23 ATR), 280,53 (S1, -0.50 ATR), 279,82 (swing D1 ×3, ostatnio 2026-12-30, -0.62 ATR), 279,00 (dołek 5 sesji, -0.75 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG | limit: granica zakresu 279.65 (10 sesji), TP1 przed przeciwną granicą | 280,26 | 274,16 | 296,89 / 299,94 | 2.05 | -0.55 ATR | 19 | ok |
| LONG | stop: wybicie zakresu za 297.50: zmiana reżimu, wejście z kontynuacji | 298,11 | 285,90 | 322,52 / 334,73 | 1.70 | +2.38 ATR | 10 | stop 2.38× ATR D1 od ceny: daleko, do przeliczenia po sesji |
| SHORT | limit: granica zakresu 297.50 (10 sesji), TP1 przed przeciwną granicą | 296,89 | 302,99 | 280,26 / 277,21 | 2.05 | +2.18 ATR | 19 | limit 2.18× ATR D1 od ceny: w 1-2 sesje mało realny, liczy się noga stop |
| SHORT | stop: wybicie zakresu za 279.65: zmiana reżimu, wejście z kontynuacji | 279,04 | 291,25 | 254,63 / 242,42 | 1.70 | -0.75 ATR | 10 | silny poziom 276.43 przed TP1: rozważyć częściowe wyjście przed nim |

## Kakao (NY CC)

Błąd: za mało świec D1

## Alerty

- kawa: nieudane wybicie dołem (279.00 < 279.65, zamknięcie 283.75)

## Kalendarz (14 dni)

| Data | Godz. PL | Rynek | Wydarzenie | Waga |
|---|---|---|---|---|
| 2027-01-01 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2027-01-04 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2027-01-08 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2027-01-11 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2027-01-14 | 08:00 | kakao | Przemiał kakao Q4: Europa (ECA) 08:00, Azja (CAA) ok. 10:00, Ameryka Płn. (NCA) wieczorem | wysoka |
