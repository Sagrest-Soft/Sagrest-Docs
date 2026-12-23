# Utilizzo della cassa

Il **client** è il programma installato sui computer delle casse. Permette di registrare gli ordini, incassare i pagamenti e stampare comande e scontrini. Per funzionare deve essere collegato al [server locale](/docs/server/introduzione.md).

## Primo collegamento al server[​](#primo-collegamento-al-server "Link diretto a Primo collegamento al server")

Al primo collegamento, la cassa mostra l'**impronta** del certificato del server. Serve a verificare di essere collegati al server corretto.

1. Dal computer dell'amministratore, aprire [Amministrazione di sistema](/docs/server/amministrazione.md#certificato-https) e cercare `Impronta chiave (casse)`.
2. Confrontare il valore con quello mostrato dalla cassa.
3. Se sono identici, premere `Le impronte coincidono, accetta`.

pericolo

Se in seguito la cassa segnala che il **certificato è cambiato**, non accettarlo subito. Chiedere all'amministratore se è stato rigenerato e confrontare di nuovo l'impronta.

## Accesso alla cassa[​](#accesso-alla-cassa "Link diretto a Accesso alla cassa")

Ogni cassiere accede con il proprio utente, lo stesso utilizzato per la dashboard:

1. Nella schermata `ACCESSO CASSA`, selezionare il proprio nome.
2. Inserire il **PIN**.
3. Premere `ACCEDI`.

Gli ordini registrati riportano il nome del cassiere. Per creare gli utenti o cambiare un PIN, vedi [Utenti](/docs/server/utenti.md).

