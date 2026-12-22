# Taratura delle previsioni con le stazioni

Aggiornata il 2026-12-22 13:36 UTC · 184 stazioni con dati · periodo 2024-03-01 → 2026-12-22

Errore medio assoluto su tutto il periodo, con previsioni corrette «fuori campione»: le settimane sono divise in 4 turni e ogni turno è corretto con le correzioni calcolate dagli altri.

## Previsione combinata, per variabile

Temperatura, umidità, vento e raffiche come in un paese SENZA stazione (correzioni delle altre stazioni); le altre variabili con la correzione della stazione stessa. Tutte le colonne di una riga sono sulle stesse ore.

| Variabile | Scadenza | Miglior modello | ICON-2I | Miglior modello tarato | Combinato con i pesi di partenza | Combinato tarato | Ore |
|---|---|---|---|---|---|---|---|
| Temperatura (°C) | giorno 0 | ICON-2I 1.17 | 1.17 | ICON-2I 1.19 | 1.23 | **1.12** | 146917 |
| Temperatura (°C) | giorno 1 | ICON-2I 1.2 | 1.2 | ICON-2I 1.22 | 1.29 | **1.15** | 146724 |
| Temperatura (°C) | giorno 2 | ICON-2I 1.25 | 1.25 | ICON-2I 1.27 | 1.33 | **1.2** | 146135 |
| Umidità (%) | giorno 0 | ICON-2I 8.42 | 8.42 | ICON-2I 8.64 | 8.06 | **7.92** | 53917 |
| Umidità (%) | giorno 1 | ICON-2I 8.72 | 8.72 | ICON-2I 8.93 | 8.58 | **8.2** | 53724 |
| Umidità (%) | giorno 2 | ICON-2I 9.16 | 9.16 | ICON-2I 9.42 | 9.06 | **8.53** | 53185 |
| Pioggia (mm/ora) | giorno 0 | ICON-EU 0.1 | 0.12 | ICON-EU 0.11 | 0.11 | **0.11** | 160959 |
| Pioggia (mm/ora) | giorno 1 | ICON-EU 0.1 | 0.13 | ICON-EU 0.11 | 0.12 | **0.12** | 160959 |
| Pioggia (mm/ora) | giorno 2 | ICON-EU 0.11 | 0.13 | ICON-EU 0.12 | 0.13 | **0.12** | 160959 |
| Vento medio (km/h) | giorno 0 | ICON-2I 4.98 | 4.98 | ICON-2I 5.07 | 4.85 | **4.8** | 61862 |
| Vento medio (km/h) | giorno 1 | ICON-2I 5.07 | 5.07 | ICON-2I 5.15 | 5.04 | **4.87** | 61669 |
| Vento medio (km/h) | giorno 2 | ICON-2I 5.27 | 5.27 | ICON-2I 5.35 | 5.27 | **5.05** | 61102 |
| Raffiche (km/h) | giorno 0 | ICON-2I 8.05 | 8.05 | ICON-2I 7.27 | 7.96 | **7.25** | 21926 |
| Raffiche (km/h) | giorno 1 | ICON-2I 8.16 | 8.16 | ICON-2I 7.42 | 8.49 | **7.42** (solo ICON-2I) | 21926 |
| Raffiche (km/h) | giorno 2 | ICON-2I 8.55 | 8.55 | ICON-2I 7.84 | 8.67 | **7.9** | 21859 |
| Direzione del vento (gradi) | giorno 0 | ICON-2I 31.91 | 31.91 | ICON-2I 27.94 | 31.2 | **26.86** | 40829 |
| Direzione del vento (gradi) | giorno 1 | ICON-2I 33.04 | 33.04 | ICON-2I 29.11 | 33.68 | **27.83** | 40640 |
| Direzione del vento (gradi) | giorno 2 | ICON-2I 34.12 | 34.12 | ICON-2I 30.31 | 36.39 | **28.65** | 40197 |
| Pressione (hPa) | giorno 0 | ICON-2I 0.72 | 0.72 | ICON-2I 0.58 | 0.76 | **0.51** | 33239 |
| Pressione (hPa) | giorno 1 | ICON-2I 0.8 | 0.8 | ICON-2I 0.66 | 0.81 | **0.58** | 33046 |
| Pressione (hPa) | giorno 2 | ICON-2I 0.87 | 0.87 | AIFS 0.76 | 0.84 | **0.65** | 32563 |

## Temperatura (°C), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 1.76 | 1.13 | 163824 |
| AIFS | giorno 1 | 1.87 | 1.21 | 163691 |
| AIFS | giorno 2 | 1.87 | 1.23 | 163558 |
| BOLAM | giorno 0 | 3.02 | 1.62 | 92330 |
| BOLAM | giorno 1 | 3.24 | 1.64 | 94914 |
| BOLAM | giorno 2 | 3.46 | 1.65 | 88336 |
| ECMWF IFS | giorno 0 | 1.5 | 1.17 | 204832 |
| ECMWF IFS | giorno 1 | 1.59 | 1.23 | 204832 |
| ECMWF IFS | giorno 2 | 1.64 | 1.28 | 204832 |
| ICON-2I | giorno 0 | 1.16 | 0.97 | 157477 |
| ICON-2I | giorno 1 | 1.2 | 1.01 | 157284 |
| ICON-2I | giorno 2 | 1.25 | 1.07 | 156695 |
| ICON-EU | giorno 0 | 1.31 | 1.08 | 204832 |
| ICON-EU | giorno 1 | 1.31 | 1.09 | 204832 |
| ICON-EU | giorno 2 | 1.36 | 1.15 | 204832 |
| MOLOCH | giorno 0 | 1.83 | 1.24 | 92814 |
| MOLOCH | giorno 1 | 2.14 | 1.27 | 86994 |
| WRF CIMA | giorno 0 | 1.66 | 1.2 | 93292 |
| WRF CIMA | giorno 1 | 1.77 | 1.3 | 95581 |
| WRF CIMA | giorno 2 | 2.1 | 1.5 | 3940 |
| WRF ItaliaMeteo | giorno 0 | 1.43 | 1.14 | 77704 |
| WRF ItaliaMeteo | giorno 1 | 1.55 | 1.27 | 79979 |
| WRF ItaliaMeteo | giorno 2 | 1.58 | 1.32 | 80454 |

