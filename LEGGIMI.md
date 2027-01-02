# Dati elaborati - Calabria Meteo Lab

Ramo generato automaticamente da `.github/workflows/meteohub.yml`: non modificarlo a mano.

- `meteohub/ultima.json`, `meteohub/ultima.bin`: ultima corsa di MOLOCH, WRF ItaliaMeteo,
  WRF CIMA e BOLAM sulla Calabria (griglia di 0,02°).
- `meteohub/storico/AAAA/AAAA-MM-GG.npz`: le stesse previsioni su griglia di 0,1°, ogni giorno.
- `meteohub/mappe/`: media pesata dei modelli per le prossime 48 ore (un byte per valore), per le
  mappe meteo dell'app.
- `meteohub/temporali_zone.json`: CAPE e pioggia di ICON-2I ora per ora nelle zone di circa 20 km
  della Calabria, per il rischio temporali.
- `storico/`: osservazioni orarie delle stazioni e previsioni passate dei modelli nei loro punti.
- `correzioni/`: taratura delle previsioni con le stazioni (correzioni.json, rapporto.md).

Dati: ICON-2I (Agenzia ItaliaMeteo, ARPAE Emilia-Romagna), MOLOCH e BOLAM (CNR-ISAC),
WRF (Agenzia ItaliaMeteo, Fondazione CIMA, LaMMA),
dai dati aperti di MeteoHub - Agenzia ItaliaMeteo. Licenze CC BY 4.0 / CC BY-SA 4.0:
questi dati derivati sono distribuiti con licenza CC BY-SA 4.0.
Stazioni: rete della Protezione Civile in Calabria (MeteoHub, CC BY 4.0) e Meteostat
(CC BY-NC 4.0). Previsioni passate: Open-Meteo (CC BY 4.0).
