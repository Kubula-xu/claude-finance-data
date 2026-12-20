# Softy: kawa i kakao, analiza z 2026-12-20 04:43 PL

Automat (softy/analiza.py). Bias to suma czynników z jawnymi wagami, nie wyrocznia: agent softów weryfikuje go newsami.

## Kawa (Arabica KC): LONG 4/5 (suma +3.0)

- Cena 287,25 c/lb (2026-12-18T18:15:00Z UTC). ATR D1 3,05, ATR H1 (sesja) 2,92. 5 sesji +6.2%, 20 sesji +4.3%.
- Reżim: **wybicie gora** (zamknięcie/cena nad szczytem 10 sesji 289.10). Zakres 10 sesji 269,00–289,10 (20 sesji 265,00–289,10), EMA20 280,33, EMA50 284,84, SMA200 299,47.

| Czynnik | Wynik | Opis |
|---|---|---|
| Technika (reżim) | +1.5 | zamknięcie/cena nad szczytem 10 sesji 289.10 |
| COT | +1.0 | fundusze net +2,052, 1. percentyl 3 lat: pozycja funduszy najniższa od lat, mało do likwidacji, paliwo do odbicia/squeeze |
| Pogoda | +0.0 | opad 30 dni 106% normy, prognoza 16 dni 24% normy (średnia ważona regionów) |
| Krzywa | +0.0 | KCZ26.NYB vs KCH27.NYB: +0.85%, 5 dni temu +1.37%, backwardation (ciasno w bieżącej dostawie) |
| Zapasy ICE | +0.0 | 239,748 (2026-10-21), zmiana od 2026-10-13: -2.9% |
| BRL | +0.5 | USD/BRL 5.652, 5 sesji -2.1%: real mocnieje, rolnicy mniej sprzedają |
| Sezonowość | +0.0 | kolejne 20 sesji od tej daty w 26 latach: mediana +0.9%, wzrost w 58% lat |

Opory: 288,30 (swing D1 ×1, ostatnio 2026-11-17, +0.34 ATR), 289,70 (swing D1 ×2, ostatnio 2026-12-18, +0.80 ATR), 289,70 (szczyt 5 sesji, +0.80 ATR), 291,23 (P, +1.31 ATR)

Wsparcia: 283,68 (swing D1 ×2, ostatnio 2026-11-30, -1.17 ATR), 280,80 (swing D1 ×1, ostatnio 2026-10-29, -2.12 ATR), 280,00 (okrągły poziom, -2.38 ATR), 277,10 (swing D1 ×1, ostatnio 2026-12-03, -3.33 ATR)

| Kierunek | Noga | Wejście | SL | TP1 / TP2 | R:R netto | Od ceny | Kontrakty | Uwagi |
|---|---|---|---|---|---|---|---|---|
| LONG | limit: cofnięcie do 283.68 (swing D1 ×2, ostatnio 2026-11-30) | 283,98 | 277,89 | 296,17 / 302,26 | 1.46 | -1.07 ATR | 19 | limit 1.07× ATR D1 od ceny: w 1-2 sesje mało realny, liczy się noga stop; silny poziom 289.7 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.46 < 2.0: według ryzyko.md 10a nie składać |
| LONG | stop: kontynuacja: przebicie szczytu ostatniej sesji 289.70 | 290,00 | 283,91 | 302,19 / 308,28 | 1.46 | +0.90 ATR | 19 | R:R po kosztach 1.46 < 2.0: według ryzyko.md 10a nie składać |
| SHORT (pod prąd) | limit: cofnięcie do 289.70 (swing D1 ×2, ostatnio 2026-12-18) | 289,40 | 295,49 | 277,21 / 271,12 | 1.46 | +0.70 ATR | 19 | silny poziom 283.68 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.46 < 2.0: według ryzyko.md 10a nie składać |
| SHORT (pod prąd) | stop: kontynuacja: przebicie dołka ostatniej sesji 287.25 | 286,95 | 293,04 | 274,76 / 268,67 | 1.46 | -0.10 ATR | 19 | silny poziom 283.68 przed TP1: rozważyć częściowe wyjście przed nim; R:R po kosztach 1.46 < 2.0: według ryzyko.md 10a nie składać |

## Kakao (NY CC)

Błąd: za mało świec D1

## Alerty

- kawa: reżim zakres → wybicie_gora: przeliczyć plan i wiszące zlecenia
- kawa: bias NEUTRAL → LONG (4/5)

## Kalendarz (14 dni)

| Data | Godz. PL | Rynek | Wydarzenie | Waga |
|---|---|---|---|---|
| 2026-12-21 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-25 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
| 2026-12-28 | rano | kakao | przybycia kakao do portów CIV (Reuters/Bloomberg, szacunki eksporterów) | średnia-wysoka |
| 2026-12-30 |  | oba | Start stosowania EUDR (kakao i kawa wchodzące do UE) | średnia |
| 2027-01-01 | 21:30 | oba | CFTC COT (stan na wtorek) | średnia |