## Umidità (%), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 10.0 | 8.37 | 74451 |
| AIFS | giorno 1 | 9.87 | 8.74 | 74318 |
| AIFS | giorno 2 | 9.97 | 8.83 | 74185 |
| BOLAM | giorno 0 | 13.82 | 9.22 | 31469 |
| BOLAM | giorno 1 | 14.51 | 9.43 | 32260 |
| BOLAM | giorno 2 | 14.97 | 9.58 | 29959 |
| ECMWF IFS | giorno 0 | 10.46 | 9.17 | 116228 |
| ECMWF IFS | giorno 1 | 10.79 | 9.42 | 116228 |
| ECMWF IFS | giorno 2 | 11.09 | 9.77 | 116118 |
| ICON-2I | giorno 0 | 8.3 | 7.73 | 65613 |
| ICON-2I | giorno 1 | 8.53 | 7.99 | 65420 |
| ICON-2I | giorno 2 | 8.97 | 8.54 | 64881 |
| ICON-EU | giorno 0 | 9.38 | 8.55 | 114662 |
| ICON-EU | giorno 1 | 9.46 | 8.7 | 114662 |
| ICON-EU | giorno 2 | 9.76 | 9.01 | 114662 |
| MOLOCH | giorno 0 | 10.28 | 8.38 | 31788 |
| MOLOCH | giorno 1 | 11.05 | 9.08 | 29757 |
| WRF ItaliaMeteo | giorno 0 | 10.79 | 9.55 | 25577 |
| WRF ItaliaMeteo | giorno 1 | 12.14 | 10.67 | 26315 |
| WRF ItaliaMeteo | giorno 2 | 12.49 | 11.22 | 26527 |

## Pioggia (mm/ora), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 0.13 | 0.12 | 174818 |
| AIFS | giorno 1 | 0.14 | 0.13 | 174818 |
| AIFS | giorno 2 | 0.15 | 0.14 | 174818 |
| BOLAM | giorno 0 | 0.14 | 0.13 | 128733 |
| BOLAM | giorno 1 | 0.16 | 0.15 | 132417 |
| BOLAM | giorno 2 | 0.15 | 0.14 | 123191 |
| ECMWF IFS | giorno 0 | 0.14 | 0.12 | 174818 |
| ECMWF IFS | giorno 1 | 0.14 | 0.13 | 174818 |
| ECMWF IFS | giorno 2 | 0.15 | 0.14 | 174818 |
| ICON-2I | giorno 0 | 0.12 | 0.12 | 174818 |
| ICON-2I | giorno 1 | 0.14 | 0.13 | 174818 |
| ICON-2I | giorno 2 | 0.14 | 0.13 | 174818 |
| ICON-EU | giorno 0 | 0.1 | 0.11 | 174818 |
| ICON-EU | giorno 1 | 0.11 | 0.11 | 174818 |
| ICON-EU | giorno 2 | 0.11 | 0.12 | 174818 |
| MOLOCH | giorno 0 | 0.14 | 0.14 | 129374 |
| MOLOCH | giorno 1 | 0.15 | 0.15 | 121261 |
| WRF CIMA | giorno 0 | 0.13 | 0.13 | 130031 |
| WRF CIMA | giorno 1 | 0.17 | 0.17 | 133355 |
| WRF CIMA | giorno 2 | 0.14 | 0.14 | 5553 |
| WRF ItaliaMeteo | giorno 0 | 0.08 | 0.09 | 108265 |
| WRF ItaliaMeteo | giorno 1 | 0.1 | 0.11 | 111471 |
| WRF ItaliaMeteo | giorno 2 | 0.11 | 0.12 | 112167 |

## Vento medio (km/h), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 5.97 | 4.81 | 68759 |
| AIFS | giorno 1 | 6.11 | 4.7 | 68625 |
| AIFS | giorno 2 | 6.2 | 4.82 | 68492 |
| BOLAM | giorno 0 | 7.36 | 4.94 | 21950 |
| BOLAM | giorno 1 | 7.27 | 4.94 | 22620 |
| BOLAM | giorno 2 | 7.26 | 5.11 | 21008 |
| ECMWF IFS | giorno 0 | 6.04 | 4.71 | 109261 |
| ECMWF IFS | giorno 1 | 6.18 | 4.8 | 109261 |
| ECMWF IFS | giorno 2 | 6.25 | 4.92 | 109261 |
| ICON-2I | giorno 0 | 4.98 | 3.81 | 61862 |
| ICON-2I | giorno 1 | 5.07 | 3.95 | 61669 |
| ICON-2I | giorno 2 | 5.27 | 4.18 | 61102 |
| ICON-EU | giorno 0 | 5.35 | 4.29 | 109261 |
| ICON-EU | giorno 1 | 5.48 | 4.42 | 109261 |
| ICON-EU | giorno 2 | 5.6 | 4.6 | 109261 |
| MOLOCH | giorno 0 | 6.47 | 4.27 | 22048 |
| MOLOCH | giorno 1 | 6.56 | 4.48 | 20670 |
| WRF CIMA | giorno 0 | 6.57 | 4.62 | 22126 |
| WRF CIMA | giorno 1 | 6.72 | 4.81 | 22698 |
| WRF CIMA | giorno 2 | 6.89 | 5.02 | 936 |
| WRF ItaliaMeteo | giorno 0 | 7.21 | 4.6 | 18694 |
| WRF ItaliaMeteo | giorno 1 | 6.92 | 4.61 | 19240 |
| WRF ItaliaMeteo | giorno 2 | 7.18 | 4.86 | 19344 |

