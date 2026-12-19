# Taratura delle previsioni con le stazioni

Aggiornata il 2026-12-19 11:33 UTC · 184 stazioni con dati · periodo 2024-03-01 → 2026-12-19

Errore medio assoluto su tutto il periodo, con previsioni corrette «fuori campione»: le settimane sono divise in 4 turni e ogni turno è corretto con le correzioni calcolate dagli altri.

## Previsione combinata, per variabile

Temperatura e umidità come in un paese SENZA stazione (correzioni delle altre stazioni); le altre variabili con la correzione della stazione stessa. Tutte le colonne di una riga sono sulle stesse ore.

| Variabile | Scadenza | Miglior modello | ICON-2I | Miglior modello tarato | Combinato con i pesi di partenza | Combinato tarato | Ore |
|---|---|---|---|---|---|---|---|
| Temperatura (°C) | giorno 0 | ICON-2I 1.17 | 1.17 | ICON-2I 1.19 | 1.22 | **1.12** | 139517 |
| Temperatura (°C) | giorno 1 | ICON-2I 1.2 | 1.2 | ICON-2I 1.22 | 1.29 | **1.15** | 139324 |
| Temperatura (°C) | giorno 2 | ICON-2I 1.25 | 1.25 | ICON-2I 1.26 | 1.33 | **1.19** | 138735 |
| Umidità (%) | giorno 0 | ICON-2I 8.39 | 8.39 | ICON-2I 8.61 | 8.02 | **7.89** | 51771 |
| Umidità (%) | giorno 1 | ICON-2I 8.69 | 8.69 | ICON-2I 8.89 | 8.55 | **8.17** | 51578 |
| Umidità (%) | giorno 2 | ICON-2I 9.14 | 9.14 | ICON-2I 9.39 | 9.03 | **8.5** | 51039 |
| Pioggia (mm/ora) | giorno 0 | ICON-EU 0.09 | 0.11 | ICON-EU 0.1 | 0.1 | **0.1** | 150606 |
| Pioggia (mm/ora) | giorno 1 | ICON-EU 0.09 | 0.11 | ICON-EU 0.1 | 0.11 | **0.11** | 150606 |
| Pioggia (mm/ora) | giorno 2 | ICON-EU 0.1 | 0.11 | ICON-EU 0.1 | 0.12 | **0.11** | 150606 |
| Vento medio (km/h) | giorno 0 | ICON-2I 5.68 | 5.68 | ICON-2I 3.58 | 5.59 | **3.27** | 59938 |
| Vento medio (km/h) | giorno 1 | ICON-2I 5.76 | 5.76 | ICON-2I 3.69 | 5.69 | **3.37** | 59745 |
| Vento medio (km/h) | giorno 2 | ICON-2I 5.9 | 5.9 | ICON-2I 3.87 | 5.78 | **3.55** | 59178 |
| Raffiche (km/h) | giorno 0 | ICON-2I 7.9 | 7.9 | ICON-2I 5.69 | 7.83 | **5.23** | 20890 |
| Raffiche (km/h) | giorno 1 | ICON-2I 8.02 | 8.02 | ICON-2I 5.9 | 8.35 | **5.47** | 20890 |
| Raffiche (km/h) | giorno 2 | ICON-2I 8.37 | 8.37 | ICON-2I 6.37 | 8.5 | **5.77** | 20823 |
| Direzione del vento (gradi) | giorno 0 | ICON-2I 32.03 | 32.03 | ICON-2I 28.17 | 31.03 | **27.11** | 34005 |
| Direzione del vento (gradi) | giorno 1 | ICON-2I 33.02 | 33.02 | ICON-2I 29.21 | 33.53 | **28.11** | 33816 |
| Direzione del vento (gradi) | giorno 2 | ICON-2I 34.2 | 34.2 | ICON-2I 30.52 | 36.1 | **28.86** | 33373 |
| Pressione (hPa) | giorno 0 | ICON-2I 0.71 | 0.71 | ICON-2I 0.57 | 0.75 | **0.5** | 32427 |
| Pressione (hPa) | giorno 1 | ICON-2I 0.79 | 0.79 | ICON-2I 0.65 | 0.81 | **0.57** | 32234 |
| Pressione (hPa) | giorno 2 | ICON-2I 0.86 | 0.86 | AIFS 0.75 | 0.84 | **0.64** | 31751 |

