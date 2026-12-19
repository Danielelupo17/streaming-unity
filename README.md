# Schermo+ · interfaccia TV

Sito statico per navigare una raccolta personale con il telecomando: stagioni sempre visibili, episodi selezionabili e lettore HTML5.

## Configurare il catalogo

Modifica `catalog.js`: cambia il titolo e la descrizione, poi sostituisci i valori `url: ""` con URL diretti ai tuoi video o stream autorizzati. Ogni stagione può avere quanti episodi vuoi.

Gli URL devono puntare al file multimediale riproducibile, non alla pagina web che lo contiene. MP4 e WebM sono le opzioni più compatibili; il supporto HLS (`.m3u8`) dipende dal browser Fire TV e dal server. Questo prototipo non include un servizio di autenticazione o un proxy.

Il repository è pubblico e GitHub Pages pubblica anche `catalog.js`: non inserire password, token o URL privati. Prima di caricare URL reali, controlla che siano destinati a essere pubblici. Per sorgenti riservate serve un servizio autenticato, non un segreto nel codice della pagina.

## GitHub Pages

Pubblicazione configurata da `main` / root. Il sito non richiede build o dipendenze.