## Raffiche (km/h), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| ECMWF IFS | giorno 0 | 9.89 | 6.89 | 21967 |
| ICON-2I | giorno 0 | 8.05 | 5.82 | 21926 |
| ICON-2I | giorno 1 | 8.16 | 6.04 | 21926 |
| ICON-2I | giorno 2 | 8.55 | 6.53 | 21859 |
| ICON-EU | giorno 0 | 11.27 | 6.32 | 21967 |
| ICON-EU | giorno 1 | 11.21 | 6.47 | 21967 |
| ICON-EU | giorno 2 | 11.36 | 6.71 | 21967 |

## Direzione del vento (gradi), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 44.41 | 37.99 | 48559 |
| AIFS | giorno 1 | 48.86 | 40.85 | 48458 |
| AIFS | giorno 2 | 49.24 | 41.32 | 48358 |
| BOLAM | giorno 0 | 41.4 | 34.51 | 15964 |
| BOLAM | giorno 1 | 43.72 | 36.63 | 16230 |
| BOLAM | giorno 2 | 45.44 | 38.92 | 14829 |
| ECMWF IFS | giorno 0 | 47.28 | 38.4 | 83516 |
| ECMWF IFS | giorno 1 | 48.11 | 39.2 | 83516 |
| ECMWF IFS | giorno 2 | 48.77 | 40.09 | 83516 |
| ICON-2I | giorno 0 | 31.91 | 27.94 | 40829 |
| ICON-2I | giorno 1 | 33.04 | 29.11 | 40640 |
| ICON-2I | giorno 2 | 34.12 | 30.31 | 40197 |
| ICON-EU | giorno 0 | 39.22 | 31.71 | 82572 |
| ICON-EU | giorno 1 | 40.32 | 32.7 | 82572 |
| ICON-EU | giorno 2 | 41.62 | 34.16 | 82572 |
| MOLOCH | giorno 0 | 36.03 | 31.36 | 15932 |
| MOLOCH | giorno 1 | 37.9 | 33.17 | 14885 |
| WRF CIMA | giorno 0 | 39.99 | 34.0 | 15922 |
| WRF CIMA | giorno 1 | 42.41 | 36.38 | 16210 |
| WRF CIMA | giorno 2 | 44.8 | 37.42 | 668 |
| WRF ItaliaMeteo | giorno 0 | 36.48 | 30.74 | 13326 |
| WRF ItaliaMeteo | giorno 1 | 38.36 | 32.77 | 13612 |
| WRF ItaliaMeteo | giorno 2 | 38.91 | 33.31 | 13605 |

## Pressione (hPa), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 0.87 | 0.65 | 40174 |
| AIFS | giorno 1 | 0.89 | 0.71 | 40044 |
| AIFS | giorno 2 | 0.94 | 0.78 | 39912 |
| ECMWF IFS | giorno 0 | 0.84 | 0.68 | 75740 |
| ECMWF IFS | giorno 1 | 0.87 | 0.75 | 75740 |
| ECMWF IFS | giorno 2 | 0.93 | 0.82 | 75740 |
| ICON-2I | giorno 0 | 0.72 | 0.58 | 33239 |
| ICON-2I | giorno 1 | 0.8 | 0.66 | 33046 |
| ICON-2I | giorno 2 | 0.87 | 0.8 | 32563 |
| ICON-EU | giorno 0 | 0.74 | 0.63 | 73928 |
| ICON-EU | giorno 1 | 0.79 | 0.7 | 73928 |
| ICON-EU | giorno 2 | 0.91 | 0.84 | 73928 |
| WRF CIMA | giorno 0 | 1.27 | 0.83 | 8583 |
| WRF CIMA | giorno 1 | 1.55 | 1.17 | 8783 |
| WRF CIMA | giorno 2 | 1.57 | 1.3 | 363 |
| WRF ItaliaMeteo | giorno 0 | 1.23 | 0.67 | 7122 |
| WRF ItaliaMeteo | giorno 1 | 1.36 | 0.88 | 7322 |
| WRF ItaliaMeteo | giorno 2 | 1.36 | 0.97 | 7366 |

## Temperatura per fascia di quota (giorno 0, °C: prima → dopo la taratura)

| Modello | pianura (< 300 m) | collina (300-800 m) | montagna (> 800 m) |
|---|---|---|---|
| AIFS | 1.64 → 1.24 (79037 h) | 1.76 → 0.98 (44322 h) | 2.18 → 1.09 (29905 h) |
| BOLAM | 3.11 → 1.55 (35476 h) | 3.3 → 1.72 (31838 h) | 1.98 → 1.56 (16896 h) |
| ECMWF IFS | 1.42 → 1.19 (106335 h) | 1.58 → 1.07 (49117 h) | 1.59 → 1.24 (38820 h) |
| ICON-2I | 1.17 → 1.01 (74223 h) | 1.14 → 0.87 (43373 h) | 1.2 → 0.99 (29321 h) |
| ICON-EU | 1.2 → 1.08 (106335 h) | 1.4 → 0.99 (49117 h) | 1.44 → 1.15 (38820 h) |
| MOLOCH | 1.85 → 1.29 (35509 h) | 1.93 → 1.22 (31968 h) | 1.51 → 1.18 (16937 h) |
| WRF CIMA | 1.76 → 1.3 (35686 h) | 1.71 → 1.11 (32088 h) | 1.46 → 1.13 (17017 h) |
| WRF ItaliaMeteo | 1.44 → 1.23 (30090 h) | 1.44 → 1.06 (27062 h) | 1.36 → 1.09 (14357 h) |

## Gradiente termico verticale appreso (°C ogni 100 m, notte / giorno)

