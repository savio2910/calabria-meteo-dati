# Taratura delle previsioni con le stazioni

Aggiornata il 2027-01-02 12:46 UTC · 184 stazioni con dati · periodo 2024-03-01 → 2027-01-02

Errore medio assoluto su tutto il periodo, con previsioni corrette «fuori campione»: le settimane sono divise in 4 turni e ogni turno è corretto con le correzioni calcolate dagli altri.

## Previsione combinata, per variabile

Temperatura, umidità, vento e raffiche come in un paese SENZA stazione (correzioni delle altre stazioni); le altre variabili con la correzione della stazione stessa. Tutte le colonne di una riga sono sulle stesse ore. Vento e raffiche: media degli errori delle stazioni, ognuna conta uguale (gli aeroporti hanno due anni di dati, le altre pochi mesi).

| Variabile | Scadenza | Miglior modello | ICON-2I | Miglior modello tarato | Combinato con i pesi di partenza | Combinato tarato | Ore |
|---|---|---|---|---|---|---|---|
| Temperatura (°C) | giorno 0 | ICON-2I 1.17 | 1.17 | ICON-2I 1.16 | 1.24 | **1.08** | 169703 |
| Temperatura (°C) | giorno 1 | ICON-2I 1.21 | 1.21 | ICON-2I 1.19 | 1.3 | **1.11** | 169510 |
| Temperatura (°C) | giorno 2 | ICON-2I 1.25 | 1.25 | ICON-2I 1.24 | 1.34 | **1.15** | 168921 |
| Umidità (%) | giorno 0 | ICON-2I 8.21 | 8.21 | ICON-2I 8.35 | 7.9 | **7.71** | 59306 |
| Umidità (%) | giorno 1 | ICON-2I 8.49 | 8.49 | ICON-2I 8.61 | 8.42 | **7.97** | 59113 |
| Umidità (%) | giorno 2 | ICON-2I 8.92 | 8.92 | ICON-2I 9.09 | 8.89 | **8.29** | 58574 |
| Pioggia (mm/ora) | giorno 0 | ICON-EU 0.09 | 0.11 | ICON-EU 0.1 | 0.1 | **0.1** | 192664 |
| Pioggia (mm/ora) | giorno 1 | ICON-EU 0.09 | 0.12 | ICON-EU 0.1 | 0.11 | **0.11** | 192664 |
| Pioggia (mm/ora) | giorno 2 | ICON-EU 0.1 | 0.12 | ICON-EU 0.1 | 0.12 | **0.11** | 192664 |
| Vento medio (km/h) | giorno 0 | ICON-2I 5.37 | 5.37 | ICON-2I 4.97 | 5.31 | **4.53** | 67471 |
| Vento medio (km/h) | giorno 1 | ICON-2I 5.45 | 5.45 | ICON-2I 5.08 | 5.46 | **4.6** | 67278 |
| Vento medio (km/h) | giorno 2 | ICON-2I 5.64 | 5.64 | ICON-2I 5.31 | 5.68 | **4.8** | 66711 |
| Raffiche (km/h) | giorno 0 | ICON-2I 7.98 | 7.98 | ICON-2I 7.21 | 8.08 | **6.8** | 24780 |
| Raffiche (km/h) | giorno 1 | ICON-2I 8.12 | 8.12 | ICON-2I 7.35 | 7.95 | **6.97** | 24780 |
| Raffiche (km/h) | giorno 2 | ICON-2I 8.54 | 8.54 | ICON-2I 7.79 | 7.93 | **7.39** | 24713 |
| Direzione del vento (gradi) | giorno 0 | ICON-2I 32.09 | 32.09 | ICON-2I 27.72 | 31.3 | **26.62** | 45512 |
| Direzione del vento (gradi) | giorno 1 | ICON-2I 33.11 | 33.11 | ICON-2I 28.81 | 33.73 | **27.49** | 45323 |
| Direzione del vento (gradi) | giorno 2 | ICON-2I 34.33 | 34.33 | ICON-2I 30.16 | 36.42 | **28.36** | 44880 |
| Pressione (hPa) | giorno 0 | ICON-2I 0.74 | 0.74 | ICON-2I 0.59 | 0.78 | **0.51** | 35742 |
| Pressione (hPa) | giorno 1 | ICON-2I 0.82 | 0.82 | ICON-2I 0.67 | 0.83 | **0.58** | 35549 |
| Pressione (hPa) | giorno 2 | ICON-2I 0.9 | 0.9 | AIFS 0.78 | 0.86 | **0.65** | 35066 |

## Temperatura (°C), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 1.78 | 1.12 | 190163 |
| AIFS | giorno 1 | 1.88 | 1.18 | 190030 |
| AIFS | giorno 2 | 1.88 | 1.2 | 189897 |
| BOLAM | giorno 0 | 3.0 | 1.62 | 96369 |
| BOLAM | giorno 1 | 3.25 | 1.64 | 96404 |
| BOLAM | giorno 2 | 3.46 | 1.64 | 91211 |
| ECMWF IFS | giorno 0 | 1.52 | 1.16 | 231171 |
| ECMWF IFS | giorno 1 | 1.61 | 1.22 | 231171 |
| ECMWF IFS | giorno 2 | 1.66 | 1.26 | 231171 |
| ICON-2I | giorno 0 | 1.17 | 0.95 | 183816 |
| ICON-2I | giorno 1 | 1.2 | 0.99 | 183623 |
| ICON-2I | giorno 2 | 1.24 | 1.04 | 183034 |
| ICON-EU | giorno 0 | 1.32 | 1.07 | 231171 |
| ICON-EU | giorno 1 | 1.33 | 1.09 | 231171 |
| ICON-EU | giorno 2 | 1.38 | 1.14 | 231171 |
| MOLOCH | giorno 0 | 1.84 | 1.24 | 96511 |
| MOLOCH | giorno 1 | 2.14 | 1.27 | 88252 |
| WRF CIMA | giorno 0 | 1.68 | 1.2 | 97331 |
| WRF CIMA | giorno 1 | 1.79 | 1.29 | 98349 |
| WRF CIMA | giorno 2 | 2.1 | 1.49 | 4171 |
| WRF ItaliaMeteo | giorno 0 | 1.44 | 1.14 | 80356 |
| WRF ItaliaMeteo | giorno 1 | 1.56 | 1.27 | 81470 |
| WRF ItaliaMeteo | giorno 2 | 1.59 | 1.32 | 80453 |

## Umidità (%), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 9.8 | 8.28 | 83705 |
| AIFS | giorno 1 | 9.67 | 8.52 | 83572 |
| AIFS | giorno 2 | 9.81 | 8.67 | 83439 |
| BOLAM | giorno 0 | 13.45 | 9.15 | 32289 |
| BOLAM | giorno 1 | 14.13 | 9.39 | 32054 |
| BOLAM | giorno 2 | 14.62 | 9.48 | 30351 |
| ECMWF IFS | giorno 0 | 10.38 | 9.06 | 124643 |
| ECMWF IFS | giorno 1 | 10.73 | 9.29 | 124643 |
| ECMWF IFS | giorno 2 | 11.01 | 9.62 | 124551 |
| ICON-2I | giorno 0 | 8.07 | 7.49 | 75019 |
| ICON-2I | giorno 1 | 8.27 | 7.75 | 74826 |
| ICON-2I | giorno 2 | 8.7 | 8.25 | 74287 |
| ICON-EU | giorno 0 | 9.13 | 8.37 | 122925 |
| ICON-EU | giorno 1 | 9.21 | 8.52 | 122925 |
| ICON-EU | giorno 2 | 9.51 | 8.83 | 122925 |
| MOLOCH | giorno 0 | 10.02 | 8.35 | 32477 |
| MOLOCH | giorno 1 | 10.75 | 9.09 | 29526 |
| WRF ItaliaMeteo | giorno 0 | 10.57 | 9.5 | 25975 |
| WRF ItaliaMeteo | giorno 1 | 11.99 | 10.61 | 26239 |
| WRF ItaliaMeteo | giorno 2 | 12.42 | 11.21 | 25856 |

## Pioggia (mm/ora), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 0.12 | 0.11 | 211408 |
| AIFS | giorno 1 | 0.13 | 0.12 | 211408 |
| AIFS | giorno 2 | 0.13 | 0.12 | 211408 |
| BOLAM | giorno 0 | 0.14 | 0.14 | 134394 |
| BOLAM | giorno 1 | 0.16 | 0.15 | 134515 |
| BOLAM | giorno 2 | 0.14 | 0.14 | 127186 |
| ECMWF IFS | giorno 0 | 0.12 | 0.11 | 211408 |
| ECMWF IFS | giorno 1 | 0.13 | 0.11 | 211408 |
| ECMWF IFS | giorno 2 | 0.14 | 0.12 | 211408 |
| ICON-2I | giorno 0 | 0.11 | 0.11 | 211408 |
| ICON-2I | giorno 1 | 0.12 | 0.12 | 211408 |
| ICON-2I | giorno 2 | 0.12 | 0.12 | 211408 |
| ICON-EU | giorno 0 | 0.09 | 0.1 | 211408 |
| ICON-EU | giorno 1 | 0.1 | 0.1 | 211408 |
| ICON-EU | giorno 2 | 0.1 | 0.1 | 211408 |
| MOLOCH | giorno 0 | 0.15 | 0.14 | 134565 |
| MOLOCH | giorno 1 | 0.15 | 0.15 | 123035 |
| WRF CIMA | giorno 0 | 0.14 | 0.13 | 135651 |
| WRF CIMA | giorno 1 | 0.17 | 0.16 | 137233 |
| WRF CIMA | giorno 2 | 0.14 | 0.13 | 5880 |
| WRF ItaliaMeteo | giorno 0 | 0.09 | 0.09 | 111982 |
| WRF ItaliaMeteo | giorno 1 | 0.1 | 0.11 | 113569 |
| WRF ItaliaMeteo | giorno 2 | 0.11 | 0.12 | 112167 |