## Temperatura (°C), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 1.77 | 1.13 | 155168 |
| AIFS | giorno 1 | 1.88 | 1.22 | 155035 |
| AIFS | giorno 2 | 1.88 | 1.24 | 154902 |
| BOLAM | giorno 0 | 2.96 | 1.57 | 84241 |
| BOLAM | giorno 1 | 3.22 | 1.6 | 86263 |
| BOLAM | giorno 2 | 3.48 | 1.61 | 79691 |
| ECMWF IFS | giorno 0 | 1.5 | 1.17 | 196176 |
| ECMWF IFS | giorno 1 | 1.59 | 1.23 | 196176 |
| ECMWF IFS | giorno 2 | 1.64 | 1.27 | 196176 |
| ICON-2I | giorno 0 | 1.16 | 0.96 | 148821 |
| ICON-2I | giorno 1 | 1.2 | 1.0 | 148628 |
| ICON-2I | giorno 2 | 1.25 | 1.06 | 148039 |
| ICON-EU | giorno 0 | 1.31 | 1.07 | 196176 |
| ICON-EU | giorno 1 | 1.31 | 1.09 | 196176 |
| ICON-EU | giorno 2 | 1.36 | 1.14 | 196176 |
| MOLOCH | giorno 0 | 1.82 | 1.22 | 84735 |
| MOLOCH | giorno 1 | 2.15 | 1.26 | 79043 |
| WRF CIMA | giorno 0 | 1.65 | 1.18 | 85203 |
| WRF CIMA | giorno 1 | 1.79 | 1.3 | 86930 |
| WRF CIMA | giorno 2 | 2.12 | 1.5 | 3589 |
| WRF ItaliaMeteo | giorno 0 | 1.43 | 1.14 | 77678 |
| WRF ItaliaMeteo | giorno 1 | 1.55 | 1.27 | 79953 |
| WRF ItaliaMeteo | giorno 2 | 1.59 | 1.32 | 78793 |

## Umidità (%), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 9.98 | 8.37 | 70891 |
| AIFS | giorno 1 | 9.87 | 8.73 | 70758 |
| AIFS | giorno 2 | 9.95 | 8.8 | 70625 |
| BOLAM | giorno 0 | 13.93 | 9.16 | 28127 |
| BOLAM | giorno 1 | 14.82 | 9.5 | 28705 |
| BOLAM | giorno 2 | 15.15 | 9.66 | 26410 |
| ECMWF IFS | giorno 0 | 10.41 | 9.18 | 112668 |
| ECMWF IFS | giorno 1 | 10.79 | 9.45 | 112668 |
| ECMWF IFS | giorno 2 | 11.09 | 9.82 | 112558 |
| ICON-2I | giorno 0 | 8.25 | 7.72 | 62053 |
| ICON-2I | giorno 1 | 8.49 | 7.96 | 61860 |
| ICON-2I | giorno 2 | 8.95 | 8.53 | 61321 |
| ICON-EU | giorno 0 | 9.34 | 8.51 | 111102 |
| ICON-EU | giorno 1 | 9.43 | 8.68 | 111102 |
| ICON-EU | giorno 2 | 9.75 | 9.02 | 111102 |
| MOLOCH | giorno 0 | 10.29 | 8.28 | 28461 |
| MOLOCH | giorno 1 | 11.18 | 9.12 | 26491 |
| WRF ItaliaMeteo | giorno 0 | 10.79 | 9.55 | 25551 |
| WRF ItaliaMeteo | giorno 1 | 12.15 | 10.67 | 26289 |
| WRF ItaliaMeteo | giorno 2 | 12.58 | 11.25 | 25832 |