1: 0.64 / 0.75, 2: 0.64 / 0.69, 3: 0.65 / 0.65, 4: 0.62 / 0.57, 5: 0.64 / 0.61, 6: 0.63 / 0.54, 7: 0.67 / 0.54, 8: 0.69 / 0.53, 9: 0.69 / 0.65, 10: 0.67 / 0.68, 11: 0.65 / 0.69, 12: 0.64 / 0.74

## Controllo delle stazioni

- Barometri starati (più di 3 hPa dai modelli; pressione non usata in quei giorni): Arasi' 45 giorni, Fitterizzi Meteo 45 giorni, Oriolo 43 giorni, Paola 45 giorni, Reggio Calabria 45 giorni, S.Sosti 41 giorni, Sellia Superiore 41 giorni, Monte Scuro 310 giorni
- Vento medio trasmesso diviso per 3,6 e quindi corretto (raffiche e direzione sono giuste), 12 stazioni su 12 dell'elenco: Belvedere Marittimo, Botte Donato, Cecita, Chiaravalle, Crotone Molo Giunti, Fitterizzi Meteo, Lamezia, Nocelle-Arvo, Oriolo, Paola, Punta Stilo, Roseto Capo Spulico

## Stazioni amatoriali (MeteoNetwork): misure non ammesse

Confronto con i modelli: scarto medio, riscaldamento diurno anomalo (schermo solare), pluviometro che non registra nei giorni piovosi; senza abbastanza ore la misura resta in prova. Il vento amatoriale non si usa mai.

- Simeri Crichi (amatoriale clb248): temperatura
- Decollatura (amatoriale clb249): umidita
- Bisignano (amatoriale clb345): temperatura
- Oppido Mamertina (amatoriale clb432): pioggia

In prova (meno di 48 ore di confronto, non ancora usate): Cosenza (amatoriale clb235) (temperatura, umidita)

## Correzioni attive (stazione × modello)

- Temperatura: 1001
- Umidità: 396
- Pioggia: 1341
- Vento medio: 233
- Raffiche: 45
- Direzione del vento: 231
- Pressione: 89

## Pesi dei modelli appresi

- Temperatura, giorno 0: ICON-2I 38%, ICON-EU 21%, WRF ItaliaMeteo 13%, ECMWF IFS 9%, WRF CIMA 8%, MOLOCH 7%, AIFS 3%, BOLAM 1%
- Temperatura, giorno 1: ICON-2I 39%, ICON-EU 25%, ECMWF IFS 9%, WRF ItaliaMeteo 9%, MOLOCH 8%, WRF CIMA 7%, AIFS 3%, BOLAM 1%
- Temperatura, giorno 2: ICON-2I 42%, ICON-EU 28%, ECMWF IFS 11%, WRF ItaliaMeteo 9%, WRF CIMA 6%, AIFS 3%, BOLAM 1%
- Umidità, giorno 0: ICON-2I 20%, ICON-EU 18%, MOLOCH 18%, AIFS 15%, ECMWF IFS 11%, WRF ItaliaMeteo 10%, BOLAM 10%
- Umidità, giorno 1: ICON-EU 21%, ICON-2I 21%, AIFS 15%, MOLOCH 14%, ECMWF IFS 12%, BOLAM 11%, WRF ItaliaMeteo 7%
- Umidità, giorno 2: ICON-EU 27%, ICON-2I 21%, AIFS 20%, ECMWF IFS 14%, BOLAM 11%, WRF ItaliaMeteo 8%
- Pioggia, giorno 0: AIFS 15%, ECMWF IFS 15%, BOLAM 13%, WRF ItaliaMeteo 13%, ICON-EU 11%, WRF CIMA 11%, ICON-2I 11%, MOLOCH 10%
- Pioggia, giorno 1: AIFS 17%, ECMWF IFS 15%, ICON-EU 13%, WRF ItaliaMeteo 12%, BOLAM 11%, MOLOCH 11%, ICON-2I 10%, WRF CIMA 9%
- Pioggia, giorno 2: AIFS 19%, ICON-EU 17%, ECMWF IFS 17%, BOLAM 17%, WRF ItaliaMeteo 15%, ICON-2I 15%
- Vento medio, giorno 0: ICON-2I 35%, MOLOCH 22%, WRF CIMA 13%, ICON-EU 10%, WRF ItaliaMeteo 8%, AIFS 5%, BOLAM 4%, ECMWF IFS 3%
- Vento medio, giorno 1: ICON-2I 34%, MOLOCH 20%, WRF CIMA 11%, WRF ItaliaMeteo 10%, ICON-EU 9%, AIFS 8%, BOLAM 5%, ECMWF IFS 3%
- Vento medio, giorno 2: ICON-2I 38%, AIFS 16%, ICON-EU 13%, WRF ItaliaMeteo 12%, BOLAM 8%, WRF CIMA 8%, ECMWF IFS 5%
- Raffiche, giorno 0: ICON-2I 56%, ICON-EU 22%, ECMWF IFS 22%
- Raffiche, giorno 1: ICON-2I 100%, ICON-EU 0%
- Raffiche, giorno 2: ICON-2I 68%, ICON-EU 32%
- Direzione del vento, giorno 0: ICON-2I 16%, ICON-EU 15%, WRF ItaliaMeteo 12%, MOLOCH 12%, ECMWF IFS 12%, AIFS 12%, WRF CIMA 11%, BOLAM 11%
- Direzione del vento, giorno 1: ICON-2I 16%, ICON-EU 15%, ECMWF IFS 12%, MOLOCH 12%, WRF ItaliaMeteo 12%, AIFS 11%, WRF CIMA 11%, BOLAM 11%
- Direzione del vento, giorno 2: ICON-2I 18%, ICON-EU 18%, WRF ItaliaMeteo 14%, ECMWF IFS 14%, AIFS 13%, BOLAM 12%, WRF CIMA 10%
- Pressione, giorno 0: ICON-EU 31%, ICON-2I 31%, ECMWF IFS 20%, AIFS 11%, WRF ItaliaMeteo 6%, WRF CIMA 1%
- Pressione, giorno 1: ICON-EU 33%, ICON-2I 27%, ECMWF IFS 22%, AIFS 15%, WRF ItaliaMeteo 3%, WRF CIMA 0%
- Pressione, giorno 2: AIFS 29%, ECMWF IFS 26%, ICON-EU 21%, ICON-2I 21%, WRF ItaliaMeteo 3%, WRF CIMA 0%
- Minima del giorno (ARPACAL), giorno 0: ICON-2I 20%, ICON-EU 18%, AIFS 16%, ECMWF IFS 14%, WRF ItaliaMeteo 12%, WRF CIMA 9%, MOLOCH 8%, BOLAM 4%
- Minima del giorno (ARPACAL), giorno 1: ICON-2I 21%, ICON-EU 18%, AIFS 16%, ECMWF IFS 13%, WRF ItaliaMeteo 12%, WRF CIMA 8%, MOLOCH 7%, BOLAM 5%
- Minima del giorno (ARPACAL), giorno 2: ICON-2I 24%, ICON-EU 21%, AIFS 19%, WRF ItaliaMeteo 16%, ECMWF IFS 16%, BOLAM 5%
- Massima del giorno (ARPACAL), giorno 0: ICON-2I 18%, ICON-EU 18%, ECMWF IFS 14%, WRF ItaliaMeteo 13%, AIFS 11%, WRF CIMA 11%, MOLOCH 10%, BOLAM 5%
- Massima del giorno (ARPACAL), giorno 1: ICON-2I 20%, ICON-EU 19%, ECMWF IFS 15%, WRF ItaliaMeteo 13%, AIFS 12%, WRF CIMA 9%, MOLOCH 8%, BOLAM 4%
- Massima del giorno (ARPACAL), giorno 2: ICON-2I 24%, ICON-EU 23%, ECMWF IFS 19%, AIFS 15%, WRF ItaliaMeteo 15%, BOLAM 4%
- Pioggia del giorno (ARPACAL), giorno 0: AIFS 18%, WRF ItaliaMeteo 16%, BOLAM 14%, ECMWF IFS 13%, WRF CIMA 12%, ICON-2I 10%, ICON-EU 10%, MOLOCH 8%
- Pioggia del giorno (ARPACAL), giorno 1: AIFS 21%, ECMWF IFS 15%, WRF ItaliaMeteo 15%, ICON-EU 13%, ICON-2I 12%, WRF CIMA 10%, BOLAM 9%, MOLOCH 7%
- Pioggia del giorno (ARPACAL), giorno 2: AIFS 24%, ECMWF IFS 18%, WRF ItaliaMeteo 16%, BOLAM 15%, ICON-EU 14%, ICON-2I 13%