## Vento medio (km/h), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 6.01 | 4.79 | 74368 |
| AIFS | giorno 1 | 6.12 | 4.68 | 74234 |
| AIFS | giorno 2 | 6.2 | 4.78 | 74101 |
| BOLAM | giorno 0 | 7.34 | 4.91 | 22754 |
| BOLAM | giorno 1 | 7.28 | 4.91 | 22834 |
| BOLAM | giorno 2 | 7.34 | 5.14 | 21527 |
| ECMWF IFS | giorno 0 | 6.07 | 4.68 | 113879 |
| ECMWF IFS | giorno 1 | 6.2 | 4.77 | 113879 |
| ECMWF IFS | giorno 2 | 6.28 | 4.89 | 113879 |
| ICON-2I | giorno 0 | 5.0 | 3.81 | 67471 |
| ICON-2I | giorno 1 | 5.1 | 3.95 | 67278 |
| ICON-2I | giorno 2 | 5.29 | 4.18 | 66711 |
| ICON-EU | giorno 0 | 5.33 | 4.24 | 113879 |
| ICON-EU | giorno 1 | 5.47 | 4.37 | 113879 |
| ICON-EU | giorno 2 | 5.59 | 4.54 | 113879 |
| MOLOCH | giorno 0 | 6.43 | 4.25 | 22753 |
| MOLOCH | giorno 1 | 6.53 | 4.45 | 20824 |
| WRF CIMA | giorno 0 | 6.5 | 4.57 | 22931 |
| WRF CIMA | giorno 1 | 6.68 | 4.79 | 23210 |
| WRF CIMA | giorno 2 | 6.79 | 4.91 | 980 |
| WRF ItaliaMeteo | giorno 0 | 7.16 | 4.56 | 19184 |
| WRF ItaliaMeteo | giorno 1 | 6.85 | 4.56 | 19446 |
| WRF ItaliaMeteo | giorno 2 | 7.11 | 4.81 | 19225 |

## Raffiche (km/h), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 9.56 | 7.86 | 24780 |
| AIFS | giorno 1 | 9.25 | 7.36 | 24780 |
| AIFS | giorno 2 | 9.26 | 7.44 | 24713 |
| BOLAM | giorno 0 | 12.32 | 8.04 | 12229 |
| BOLAM | giorno 1 | 12.05 | 8.04 | 12223 |
| BOLAM | giorno 2 | 11.96 | 8.3 | 11515 |
| ECMWF IFS | giorno 0 | 9.93 | 6.75 | 24821 |
| ICON-2I | giorno 0 | 7.82 | 5.72 | 24780 |
| ICON-2I | giorno 1 | 7.98 | 5.92 | 24780 |
| ICON-2I | giorno 2 | 8.38 | 6.41 | 24713 |
| ICON-EU | giorno 0 | 10.98 | 6.22 | 24821 |
| ICON-EU | giorno 1 | 10.94 | 6.4 | 24821 |
| ICON-EU | giorno 2 | 11.05 | 6.61 | 24821 |
| MOLOCH | giorno 0 | 10.47 | 7.37 | 12181 |
| MOLOCH | giorno 1 | 10.44 | 7.49 | 11133 |
| WRF CIMA | giorno 0 | 11.57 | 7.47 | 12299 |
| WRF CIMA | giorno 1 | 11.95 | 7.9 | 12431 |
| WRF CIMA | giorno 2 | 12.02 | 7.81 | 523 |
| WRF ItaliaMeteo | giorno 0 | 14.12 | 7.48 | 10265 |
| WRF ItaliaMeteo | giorno 1 | 13.05 | 7.49 | 10395 |
| WRF ItaliaMeteo | giorno 2 | 13.82 | 8.05 | 10282 |

## Direzione del vento (gradi), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 44.41 | 37.45 | 53242 |
| AIFS | giorno 1 | 48.62 | 40.36 | 53141 |
| AIFS | giorno 2 | 49.03 | 40.83 | 53041 |
| BOLAM | giorno 0 | 41.37 | 34.41 | 16743 |
| BOLAM | giorno 1 | 43.74 | 36.65 | 16524 |
| BOLAM | giorno 2 | 45.42 | 38.83 | 15335 |
| ECMWF IFS | giorno 0 | 47.01 | 38.08 | 88199 |
| ECMWF IFS | giorno 1 | 47.89 | 38.91 | 88199 |
| ECMWF IFS | giorno 2 | 48.54 | 39.76 | 88199 |
| ICON-2I | giorno 0 | 32.09 | 27.72 | 45512 |
| ICON-2I | giorno 1 | 33.11 | 28.81 | 45323 |
| ICON-2I | giorno 2 | 34.33 | 30.16 | 44880 |
| ICON-EU | giorno 0 | 39.17 | 31.5 | 87255 |
| ICON-EU | giorno 1 | 40.21 | 32.48 | 87255 |
| ICON-EU | giorno 2 | 41.49 | 33.9 | 87255 |
| MOLOCH | giorno 0 | 36.07 | 31.37 | 16648 |
| MOLOCH | giorno 1 | 37.9 | 33.17 | 15129 |
| WRF CIMA | giorno 0 | 39.97 | 33.94 | 16654 |
| WRF CIMA | giorno 1 | 42.28 | 36.26 | 16766 |
| WRF CIMA | giorno 2 | 44.63 | 37.23 | 713 |
| WRF ItaliaMeteo | giorno 0 | 36.56 | 30.78 | 13861 |
| WRF ItaliaMeteo | giorno 1 | 38.43 | 32.88 | 13906 |
| WRF ItaliaMeteo | giorno 2 | 38.91 | 33.37 | 13605 |

## Pressione (hPa), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 0.89 | 0.66 | 42677 |
| AIFS | giorno 1 | 0.91 | 0.73 | 42547 |
| AIFS | giorno 2 | 0.96 | 0.8 | 42415 |
| ECMWF IFS | giorno 0 | 0.84 | 0.69 | 78243 |
| ECMWF IFS | giorno 1 | 0.88 | 0.75 | 78243 |
| ECMWF IFS | giorno 2 | 0.94 | 0.83 | 78243 |
| ICON-2I | giorno 0 | 0.74 | 0.59 | 35742 |
| ICON-2I | giorno 1 | 0.82 | 0.67 | 35549 |
| ICON-2I | giorno 2 | 0.9 | 0.82 | 35066 |
| ICON-EU | giorno 0 | 0.75 | 0.63 | 76431 |
| ICON-EU | giorno 1 | 0.8 | 0.7 | 76431 |
| ICON-EU | giorno 2 | 0.92 | 0.84 | 76431 |
| WRF CIMA | giorno 0 | 1.26 | 0.83 | 8968 |
| WRF CIMA | giorno 1 | 1.54 | 1.16 | 9047 |
| WRF CIMA | giorno 2 | 1.58 | 1.32 | 385 |
| WRF ItaliaMeteo | giorno 0 | 1.24 | 0.67 | 7375 |
| WRF ItaliaMeteo | giorno 1 | 1.37 | 0.88 | 7454 |
| WRF ItaliaMeteo | giorno 2 | 1.36 | 0.97 | 7366 |

## Temperatura per fascia di quota (giorno 0, °C: prima → dopo la taratura)

| Modello | pianura (< 300 m) | collina (300-800 m) | montagna (> 800 m) |
|---|---|---|---|
| AIFS | 1.64 → 1.22 (88652 h) | 1.78 → 0.97 (53010 h) | 2.24 → 1.09 (34388 h) |
| BOLAM | 3.09 → 1.54 (36946 h) | 3.29 → 1.73 (33168 h) | 1.99 → 1.55 (17596 h) |
| ECMWF IFS | 1.44 → 1.18 (115950 h) | 1.6 → 1.06 (57805 h) | 1.58 → 1.23 (43303 h) |
| ICON-2I | 1.18 → 1.0 (83838 h) | 1.14 → 0.85 (52061 h) | 1.2 → 0.98 (33804 h) |
| ICON-EU | 1.22 → 1.08 (115950 h) | 1.41 → 0.99 (57805 h) | 1.43 → 1.14 (43303 h) |
| MOLOCH | 1.84 → 1.29 (36853 h) | 1.94 → 1.22 (33183 h) | 1.51 → 1.17 (17577 h) |
| WRF CIMA | 1.77 → 1.29 (37156 h) | 1.73 → 1.11 (33417 h) | 1.47 → 1.12 (17717 h) |
| WRF ItaliaMeteo | 1.44 → 1.23 (31056 h) | 1.45 → 1.06 (27935 h) | 1.36 → 1.08 (14817 h) |

