---
sidebar_position: 3
---

# Pacchetti
![](/img/server/bundles.png)
In questa sezione è possibile creare e gestire i “pacchetti”.
Un **pacchetto** può essere definito come un raggruppamento (insieme) di prodotti il cui prezzo complessivo di vendita
risulta scontato e inferiore rispetto alla somma dei prezzi dei singoli prodotti costituenti il suddetto pacchetto.
Un pacchetto permette di personalizzare la scelta e la combinazione dei prodotti che lo costituiscono.  
Tipicamente, un pacchetto è costituito da prodotti appartenenti a categorie diverse (es. primi, secondi, panini, dolci, bibite, etc):
all'interno di ciascuna di tali categorie possono essere presenti varie proposte di prodotti tra cui scegliere.

:::info
Le modifiche sono bloccate finché ci sono casse connesse. Per disconnetterle, vedi [Amministrazione di sistema](amministrazione.md#gestione-client-connessi).
:::

Si veda il seguente esempio: *Pacchetto “Panino + Bibita”*.  
*![](/img/server/bundles_example.svg)*  

- Il pacchetto “Panino + Bibita”, che include un panino e una bibita, sarà venduto ad un prezzo inferiore rispetto alla somma
dei prezzi di panino e bibita acquistati singolarmente
- *STEP 1*: la categoria/elemento “Panino” consente la scelta tra due tipologie di panino: per esempio
  -	Pane e strinù
  - Panino con porchetta  
  <ins>N.B. è obbligatorio effettuare una scelta tra i due elementi panino proposti per poter procedere</ins>
- *STEP 2*: la categoria/elemento “Bibita” consente la scelta tra quattro tipologie di bibite: esempio
  - Acqua naturale 0,5L
  - Acqua frizzante 0,5L
  - The limone
  - The pesca  
  <ins>N.B. è obbligatorio effettuare una scelta tra i quattro elementi bibita proposti per poter procedere e chiudere il confezionamento del pacchetto</ins>
- Dopo aver scelto i due prodotti costituenti il pacchetto, questo viene aggiunto all'ordine

Oltre ai prodotti da scegliere obbligatoriamente, un pacchetto può presentare elementi la cui scelta sarà **opzionale**:
in tal caso, l'utente può decidere se includere o meno tali elementi nel pacchetto (es. _dolci_, vedi figura sottostante).  
*![](/img/server/bundles_example_optional.svg)*  

## Creare un nuovo pacchetto
![](/img/server/bundles_add.png)  
Per creare un nuovo pacchetto, premere il pulsante `Aggiungi pacchetto` e compilare il form con i dati richiesti:
- **Nome**: inserire il nome del pacchetto
- **Categoria**: selezionare la categoria a cui appartiene il pacchetto. Se non esiste una categoria adatta, crearla prima dalla pagina [Categorie](categorie.md).
- **Prezzo del pacchetto**: è possibile selezionare 2 diverse modalità per il calcolo del prezzo del pacchetto:
  - **Prezzo fisso**: inserire nel campo successivo il prezzo fisso del pacchetto. Il cliente pagherà sempre questo prezzo, indipendentemente dal prezzo dei prodotti inclusi nel pacchetto.
  - **Somma prezzi prodotti**: il prezzo del pacchetto sarà uguale alla somma dei prezzi dei prodotti scelti, meno uno sconto. Compilare **uno solo** dei campi `Sconto %` e `Sconto €`.

:::warning
Il nome dei pacchetti deve essere **univoco**. Non è possibile creare due pacchetti con lo stesso nome.
:::

:::info
Se il prezzo fisso di un pacchetto è intero, non è necessario inserire i decimali.
:::

A questo punto, una volta premuto il pulsante di conferma, sarà possibile vedere una nuova riga nella tabella dei pacchetti.  
Per poter aggiungere i prodotti al pacchetto, premere il pulsante di modifica _(matita stilizzata)_ nella riga corrispondente al pacchetto appena creato. Si aprirà una finestra simile a quella di aggiunta, con in più la sezione per gli elementi:  
![Modifica di un pacchetto, con i suoi elementi](/img/server/bundles_edit.png)  
Per aggiungere un nuovo elemento, premere il pulsante `Aggiungi elemento` e compilare il form con i dati richiesti:  
![Aggiunta di un elemento al pacchetto](/img/server/bundles_add_element.png)  
- **Nome**: inserire il nome mostrato durante la scelta, ad esempio "Bibita"
- **Obbligatorio**: disattivarlo se il cliente può rinunciare a questo elemento
- **Prodotti selezionabili**: scegliere uno o più prodotti tra quelli proposti, raggruppati per categoria

Premere `Salva elemento` per ogni elemento. Alla fine, premere `Salva` per confermare il pacchetto.  

:::tip
Se un elemento ha una sola scelta possibile, la cassa può saltare la domanda: attivare `Salta la selezione di un elemento di un bundle se è presente una sola scelta` nelle [impostazioni della cassa](/docs/client/introduzione#impostazioni-della-cassa).
:::

### Esempio
Di seguito, un video che mostra la creazione di un pacchetto con 3 elementi.

:::info
Il video è stato registrato con una versione precedente del programma, quindi l'interfaccia potrebbe essere leggermente diversa da quella attuale, ma la procedura è la stessa.
:::

import PeertubeVideo from '@site/src/components/PeertubeVideo';

<PeertubeVideo 
  videoId="wkya4AbrojqhCiMWwFkBEg" 
  title="Sagrest - Aggiunta pacchetti"
  fallbackVideoPath="/video/server/bundles_add.mp4"
/>

## Modificare un pacchetto
Per modificare un pacchetto, premere il pulsante di modifica _(matita stilizzata)_ nella riga corrispondente al pacchetto che si intende modificare.  
Compilare il form con i dati richiesti e premere il pulsante `Salva` per confermare le modifiche.

## Pacchetti e scontrini fiscali
Con la [fiscalizzazione CassaPlus](cassaplus.md) attiva:
- sullo scontrino compare una riga per ogni prodotto scelto, con la propria aliquota IVA
- lo sconto del pacchetto viene ripartito tra i suoi prodotti
- dopo l'emissione dello scontrino non è possibile cambiare le scelte, ma solo rendere il **pacchetto intero**

## Eliminare un pacchetto
Un pacchetto si può eliminare solo quando non contiene più elementi:
1. Aprire il pacchetto con il pulsante di modifica _(matita stilizzata)_.
2. Premere il cestino accanto a ogni elemento e confermare.
3. Chiudere la finestra e premere il pulsante di eliminazione _(cestino stilizzato)_ nella riga corrispondente al pacchetto che si intende eliminare.

:::danger
Un pacchetto **già ordinato non può essere eliminato**, e lo stesso vale per i suoi elementi già scelti in un ordine. Viene mostrato un messaggio di errore.  
Per non venderlo più, non inserirlo nei nuovi menù.
:::
