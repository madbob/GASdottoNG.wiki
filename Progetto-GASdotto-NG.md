## Tool di progettazione e gestione del progetto
* 	Github (bug tracking, versioning)

## Architettura generale
* Server
    * Esegue tutte le elaborazioni e le operazioni sul DB
    * Fornisce al client i template html
    * Risponde alle richieste di dati del client
* Client
    * Gestisce la presentazione dei menu e dei dati; da confermare la struttura grafica dell'interfaccia
    * Gestisce l'acquisizione e la validazione dei dati

## Linguaggio
* 	Server: PHP
*       Client: JavaScript

## Framework di sviluppo:
* 	Server: Laravel
*       Client: Angular + Bootstrap

## DBMS
* 	MySQL
*       Query language ?

## Documentazione
*	Laravel

## Funzioni base
* 	Profilazione utenti: Laravel
* 	Logging ?
*       Gestione errori ?

## Next steps:
* 	Discussione datamodel
* 	Definizione di massima delle funzioni utente
* 	Scheletro progetto su Laravel/github: Bob + Maurizio

## Prossima riunione: 11/5/2015

## Struttura menu (bozza)
* Home
* Dati personali
    * Dati anagrafici
    * Movimenti contabili
    * Storico prenotazioni (per Fornitore)
* Gestione utenti
    * Inserimento
    * Aggiornamento
    * Interrogazioni
    * Elenchi
* Gestione fornitori
    * Inserimento
    * Aggiornamento
    * Interrogazioni
    * Listini
    * Tabelle Categorie e UM
* Ordini
    * Nuovo ordine
    * Situazione e aggiornamento
    * Report
    * Consegne
* Prenotazioni
* Gestione contabile
    * Tipi movimento
    * Nuovo movimento
    * Ricerca e aggiornamento
    * Aggiornamento saldi e chiusura periodi
* Gestione GAS
    * Dati generali
    * Link e contenuti
    * Importazione dati
    * Statistiche
    * Log
* Messaggi, notifiche, news