Le funzioni disponibili dipendono dai [permessi per le casse](/docs/server/utenti.md#permessi-per-le-casse) dell'utente. Quelle non consentite sono nascoste o disattivate.

### Cambiare cassiere[​](#cambiare-cassiere "Link diretto a Cambiare cassiere")

Dal menu principale, premere `Esci` accanto al nome del cassiere. Il nuovo cassiere può quindi accedere con il proprio PIN.

### Quando viene richiesto di nuovo il PIN[​](#quando-viene-richiesto-di-nuovo-il-pin "Link diretto a Quando viene richiesto di nuovo il PIN")

* Dopo **2 ore** di inattività e, in ogni caso, dopo **24 ore** dall'accesso
* Se il PIN, lo username o i permessi per le casse dell'utente vengono modificati
* Se un amministratore termina l'accesso
* Se viene effettuato un altro accesso con lo stesso numero di cassa

### PIN errato[​](#pin-errato "Link diretto a PIN errato")

Dopo **5 tentativi errati**, l'accesso viene bloccato per 30 secondi. Se gli errori continuano, l'attesa raddoppia ogni volta, fino a 15 minuti. Se il PIN è stato dimenticato, un amministratore può [impostarne uno nuovo](/docs/server/utenti.md#modificare-un-utente-e-reset-del-pin).

## Menu principale[​](#menu-principale "Link diretto a Menu principale")

Dopo l'accesso, selezionare il [menù](/docs/server/menu.md) della serata e premere `Apri cassa`. Da questa schermata si possono aprire anche `Archivio ordini` e `Impostazioni`.

## Registrare un ordine[​](#registrare-un-ordine "Link diretto a Registrare un ordine")

1. Selezionare i prodotti e le quantità. Per i [pacchetti](/docs/server/pacchetti.md), scegliere i prodotti che li compongono.
2. Se richiesto, compilare `TAVOLO` e `CLIENTE`.
3. Applicare eventuali sconti.
4. Inserire l'`IMPORTO VERSATO` per calcolare il resto. Con la [fiscalizzazione](/docs/server/cassaplus.md) attiva, è obbligatorio per i pagamenti in contanti.
5. Premere il pulsante del **metodo di pagamento** per concludere e stampare l'ordine.

### Sconti e omaggi[​](#sconti-e-omaggi "Link diretto a Sconti e omaggi")

Il campo `SCONTO` accetta un valore in euro o in percentuale. Il pulsante `GRATIS` applica uno sconto del 100%.

### Parcheggiare un ordine[​](#parcheggiare-un-ordine "Link diretto a Parcheggiare un ordine")

`PARCHEGGIA ORDINE` mette da parte un ordine non ancora pagato, per servire il cliente successivo. Per riprenderlo, premere `RICHIAMA ORDINE` e inserire il suo numero.

### Ordini online[​](#ordini-online "Link diretto a Ordini online")

Quando il cliente comunica il codice del suo [ordine online](/docs/online/introduzione.md), premere `RICHIAMA ORDINE`, inserire il numero e procedere con il pagamento.

## Pagamento con carta[​](#pagamento-con-carta "Link diretto a Pagamento con carta")

Se la cassa è associata a un [lettore SumUp](/docs/server/sumup.md), premendo il metodo di pagamento con carta l'importo viene inviato al lettore. Attendere l'esito prima di fare altre operazioni.

Il pulsante `POS MANUALE`, se attivato, invia al lettore un importo a scelta. Richiede il permesso `Pagamento POS manuale`. **Non chiude e non stampa l'ordine.**

warning

Se la carta è stata addebitata ma l'ordine non è stato chiuso, premere di nuovo **lo stesso metodo di pagamento**: la carta non verrà addebitata una seconda volta.

## Modificare o eliminare un ordine[​](#modificare-o-eliminare-un-ordine "Link diretto a Modificare o eliminare un ordine")

1. Premere `RICHIAMA ORDINE` e inserire il numero dell'ordine.
2. Per modificarlo, cambiare i prodotti e confermare con il metodo di pagamento.
3. Per eliminarlo, premere `ELIMINA ORDINE`.

Per gli ordini registrati da un'altra cassa serve il permesso `Ordini di altre casse`.

Se è già stato emesso uno scontrino fiscale, sono possibili **solo resi o l'annullo completo**. Vedi [Resi e annulli](/docs/server/cassaplus.md#resi-e-annulli).

## Archivio ordini[​](#archivio-ordini "Link diretto a Archivio ordini")

L'archivio elenca gli ordini del menù selezionato. Da qui è possibile modificarli, eliminarli e, con la fiscalizzazione attiva, ristampare lo scontrino con `RISTAMPA SCONTRINO`.

## Impostazioni della cassa[​](#impostazioni-della-cassa "Link diretto a Impostazioni della cassa")

Le impostazioni valgono solo per la cassa sulla quale vengono modificate. Per aprirle serve il permesso `Impostazioni avanzate della cassa`; prima dell'accesso sono disponibili solo quelle di connessione.

| Sezione            | Contenuto                                                                                                            |
| ------------------ | -------------------------------------------------------------------------------------------------------------------- |
| **Configurazione** | Indirizzo del server, numero della cassa, aspetto dell'elenco prodotti, interfaccia touch, avviso di bassa rimanenza |
| **Stampanti**      | Dispositivo reale da utilizzare per ogni [stampante](/docs/server/stampanti.md) configurata nel server               |
| **Categorie**      | Categorie di prodotti da mostrare in questa cassa                                                                    |
| **POS**            | Lettore di carte da utilizzare e pulsante per il pagamento manuale                                                   |

warning

Ogni cassa deve avere un **ID diverso**. Se due casse usano lo stesso ID, l'accesso di una scollega l'altra.

Alcune opzioni utili:

* `Impedire di modificare gli ordini di altre casse`: ogni cassa può modificare solo i propri ordini, anche se l'utente ha il permesso `Ordini di altre casse`.
* `Permettere di non stampare un ordine modificato`: consente di salvare una modifica senza ristampare la comanda.
* `Salta la selezione di un elemento di un bundle se è presente una sola scelta`: velocizza l'inserimento dei pacchetti.
* `Dimentica il certificato del server`: fa chiedere di nuovo la conferma dell'impronta al collegamento successivo.

## Risoluzione dei problemi della cassa[​](#risoluzione-dei-problemi-della-cassa "Link diretto a Risoluzione dei problemi della cassa")

| Problema                                         | Cosa fare                                                                                                            |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| Un utente non compare nella schermata di accesso | Assegnargli il permesso [`Usare la cassa`](/docs/server/utenti.md#permessi-per-le-casse).                            |
| Un pulsante manca o è disattivato                | Controllare i permessi dell'utente.                                                                                  |
| Errore nella connessione al server               | Verificare che il server sia acceso, che la cassa sia in rete e che l'indirizzo sia corretto.                        |
| La connessione cade durante l'invio di un ordine | Attendere: la cassa controlla se l'ordine è stato registrato. **Non inserirlo di nuovo** prima dell'esito.           |
| Errore nella configurazione delle stampanti      | In `Impostazioni`, controllare il dispositivo associato a ogni stampante.                                            |
| Il lettore di carte non viene trovato            | Controllare il `POS da utilizzare` e lo [stato del lettore](/docs/server/sumup.md#controllare-lo-stato-dei-lettori). |