## Pioggia (mm/ora), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 0.12 | 0.11 | 162784 |
| AIFS | giorno 1 | 0.13 | 0.13 | 162784 |
| AIFS | giorno 2 | 0.14 | 0.13 | 162784 |
| BOLAM | giorno 0 | 0.13 | 0.13 | 117509 |
| BOLAM | giorno 1 | 0.14 | 0.14 | 120383 |
| BOLAM | giorno 2 | 0.13 | 0.13 | 111157 |
| ECMWF IFS | giorno 0 | 0.13 | 0.12 | 162784 |
| ECMWF IFS | giorno 1 | 0.13 | 0.12 | 162784 |
| ECMWF IFS | giorno 2 | 0.14 | 0.13 | 162784 |
| ICON-2I | giorno 0 | 0.11 | 0.11 | 162784 |
| ICON-2I | giorno 1 | 0.11 | 0.11 | 162784 |
| ICON-2I | giorno 2 | 0.12 | 0.12 | 162784 |
| ICON-EU | giorno 0 | 0.09 | 0.1 | 162784 |
| ICON-EU | giorno 1 | 0.1 | 0.1 | 162784 |
| ICON-EU | giorno 2 | 0.1 | 0.11 | 162784 |
| MOLOCH | giorno 0 | 0.13 | 0.13 | 118149 |
| MOLOCH | giorno 1 | 0.13 | 0.13 | 110203 |
| WRF CIMA | giorno 0 | 0.12 | 0.12 | 118807 |
| WRF CIMA | giorno 1 | 0.15 | 0.15 | 121321 |
| WRF CIMA | giorno 2 | 0.12 | 0.11 | 5059 |
| WRF ItaliaMeteo | giorno 0 | 0.08 | 0.09 | 108265 |
| WRF ItaliaMeteo | giorno 1 | 0.1 | 0.11 | 111471 |
| WRF ItaliaMeteo | giorno 2 | 0.11 | 0.12 | 109884 |

## Vento medio (km/h), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 6.28 | 4.47 | 66835 |
| AIFS | giorno 1 | 6.46 | 4.4 | 66701 |
| AIFS | giorno 2 | 6.52 | 4.51 | 66568 |
| BOLAM | giorno 0 | 8.84 | 4.38 | 20156 |
| BOLAM | giorno 1 | 8.63 | 4.3 | 20696 |
| BOLAM | giorno 2 | 8.38 | 4.36 | 19084 |
| ECMWF IFS | giorno 0 | 6.2 | 4.49 | 107337 |
| ECMWF IFS | giorno 1 | 6.3 | 4.57 | 107337 |
| ECMWF IFS | giorno 2 | 6.36 | 4.67 | 107337 |
| ICON-2I | giorno 0 | 5.68 | 3.58 | 59938 |
| ICON-2I | giorno 1 | 5.76 | 3.69 | 59745 |
| ICON-2I | giorno 2 | 5.9 | 3.87 | 59178 |
| ICON-EU | giorno 0 | 5.63 | 4.12 | 107337 |
| ICON-EU | giorno 1 | 5.75 | 4.23 | 107337 |
| ICON-EU | giorno 2 | 5.85 | 4.4 | 107337 |
| MOLOCH | giorno 0 | 8.38 | 3.88 | 20254 |
| MOLOCH | giorno 1 | 8.37 | 3.99 | 18902 |
| WRF CIMA | giorno 0 | 8.74 | 4.31 | 20332 |
| WRF CIMA | giorno 1 | 8.68 | 4.37 | 20774 |
| WRF CIMA | giorno 2 | 8.63 | 4.42 | 858 |
| WRF ItaliaMeteo | giorno 0 | 9.72 | 4.69 | 18694 |
| WRF ItaliaMeteo | giorno 1 | 9.2 | 4.53 | 19240 |
| WRF ItaliaMeteo | giorno 2 | 9.38 | 4.73 | 18980 |

## Raffiche (km/h), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| ECMWF IFS | giorno 0 | 9.79 | 6.82 | 20931 |
| ICON-2I | giorno 0 | 7.9 | 5.69 | 20890 |
| ICON-2I | giorno 1 | 8.02 | 5.9 | 20890 |
| ICON-2I | giorno 2 | 8.37 | 6.37 | 20823 |
| ICON-EU | giorno 0 | 11.18 | 6.24 | 20931 |
| ICON-EU | giorno 1 | 11.08 | 6.39 | 20931 |
| ICON-EU | giorno 2 | 11.24 | 6.61 | 20931 |