## Valori giornalieri con l'archivio ARPACAL (2024-03-01 → 2026-11-28)

Dati: Centro Funzionale Multirischi ARPACAL (serie giornaliere validate). Errore medio assoluto su tutto il periodo, con previsioni corrette fuori campione (settimane a turno, 4 turni).

| Variabile | Scadenza | Miglior modello | ICON-2I | Combinato con i pesi di partenza | Combinato tarato | Giorni |
|---|---|---|---|---|---|---|
| Minima del giorno (°C) | giorno 0 | ICON-EU 1.59 | None | 1.54 | **0.96** | 87415 |
| Minima del giorno (°C) | giorno 1 | ICON-EU 1.58 | None | 1.6 | **0.97** | 87415 |
| Minima del giorno (°C) | giorno 2 | ICON-EU 1.59 | None | 1.69 | **1.0** | 87415 |
| Massima del giorno (°C) | giorno 0 | ICON-EU 1.57 | None | 1.63 | **0.96** | 87415 |
| Massima del giorno (°C) | giorno 1 | ICON-EU 1.59 | None | 1.72 | **1.0** | 87415 |
| Massima del giorno (°C) | giorno 2 | ICON-EU 1.63 | None | 1.8 | **1.05** | 87415 |
| Pioggia del giorno (mm) | giorno 0 | ICON-EU 5.8 | None | 5.21 | **5.51** | 38277 |
| Pioggia del giorno (mm) | giorno 1 | ICON-EU 5.98 | None | 5.47 | **5.58** | 38277 |
| Pioggia del giorno (mm) | giorno 2 | ECMWF IFS 6.19 | None | 5.64 | **5.71** | 38277 |

Correzioni giornaliere attive (stazione × modello): Minima del giorno 767, Massima del giorno 768, Pioggia del giorno 944

Per la pioggia l'errore medio da solo inganna: premia chi prevede sempre poco (i giorni asciutti sono la maggioranza) e non vede le piogge forti. Per questo la tabella qui sotto guarda anche quanti giorni con almeno 1, 10 e 25 mm vengono riconosciuti (ETS: 0 = a caso, 1 = perfetto).


### Pioggia del giorno riportata sulla distribuzione dei pluviometri

La media dei modelli appiattisce la pioggia: troppi giorni con poca pioggia che non arriva, piogge forti sottostimate. Ogni totale previsto si sostituisce con il totale osservato che ha lo stesso posto nella classifica (stesso quantile). Verifica fuori campione (settimane a turno).

| Scadenza | Errore (mm) | Totale prev./oss. | Giorni sì/no giusti | ETS 1 mm | ETS 10 mm | ETS 25 mm | Giorni ≥ 25 mm prev./oss. | In uso |
|---|---|---|---|---|---|---|---|---|
| giorno 0 | 5.506 → 5.902 | 1.061 → 1.112 | 76.6% → 76.4% | 0.235 → 0.278 | 0.363 → 0.362 | 0.343 → 0.339 | 0.93 → 1.18 | no: non migliora i giorni tenuti da parte |
| giorno 1 | 5.583 → 6.239 | 0.975 → 1.087 | 76.2% → 75.6% | 0.237 → 0.27 | 0.345 → 0.344 | 0.304 → 0.316 | 0.79 → 1.16 | no: non migliora i giorni tenuti da parte |
| giorno 2 | 5.715 → 6.322 | 0.937 → 1.051 | 75.9% → 74.4% | 0.235 → 0.255 | 0.329 → 0.329 | 0.286 → 0.297 | 0.73 → 1.09 | no: non migliora i giorni tenuti da parte |