## Gradiente termico verticale appreso (°C ogni 100 m, notte / giorno)

1: 0.68 / 0.78, 2: 0.68 / 0.74, 3: 0.68 / 0.66, 4: 0.66 / 0.58, 5: 0.66 / 0.63, 6: 0.65 / 0.54, 7: 0.69 / 0.55, 8: 0.71 / 0.56, 9: 0.72 / 0.67, 10: 0.69 / 0.70, 11: 0.68 / 0.73, 12: 0.67 / 0.77

## Controllo delle stazioni

- Barometri starati (più di 3 hPa dai modelli; pressione non usata in quei giorni): Arasi' 55 giorni, Fitterizzi Meteo 55 giorni, Oriolo 53 giorni, Paola 55 giorni, Reggio Calabria 55 giorni, S.Sosti 51 giorni, Sellia Superiore 51 giorni, Monte Scuro 310 giorni
- Vento medio trasmesso diviso per 3,6 e quindi corretto (raffiche e direzione sono giuste), 12 stazioni su 12 dell'elenco: Belvedere Marittimo, Botte Donato, Cecita, Chiaravalle, Crotone Molo Giunti, Fitterizzi Meteo, Lamezia, Nocelle-Arvo, Oriolo, Paola, Punta Stilo, Roseto Capo Spulico
- Anemometri bloccati a zero (ghiaccio o guasto; vento e raffiche non usati in quelle ore): Allai 14 ore, Belvedere Marittimo 6 ore, Botte Donato 237 ore, Serralta di San Vito 991 ore
- Temperature impossibili (oltre 12 °C dai modelli; non usate): Scilla - Tagli 1 ore, Decollatura (amatoriale clb249) 1 ore
- Igrometri rotti (non arrivano mai all'aria satura; umidità non usata in quelle ore, ancora rotti: Altilia, Serralta di San Vito): Altilia 1300 ore, Serralta di San Vito 991 ore

## Stazioni amatoriali (MeteoNetwork): misure non ammesse

Confronto con i modelli: scarto medio, riscaldamento diurno anomalo (schermo solare), pluviometro che non registra nei giorni piovosi; senza abbastanza ore la misura resta in prova. Il vento amatoriale non si usa mai.

- Simeri Crichi (amatoriale clb248): temperatura
- Decollatura (amatoriale clb249): umidita
- Bisignano (amatoriale clb345): temperatura
- Oppido Mamertina (amatoriale clb432): pioggia

In prova (meno di 48 ore di confronto, non ancora usate): Cosenza (amatoriale clb235) (temperatura, umidita)

## Correzioni attive (stazione × modello)

- Temperatura: 1001
- Umidità: 387
- Pioggia: 1341
- Vento medio: 231
- Raffiche: 116
- Direzione del vento: 231
- Pressione: 89

## Pesi dei modelli appresi

- Temperatura, giorno 0: ICON-2I 36%, ICON-EU 23%, WRF ItaliaMeteo 12%, ECMWF IFS 11%, WRF CIMA 8%, MOLOCH 6%, AIFS 3%, BOLAM 0%
- Temperatura, giorno 1: ICON-2I 37%, ICON-EU 26%, ECMWF IFS 11%, WRF ItaliaMeteo 8%, MOLOCH 7%, WRF CIMA 7%, AIFS 3%, BOLAM 1%
- Temperatura, giorno 2: ICON-2I 40%, ICON-EU 28%, ECMWF IFS 13%, WRF ItaliaMeteo 9%, WRF CIMA 6%, AIFS 4%, BOLAM 1%
- Umidità, giorno 0: ICON-2I 26%, ICON-EU 21%, MOLOCH 16%, AIFS 14%, ECMWF IFS 9%, WRF ItaliaMeteo 8%, BOLAM 5%
- Umidità, giorno 1: ICON-2I 27%, ICON-EU 25%, AIFS 15%, MOLOCH 11%, ECMWF IFS 10%, BOLAM 6%, WRF ItaliaMeteo 5%
- Umidità, giorno 2: ICON-EU 32%, ICON-2I 25%, AIFS 20%, ECMWF IFS 12%, BOLAM 6%, WRF ItaliaMeteo 6%
- Pioggia, giorno 0: AIFS 15%, ECMWF IFS 14%, WRF ItaliaMeteo 14%, BOLAM 13%, WRF CIMA 11%, ICON-EU 11%, ICON-2I 11%, MOLOCH 10%
- Pioggia, giorno 1: AIFS 17%, ECMWF IFS 15%, ICON-EU 13%, WRF ItaliaMeteo 12%, BOLAM 12%, MOLOCH 11%, ICON-2I 11%, WRF CIMA 9%
- Pioggia, giorno 2: AIFS 20%, ICON-EU 17%, ECMWF IFS 17%, BOLAM 16%, WRF ItaliaMeteo 15%, ICON-2I 15%
- Vento medio, giorno 0: ICON-2I 31%, MOLOCH 21%, ICON-EU 15%, WRF ItaliaMeteo 13%, AIFS 7%, WRF CIMA 6%, ECMWF IFS 5%, BOLAM 3%
- Vento medio, giorno 1: ICON-2I 30%, MOLOCH 17%, WRF ItaliaMeteo 15%, ICON-EU 14%, AIFS 12%, WRF CIMA 5%, ECMWF IFS 4%, BOLAM 3%
- Vento medio, giorno 2: ICON-2I 28%, AIFS 21%, WRF ItaliaMeteo 20%, ICON-EU 18%, ECMWF IFS 6%, BOLAM 4%, WRF CIMA 3%
- Raffiche, giorno 0: ICON-2I 43%, WRF CIMA 16%, WRF ItaliaMeteo 13%, MOLOCH 12%, ECMWF IFS 6%, ICON-EU 5%, AIFS 4%, BOLAM 3%
- Raffiche, giorno 1: ICON-2I 45%, WRF ItaliaMeteo 15%, WRF CIMA 13%, MOLOCH 12%, AIFS 6%, ICON-EU 6%, BOLAM 3%
- Raffiche, giorno 2: ICON-2I 46%, WRF ItaliaMeteo 16%, WRF CIMA 15%, AIFS 11%, ICON-EU 8%, BOLAM 4%
- Direzione del vento, giorno 0: ICON-2I 16%, ICON-EU 14%, MOLOCH 12%, WRF ItaliaMeteo 12%, ECMWF IFS 12%, AIFS 12%, WRF CIMA 11%, BOLAM 11%
- Direzione del vento, giorno 1: ICON-2I 16%, ICON-EU 15%, MOLOCH 12%, WRF ItaliaMeteo 12%, ECMWF IFS 12%, WRF CIMA 11%, BOLAM 11%, AIFS 11%
- Direzione del vento, giorno 2: ICON-2I 18%, ICON-EU 18%, ECMWF IFS 14%, WRF ItaliaMeteo 14%, AIFS 13%, BOLAM 12%, WRF CIMA 11%
- Pressione, giorno 0: ICON-2I 35%, ICON-EU 29%, ECMWF IFS 19%, AIFS 11%, WRF ItaliaMeteo 5%, WRF CIMA 1%
- Pressione, giorno 1: ICON-EU 31%, ICON-2I 30%, ECMWF IFS 21%, AIFS 15%, WRF ItaliaMeteo 3%, WRF CIMA 0%
- Pressione, giorno 2: AIFS 26%, ICON-EU 26%, ECMWF IFS 25%, ICON-2I 19%, WRF ItaliaMeteo 3%, WRF CIMA 0%

## Validazione spaziale: quanto è precisa la previsione ovunque

Previsione del giorno prima, 2026-11-04 - 2027-01-02. Ogni stazione nascosta e prevista con le altre, come un paese senza stazione (la pioggia con la correzione del pluviometro, stimata in altre settimane); ognuna conta uguale. Tra parentesi ICON-2I così com'esce nelle stesse ore, poi il numero di stazioni.

| Variabile | Errore | Incertezza | Stazione migliore e peggiore | Meglio di ICON-2I | Parte fissa dell'errore |
|---|---|---|---|---|---|
| Temperatura (°C) | **1.05** (1.21) · 100 | ± 0.03 | 0.55 e 2.47 | 81 su 100 | 26% |
| Minima (°C) | **1.08** (1.36) · 100 | ± 0.05 | 0.51 e 2.74 | 72 su 100 | 44% |
| Massima (°C) | **0.99** (1.24) · 100 | ± 0.04 | 0.44 e 3.07 | 71 su 100 | 47% |
| Umidità (punti) | **7.76** (8.86) · 28 | ± 0.40 | 5.29 e 16.50 | 27 su 28 | 12% |
| Vento (km/h) | **4.45** (5.63) · 26 | ± 0.30 | 2.59 e 10.20 | 24 su 26 | 22% |
| Raffiche (km/h) | **7.20** (8.16) · 14 | ± 0.57 | 5.35 e 12.39 | 11 su 14 | 25% |
| Pioggia del giorno (mm) | **1.23** (1.57) · 140 · giorni azzeccati 56% (48%) | ± 0.05 | 0.23 e 3.48 | 117 su 140 | — |

| Tipo di luogo | Temperatura (°C) | Minima (°C) | Massima (°C) | Umidità (punti) | Vento (km/h) | Raffiche (km/h) | Pioggia del giorno (mm) |
|---|---|---|---|---|---|---|---|
| sulla costa (41 comuni) | **1.01** (1.18) · 17 | **1.13** (1.31) · 17 | **0.83** (0.90) · 17 | **6.50** (7.60) · 3 | **4.24** (5.14) · 7 | **6.75** (7.58) · 7 | **1.19** (1.32) · 21 · giorni azzeccati 53% (49%) |
| in valli e conche (51 comuni) | **1.16** (1.31) · 14 | **1.23** (1.47) · 14 | **1.03** (1.35) · 14 | **7.01** (8.27) · 5 | — | — | **1.57** (1.89) · 22 · giorni azzeccati 59% (48%) |
| sui versanti (106 comuni) | **1.13** (1.34) · 15 | **1.13** (1.48) · 15 | **1.04** (1.35) · 15 | — | — | — | **1.25** (1.70) · 23 · giorni azzeccati 56% (51%) |
| su colli e crinali (135 comuni) | **0.90** (1.05) · 27 | **0.85** (1.06) · 27 | **1.07** (1.27) · 27 | **7.32** (8.35) · 11 | **4.34** (5.71) · 12 | — | **1.19** (1.56) · 38 · giorni azzeccati 58% (46%) |
| tra rilievi dolci (71 comuni) | **1.10** (1.27) · 27 | **1.17** (1.56) · 27 | **0.95** (1.31) · 27 | **8.38** (9.84) · 7 | **3.01** (4.05) · 3 | **5.95** (7.26) · 3 | **1.09** (1.44) · 36 · giorni azzeccati 52% (46%) |

| Zona di allerta | Temperatura (°C) | Minima (°C) | Massima (°C) | Umidità (punti) | Vento (km/h) | Raffiche (km/h) | Pioggia del giorno (mm) |
|---|---|---|---|---|---|---|---|
| Versante Tirrenico Settentrionale (48 comuni) | **1.13** (1.22) · 6 | **0.95** (1.12) · 6 | **1.31** (1.41) · 6 | — | — | — | **2.21** (2.13) · 10 · giorni azzeccati 72% (53%) |
| Versante Tirrenico Centro-settentrionale (61 comuni) | **1.08** (1.35) · 16 | **1.04** (1.60) · 16 | **1.08** (1.38) · 16 | **9.66** (10.39) · 7 | **5.12** (5.81) · 6 | **8.48** (8.82) · 3 | **1.77** (2.43) · 15 · giorni azzeccati 63% (60%) |
| Versante Tirrenico Centro-meridionale (65 comuni) | **1.03** (1.10) · 12 | **0.98** (1.21) · 12 | **0.88** (0.99) · 12 | — | — | — | **1.02** (1.66) · 17 · giorni azzeccati 53% (51%) |
| Versante Tirrenico Meridionale (46 comuni) | **1.08** (1.24) · 15 | **1.12** (1.42) · 15 | **0.99** (1.20) · 15 | **7.05** (8.34) · 4 | **4.62** (5.93) · 4 | — | **1.49** (1.69) · 29 · giorni azzeccati 57% (54%) |
| Versante Jonico Settentrionale (29 comuni) | **1.21** (1.32) · 10 | **1.25** (1.37) · 10 | **1.12** (1.39) · 10 | **7.40** (9.03) · 3 | **5.07** (6.43) · 3 | **6.54** (8.05) · 3 | **1.06** (1.21) · 14 · giorni azzeccati 51% (51%) |
| Versante Jonico Centro-settentrionale (33 comuni) | **0.96** (1.12) · 7 | **1.04** (1.11) · 7 | **0.74** (0.99) · 7 | — | **4.23** (5.61) · 3 | — | **0.92** (1.17) · 12 · giorni azzeccati 43% (39%) |
| Versante Jonico Centro-meridionale (62 comuni) | **0.96** (1.19) · 14 | **1.09** (1.40) · 14 | **0.98** (1.47) · 14 | **7.08** (8.28) · 5 | **3.18** (4.28) · 3 | — | **0.55** (1.00) · 20 · giorni azzeccati 47% (33%) |
| Versante Jonico Meridionale (60 comuni) | **0.98** (1.13) · 20 | **1.10** (1.32) · 20 | **0.90** (1.11) · 20 | **6.93** (7.68) · 3 | **4.39** (5.96) · 3 | — | **1.16** (1.46) · 23 · giorni azzeccati 53% (33%) |

| Quota | Temperatura (°C) | Minima (°C) | Massima (°C) | Umidità (punti) | Vento (km/h) | Raffiche (km/h) | Pioggia del giorno (mm) |
|---|---|---|---|---|---|---|---|
| fino a 200 m | **1.07** (1.26) · 32 | **1.18** (1.49) · 32 | **0.88** (1.15) · 32 | **7.68** (9.07) · 8 | **3.96** (4.82) · 9 | **6.63** (7.54) · 9 | **1.15** (1.32) · 44 · giorni azzeccati 52% (48%) |
| 200-500 m | **1.09** (1.22) · 25 | **1.05** (1.20) · 25 | **1.07** (1.32) · 25 | **7.70** (9.00) · 7 | **4.40** (4.90) · 4 | — | **1.19** (1.52) · 40 · giorni azzeccati 54% (49%) |
| 500-800 m | **0.96** (1.12) · 23 | **0.95** (1.17) · 23 | **0.98** (1.28) · 23 | **7.11** (8.04) · 8 | **4.15** (5.43) · 8 | — | **1.23** (1.68) · 33 · giorni azzeccati 59% (50%) |
| oltre 800 m | **1.05** (1.23) · 20 | **1.11** (1.56) · 20 | **1.04** (1.23) · 20 | **9.01** (9.62) · 5 | **5.88** (7.97) · 5 | **10.13** (10.99) · 3 | **1.47** (1.96) · 23 · giorni azzeccati 58% (44%) |

| Parte del giorno | Temperatura | Umidità | Vento | Raffiche |
|---|---|---|---|---|
| notte (0-6) | **1.10** (1.31) | **8.07** (8.99) | **4.60** (5.79) | **6.95** (7.82) |
| mattina (6-12) | **1.09** (1.27) | **8.28** (9.36) | **4.40** (5.57) | **7.38** (8.23) |
| pomeriggio (12-18) | **0.98** (1.07) | **7.17** (8.44) | **4.34** (5.51) | **7.42** (8.76) |
| sera (18-24) | **1.01** (1.20) | **7.50** (8.62) | **4.49** (5.64) | **7.05** (7.84) |

| Stazioni usate nelle correzioni | Temperatura | Minima | Massima | Umidità | Vento | Raffiche |
|---|---|---|---|---|---|---|
| con la stazione nel luogo | 0.80 (-0.249 ± 0.029) | 0.76 (-0.317 ± 0.036) | 0.69 (-0.292 ± 0.038) | 6.57 (-1.189 ± 0.212) | 3.34 (-1.118 ± 0.219) | 5.50 (-1.698 ± 0.501) |
| **senza, come sopra** | 1.05 (+0.000 ± 0.000) | 1.08 (+0.000 ± 0.000) | 0.99 (+0.000 ± 0.000) | 7.76 (+0.000 ± 0.000) | 4.45 (+0.000 ± 0.000) | 7.20 (+0.000 ± 0.000) |
| e nessuna entro 10 km | 1.05 (+0.004 ± 0.005) | 1.08 (+0.003 ± 0.007) | 0.99 (+0.008 ± 0.007) | 7.76 (+0.002 ± 0.036) | — | — |
| e nessuna entro 25 km | 1.05 (+0.010 ± 0.006) | 1.09 (+0.009 ± 0.009) | 0.99 (+0.008 ± 0.008) | 7.81 (+0.055 ± 0.060) | — | — |
| e nessuna nella stessa zona di allerta | 1.06 (+0.015 ± 0.007) | 1.10 (+0.018 ± 0.009) | 1.00 (+0.010 ± 0.009) | 7.80 (+0.038 ± 0.074) | — | — |

Temperatura, parte fissa dell'errore in due posti vicini (0 niente in comune, 1 uguale): 0-10 km -0.19 ± 0.11 (82 coppie); 10-25 km -0.12 ± 0.05 (411 coppie)

Minima, parte fissa dell'errore in due posti vicini (0 niente in comune, 1 uguale): 0-10 km -0.07 ± 0.11 (82 coppie); 10-25 km -0.08 ± 0.05 (411 coppie)

Massima, parte fissa dell'errore in due posti vicini (0 niente in comune, 1 uguale): 0-10 km -0.13 ± 0.11 (82 coppie); 10-25 km -0.10 ± 0.05 (411 coppie)

Umidità, parte fissa dell'errore in due posti vicini (0 niente in comune, 1 uguale): 0-10 km +0.12 ± 0.32 (10 coppie); 10-25 km -0.25 ± 0.18 (31 coppie)

Vento, parte fissa dell'errore in due posti vicini (0 niente in comune, 1 uguale): 10-25 km +0.06 ± 0.22 (21 coppie)

| Strumento | Stazioni | Distanza dai 404 comuni (mediana) | Comuni entro 5, 10, 25 km | Il comune più lontano |
|---|---|---|---|---|
| Termometro | 129 | 4.8 km | 212, 360, 404 | Savelli, 21.4 km |
| Igrometro | 59 | 9.1 km | 96, 225, 390 | Roccella Ionica, 31.7 km |
| Anemometro | 32 | 12.1 km | 55, 161, 339 | Sant'Ilario dello Ionio, 40.6 km |
| Anemometro con le raffiche | 15 | 19.3 km | 18, 72, 278 | Bovalino, 47.0 km |
| Pluviometro | 170 | 3.7 km | 270, 392, 404 | Santa Maria del Cedro, 13.1 km |

Stazioni da controllare, con uno scarto fisso che non somiglia a quello di nessun'altra (positivo: la previsione è più alta della misura): Castrovillari (391 m) temperatura -2.2 °C, Joppolo (23 m) temperatura +2.4 °C

## Valori giornalieri con l'archivio ARPACAL (2024-03-01 → 2026-11-28)

Dati: Centro Funzionale Multirischi ARPACAL (serie giornaliere validate).

Minima e massima dell'app, prova indipendente: errore medio e scarto medio (vero meno previsto), °C.

| | Scadenza | Paese senza stazione | Con la stazione nel luogo | Giornate |
|---|---|---|---|---|
| minima | giorno 0 | **0.96** (-0.09) | **0.71** (+0.11) | 2299 |
| minima | giorno 1 | **0.99** (-0.03) | **0.75** (+0.17) | 2299 |
| minima | giorno 2 | **1.04** (-0.03) | **0.81** (+0.17) | 2299 |
| massima | giorno 0 | **0.99** (+0.07) | **0.72** (+0.16) | 2299 |
| massima | giorno 1 | **1.02** (+0.11) | **0.76** (+0.19) | 2299 |
| massima | giorno 2 | **1.05** (+0.24) | **0.81** (+0.32) | 2299 |

Pioggia del giorno, errore medio (mm; prima di togliere la pioviggine finta della media):

| Scadenza | Miglior modello | ICON-2I | Modelli insieme, con i pesi delle ore | Giorni-stazione |
|---|---|---|---|---|
| giorno 0 | ICON-EU 5.89 | None | **5.21** | 37497 |
| giorno 1 | ICON-EU 6.07 | None | **5.41** | 37493 |
| giorno 2 | ECMWF IFS 6.28 | None | **5.59** | 37490 |

## Probabilità di pioggia tarata con i pluviometri

- **Ore (≥ 0,2 mm)**: 68919 casi, 4421 con pioggia · attiva · Brier sugli ultimi giorni 0.0371 → 0.0339
  - con gli otto modelli insieme agli scenari: Brier 0.0391 → 0.0371 (+5.2% di errore in meno) su 3 periodi previsti in avanti · in uso (dal 2026-12-06: 0.0480 → 0.0472; dal 2026-12-12: 0.0191 → 0.0171; dal 2026-12-19: 0.0723 → 0.0686)
  - da 140 pluviometri, coi soli modelli: Brier 0.0371 → 0.0363 · in uso (dal 2026-12-06: 0.0472 → 0.0466; dal 2026-12-12: 0.0171 → 0.0166; dal 2026-12-19: 0.0686 → 0.0668)
  - ore bagnate (probabilità da 29% in su, in uso), ETS prima → adesso (senza pluviometro): oggi 0.364 → 0.391 (0.390), errore sul giorno 0.83 → 0.83 mm; domani 0.343 → 0.357 (0.352), errore sul giorno 0.99 → 0.99 mm; dopodomani 0.307 → 0.315 (0.312), errore sul giorno 0.93 → 0.93 mm
- **Giorni (≥ 1 mm)**: 2447 casi, 629 con pioggia · attiva · Brier sugli ultimi giorni 0.0618 → 0.0499
  - con gli otto modelli insieme agli scenari: Brier 0.0715 → 0.0644 (+9.9% di errore in meno) su 3 periodi previsti in avanti · in uso (dal 2026-12-05: 0.0846 → 0.0887; dal 2026-12-11: 0.1011 → 0.0773; dal 2026-12-17: 0.0307 → 0.0268)
- **Prossime 12 ore (almeno un'ora ≥ 0,2 mm)**, dalle probabilità delle singole ore: 2660 finestre, 579 con pioggia · Brier 0.0847 (migliore ricostruzione dai soli scenari) → 0.0730 · in uso (dal 2026-12-05: 0.1095 → 0.0969; dal 2026-12-11: 0.0694 → 0.0496; dal 2026-12-17: 0.0817 → 0.0808)

## Quanta pioggia e pioggia forte (in uso)

10206 giornate-stazione con pioggia prevista, 50 giorni, ogni settimana prevista con le altre.

- Forchetta: il valore alto è superato 11.9 volte su 100 (deve essere 10)
- Almeno 20 mm nel giorno (432 casi): bravura +0.264 · previsto → avvenuto 1% → 1% (8674), 7% → 8% (502), 14% → 17% (454), 26% → 33% (309), 41% → 37% (153), 65% → 70% (114)
- Almeno 15 mm in 3 ore (282 casi): bravura +0.149 · previsto → avvenuto 1% → 1% (8883), 7% → 7% (528), 14% → 16% (438), 26% → 20% (250), 42% → 32% (65), 64% → 67% (42)
- Corsa di 0 giorni prima: pioggia forte segnalata (dal 20%) 80 volte su 144, a vuoto 83; la media dei modelli 28 su 144, a vuoto 11
- Corsa di 1 giorni prima: pioggia forte segnalata (dal 20%) 78 volte su 144, a vuoto 153; la media dei modelli 35 su 144, a vuoto 15
- Corsa di 2 giorni prima: pioggia forte segnalata (dal 20%) 81 volte su 144, a vuoto 101; la media dei modelli 27 su 144, a vuoto 16
- Parte del giorno col rovescio più forte: giusta 66 volte su 100 (1737 giornate)

## Machine learning (livello 2)

| Variabile | Giorni rete DPC | Errore combinato | Con ML | Miglioramento | Attivo | Più importanti |
|---|---|---|---|---|---|---|
| Temperatura | 59 | 0.947 | 0.944 | 0.3% | no | anno_sin, quota, lon |
| Umidità | 56 | 7.194 | 7.802 | -8.5% | no | quota, anno_sin, anno_cos |
| Vento medio | 59 | 2.845 | 2.833 | 0.4% | no | comb_raffica, quota, anno_sin |
| Raffiche | 59 | 6.351 | 6.307 | 0.7% | no | scarto_ICON-EU, comb_raffica, scarto_AIFS |
| Pioggia oraria | 59 | 0.098 | 0.112 | -14.7% | no | anno_sin, ora_cos, ora_sin |

(verifica sugli ultimi giorni e su stazioni tenute fuori dall'allenamento; si accende con almeno 60 giorni della rete DPC e 3% di errore in meno)

## Rischio temporali verificato con i fulmini e il radar

- Temporale vero da: fulmini dal satellite 336.570 ore-zona, radar (dove mancano i fulmini) 704 ore-zona
- **Ora per ora**: 337274 casi, 10862 temporali veri, 227 giorni · Brier tarata 0.0195, metodo attuale 0.0218, frequenza media 0.0215 · attivo
- **Giorno per giorno**: 14050 casi, 2951 temporali veri, 224 giorni · Brier tarata 0.0712, metodo attuale 0.1432, frequenza media 0.1307 · attivo
- **Ora per ora, con le zone vicine e le ore accanto**: 337274 casi, 10862 temporali veri, 227 giorni · Brier in avanti su 5 periodi: 0.0368 (solo la zona) → 0.0308 (+16% di errore in meno; per periodo +9%, +22%, +23%, +7%, +9%) · attivo
- **Giorno per giorno, con le zone vicine**: 14050 casi, 2951 temporali veri, 224 giorni · Brier in avanti su 5 periodi: 0.1182 (solo la zona) → 0.0878 (+26% di errore in meno; per periodo +28%, +39%, +23%, +6%, +11%) · attivo
- **1 ora dopo i fulmini osservati**: 333188 casi, 10792 temporali veri, 227 giorni · Brier in avanti su 5 periodi: 0.0310 (zone vicine) → 0.0216 (+30% di errore in meno; per periodo +34%, +28%, +34%, +22%, +15%) · attivo
- **2 ore dopo i fulmini osservati**: 332553 casi, 10737 temporali veri, 227 giorni · Brier in avanti su 5 periodi: 0.0309 (zone vicine) → 0.0279 (+10% di errore in meno; per periodo +14%, +7%, +11%, +5%, -1%) · attivo
- **3 ore dopo i fulmini osservati**: 332233 casi, 10688 temporali veri, 227 giorni · Brier in avanti su 5 periodi: 0.0308 (zone vicine) → 0.0297 (+3% di errore in meno; per periodo +7%, -2%, +5%, +0%, +5%) · attivo

## Mare tarato con le boe

- Fonte delle misure: E.U. Copernicus Marine Service Information
- Nessuna boa con misure e previsioni da confrontare (il motivo è nel registro del lavoro notturno, alle righe «Boe:»)

## Minime nelle notti serene e calme (valli, conche, crinali)

- Casi: 88866 giorni-stazione (100 stazioni), 28973 notti serene e calme
- Verifica dal 2026-04-15 (22223 casi): errore medio della minima 1.04 → 1.04 °C; nelle 7634 notti serene e calme 1.08 → 1.10 °C
- Notti serene e calme, scarto della minima rispetto alla media della stazione: < -100 m -0.2 °C, -100/-50 -0.3 °C, -50/0 +0.3 °C, 0/+50 +0.3 °C, > +50 m +0.6 °C
- Non attiva (servono almeno 400 casi, 80 notti serene e un miglioramento verificato)

## Inversioni notturne (valli, conche e crinali)

Nel luogo (stazione entro 3 km e 150 m): **attiva** · paesi senza stazione: **attiva (forma del terreno)** · 105 stazioni · gamma comune -0.195 °C per unità di indice

gamma e R medio secondo la forma del terreno: 14 caratteri del rilievo, 100 stazioni, restrizione 1000

Paesi senza stazione (ogni stazione stimata dalle altre), errore notturno senza → retta → terreno: fino al 2027-01-02 0.928 → 0.923 → 0.893; fino al 2026-12-23 1.037 → 1.029 → 1.013; fino al 2026-12-13 0.934 → 0.927 → 0.901 (media 0.9663 → 0.9597 → 0.9357 °C; stazioni migliorate/peggiorate: retta 94/63, terreno 116/55)

Notte serena riconosciuta anche dalla **nuvolosità prevista**: errore notturno nel luogo, escursione → con le nuvole: fino al 2027-01-02 0.835 → 0.822; fino al 2026-12-22 0.962 → 0.962; fino al 2026-12-13 0.874 → 0.854 (media 0.89 → 0.879 °C)

- Nel luogo, verifica dal 2026-12-23: errore notturno 0.928 → 0.822 °C (46011 ore); notti calme e serene 1.31 → 0.961 °C (5402 ore); stazioni migliorate 75, peggiorate 7

## Misure di adesso nelle ore seguenti (quanto dura lo scarto)

Errore medio nelle 24 ore dopo la misura, sui giorni di verifica (stazione nel luogo):

| Variabile | Senza misure | Regola di prima (6 ore) | Curva imparata | Attiva | Quota dopo 3 / 6 / 12 / 24 ore |
|---|---|---|---|---|---|
| temperatura | 0.714 | 0.693 | **0.684** | sì | 0.48 / 0.28 / 0.15 / 0.25 |
| umidita | 6.021 | 5.801 | **5.782** | no | 0.54 / 0.35 / 0.23 / 0.28 |

Verifica dal temperatura 2026-12-24 (107 stazioni), umidita 2026-12-24 (34 stazioni)

Domani, visto la sera (dalle 18 alle 23, 106 stazioni, 7596 giornate, ogni settimana con la curva delle altre): minima 0.846 → **0.783** °C, migliora in 4 turni su 4; massima 0.773 → **0.766** °C, migliora in 3 turni su 4

## Föhn nei paesi sottovento (in uso)

150 stazioni come paesi senza stazione (128 a volte sottovento), 519 giorni di cui 70 con almeno 35 km/h a 850 hPa. Riscaldamento pieno 0.57 °C, il doppio da 55 km/h; migliora in 3 turni su 4. Errore senza → con (°C):

| Scadenza | Tutte le ore | Ore di föhn | Previsto troppo freddo di | Massima, giorni di föhn | Minima, giorni di föhn | Massima, tutti | Minima, tutti |
|---|---|---|---|---|---|---|---|
| oggi | 1.06 → **1.05** | 1.20 → **1.14** | 0.48 → **-0.14** | 1.00 → **0.96** | 1.19 → **1.15** | 0.96 → **0.95** | 1.11 → **1.11** |
| domani | 1.09 → **1.08** | 1.26 → **1.16** | 0.58 → **-0.04** | 1.07 → **1.02** | 1.21 → **1.16** | 0.98 → **0.98** | 1.14 → **1.14** |
| dopodomani | 1.13 → **1.12** | 1.28 → **1.17** | 0.65 → **0.03** | 1.09 → **1.00** | 1.26 → **1.16** | 1.02 → **1.01** | 1.18 → **1.18** |

## Come sbaglia ogni luogo secondo il tempo che fa

Errore medio senza → con (ogni settimana con i coefficienti imparati sulle altre); nei paesi senza stazione con quelli delle altre stazioni:

| Variabile | Dove | Oggi | Domani | Dopodomani | Turni migliorati | Stazioni (migliorano, peggiorano) | In uso |
|---|---|---|---|---|---|---|---|
| Temperatura (°C) | stazione nel luogo | 0.822 → **0.752** | 0.859 → **0.796** | 0.906 → **0.852** | 4 su 4 | 100 (91, 4) | sì |
| Temperatura (°C) | senza stazione | 1.039 → **1.015** | 1.067 → **1.045** | 1.109 → **1.092** | 4 su 4 | 100 (62, 21) | sì |
| Umidità (punti) | stazione nel luogo | 7.050 → **6.318** | 7.368 → **6.664** | 7.704 → **7.005** | 4 su 4 | 28 (22, 1) | sì |
| Umidità (punti) | senza stazione | 7.819 → **7.504** | 8.107 → **7.806** | 8.426 → **8.147** | 3 su 4 | 28 (16, 6) | sì |
| Vento (km/h) | stazione nel luogo | 3.365 → **3.232** | 3.446 → **3.325** | 3.623 → **3.487** | 3 su 4 | 26 (16, 5) | sì |
| Vento (km/h) | senza stazione | 4.338 → **4.341** | 4.417 → **4.417** | 4.640 → **4.634** | 2 su 4 | 26 (9, 8) | no |

Periodo 2026-11-04 - 2027-01-02

## Minima e massima del giorno dalle ore (in uso)

104 stazioni come paesi senza stazione, 6588 giornate; ogni giorno con lo scarto tipico imparato solo dai giorni prima. Errore medio: l'ora più fredda (calda) della previsione → con lo scarto tipico.

| | Scadenza | Scarto tipico (°C) | Senza stazione (°C) | Con la stazione nel luogo (°C) | Turni migliorati |
|---|---|---|---|---|---|
| minima | oggi | -0.62 | 1.19 → **1.10** | 0.81 → **0.74** | 4 su 4 |
| minima | domani | -0.66 | 1.22 → **1.13** | 0.85 → **0.78** | 4 su 4 |
| minima | dopodomani | -0.70 | 1.27 → **1.17** | 0.92 → **0.84** | 4 su 4 |
| massima | oggi | +0.64 | 1.06 → **0.93** | 0.87 → **0.67** | 4 su 4 |
| massima | domani | +0.66 | 1.10 → **0.97** | 0.91 → **0.72** | 4 su 4 |
| massima | dopodomani | +0.66 | 1.14 → **1.01** | 0.97 → **0.77** | 4 su 4 |

## Misure in tempo reale nei paesi senza una stazione

Errore medio nelle ore dopo la misura, senza → con lo scarto stimato dalle stazioni della regione (settimane e stazioni tenute da parte):

| Variabile | Adesso | +1 ora | +2 ore | +3 ore | +6 ore | Quando lo scarto è grande | Attiva |
|---|---|---|---|---|---|---|---|
| temperatura | 1.01 → **0.93** | 1.01 → **0.95** | 1.01 → **0.98** | 1.01 → **0.99** | 1.01 → **1.01** | da 1 in su (6% delle ore): 1.49 → **0.98** | sì |
| umidita | 7.50 → **7.07** | 7.51 → **7.19** | 7.51 → **7.30** | 7.51 → **7.37** | 7.52 → **7.49** | da 8 in su (5% delle ore): 11.10 → **8.45** | sì |

Periodo 2026-11-04 - 2027-01-02, temperatura 105 stazioni (98 migliorano, 4 peggiorano), umidita 33 stazioni (28 migliorano, 3 peggiorano)

## Vento e raffiche nei luoghi senza anemometro (in uso)

Ogni stazione prevista senza di lei e senza la sua settimana, 2026-09-04 → 2027-01-02. «Prima»: media delle correzioni delle altre stazioni; «adesso»: vento secondo l'esposizione del luogo, raffiche con tutti i modelli e la curva delle raffiche forti (meteo/vento_luogo.py). Errore: di tutte le ore e, tra parentesi, media delle stazioni (ognuna conta uguale). Riconosciute = ETS (1 perfetto, 0 a caso); frequenza = ore previste / ore misurate.


### Vento medio

| Scadenza | Metodo | Errore (km/h) | ≥ 25 km/h: frequenza, riconosciute | ≥ 35 km/h: frequenza, riconosciute | ≥ 50 km/h: frequenza, riconosciute |
|---|---|---|---|---|---|
| giorno 0 | ICON-2I da solo | 5.52 (5.55) | 0.66, 0.269 | 0.39, 0.141 | 0.15, 0.033 |
| giorno 0 | ICON-2I corretto (viaggio) | 4.79 (4.82) | 0.82, 0.387 | 0.74, 0.295 | 0.58, 0.184 |
| giorno 0 | prima | 5.24 (5.28) | 0.79, 0.319 | 0.56, 0.227 | 0.22, 0.093 |
| giorno 0 | **adesso** | 4.34 (4.38) | 0.77, 0.416 | 0.63, 0.339 | 0.36, 0.227 |
| giorno 0 | con la sua stazione | 3.36 (3.39) | 0.84, 0.547 | 0.84, 0.456 | 0.65, 0.411 |
| giorno 1 | ICON-2I da solo | 5.59 (5.62) | 0.66, 0.258 | 0.35, 0.125 | 0.15, 0.029 |
| giorno 1 | ICON-2I corretto (viaggio) | 4.9 (4.94) | 0.85, 0.375 | 0.74, 0.286 | 0.5, 0.251 |
| giorno 1 | prima | 5.28 (5.33) | 0.74, 0.296 | 0.45, 0.211 | 0.18, 0.084 |
| giorno 1 | **adesso** | 4.42 (4.46) | 0.74, 0.397 | 0.56, 0.315 | 0.38, 0.251 |
| giorno 1 | con la sua stazione | 3.44 (3.46) | 0.8, 0.523 | 0.77, 0.425 | 0.65, 0.423 |
| giorno 2 | ICON-2I da solo | 5.78 (5.81) | 0.65, 0.239 | 0.38, 0.124 | 0.18, 0.025 |
| giorno 2 | ICON-2I corretto (viaggio) | 5.13 (5.16) | 0.81, 0.353 | 0.78, 0.268 | 0.55, 0.201 |
| giorno 2 | prima | 5.49 (5.54) | 0.74, 0.283 | 0.44, 0.176 | 0.2, 0.059 |
| giorno 2 | **adesso** | 4.65 (4.69) | 0.73, 0.372 | 0.56, 0.273 | 0.32, 0.183 |
| giorno 2 | con la sua stazione | 3.63 (3.65) | 0.77, 0.496 | 0.75, 0.406 | 0.65, 0.373 |

### Raffiche

| Scadenza | Metodo | Errore (km/h) | ≥ 50 km/h: frequenza, riconosciute | ≥ 60 km/h: frequenza, riconosciute | ≥ 75 km/h: frequenza, riconosciute |
|---|---|---|---|---|---|
| giorno 0 | ICON-2I da solo | 7.98 (8.02) | 1.28, 0.346 | 1.39, 0.316 | 2.47, 0.203 |
| giorno 0 | ICON-2I corretto (viaggio) | 7.26 (7.31) | 0.77, 0.32 | 0.72, 0.246 | 1.05, 0.158 |
| giorno 0 | prima | 7.29 (7.41) | 0.66, 0.266 | 0.46, 0.123 | 0.36, 0.034 |
| giorno 0 | **adesso** | 7.14 (7.2) | 0.99, 0.319 | 0.99, 0.249 | 1.03, 0.083 |
| giorno 0 | con la sua stazione | 5.17 (5.22) | 0.97, 0.528 | 1.03, 0.452 | 1.53, 0.337 |
| giorno 1 | ICON-2I da solo | 8.12 (8.16) | 1.29, 0.338 | 1.34, 0.316 | 2.58, 0.195 |
| giorno 1 | ICON-2I corretto (viaggio) | 7.38 (7.44) | 0.74, 0.311 | 0.73, 0.239 | 1.22, 0.132 |
| giorno 1 | prima | 7.44 (7.56) | 0.64, 0.248 | 0.47, 0.12 | 0.37, 0.027 |
| giorno 1 | **adesso** | 7.29 (7.36) | 1.0, 0.311 | 1.0, 0.238 | 1.08, 0.086 |
| giorno 1 | con la sua stazione | 5.41 (5.46) | 0.99, 0.495 | 1.04, 0.43 | 1.46, 0.295 |
| giorno 2 | ICON-2I da solo | 8.55 (8.6) | 1.25, 0.285 | 1.31, 0.284 | 2.42, 0.175 |
| giorno 2 | ICON-2I corretto (viaggio) | 7.84 (7.89) | 0.74, 0.274 | 0.68, 0.209 | 1.22, 0.116 |
| giorno 2 | prima | 7.84 (7.97) | 0.62, 0.221 | 0.42, 0.119 | 0.37, 0.027 |
| giorno 2 | **adesso** | 7.77 (7.84) | 1.04, 0.272 | 1.06, 0.212 | 1.0, 0.096 |
| giorno 2 | con la sua stazione | 5.72 (5.77) | 0.98, 0.47 | 1.04, 0.416 | 1.52, 0.287 |

Probabilità di raffiche ≥ 50 km/h nell'ora: errore quadratico 0.0419 (sempre la frequenza media: 0.0575). Prevista → osservata: 1% → 1% (14327 ore), 11% → 11% (2657 ore), 29% → 25% (998 ore), 49% → 52% (503 ore), 68% → 58% (350 ore), 85% → 55% (71 ore)

### Misure in tempo reale, prime 6 ore dopo la misura (stazione nel luogo)

| | Senza misure | Prima | Adesso | Quota dopo 1 / 3 / 6 / 12 ore |
|---|---|---|---|---|
| vento medio | 3.36 | 2.99 | **2.95** | 1.00 / 0.65 / 0.35 / 0.20 |
| raffiche (misurate) | 5.17 | 5.09 | **4.68** | 1.00 / 0.55 / 0.30 / 0.15 |
| raffiche (dal vento medio) | 5.17 | 5.09 | **4.81** | 0.65 / 0.35 / 0.20 / 0.10 |

## Neve o pioggia: soglia tarata con le osservazioni

- Casi osservati: 8254 (1135 neve, 92 neve mista, 7027 pioggia), 1447 con bulbo umido tra -1 e 4 °C
- Stazioni: Crotone 265, Lamezia Terme 2049, Messina 2007, Monte Scuro 2924, Reggio Calabria 1009
- Verifica dal 2020-10-12 (2066 casi), punteggio di Brier: tarata 0.0228, partenza 0.0242, vecchia regola (≤ 1.5 °C) 0.0278
- Solo i 390 casi con bulbo umido tra -1 e 4 °C: tarata 0.1117, partenza 0.1191, vecchia regola 0.1385
- Metà neve con bulbo umido +1.10 °C, passaggio neve-pioggia ±1.6 °C · attiva

## Orario della pioggia (anticipo o ritardo dei modelli rispetto al radar)

- Giorni con pioggia oraria del radar e dei modelli: 45
- Nessuno spostamento attivo (servono almeno 30 giorni-zona piovosi per modello e un miglioramento verificato)

## Pioggia combinata: niente pioviggine finta (ore sotto soglia asciutte, totale del giorno uguale)

| Soglia (mm/h) | ETS 0,2 mm/h | Ore bagnate prev./oss. | Errore sul giorno (mm) | Giorni sì/no giusti |
|---|---|---|---|---|
| nessuna (media) | 0.333 | 1.59 | 0.949 | 89.6% |
| 0.1 | 0.32 | 1.77 | 0.924 | 89.7% |
| 0.2 | 0.333 | 1.59 | 0.894 | 90.7% |
| 0.3 | 0.341 | 1.21 | 0.872 | 91.9% |
| 0.4 | 0.32 | 0.96 | 0.852 | 93.2% |

Giorni tenuti da parte: 7548 giorni-stazione · soglia in uso: **0.3 mm/h**

**Durata dei rovesci** (974 giorni bagnati tenuti da parte, 1715 episodi per imparare: frazione = 0.217 + 0.118 ln(mm); in uso)

| | Misurate | Media dei modelli | Concentrata | Errore prima | Errore dopo |
|---|---|---|---|---|---|
| Ore in cui cade l'80% | 3.57 | 5.97 | 4.14 | 2.86 | 1.4 |
| Ora più piovosa (mm) | 3.34 | 2.08 | 3.42 | 1.77 | 1.53 |

## Previsioni emesse dall'app, verificate con le stazioni (archivio)

- Periodo 2026-11-25 → 2027-01-04 · 15 città con una stazione vicina

| Anticipo | Temperatura (errore medio °C) | Pioggia ≥ 0,2 mm/h: ETS | frequenza prevista/osservata | Brier | Ore |
|---|---|---|---|---|---|
| 0-6 ore | 1.14 | 0.325 | 1.12 | 0.0501 | 11715 |
| 6-24 ore | 1.29 | 0.311 | 1.26 | 0.0458 | 34069 |
| 24-48 ore | 1.32 | 0.278 | 1.23 | 0.0457 | 44652 |

| Giorno | Massima (°C) | Minima (°C) | Pioggia sì/no giusti | asciutti giusti | piovosi giusti | Giorni |
|---|---|---|---|---|---|---|
| 0 | 0.98 | 1.3 | 90% | 93% | 82% | 356 |
| 1 | 1.04 | 1.34 | 91% | 92% | 88% | 330 |
| 2 | 1.08 | 1.4 | 88% | 89% | 84% | 330 |

### Punti di verifica: previsti sulla stazione ma ignorandola, come un campo senza stazione

- Periodo 2026-12-20 → 2027-01-04 · 24 punti

| Anticipo | Temperatura (errore medio °C) | Pioggia ≥ 0,2 mm/h: ETS | frequenza prevista/osservata | Brier | Ore |
|---|---|---|---|---|---|
| 0-6 ore | 1.1 | 0.236 | 1.2 | 0.1051 | 936 |
| 6-24 ore | 1.18 | 0.304 | 1.08 | 0.1446 | 2058 |
| 24-48 ore | 1.24 | 0.315 | 0.89 | 0.1195 | 1128 |

| Giorno | Massima (°C) | Minima (°C) | Pioggia sì/no giusti | asciutti giusti | piovosi giusti | Giorni |
|---|---|---|---|---|---|---|
| 0 | 0.87 | 1.34 | 87% | 85% | 90% | 72 |
| 1 | 0.75 | 0.88 | 96% | 0% | 100% | 24 |
| 2 | 0.94 | 1.51 | 96% | 100% | 0% | 24 |

Forchette di temperatura (dovrebbero contenere il misurato 8 volte su 10):

- Massima, giorno 0: 353 casi, copertura delle forchette degli scenari 43%; nei giorni di prova 47% → 80% con k = 2.43 · attiva
- Massima, giorno 1: 328 casi, copertura delle forchette degli scenari 43%; nei giorni di prova 44% → 81% con k = 2.14 · attiva
- Massima, giorno 2: 329 casi, copertura delle forchette degli scenari 46%; nei giorni di prova 45% → 79% con k = 1.94 · attiva
- Minima, giorno 0: 353 casi, copertura delle forchette degli scenari 58%; nei giorni di prova 60% → 78% con k = 1.85 · attiva
- Minima, giorno 1: 328 casi, copertura delle forchette degli scenari 57%; nei giorni di prova 57% → 76% con k = 1.72 · attiva
- Minima, giorno 2: 329 casi, copertura delle forchette degli scenari 59%; nei giorni di prova 63% → 79% con k = 1.51 · attiva

## Affidabilità in percentuale (in uso)

Quante volte massima e minima sbagliano al massimo di 2 °C: 103 stazioni, 18891 giornate, ogni stazione prevista senza di lei e senza la sua settimana. Previsto → giusto in ogni quinto dei casi:

- massima: giusta 93 volte su 100 · 86% → 88%, 91% → 90%, 93% → 92%, 95% → 95%, 97% → 97%
- minima: giusta 89 volte su 100 · 76% → 77%, 86% → 87%, 91% → 89%, 95% → 95%, 97% → 97%

Sulle previsioni emesse (13 città, 29 giorni, 1010 giornate): indice medio 89%, cose giuste 85%. Per quinti: 81% → 79%, 87% → 80%, 90% → 84%, 92% → 88%, 95% → 95%. Pioggia sì/no: 70% → 72%, 92% → 91%, 99% → 100%, 100% → 99%.

| Livello | Giornate | Indice | Cose giuste |
|---|---|---|---|
| alta | 770 | 91% | 87% |
| media | 205 | 83% | 80% |
| bassa | 35 | 73% | 73% |

Forchetta della massima (in uso), scenari tarati → errore atteso: mezza larghezza 1.89 → 1.62 °C, punteggio 5.39 → **4.77** (meno è meglio), migliore in 4 turni su 4; il misurato ci sta 80 volte su 100

Forchetta della minima (in uso), scenari tarati → errore atteso: mezza larghezza 2.49 → 2.11 °C, punteggio 7.85 → **6.27** (meno è meglio), migliore in 4 turni su 4; il misurato ci sta 79 volte su 100

Gelate (in uso): 1019 notti-stazione con la minima fino a 0 °C in 65 notti. Segnalate dal 25% in su: 869 riconosciute, 453 a vuoto, 150 perse; con la regola «minima prevista fino a 0 °C» 697, 145 e 322. Previsto → avvenuto: 0% → 0% (32143), 5% → 4% (2003), 16% → 13% (1062), 36% → 38% (785), 62% → 67% (549), 93% → 92% (1240)

## Raccordo radar-modelli nelle prime 6 ore

- Stime rifatte: 279877 ore-stazione in 58 giorni; pesi in uso: imparati
- Peso del radar sulla quantità (1-6 ore): 0.56, 0.30, 0.28, 0.27, 0.20, 0.20
- Peso del radar sulla probabilità (1-6 ore): 0.40, 0.26, 0.21, 0.08, 0.04, 0.02
- Verifica quantità (errore quadratico, ultimi giorni): solo modelli 0.0959, pesi di partenza 0.0935, imparati 0.0890 (attivi)
- Verifica probabilità (errore quadratico, ultimi giorni): senza radar (quella mostrata dall'app) 0.0302, pesi di partenza 0.0347, imparati 0.0297 (attivi)

## Pesi dei modelli secondo il tipo di tempo

- Giorni per tipo di tempo (vento a 850 hPa): debole 214, O-NO 195, S-SO 53, E-SE 29, N-NE 28

| Variabile · giorno | Pesi generali | Per tipo di tempo | Ore | Attivi |
|---|---|---|---|---|
| temperatura · 0 | 0.857 | 0.853 | 85033 | sì |
| temperatura · 1 | 0.893 | 0.890 | 85033 | no |
| temperatura · 2 | 0.922 | 0.921 | 85033 | no |
| umidita · 0 | 6.754 | 6.751 | 23689 | no |
| umidita · 1 | 7.004 | 7.002 | 23689 | no |
| umidita · 2 | 7.280 | 7.262 | 23689 | no |
| pioggia · 0 | 0.101 | 0.102 | 118866 | no |
| pioggia · 1 | 0.112 | 0.112 | 118866 | no |
| pioggia · 2 | 0.112 | 0.112 | 118866 | no |
| vento · 0 | 3.063 | 3.058 | 21846 | no |
| vento · 1 | 3.131 | 3.119 | 21846 | no |
| vento · 2 | 3.329 | 3.317 | 21846 | no |
| raffica · 0 | 4.655 | 4.636 | 11601 | no |
| raffica · 1 | 4.824 | 4.784 | 11601 | sì |
| raffica · 2 | 5.068 | 5.040 | 11601 | sì |
| direzione · 0 | 24.318 | 24.226 | 16921 | no |
| direzione · 1 | 24.828 | 24.789 | 16921 | no |
| direzione · 2 | 25.936 | 25.869 | 16921 | no |
| pressione · 0 | 0.444 | 0.442 | 9359 | no |
| pressione · 1 | 0.495 | 0.491 | 9359 | sì |
| pressione · 2 | 0.543 | 0.540 | 9359 | sì |

## Pioggia: il radar come pluviometro (celle di 5 km)

- Giorni con radar e previsioni: 59 (piovosi: 28), dal 2026-10-15 al 2027-01-01
- Fattori attivi: BOLAM|0, BOLAM|1, ICON-2I|0, ICON-2I|2, MOLOCH|1, WRF CIMA|0, WRF CIMA|1, WRF ItaliaMeteo|2
- Pesi attivi per le scadenze (giorni): 1

| Modello · giorno | Errore grezzo | Errore corretto |
|---|---|---|
| BOLAM · 0 | 0.591 | 0.553 |
| BOLAM · 1 | 0.751 | 0.715 |
| BOLAM · 2 | 0.762 | 0.791 |
| ICON-2I · 0 | 0.392 | 0.386 |
| ICON-2I · 1 | 0.465 | 0.471 |
| ICON-2I · 2 | 0.403 | 0.392 |
| MOLOCH · 1 | 0.740 | 0.600 |
| WRF CIMA · 0 | 0.393 | 0.381 |
| WRF CIMA · 1 | 0.641 | 0.563 |
| WRF ItaliaMeteo · 0 | 0.632 | 0.666 |
| WRF ItaliaMeteo · 1 | 0.014 | 0.015 |
| WRF ItaliaMeteo · 2 | 0.078 | 0.074 |

| Giorno | Pesi delle stazioni | Pesi delle celle |
|---|---|---|
| 0 | 0.384 | 0.387 |
| 1 | 0.600 | 0.596 |
| 2 | 0.535 | 0.536 |

(errore medio sulla radice della pioggia del giorno, ultimi giorni tenuti da parte)
