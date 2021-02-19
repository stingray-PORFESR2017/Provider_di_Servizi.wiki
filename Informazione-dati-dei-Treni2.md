Informazioni Treani Italia
========

Base URL: 
https://stingray.isti.cnr.it:8443/serviziosupervisionestazione/pis/viaggiatreno/

Elenco Stazioni
---------------
https://stingray.isti.cnr.it:8443/serviziosupervisionestazione/pis/viaggiatreno/elencostazioni/
scarica elenco stazioni formato geojson


La chiamata di autocompletamento è
https://stingray.isti.cnr.it:8443/serviziosupervisionestazione/pis/viaggiatreno/autocompletaStazione/[stringa]
o anche (qual'è la differenza?)
https://stingray.isti.cnr.it:8443/serviziosupervisionestazione/pis/viaggiatreno/autocompletaStazioneNTS/[stringa]

Risposta testuale separata dal carattere di pipe (|)


In alternativa questa ricerca mostra informazioni più complete in json
https://stingray.isti.cnr.it:8443/serviziosupervisionestazione/pis/viaggiatreno/cercaStazione/[stringa]

O ancora, elenco stazioni per regione
https://stingray.isti.cnr.it:8443/serviziosupervisionestazione/pis/viaggiatreno/elencoStazioni/[idRegione]

Dettagli Stazione
-----------------
Trova la regione di appartenenza (esempio Oristano)
https://stingray.isti.cnr.it:8443/serviziosupervisionestazione/pis/viaggiatreno/regione/S12878 (restituisce il valore 20)

Dettagli per la stazione di Oristano
https://stingray.isti.cnr.it:8443/serviziosupervisionestazione/pis/viaggiatreno/dettaglioStazione/S12878/20
(codice_stazione/regione)

Vedi stazioni_coord.tsv per un dump contenente le coordinate, e stazioni_coord.geojson per la conversione (effettuata con geojson.io).

Stringhe varie
-------
Per ottenere stringhe in una determinata lingua che traducono le proprietà usate
https://stingray.isti.cnr.it:8443/serviziosupervisionestazione/pis/viaggiatreno/language/{lingua}

Vedi stringsIT.tsv per l'esempio italiano.


Dettagli viaggio
----------------
Elenco stazioni con stato per ognuna
https://stingray.isti.cnr.it:8443/serviziosupervisionestazione/pis/viaggiatreno/tratteCanvas/[codPartenza]/[codTreno]
dove:
- codPartenza è il codice trenitalia della stazione di partenza del treno
- codTreno è il codice del treno che parte dalla stazione richiesta
(se si vuole sapere lo status del treno 666 a Brignole, richiedere La Spezia Centrale (S06000) più il treno (666)

Gli orari sono in UNIX Timestamp con millisecondi (!!!), quindi basta togliere i tre zeri finali e convertirli nell'orario "normale".

Situazione treno
---------

https://stingray.isti.cnr.it:8443/serviziosupervisionestazione/pis/viaggiatreno/andamentoTreno/[codPartenza]/[codTreno]

Simile a tratteCanvas.

Trova stazione di partenza da codice treno
-----------
La chiamata di autocompletamento è
https://stingray.isti.cnr.it:8443/serviziosupervisionestazione/pis/viaggiatreno/cercaNumeroTrenoTrenoAutocomplete/[codTreno]

dove codTreno è il codice del treno. Ad esempio il treno 666 restituisce una stringa del tipo
666 - LA SPEZIA CENTRALE|666-S06000
dove LA SPEZIA CENTRALE e S06000 si riferiscono alla stazione di partenza

In json invece è
https://stingray.isti.cnr.it:8443/serviziosupervisionestazione/pis/viaggiatreno/cercaNumeroTreno/666

Varie
-------
Situazione meteo in diverse città
https://stingray.isti.cnr.it:8443/serviziosupervisionestazione/pis/viaggiatreno/datimeteo/0

0 richiede per tutta Italia, altrimenti usare l'id della Regione (funziona solo per certe stazioni)

Notizie sulla rete
https://stingray.isti.cnr.it:8443/serviziosupervisionestazione/pis/viaggiatreno/news/0/[lingua]
Ugualmente, 0 per tutta italia, altrimenti per regione. Lingua è il codice di due lettere (it/en/..)

Treni circolanti in un dato momento
https://stingray.isti.cnr.it:8443/serviziosupervisionestazione/pis/viaggiatreno/statistiche/[timestamp]

Da documentare
-------------

// GET <baseurl>/property/{name}

// GET <baseurl>/elencoTratte/{idRegione}/{zoomlevel}/{categoriaTreni}/{catAV}/{timestamp}

// GET <baseurl>/partenze/{codiceStazione}/{orario}

// GET <baseurl>/arrivi/{codiceStazione}/{orario}

// GET <baseurl>/elencoStazioniCitta/{stazione}

// GET <baseurl>/dettagliTratta/{idRegione}/{idTrattaAB}/{idTrattaBA}/{categoriaTreni}/{catAV}

// GET <baseurl>/dettaglioProgrammaOrario/{dataDa}/{dataA}/{idStazionePartenza}/{idStazioneArrivo}

// GET <baseurl>/soluzioniViaggioNew/{codLocOrig}/{codLocDest}/{date}

// GET <baseurl>/cercaProgrammaOrarioDestinazioneAutocomplete/{idStazionePartenza}

// GET <baseurl>/cercaProgrammaOrarioOrigineAutocomplete/{idStazioneArrivo}

// GET <baseurl>/dettaglioViaggio/{idStazioneDa}/{idStazioneA}

