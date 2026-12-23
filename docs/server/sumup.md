# Pagamenti con SumUp

Sagrest può inviare l'importo dell'ordine direttamente a un lettore di carte **SumUp Solo**: il cassiere non deve digitarlo e il pagamento viene collegato all'ordine.

Per utilizzare questa funzione servono:

* un account SumUp con il relativo **API Token** e **Merchant Code**
* uno o più lettori SumUp Solo
* una **connessione a Internet**, sia per il server sia per i lettori

La configurazione si effettua dalla pagina [Amministrazione di sistema](/docs/server/amministrazione.md), nella sezione `Elenco dispositivi collegati`.

informazioni

Per configurare account e lettori serve il permesso `Gestione integrazioni di pagamento`. Per avviare pagamenti dalla dashboard serve `Gestione pagamenti elettronici`. Vedi [Utenti](/docs/server/utenti.md#permessi).

## Collegare un account SumUp[​](#collegare-un-account-sumup "Link diretto a Collegare un account SumUp")

1. Premere `Gestisci integrazioni`.
2. Nella sezione `Account SumUp`, inserire `API Token` e `Merchant Code`.
3. Premere `Aggiungi account`.
4. Verificare che lo stato dell'account sia `Connesso`.



pericolo

L'API Token permette di operare sull'account SumUp. Non condividerlo e non inviarlo tramite chat o email.

## Collegare un lettore SumUp[​](#collegare-un-lettore-sumup "Link diretto a Collegare un lettore SumUp")

1. Sul lettore, avviare la procedura di accoppiamento tramite API, che mostra un **codice di accoppiamento**.
2. In Sagrest, premere `Aggiungi dispositivo`.
3. Selezionare `SumUp` come tipo di dispositivo e scegliere l'account.
4. Inserire il codice mostrato dal lettore e premere `Accoppia dispositivo`.



## Controllare lo stato dei lettori[​](#controllare-lo-stato-dei-lettori "Link diretto a Controllare lo stato dei lettori")

Per ogni lettore vengono mostrati lo stato, il livello e la temperatura della batteria e il tipo di connessione.



I dati vengono aggiornati periodicamente. Per aggiornarli subito, aprire `Gestisci integrazioni` e premere `Aggiorna dispositivi`.

## Usare il lettore in cassa[​](#usare-il-lettore-in-cassa "Link diretto a Usare il lettore in cassa")

1. Nella pagina [Metodi di pagamento](/docs/server/metodiPagamento.md), attivare `Usa POS` sul metodo utilizzato per le carte.
2. Su ogni cassa, aprire `Impostazioni` e scegliere il lettore nel campo `POS da utilizzare`. Vedi [Impostazioni della cassa](/docs/client/introduzione.md#impostazioni-della-cassa).

Quando il cassiere preme quel metodo di pagamento, l'importo compare sul lettore. L'esito viene gestito in due modi:

* **Server degli ordini online connesso**: la cassa riceve l'esito in automatico e chiude l'ordine.
* **Server degli ordini online non connesso**: la cassa chiede al cassiere se la transazione è riuscita. Controllare il lettore prima di rispondere.

warning

Se la cassa segnala che l'esito del pagamento è sconosciuto, **controllare sul lettore** se la carta è stata addebitata prima di riprovare.

## Fare un pagamento dalla dashboard[​](#fare-un-pagamento-dalla-dashboard "Link diretto a Fare un pagamento dalla dashboard")

Il pulsante `Pagamento` di un lettore avvia una transazione senza passare dalla cassa, ad esempio per provare il collegamento. Inserire l'importo e, se serve, il progressivo dell'ordine, quindi premere `Avvia pagamento`.



warning

Il pagamento è **reale**: la carta viene addebitata. L'operazione non registra e non chiude alcun ordine.

## Rimborsi su carta[​](#rimborsi-su-carta "Link diretto a Rimborsi su carta")

Con la [fiscalizzazione CassaPlus](/docs/server/cassaplus.md) attiva, quando si annulla o si rende un ordine pagato con il lettore, Sagrest emette il documento fiscale e poi rimborsa la carta tramite SumUp.

Se il documento viene emesso ma il rimborso non riesce, la cassa mostra `RIMBORSO NON RIUSCITO`. **Non restituire contanti**: riprovare subito, oppure più tardi richiamando l'ordine dal suo numero.

Senza fiscalizzazione il rimborso non è automatico: va eseguito da SumUp.

## Scollegare un lettore o un account[​](#scollegare-un-lettore-o-un-account "Link diretto a Scollegare un lettore o un account")

* Per scollegare un lettore, premere `Disconnetti` nel suo riquadro.
* Per rimuovere un account, aprire `Gestisci integrazioni` e premere il cestino nella riga dell'account.

## Risoluzione dei problemi con SumUp[​](#risoluzione-dei-problemi-con-sumup "Link diretto a Risoluzione dei problemi con SumUp")

| Problema                                       | Cosa fare                                                      |
| ---------------------------------------------- | -------------------------------------------------------------- |
| Il lettore non è raggiungibile                 | Controllare che sia acceso, carico e connesso a Internet.      |
| Il lettore ha già un pagamento in corso        | Concluderlo o annullarlo sul lettore, poi riprovare.           |
| Il pulsante della carta è disattivato in cassa | Controllare il POS scelto nelle impostazioni della cassa.      |
| L'account non si connette                      | Verificare token, Merchant Code e connessione a Internet.      |
| Il collegamento resta bloccato                 | In `Gestisci integrazioni`, premere `Reset forzato SDK SumUp`. |

Se l'opzione [`Limita utilizzo di connessione a internet`](/docs/server/opzioni.md#connessione-a-internet) è attiva, lo stato dei lettori viene aggiornato meno spesso e SumUp non viene ricollegato in automatico dopo un'interruzione.
