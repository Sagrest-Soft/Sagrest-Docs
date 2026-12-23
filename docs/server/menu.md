# Menù

&#x20;In questa sezione è possibile gestire i menù registrati all'interno del gestionale.

## Creare un nuovo menù[​](#creare-un-nuovo-menù "Link diretto a Creare un nuovo menù")

<br /><!-- -->Per creare un nuovo menù, premere il pulsante `Aggiungi menù` e compilare il form con i dati richiesti:

* **Nome**: inserire il nome del menù
* **Data**: selezionare la data nella quale il menù sarà utilizzato. Questo valore non è vincolante per l'utilizzo del menù, ma può essere utile per tenere traccia delle vendite in relazione ai giorni dell'evento. Si può inserire una data nel formato `gg/mm/aaaa` oppure selezionarla dal calendario `(premendo sull'icona del calendario)`.

warning

Il nome dei menù deve essere **univoco**. Non è possibile creare due menù con lo stesso nome.

warning

Se è presente un menù con nome "**TEST**", questo non sarà conteggiato nel report generale di tutti i menù.<br /><!-- -->Per ulteriori informazioni, consultare la sezione [Report](/docs/server/report.md).

Una volta premuto il pulsante di conferma, sarà possibile vedere una nuova riga nella tabella dei menù.<br /><!-- -->A questo punto, per poter aggiungere i prodotti al menù, premere il pulsante di modifica *(matita stilizzata)* nella riga corrispondente al menù appena creato oppure premere sul nome del menù. A questo punto si verrà reindirizzati alla pagina di gestione del menù, simile a quella indicata di seguito:<br />

## Duplicare un menù[​](#duplicare-un-menù "Link diretto a Duplicare un menù")

Per gli eventi di più giorni, è possibile creare un menù partendo da uno esistente:

1. Premere il pulsante `Duplica menù`.
2. Selezionare il **menù di partenza** e inserire **nome** e **data** del nuovo menù.
3. Attivare `Mantieni quantità prodotti rimanenti` per copiare anche le rimanenze attuali.
4. Premere `Duplica menù` per confermare.



## Importare un menù con l'AI[​](#importare-un-menù-con-lai "Link diretto a Importare un menù con l'AI")

Il pulsante `Importa menù con AI` permette di creare un menù partendo dalla foto di un listino. È visibile solo se SagrestAI è attivo. Per la procedura, vedi [Importare un menù da una foto](/docs/server/sagrestai.md#importare-un-men%C3%B9-da-una-foto).

## Attivazione automatica online[​](#attivazione-automatica-online "Link diretto a Attivazione automatica online")

È possibile programmare il momento in cui un menù diventa quello mostrato nella pagina degli [ordini online](/docs/online/introduzione.md). Nella pagina di gestione del menù, impostare data e ora nel campo `Attivazione automatica online` e premere `Modifica`. Per annullare la programmazione, premere `Rimuovi`.

Se il server è spento all'orario indicato, il menù viene attivato al primo avvio successivo.

## Consultare gli ordini di un menù[​](#consultare-gli-ordini-di-un-menù "Link diretto a Consultare gli ordini di un menù")

Premere il pulsante azzurro *(forchetta e coltello)* nella riga del menù per aprire l'[elenco degli ordini](/docs/server/ordini.md).

## Aggiunta di prodotti al menù[​](#aggiunta-di-prodotti-al-menù "Link diretto a Aggiunta di prodotti al menù")

Per aggiungere un prodotto o un pacchetto al menù, seguire le seguenti istruzioni:

1. Raggiungere la pagina di gestione del menù [(vedi sezione dedicata)](#raggiungere-la-pagina-di-gestione-del-men%C3%B9)
2. Se si vuole aggiungere un prodotto o un pacchetto, premere il pulsante `Aggiungi singolo elemento` e compilare il modulo con i dati richiesti. **La quantità non è necessaria**.
3. Se si vuole aggiungere contemporaneamente più prodotti o pacchetti, premere la lista a discesa sotto al titolo `Elementi`, selezionare il prodotto o il pacchetto desiderato e premere il pulsante `Aggiungi`.&#x20;

Per cambiare l'ordine degli elementi, trascinare le righe utilizzando il simbolo `☰`.

## Modifica delle rimanenze di un prodotto o un pacchetto[​](#modifica-delle-rimanenze-di-un-prodotto-o-un-pacchetto "Link diretto a Modifica delle rimanenze di un prodotto o un pacchetto")

Per modificare le rimanenze di un prodotto o un pacchetto all'interno di un menù, raggiungere la pagina di gestione del menù [(vedi sezione dedicata)](#raggiungere-la-pagina-di-gestione-del-men%C3%B9) e inserire un valore nel campo corrispondente, nella colonna "Rimanenti" della tabella, e premere il tasto `Modifica`.<br /><!-- -->Per impostare le rimanenze a **illimitate**, inserire il valore `-1` oppure svuotare il campo di inserimento e premere il tasto `Modifica`.



informazioni

Per *impedire l'ordine online di un prodotto o un pacchetto*, abilitare il check "**Nascosto online**" per quell'elemento.

## Raggiungere la pagina di gestione del menù[​](#raggiungere-la-pagina-di-gestione-del-menù "Link diretto a Raggiungere la pagina di gestione del menù")

Per modificare un menù, le rimanenze e gli elementi che contiene, premere il pulsante di modifica *(matita stilizzata)* nella riga corrispondente al menù che si intende modificare.

## Eliminare un menù[​](#eliminare-un-menù "Link diretto a Eliminare un menù")

Per eliminare un menù, premere il pulsante di eliminazione *(cestino stilizzato)* nella riga corrispondente al menù che si intende eliminare.

pericolo

Per eliminare un menù, **non devono esserci ordini all'interno di esso**. In caso contrario, viene mostrato un messaggio di errore e il menù non viene eliminato.<br /><!-- -->Gli ordini si eliminano dalla [cassa](/docs/client/introduzione.md#modificare-o-eliminare-un-ordine). L'operazione è definitiva e li toglie anche dai report.

Con la [fiscalizzazione](/docs/server/cassaplus.md) attiva non è possibile eliminare i menù.