## Direzione del vento (gradi), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 44.7 | 39.09 | 41258 |
| AIFS | giorno 1 | 49.48 | 42.05 | 41157 |
| AIFS | giorno 2 | 49.87 | 42.5 | 41057 |
| BOLAM | giorno 0 | 41.37 | 34.58 | 10321 |
| BOLAM | giorno 1 | 44.04 | 37.05 | 10410 |
| BOLAM | giorno 2 | 46.26 | 39.79 | 9469 |
| ECMWF IFS | giorno 0 | 47.43 | 38.62 | 76432 |
| ECMWF IFS | giorno 1 | 48.29 | 39.48 | 76432 |
| ECMWF IFS | giorno 2 | 48.95 | 40.36 | 76432 |
| ICON-2I | giorno 0 | 32.03 | 28.17 | 34005 |
| ICON-2I | giorno 1 | 33.02 | 29.21 | 33816 |
| ICON-2I | giorno 2 | 34.2 | 30.52 | 33373 |
| ICON-EU | giorno 0 | 39.39 | 31.91 | 75559 |
| ICON-EU | giorno 1 | 40.62 | 32.97 | 75559 |
| ICON-EU | giorno 2 | 41.92 | 34.45 | 75559 |
| MOLOCH | giorno 0 | 35.57 | 31.04 | 10295 |
| MOLOCH | giorno 1 | 36.29 | 31.7 | 9607 |
| WRF CIMA | giorno 0 | 40.58 | 34.51 | 10267 |
| WRF CIMA | giorno 1 | 42.82 | 36.66 | 10396 |
| WRF CIMA | giorno 2 | 46.25 | 38.33 | 427 |
| WRF ItaliaMeteo | giorno 0 | 36.77 | 30.84 | 9566 |
| WRF ItaliaMeteo | giorno 1 | 38.7 | 32.8 | 9693 |
| WRF ItaliaMeteo | giorno 2 | 39.16 | 33.34 | 9484 |

## Pressione (hPa), modello per modello