Giorni-stazione: 38277, 38277, 38277 (con almeno 25 mm: 3184, 3184, 3184)

### Solo pioggia debole (pioggerellina)

Se la curva intera non serve, si usa solo per abbassare i totali piccoli: piena fino alla soglia, poi sfuma fino al doppio; le piogge più forti restano come prima. Si sceglie la soglia con più giorni sì/no giusti, purché l'errore non peggiori, l'ETS a 1 mm migliori e quelli a 5, 10 e 25 mm non peggiorino.

| Scadenza | Soglia | Errore (mm) | Giorni sì/no giusti | ETS 1 mm | Giorni ≥ 1 mm prev./oss. | ETS 5 / 10 / 25 mm | In uso |
|---|---|---|---|---|---|---|---|
| giorno 0 | 1 mm | 5.506 → 5.508 | 76.6% → 76.9% | 0.235 → 0.269 | 1.17 → 1.08 | 0.335 / 0.363 / 0.343 |  |
| giorno 0 | 2 mm | 5.506 → 5.494 | 76.6% → 76.4% | 0.235 → 0.278 | 1.17 → 1.02 | 0.335 / 0.363 / 0.343 |  |
| giorno 0 | 3 mm | 5.506 → 5.473 | 76.6% → 76.4% | 0.235 → 0.278 | 1.17 → 1.02 | 0.34 / 0.363 / 0.343 |  |
| giorno 0 | 5 mm | 5.506 → 5.447 | 76.6% → 76.4% | 0.235 → 0.278 | 1.17 → 1.02 | 0.346 / 0.363 / 0.343 |  |
| giorno 1 | 1 mm | 5.583 → 5.59 | 76.2% → 76.2% | 0.237 → 0.265 | 1.14 → 1.05 | 0.325 / 0.345 / 0.304 |  |
| giorno 1 | 2 mm | 5.583 → 5.584 | 76.2% → 75.6% | 0.237 → 0.27 | 1.14 → 1.0 | 0.325 / 0.345 / 0.304 |  |
| giorno 1 | 3 mm | 5.583 → 5.573 | 76.2% → 75.6% | 0.237 → 0.27 | 1.14 → 1.0 | 0.327 / 0.345 / 0.304 |  |
| giorno 1 | 5 mm | 5.583 → 5.561 | 76.2% → 75.6% | 0.237 → 0.27 | 1.14 → 1.0 | 0.329 / 0.345 / 0.304 |  |
| giorno 2 | 1 mm | 5.715 → 5.725 | 75.9% → 75.3% | 0.235 → 0.251 | 1.12 → 1.04 | 0.314 / 0.329 / 0.286 |  |
| giorno 2 | 2 mm | 5.715 → 5.722 | 75.9% → 74.4% | 0.235 → 0.255 | 1.12 → 0.97 | 0.314 / 0.329 / 0.286 |  |
| giorno 2 | 3 mm | 5.715 → 5.713 | 75.9% → 74.4% | 0.235 → 0.255 | 1.12 → 0.97 | 0.317 / 0.329 / 0.286 |  |
| giorno 2 | 5 mm | 5.715 → 5.704 | 75.9% → 74.4% | 0.235 → 0.255 | 1.12 → 0.97 | 0.317 / 0.329 / 0.286 |  |


## Probabilità di pioggia tarata con i pluviometri

- **Ore (≥ 0,2 mm)**: 67532 casi, 4375 con pioggia · attiva · Brier sugli ultimi giorni 0.0368 → 0.0331
- **Giorni (≥ 1 mm)**: 2410 casi, 637 con pioggia · attiva · Brier sugli ultimi giorni 0.0528 → 0.0441

## Machine learning (livello 2)

| Variabile | Giorni rete DPC | Errore combinato | Con ML | Miglioramento | Attivo | Più importanti |
|---|---|---|---|---|---|---|
| Temperatura | 49 | 0.942 | 0.929 | 1.5% | no | anno_sin, quota, lat |
| Umidità | 46 | 5.945 | 6.235 | -4.9% | no | anno_sin, quota, anno_cos |
| Vento medio | 49 | 2.851 | 2.889 | -1.3% | no | comb_raffica, anno_sin, quota |
| Raffiche | 49 | 7.675 | 7.56 | 1.5% | no | scarto_ICON-EU, comb_raffica, anno_sin |
| Pioggia oraria | 49 | 0.089 | 0.113 | -26.9% | no | anno_sin, ora_cos, lat |

