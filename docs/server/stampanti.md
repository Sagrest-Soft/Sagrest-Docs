# Stampanti

&#x20;In questa sezione è possibile gestire le stampanti registrate all'interno del gestionale. Ognuna rappresenta un punto di stampa, ad esempio cucina o bar: il dispositivo reale si associa poi nelle [impostazioni di ogni cassa](/docs/client/introduzione.md#impostazioni-della-cassa).

informazioni

Le modifiche sono bloccate finché ci sono casse connesse. Per disconnetterle, vedi [Amministrazione di sistema](/docs/server/amministrazione.md#gestione-client-connessi).

## Creare una nuova stampante[​](#creare-una-nuova-stampante "Link diretto a Creare una nuova stampante")

<br /><!-- -->Per creare una nuova stampante, premere il pulsante `Aggiungi stampante` e compilare il form con i dati richiesti:

* **Nome**: inserire il nome della stampante
* **Dividi i prodotti presenti nei pacchetti**: se attivato, ogni prodotto di un pacchetto viene stampato singolarmente, come se fosse stato ordinato da solo. Se disattivato, i prodotti vengono stampati insieme, sotto il nome del pacchetto.
* **Stampante fiscale**: attivarlo per la stampante degli scontrini [(vedi sezione dedicata)](#stampante-fiscale)
* **Stampa gli sconti**: se attivato, vengono stampati anche gli sconti applicati all'ordine
* **Categorie**: selezionare le categorie di prodotti che verranno stampati da quella stampante

warning

Il nome delle stampanti deve essere **univoco**. Non è possibile creare due stampanti con lo stesso nome.

## Stampante fiscale[​](#stampante-fiscale "Link diretto a Stampante fiscale")

La stampante fiscale stampa gli scontrini emessi con la [fiscalizzazione CassaPlus](/docs/server/cassaplus.md). Stampa sempre gli sconti e divide sempre i prodotti dei pacchetti: queste due opzioni non sono modificabili.

warning

Quando la fiscalizzazione è attiva deve esistere **almeno una stampante fiscale**. L'ultima rimasta non può essere eliminata né trasformata in una stampante normale.

## Modificare una stampante[​](#modificare-una-stampante "Link diretto a Modificare una stampante")

Per modificare una stampante, premere il pulsante di modifica *(matita stilizzata)* nella riga corrispondente alla stampante che si intende modificare.<br /><!-- -->Compilare il form con i dati richiesti e premere il pulsante `Salva modifiche` per confermare le modifiche.

## Eliminare una stampante[​](#eliminare-una-stampante "Link diretto a Eliminare una stampante")

Per eliminare una stampante, premere il pulsante di eliminazione *(cestino stilizzato)* nella riga corrispondente alla stampante che si intende eliminare.
