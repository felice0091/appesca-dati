# Dati del mare per Appesca

`mare.json` si aggiorna da solo due volte al giorno: condizioni del mare previste per circa 7 giorni lungo l'Adriatico pugliese e promemoria di alcune regole di pesca.

**Prototipo sperimentale.** Non sostituisce i bollettini meteo-marini, le carte nautiche o le norme ufficiali. L'elenco delle regole non è completo. Nessuna garanzia di continuità.

## Fonti

- Mare, onde e plancton: *Generated using E.U. Copernicus Marine Service Information*. Valori estratti e riassunti per cella e per giorno.
  - MEDSEA_ANALYSISFORECAST_PHY_006_013, https://doi.org/10.48670/mds-00359
  - MEDSEA_ANALYSISFORECAST_BGC_006_014, https://doi.org/10.48670/mds-00358
  - MEDSEA_ANALYSISFORECAST_WAV_006_017, https://doi.org/10.48670/mds-00373
- Vento: ECMWF open data, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), modificato: massimo giornaliero nel punto più vicino a ogni cella. ECMWF non risponde di questa elaborazione.

## Se usi questi dati

I dati Copernicus Marine sono dell'Unione europea e restano soggetti alla loro [licenza](https://marine.copernicus.eu/user-corner/service-commitments-and-licence). In particolare:

- cita la fonte come sopra, in modo visibile, con i codici DOI;
- tieni traccia di come li usi e trasmetti lo stesso obbligo a chi li riceve da te;
- i dati sono forniti senza alcuna garanzia di qualità, precisione o disponibilità.