(verifica sugli ultimi giorni e su stazioni tenute fuori dall'allenamento; si accende con almeno 60 giorni della rete DPC e 3% di errore in meno)

## Rischio temporali verificato con i fulmini e il radar

- Temporale vero da: fulmini dal satellite 319.866 ore-zona, radar (dove mancano i fulmini) 704 ore-zona
- **Ora per ora**: 320570 casi, 10800 temporali veri, 216 giorni · Brier tarata 0.0209, metodo attuale 0.0238, frequenza media 0.0234 · attivo
- **Giorno per giorno**: 13354 casi, 2902 temporali veri, 213 giorni · Brier tarata 0.0752, metodo attuale 0.1649, frequenza media 0.1427 · attivo

## Mare tarato con le boe

- Fonte delle misure: E.U. Copernicus Marine Service Information
- Nessuna boa con misure e previsioni da confrontare (servono le credenziali Copernicus Marine)

## Minime nelle notti serene e calme (valli, conche, crinali)

- Casi: 89828 giorni-stazione (104 stazioni), 29458 notti serene e calme
- Verifica dal 2026-04-08 (22912 casi): errore medio della minima 1.07 → 1.07 °C; nelle 8080 notti serene e calme 1.12 → 1.15 °C
- Notti serene e calme, scarto della minima rispetto alla media della stazione: < -100 m -0.2 °C, -100/-50 -0.3 °C, -50/0 +0.2 °C, 0/+50 +0.3 °C, > +50 m +0.5 °C
- Non attiva (servono almeno 400 casi, 80 notti serene e un miglioramento verificato)

## Inversioni notturne (valli, conche e crinali)

Nel luogo (stazione entro 3 km e 150 m): **attiva** · paesi senza stazione: **attiva (forma del terreno)** · 105 stazioni · gamma comune -0.37 °C per unità di indice

gamma e R medio secondo la forma del terreno: 14 caratteri del rilievo, 100 stazioni, restrizione 1000

Paesi senza stazione (ogni stazione stimata dalle altre), errore notturno senza → retta → terreno: fino al 2026-12-22 1.031 → 1.026 → 1.008; fino al 2026-12-12 0.929 → 0.926 → 0.906; fino al 2026-12-02 0.888 → 0.886 → 0.88 (media 0.9493 → 0.946 → 0.9313 °C; stazioni migliorate/peggiorate: retta 74/64, terreno 87/36)

Notte serena riconosciuta dall’escursione prevista (nuvolosità in prova): errore notturno nel luogo, escursione → con le nuvole: fino al 2026-12-22 0.965 → 0.965; fino al 2026-12-12 0.87 → 0.853; fino al 2026-12-02 0.843 → 0.847 (media 0.893 → 0.888 °C)

- Nel luogo, verifica dal 2026-12-12: errore notturno 1.031 → 0.965 °C (47997 ore); notti calme e serene 1.526 → 1.254 °C (6036 ore); stazioni migliorate 60, peggiorate 6

## Misure di adesso nelle ore seguenti (quanto dura lo scarto)

Errore medio nelle 24 ore dopo la misura, sui giorni di verifica (stazione nel luogo):

| Variabile | Senza misure | Regola di prima (6 ore) | Curva imparata | Attiva | Quota dopo 3 / 6 / 12 / 24 ore |
|---|---|---|---|---|---|
| temperatura | 0.954 | 0.909 | **0.868** | sì | 0.55 / 0.34 / 0.20 / 0.28 |
| umidita | 7.51 | 7.13 | **7.001** | sì | 0.58 / 0.39 / 0.26 / 0.29 |

Verifica dal temperatura 2026-12-13 (107 stazioni), umidita 2026-12-13 (36 stazioni)

## Neve o pioggia: soglia tarata con le osservazioni

- Casi osservati: 8254 (1135 neve, 92 neve mista, 7027 pioggia), 1447 con bulbo umido tra -1 e 4 °C
- Stazioni: Crotone 265, Lamezia Terme 2049, Messina 2007, Monte Scuro 2924, Reggio Calabria 1009
- Verifica dal 2020-10-12 (2066 casi), punteggio di Brier: tarata 0.0228, partenza 0.0242, vecchia regola (≤ 1.5 °C) 0.0278
- Solo i 390 casi con bulbo umido tra -1 e 4 °C: tarata 0.1117, partenza 0.1191, vecchia regola 0.1385
- Metà neve con bulbo umido +1.10 °C, passaggio neve-pioggia ±1.6 °C · attiva

## Orario della pioggia (anticipo o ritardo dei modelli rispetto al radar)

- Giorni con pioggia oraria del radar e dei modelli: 34
- Nessuno spostamento attivo (servono almeno 30 giorni-zona piovosi per modello e un miglioramento verificato)

## Pioggia combinata: niente pioviggine finta (ore sotto soglia asciutte, totale del giorno uguale)

| Soglia (mm/h) | ETS 0,2 mm/h | Ore bagnate prev./oss. | Errore sul giorno (mm) | Giorni sì/no giusti |
|---|---|---|---|---|
| nessuna (media) | 0.343 | 1.61 | 1.452 | 88.3% |
| 0.1 | 0.328 | 1.75 | 1.429 | 88.3% |
| 0.2 | 0.343 | 1.61 | 1.396 | 89.5% |
| 0.3 | 0.357 | 1.26 | 1.371 | 91.3% |
| 0.4 | 0.343 | 1.03 | 1.347 | 92.7% |

Giorni tenuti da parte: 6294 giorni-stazione · soglia in uso: **0.4 mm/h**

## Previsioni emesse dall'app, verificate con le stazioni (archivio)

- Periodo 2026-11-25 → 2026-12-24 · 15 città con una stazione vicina

| Anticipo | Temperatura (errore medio °C) | Pioggia ≥ 0,2 mm/h: ETS | frequenza prevista/osservata | Brier | Ore |
|---|---|---|---|---|---|
| 0-6 ore | 1.14 | 0.325 | 1.13 | 0.0504 | 11325 |
| 6-24 ore | 1.3 | 0.311 | 1.27 | 0.0459 | 33280 |
| 24-48 ore | 1.33 | 0.278 | 1.22 | 0.0462 | 43912 |

| Giorno | Massima (°C) | Minima (°C) | Pioggia sì/no giusti | asciutti giusti | piovosi giusti | Giorni |
|---|---|---|---|---|---|---|
| 0 | 0.95 | 1.38 | 91% | 94% | 81% | 343 |
| 1 | 1.1 | 1.38 | 91% | 92% | 88% | 330 |
| 2 | 1.18 | 1.45 | 88% | 89% | 85% | 317 |

### Punti di verifica: previsti sulla stazione ma ignorandola, come un campo senza stazione

- Periodo 2026-12-20 → 2026-12-24 · 24 punti

| Anticipo | Temperatura (errore medio °C) | Pioggia ≥ 0,2 mm/h: ETS | frequenza prevista/osservata | Brier | Ore |
|---|---|---|---|---|---|
| 0-6 ore | 1.12 | 0.191 | 1.33 | 0.1498 | 504 |
| 6-24 ore | 1.2 | 0.213 | 1.13 | 0.2307 | 1152 |
| 24-48 ore | 1.28 | 0.249 | 0.9 | 0.1922 | 624 |

| Giorno | Massima (°C) | Minima (°C) | Pioggia sì/no giusti | asciutti giusti | piovosi giusti | Giorni |
|---|---|---|---|---|---|---|
| 0 | 0.88 | 1.43 | 93% | 96% | 91% | 48 |
| 1 | 0.82 | 0.83 | 96% | 0% | 100% | 24 |
| 2 | — | — | —% | —% | —% | — |

Forchette di temperatura (dovrebbero contenere il misurato 8 volte su 10):

- Massima, giorno 0: 340 casi, copertura delle forchette degli scenari 48%; nei giorni di prova 47% → 75% con k = 2.25 · attiva
- Massima, giorno 1: 328 casi, copertura delle forchette degli scenari 50%; nei giorni di prova 54% → 87% con k = 2.35 · attiva
- Massima, giorno 2: 316 casi, copertura delle forchette degli scenari 51%; nei giorni di prova 55% → 84% con k = 2.15 · attiva
- Minima, giorno 0: 340 casi, copertura delle forchette degli scenari 59%; nei giorni di prova 61% → 76% con k = 2.0 · attiva
- Minima, giorno 1: 328 casi, copertura delle forchette degli scenari 60%; nei giorni di prova 63% → 78% con k = 1.78 · attiva
- Minima, giorno 2: 316 casi, copertura delle forchette degli scenari 61%; nei giorni di prova 61% → 78% con k = 1.57 · attiva

## Raccordo radar-modelli nelle prime 6 ore

- Stime rifatte: 230912 ore-stazione in 49 giorni; pesi in uso: imparati
- Peso del radar sulla quantità (1-6 ore): 0.57, 0.30, 0.27, 0.26, 0.18, 0.18
- Peso del radar sulla probabilità (1-6 ore): 0.49, 0.47, 0.47, 0.38, 0.38, 0.38
- Verifica quantità (errore quadratico, ultimi giorni): solo modelli 0.1586, pesi di partenza 0.1595, imparati 0.1517 (attivi)
- Verifica probabilità (errore quadratico, ultimi giorni): solo modelli 0.0433, pesi di partenza 0.0407, imparati 0.0379 (attivi)

## Pesi dei modelli secondo il tipo di tempo

- Giorni per tipo di tempo (vento a 850 hPa): debole 212, O-NO 191, S-SO 51, E-SE 29, N-NE 25

| Variabile · giorno | Pesi generali | Per tipo di tempo | Ore | Attivi |
|---|---|---|---|---|
| temperatura · 0 | 0.849 | 0.840 | 85636 | sì |
| temperatura · 1 | 0.888 | 0.887 | 85636 | no |
| temperatura · 2 | 0.928 | 0.927 | 85636 | no |
| umidita · 0 | 6.971 | 6.985 | 24806 | no |
| umidita · 1 | 7.236 | 7.248 | 24806 | no |
| umidita · 2 | 7.527 | 7.549 | 24806 | no |
| pioggia · 0 | 0.114 | 0.113 | 120027 | sì |
| pioggia · 1 | 0.125 | 0.126 | 120027 | no |
| pioggia · 2 | 0.129 | 0.127 | 120027 | sì |
| vento · 0 | 3.271 | 3.268 | 22360 | no |
| vento · 1 | 3.387 | 3.384 | 22360 | no |
| vento · 2 | 3.566 | 3.562 | 22360 | no |
| raffica · 0 | 5.139 | 5.137 | 12025 | no |
| raffica · 1 | 5.499 | 5.502 | 12025 | no |
| raffica · 2 | 5.791 | 5.791 | 12025 | no |
| direzione · 0 | 24.308 | 24.222 | 17557 | no |
| direzione · 1 | 24.540 | 24.610 | 17557 | no |
| direzione · 2 | 25.307 | 25.274 | 17557 | no |
| pressione · 0 | 0.450 | 0.449 | 9430 | no |
| pressione · 1 | 0.511 | 0.506 | 9430 | sì |
| pressione · 2 | 0.566 | 0.564 | 9430 | no |

## Pioggia: il radar come pluviometro (celle di 5 km)

- Giorni con radar e previsioni: 48 (piovosi: 24), dal 2026-10-15 al 2026-12-21
- Fattori attivi: BOLAM|0, BOLAM|1, BOLAM|2, MOLOCH|1, WRF CIMA|0, WRF CIMA|1, WRF ItaliaMeteo|0
- Pesi attivi per le scadenze (giorni): 0, 1

| Modello · giorno | Errore grezzo | Errore corretto |
|---|---|---|
| BOLAM · 0 | 0.394 | 0.380 |
| BOLAM · 1 | 0.461 | 0.435 |
| BOLAM · 2 | 0.602 | 0.584 |
| MOLOCH · 1 | 0.497 | 0.412 |
| WRF CIMA · 0 | 0.399 | 0.393 |
| WRF CIMA · 1 | 0.447 | 0.400 |
| WRF ItaliaMeteo · 0 | 0.105 | 0.104 |
| WRF ItaliaMeteo · 1 | 0.246 | 0.248 |
| WRF ItaliaMeteo · 2 | 0.399 | 0.406 |

| Giorno | Pesi di partenza | Pesi appresi |
|---|---|---|
| 0 | 0.367 | 0.366 |
| 1 | 0.443 | 0.417 |
| 2 | 0.461 | 0.468 |

(errore medio sulla radice della pioggia del giorno, ultimi giorni tenuti da parte)
