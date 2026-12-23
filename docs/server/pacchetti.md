# Pacchetti

&#x20;In questa sezione è possibile creare e gestire i “pacchetti”. Un **pacchetto** può essere definito come un raggruppamento (insieme) di prodotti il cui prezzo complessivo di vendita risulta scontato e inferiore rispetto alla somma dei prezzi dei singoli prodotti costituenti il suddetto pacchetto. Un pacchetto permette di personalizzare la scelta e la combinazione dei prodotti che lo costituiscono.<br /><!-- -->Tipicamente, un pacchetto è costituito da prodotti appartenenti a categorie diverse (es. primi, secondi, panini, dolci, bibite, etc): all'interno di ciascuna di tali categorie possono essere presenti varie proposte di prodotti tra cui scegliere.

informazioni

Le modifiche sono bloccate finché ci sono casse connesse. Per disconnetterle, vedi [Amministrazione di sistema](/docs/server/amministrazione.md#gestione-client-connessi).

Si veda il seguente esempio: *Pacchetto “Panino + Bibita”*.<br />**

* Il pacchetto “Panino + Bibita”, che include un panino e una bibita, sarà venduto ad un prezzo inferiore rispetto alla somma dei prezzi di panino e bibita acquistati singolarmente

* *STEP 1*: la categoria/elemento “Panino” consente la scelta tra due tipologie di panino: per esempio

  <!-- -->

  * Pane e strinù
  * Panino con porchetta
    <br />
    N.B. è obbligatorio effettuare una scelta tra i due elementi panino proposti per poter procedere

* *STEP 2*: la categoria/elemento “Bibita” consente la scelta tra quattro tipologie di bibite: esempio

  <!-- -->

  * Acqua naturale 0,5L
  * Acqua frizzante 0,5L
  * The limone
  * The pesca
    <br />
    N.B. è obbligatorio effettuare una scelta tra i quattro elementi bibita proposti per poter procedere e chiudere il confezionamento del pacchetto

* Dopo aver scelto i due prodotti costituenti il pacchetto, questo viene aggiunto all'ordine

Oltre ai prodotti da scegliere obbligatoriamente, un pacchetto può presentare elementi la cui scelta sarà **opzionale**: in tal caso, l'utente può decidere se includere o meno tali elementi nel pacchetto (es. *dolci*, vedi figura sottostante).<br />**

## Creare un nuovo pacchetto[​](#creare-un-nuovo-pacchetto "Link diretto a Creare un nuovo pacchetto")

<br /><!-- -->Per creare un nuovo pacchetto, premere il pulsante `Aggiungi pacchetto` e compilare il form con i dati richiesti:

* **Nome**: inserire il nome del pacchetto

* **Categoria**: selezionare la categoria a cui appartiene il pacchetto. Se non esiste una categoria adatta, crearla prima dalla pagina [Categorie](/docs/server/categorie.md).

* **Prezzo del pacchetto**: è possibile selezionare 2 diverse modalità per il calcolo del prezzo del pacchetto:

  <!-- -->

  * **Prezzo fisso**: inserire nel campo successivo il prezzo fisso del pacchetto. Il cliente pagherà sempre questo prezzo, indipendentemente dal prezzo dei prodotti inclusi nel pacchetto.
  * **Somma prezzi prodotti**: il prezzo del pacchetto sarà uguale alla somma dei prezzi dei prodotti scelti, meno uno sconto. Compilare **uno solo** dei campi `Sconto %` e `Sconto €`.

warning

Il nome dei pacchetti deve essere **univoco**. Non è possibile creare due pacchetti con lo stesso nome.

informazioni

Se il prezzo fisso di un pacchetto è intero, non è necessario inserire i decimali.

A questo punto, una volta premuto il pulsante di conferma, sarà possibile vedere una nuova riga nella tabella dei pacchetti.<br /><!-- -->Per poter aggiungere i prodotti al pacchetto, premere il pulsante di modifica *(matita stilizzata)* nella riga corrispondente al pacchetto appena creato. Si aprirà una finestra simile a quella di aggiunta, con in più la sezione per gli elementi:<br /><br /><!-- -->Per aggiungere un nuovo elemento, premere il pulsante `Aggiungi elemento` e compilare il form con i dati richiesti:<br />

* **Nome**: inserire il nome mostrato durante la scelta, ad esempio "Bibita"
* **Obbligatorio**: disattivarlo se il cliente può rinunciare a questo elemento
* **Prodotti selezionabili**: scegliere uno o più prodotti tra quelli proposti, raggruppati per categoria

Premere `Salva elemento` per ogni elemento. Alla fine, premere `Salva` per confermare il pacchetto.

suggerimento

Se un elemento ha una sola scelta possibile, la cassa può saltare la domanda: attivare `Salta la selezione di un elemento di un bundle se è presente una sola scelta` nelle [impostazioni della cassa](/docs/client/introduzione.md#impostazioni-della-cassa).

### Esempio[​](#esempio "Link diretto a Esempio")

Di seguito, un video che mostra la creazione di un pacchetto con 3 elementi.

informazioni

Il video è stato registrato con una versione precedente del programma, quindi l'interfaccia potrebbe essere leggermente diversa da quella attuale, ma la procedura è la stessa.

<!-- -->

[Sagrest - Aggiunta pacchetti](https://peertube.uno/videos/embed/wkya4AbrojqhCiMWwFkBEg?muted=1\&warningTitle=0\&peertubeLink=0\&p2p=0)

In caso di problemi con il caricamento del video, prova a<!-- --> [scaricarlo premendo qui](/video/server/bundles_add.mp4).

## Modificare un pacchetto[​](#modificare-un-pacchetto "Link diretto a Modificare un pacchetto")

Per modificare un pacchetto, premere il pulsante di modifica *(matita stilizzata)* nella riga corrispondente al pacchetto che si intende modificare.<br /><!-- -->Compilare il form con i dati richiesti e premere il pulsante `Salva` per confermare le modifiche.

## Pacchetti e scontrini fiscali[​](#pacchetti-e-scontrini-fiscali "Link diretto a Pacchetti e scontrini fiscali")

Con la [fiscalizzazione CassaPlus](/docs/server/cassaplus.md) attiva:

* sullo scontrino compare una riga per ogni prodotto scelto, con la propria aliquota IVA
* lo sconto del pacchetto viene ripartito tra i suoi prodotti
* dopo l'emissione dello scontrino non è possibile cambiare le scelte, ma solo rendere il **pacchetto intero**

## Eliminare un pacchetto[​](#eliminare-un-pacchetto "Link diretto a Eliminare un pacchetto")

Un pacchetto si può eliminare solo quando non contiene più elementi:

1. Aprire il pacchetto con il pulsante di modifica *(matita stilizzata)*.
2. Premere il cestino accanto a ogni elemento e confermare.
3. Chiudere la finestra e premere il pulsante di eliminazione *(cestino stilizzato)* nella riga corrispondente al pacchetto che si intende eliminare.

pericolo

Un pacchetto **già ordinato non può essere eliminato**, e lo stesso vale per i suoi elementi già scelti in un ordine. Viene mostrato un messaggio di errore.<br /><!-- -->Per non venderlo più, non inserirlo nei nuovi menù.