«Dopo»: corretto con la stazione stessa (dove una stazione c'è), quindi non confrontabile con il combinato della tabella sopra per temperatura e umidità.

| Modello | Scadenza | Prima | Dopo | Ore |
|---|---|---|---|---|
| AIFS | giorno 0 | 0.86 | 0.64 | 39362 |
| AIFS | giorno 1 | 0.89 | 0.71 | 39232 |
| AIFS | giorno 2 | 0.93 | 0.78 | 39100 |
| ECMWF IFS | giorno 0 | 0.83 | 0.68 | 74928 |
| ECMWF IFS | giorno 1 | 0.87 | 0.74 | 74928 |
| ECMWF IFS | giorno 2 | 0.93 | 0.81 | 74928 |
| ICON-2I | giorno 0 | 0.71 | 0.57 | 32427 |
| ICON-2I | giorno 1 | 0.79 | 0.65 | 32234 |
| ICON-2I | giorno 2 | 0.86 | 0.79 | 31751 |
| ICON-EU | giorno 0 | 0.74 | 0.63 | 73116 |
| ICON-EU | giorno 1 | 0.79 | 0.69 | 73116 |
| ICON-EU | giorno 2 | 0.9 | 0.84 | 73116 |
| WRF CIMA | giorno 0 | 1.25 | 0.78 | 7826 |
| WRF CIMA | giorno 1 | 1.51 | 1.04 | 7971 |
| WRF CIMA | giorno 2 | 1.48 | 1.14 | 330 |
| WRF ItaliaMeteo | giorno 0 | 1.23 | 0.67 | 7122 |
| WRF ItaliaMeteo | giorno 1 | 1.36 | 0.88 | 7322 |
| WRF ItaliaMeteo | giorno 2 | 1.37 | 0.97 | 7213 |

## Temperatura per fascia di quota (giorno 0, °C: prima → dopo la taratura)

| Modello | pianura (< 300 m) | collina (300-800 m) | montagna (> 800 m) |
|---|---|---|---|
| AIFS | 1.65 → 1.25 (75929 h) | 1.77 → 0.97 (41510 h) | 2.18 → 1.09 (28425 h) |
| BOLAM | 3.07 → 1.51 (32578 h) | 3.24 → 1.67 (29216 h) | 1.95 → 1.51 (15516 h) |
| ECMWF IFS | 1.42 → 1.19 (103227 h) | 1.57 → 1.05 (46305 h) | 1.61 → 1.25 (37340 h) |
| ICON-2I | 1.17 → 1.0 (71115 h) | 1.13 → 0.86 (40561 h) | 1.21 → 0.99 (27841 h) |
| ICON-EU | 1.2 → 1.08 (103227 h) | 1.4 → 0.98 (46305 h) | 1.45 → 1.15 (37340 h) |
| MOLOCH | 1.83 → 1.26 (32611 h) | 1.92 → 1.19 (29346 h) | 1.49 → 1.16 (15557 h) |
| WRF CIMA | 1.75 → 1.29 (32788 h) | 1.69 → 1.09 (29466 h) | 1.45 → 1.12 (15637 h) |
| WRF ItaliaMeteo | 1.44 → 1.23 (30090 h) | 1.44 → 1.06 (27062 h) | 1.36 → 1.09 (14357 h) |

## Gradiente termico verticale appreso (°C ogni 100 m, notte / giorno)

1: 0.64 / 0.75, 2: 0.64 / 0.69, 3: 0.65 / 0.65, 4: 0.62 / 0.57, 5: 0.64 / 0.61, 6: 0.63 / 0.54, 7: 0.67 / 0.54, 8: 0.69 / 0.53, 9: 0.69 / 0.65, 10: 0.67 / 0.68, 11: 0.65 / 0.69, 12: 0.64 / 0.74

## Controllo delle stazioni

- Barometri starati (più di 3 hPa dai modelli; pressione non usata in quei giorni): Arasi' 42 giorni, Fitterizzi Meteo 42 giorni, Oriolo 40 giorni, Paola 42 giorni, Reggio Calabria 42 giorni, S.Sosti 38 giorni, Sellia Superiore 38 giorni, Monte Scuro 310 giorni

## Stazioni amatoriali (MeteoNetwork): misure non ammesse

Confronto con i modelli: scarto medio, riscaldamento diurno anomalo (schermo solare), pluviometro che non registra nei giorni piovosi; senza abbastanza ore la misura resta in prova. Il vento amatoriale non si usa mai.

- Simeri Crichi (amatoriale clb248): temperatura
- Decollatura (amatoriale clb249): umidita
- Bisignano (amatoriale clb345): temperatura
- Oppido Mamertina (amatoriale clb432): pioggia

In prova (meno di 48 ore di confronto, non ancora usate): Castrolibero (amatoriale clb233) (temperatura, umidita); Cosenza (amatoriale clb235) (temperatura, umidita)

## Correzioni attive (stazione × modello)

- Temperatura: 993
- Umidità: 389
- Pioggia: 1340
- Vento medio: 233
- Raffiche: 45
- Direzione del vento: 223
- Pressione: 89

## Pesi dei modelli appresi

- Temperatura, giorno 0: ICON-2I 38%, ICON-EU 21%, WRF ItaliaMeteo 13%, ECMWF IFS 9%, WRF CIMA 8%, MOLOCH 8%, AIFS 2%, BOLAM 1%
- Temperatura, giorno 1: ICON-2I 39%, ICON-EU 26%, ECMWF IFS 9%, MOLOCH 9%, WRF ItaliaMeteo 9%, WRF CIMA 6%, AIFS 2%, BOLAM 1%
- Temperatura, giorno 2: ICON-2I 43%, ICON-EU 28%, ECMWF IFS 10%, WRF ItaliaMeteo 9%, WRF CIMA 5%, AIFS 3%, BOLAM 1%
- Umidità, giorno 0: ICON-2I 19%, ICON-EU 19%, MOLOCH 18%, AIFS 14%, ECMWF IFS 10%, BOLAM 10%, WRF ItaliaMeteo 10%
- Umidità, giorno 1: ICON-EU 23%, ICON-2I 21%, AIFS 15%, MOLOCH 13%, ECMWF IFS 11%, BOLAM 10%, WRF ItaliaMeteo 7%
- Umidità, giorno 2: ICON-EU 28%, AIFS 20%, ICON-2I 20%, ECMWF IFS 13%, BOLAM 11%, WRF ItaliaMeteo 8%
- Pioggia, giorno 0: AIFS 15%, ECMWF IFS 14%, WRF ItaliaMeteo 13%, BOLAM 13%, WRF CIMA 12%, ICON-EU 12%, ICON-2I 11%, MOLOCH 10%
- Pioggia, giorno 1: AIFS 16%, WRF ItaliaMeteo 15%, ECMWF IFS 14%, ICON-EU 13%, ICON-2I 12%, BOLAM 11%, MOLOCH 9%, WRF CIMA 9%
- Pioggia, giorno 2: AIFS 20%, ICON-EU 17%, ECMWF IFS 17%, WRF ItaliaMeteo 17%, BOLAM 16%, ICON-2I 14%
- Vento medio, giorno 0: ICON-2I 39%, ICON-EU 20%, MOLOCH 15%, ECMWF IFS 9%, AIFS 8%, BOLAM 4%, WRF CIMA 3%, WRF ItaliaMeteo 2%
- Vento medio, giorno 1: ICON-2I 32%, AIFS 22%, ICON-EU 17%, MOLOCH 10%, ECMWF IFS 8%, BOLAM 4%, WRF ItaliaMeteo 4%, WRF CIMA 3%
- Vento medio, giorno 2: AIFS 36%, ICON-2I 25%, ICON-EU 19%, ECMWF IFS 11%, BOLAM 4%, WRF ItaliaMeteo 4%, WRF CIMA 2%
- Raffiche, giorno 0: ICON-2I 35%, ICON-EU 35%, ECMWF IFS 30%
- Raffiche, giorno 1: ICON-2I 51%, ICON-EU 49%
- Raffiche, giorno 2: ICON-EU 51%, ICON-2I 49%
- Direzione del vento, giorno 0: ICON-2I 16%, ICON-EU 15%, MOLOCH 12%, WRF ItaliaMeteo 12%, ECMWF IFS 12%, AIFS 11%, WRF CIMA 11%, BOLAM 11%
- Direzione del vento, giorno 1: ICON-2I 16%, ICON-EU 15%, MOLOCH 13%, ECMWF IFS 12%, WRF ItaliaMeteo 12%, WRF CIMA 10%, BOLAM 10%, AIFS 10%
- Direzione del vento, giorno 2: ICON-2I 18%, ICON-EU 18%, ECMWF IFS 15%, WRF ItaliaMeteo 15%, AIFS 12%, BOLAM 12%, WRF CIMA 11%
- Pressione, giorno 0: ICON-2I 29%, ICON-EU 26%, ECMWF IFS 20%, AIFS 14%, WRF ItaliaMeteo 8%, WRF CIMA 3%
- Pressione, giorno 1: ICON-EU 35%, ICON-2I 24%, ECMWF IFS 21%, AIFS 16%, WRF ItaliaMeteo 4%, WRF CIMA 1%
- Pressione, giorno 2: ECMWF IFS 26%, AIFS 25%, ICON-EU 24%, ICON-2I 20%, WRF ItaliaMeteo 4%, WRF CIMA 1%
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

- **Ore (≥ 0,2 mm)**: 61847 casi, 3509 con pioggia · attiva · Brier sugli ultimi giorni 0.0323 → 0.0258
- **Giorni (≥ 1 mm)**: 2176 casi, 561 con pioggia · attiva · Brier sugli ultimi giorni 0.0851 → 0.0754

## Machine learning (livello 2)

| Variabile | Giorni rete DPC | Errore combinato | Con ML | Miglioramento | Attivo | Più importanti |
|---|---|---|---|---|---|---|
| Temperatura | 46 | 0.923 | 0.915 | 0.9% | no | quota, anno_sin, lon |
| Umidità | 43 | 5.8 | 5.887 | -1.5% | no | anno_sin, quota, anno_cos |
| Vento medio | 46 | 1.839 | 1.955 | -6.3% | no | lat, comb_vento, quota |
| Raffiche | 46 | 6.946 | 7.323 | -5.4% | no | comb_raffica, anno_sin, comb_temperatura |
| Pioggia oraria | 46 | 0.091 | 0.096 | -5.0% | no | lat, ora_sin, ora_cos |

(verifica sugli ultimi giorni e su stazioni tenute fuori dall'allenamento; si accende con almeno 60 giorni della rete DPC e 3% di errore in meno)

## Rischio temporali verificato con i fulmini e il radar

- Temporale vero da: fulmini dal satellite 315.258 ore-zona, radar (dove mancano i fulmini) 704 ore-zona
- **Ora per ora**: 315962 casi, 10632 temporali veri, 213 giorni · Brier tarata 0.0285, metodo attuale 0.0348, frequenza media 0.0336 · attivo
- **Giorno per giorno**: 13162 casi, 2846 temporali veri, 210 giorni · Brier tarata 0.0770, metodo attuale 0.1893, frequenza media 0.1548 · attivo

## Mare tarato con le boe

- Fonte delle misure: E.U. Copernicus Marine Service Information
- Nessuna boa con misure e previsioni da confrontare (servono le credenziali Copernicus Marine)

## Minime nelle notti serene e calme (valli, conche, crinali)

- Casi: 89528 giorni-stazione (104 stazioni), 29369 notti serene e calme
- Verifica dal 2026-04-06 (22828 casi): errore medio della minima 1.06 → 1.06 °C; nelle 8106 notti serene e calme 1.12 → 1.15 °C
- Notti serene e calme, scarto della minima rispetto alla media della stazione: < -100 m -0.2 °C, -100/-50 -0.3 °C, -50/0 +0.2 °C, 0/+50 +0.3 °C, > +50 m +0.5 °C
- Non attiva (servono almeno 400 casi, 80 notti serene e un miglioramento verificato)

## Inversioni notturne (valli, conche e crinali)

Nel luogo (stazione entro 3 km e 150 m): **attiva** · paesi senza stazione: **attiva (forma del terreno)** · 105 stazioni · gamma comune -0.365 °C per unità di indice

gamma e R medio secondo la forma del terreno: 14 caratteri del rilievo, 100 stazioni, restrizione 1000

Paesi senza stazione (ogni stazione stimata dalle altre), errore notturno senza → retta → terreno: fino al 2026-12-19 0.97 → 0.969 → 0.949; fino al 2026-12-09 0.952 → 0.946 → 0.931; fino al 2026-11-29 0.888 → 0.879 → 0.872 (media 0.9367 → 0.9313 → 0.9173 °C; stazioni migliorate/peggiorate: retta 83/58, terreno 98/38)

Notte serena riconosciuta dall’escursione prevista (nuvolosità in prova): errore notturno nel luogo, escursione → con le nuvole: fino al 2026-12-19 0.902 → 0.902; fino al 2026-12-09 0.891 → 0.883; fino al 2026-11-29 0.824 → 0.836 (media 0.872 → 0.874 °C)

- Nel luogo, verifica dal 2026-12-09: errore notturno 0.97 → 0.902 °C (47952 ore); notti calme e serene 1.451 → 1.204 °C (6906 ore); stazioni migliorate 59, peggiorate 10

## Misure di adesso nelle ore seguenti (quanto dura lo scarto)

Errore medio nelle 24 ore dopo la misura, sui giorni di verifica (stazione nel luogo):

| Variabile | Senza misure | Regola di prima (6 ore) | Curva imparata | Attiva | Quota dopo 3 / 6 / 12 / 24 ore |
|---|---|---|---|---|---|
| temperatura | 0.908 | 0.868 | **0.837** | sì | 0.54 / 0.33 / 0.19 / 0.29 |
| umidita | 7.177 | 6.817 | **6.66** | sì | 0.58 / 0.40 / 0.26 / 0.30 |

Verifica dal temperatura 2026-12-10 (107 stazioni), umidita 2026-12-10 (36 stazioni)

## Neve o pioggia: soglia tarata con le osservazioni

- Casi osservati: 8254 (1135 neve, 92 neve mista, 7027 pioggia), 1447 con bulbo umido tra -1 e 4 °C
- Stazioni: Crotone 265, Lamezia Terme 2049, Messina 2007, Monte Scuro 2924, Reggio Calabria 1009
- Verifica dal 2020-10-12 (2066 casi), punteggio di Brier: tarata 0.0228, partenza 0.0242, vecchia regola (≤ 1.5 °C) 0.0278
- Solo i 390 casi con bulbo umido tra -1 e 4 °C: tarata 0.1117, partenza 0.1191, vecchia regola 0.1385
- Metà neve con bulbo umido +1.10 °C, passaggio neve-pioggia ±1.6 °C · attiva

## Orario della pioggia (anticipo o ritardo dei modelli rispetto al radar)

- Giorni con pioggia oraria del radar e dei modelli: 31
- Nessuno spostamento attivo (servono almeno 30 giorni-zona piovosi per modello e un miglioramento verificato)

## Pioggia combinata: niente pioviggine finta (ore sotto soglia asciutte, totale del giorno uguale)

| Soglia (mm/h) | ETS 0,2 mm/h | Ore bagnate prev./oss. | Errore sul giorno (mm) | Giorni sì/no giusti |
|---|---|---|---|---|
| nessuna (media) | 0.299 | 1.6 | 1.026 | 86.2% |
| 0.1 | 0.276 | 1.85 | 1.002 | 86.3% |
| 0.2 | 0.299 | 1.6 | 0.964 | 87.6% |
| 0.3 | 0.321 | 1.16 | 0.933 | 89.7% |
| 0.4 | 0.313 | 0.91 | 0.9 | 91.7% |

Giorni tenuti da parte: 5871 giorni-stazione · soglia in uso: **0.4 mm/h**

## Raccordo radar-modelli nelle prime 6 ore

- Stime rifatte: 215856 ore-stazione in 46 giorni; pesi in uso: imparati
- Peso del radar sulla quantità (1-6 ore): 0.61, 0.29, 0.24, 0.24, 0.19, 0.19
- Peso del radar sulla probabilità (1-6 ore): 0.54, 0.51, 0.48, 0.41, 0.41, 0.41
- Verifica quantità (errore quadratico, ultimi giorni): solo modelli 0.1081, pesi di partenza 0.1095, imparati 0.1044 (attivi)
- Verifica probabilità (errore quadratico, ultimi giorni): solo modelli 0.0364, pesi di partenza 0.0327, imparati 0.0308 (attivi)

## Pesi dei modelli secondo il tipo di tempo

- Giorni per tipo di tempo (vento a 850 hPa): debole 212, O-NO 191, S-SO 48, E-SE 29, N-NE 25

| Variabile · giorno | Pesi generali | Per tipo di tempo | Ore | Attivi |
|---|---|---|---|---|
| temperatura · 0 | 0.843 | 0.843 | 85567 | no |
| temperatura · 1 | 0.887 | 0.888 | 85567 | no |
| temperatura · 2 | 0.927 | 0.928 | 85567 | no |
| umidita · 0 | 6.972 | 6.994 | 24806 | no |
| umidita · 1 | 7.258 | 7.274 | 24806 | no |
| umidita · 2 | 7.590 | 7.614 | 24806 | no |
| pioggia · 0 | 0.115 | 0.113 | 120035 | sì |
| pioggia · 1 | 0.121 | 0.122 | 120035 | no |
| pioggia · 2 | 0.128 | 0.127 | 120035 | no |
| vento · 0 | 2.915 | 2.918 | 22360 | no |
| vento · 1 | 2.913 | 2.913 | 22360 | no |
| vento · 2 | 3.025 | 3.025 | 22360 | no |
| raffica · 0 | 5.085 | 5.085 | 12025 | no |
| raffica · 1 | 5.457 | 5.460 | 12025 | no |
| raffica · 2 | 5.734 | 5.738 | 12025 | no |
| direzione · 0 | 24.437 | 24.392 | 12557 | no |
| direzione · 1 | 24.562 | 24.649 | 12557 | no |
| direzione · 2 | 25.394 | 25.371 | 12557 | no |
| pressione · 0 | 0.440 | 0.438 | 9432 | no |
| pressione · 1 | 0.496 | 0.490 | 9432 | sì |
| pressione · 2 | 0.558 | 0.557 | 9432 | no |

## Pioggia: il radar come pluviometro (celle di 5 km)

- Giorni con radar e previsioni: 45 (piovosi: 23), dal 2026-10-15 al 2026-12-18
- Fattori attivi: BOLAM|0, BOLAM|1, BOLAM|2, MOLOCH|1, WRF CIMA|0, WRF CIMA|1
- Pesi attivi per le scadenze (giorni): 0, 1

| Modello · giorno | Errore grezzo | Errore corretto |
|---|---|---|
| BOLAM · 0 | 0.386 | 0.383 |
| BOLAM · 1 | 0.404 | 0.398 |
| BOLAM · 2 | 0.547 | 0.534 |
| MOLOCH · 1 | 0.424 | 0.384 |
| WRF CIMA · 0 | 0.394 | 0.393 |
| WRF CIMA · 1 | 0.554 | 0.508 |
| WRF ItaliaMeteo · 0 | 0.202 | 0.211 |
| WRF ItaliaMeteo · 1 | 0.300 | 0.301 |
| WRF ItaliaMeteo · 2 | 0.468 | 0.493 |

| Giorno | Pesi di partenza | Pesi appresi |
|---|---|---|
| 0 | 0.365 | 0.364 |
| 1 | 0.422 | 0.410 |
| 2 | 0.419 | 0.433 |

(errore medio sulla radice della pioggia del giorno, ultimi giorni tenuti da parte)
