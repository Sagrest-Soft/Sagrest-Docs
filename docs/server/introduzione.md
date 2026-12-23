# Introduzione al server locale

Questa soluzione di gestione delle ordinazioni funziona grazie ad un server centrale e indipendente, installato nella rete locale, che coordina tutti i client (le casse) e comunica con il **[server remoto](/docs/online/introduzione.md)** per la funzione di ordini online.

Il dispositivo sul quale questo server è installato (contrassegnato dall'adesivo `server`) dovrà essere sempre acceso e collegato alla rete per permettere il funzionamento di Sagrest.

È all'interno di questa componente che si possono configurare le informazioni della sagra, gestire i prodotti e i menù e visualizzare i report. Per accedere alla pagina di configurazione, visitare la pagina [https://sagrest.local](https://sagrest.local/).

## Interfaccia[​](#interfaccia "Link diretto a Interfaccia")

&#x20;L'interfaccia di Sagrest è stata progettata per essere intuitiva e facile da usare. Attraverso di essa, gli operatori possono gestire tutte le funzionalità del sistema in modo efficiente. L'interfaccia principale offre accesso rapido alle sezioni più utilizzate, come la gestione dei prodotti, la configurazione dei menù e la visualizzazione dei report.<br /><!-- -->Ogni sezione è organizzata in modo logico, con menu e sottomenu che guidano l'utente attraverso le varie operazioni. Inoltre, l'interfaccia è responsive, il che significa che può essere utilizzata comodamente sia su dispositivi desktop che su dispositivi mobili.

Nelle prossime sezioni della documentazione, verranno mostrate le funzioni principali del programma e le relative impostazioni.

In fondo a ogni pagina si trovano:

* `Apri SagrestAI`: apre l'[assistente AI](/docs/server/sagrestai.md), se attivo
* `Token di accesso MCP`: permette di [collegare assistenti AI esterni](/docs/server/mcp.md)
* l'elenco delle scorciatoie da tastiera, che si apre anche premendo `?`

## Preparare un evento[​](#preparare-un-evento "Link diretto a Preparare un evento")

1. Creare [categorie](/docs/server/categorie.md), [prodotti](/docs/server/prodotti.md) e [pacchetti](/docs/server/pacchetti.md).
2. Creare un [menù](/docs/server/menu.md) per ogni serata.
3. Configurare [metodi di pagamento](/docs/server/metodiPagamento.md) e [stampanti](/docs/server/stampanti.md).
4. Se necessario, collegare i [lettori SumUp](/docs/server/sumup.md) e attivare la [fiscalizzazione](/docs/server/cassaplus.md).
5. Creare un [utente](/docs/server/utenti.md) per ogni cassiere.
6. Configurare le [casse](/docs/client/introduzione.md) e registrare qualche ordine di prova in un menù chiamato `TEST`.

## Accesso[​](#accesso "Link diretto a Accesso")

Per poter accedere alle varie pagine di configurazione, è necessario inserire le credenziali di accesso.<br /><!-- -->Queste credenziali sono state fornite dall'installatore del programma e possono essere modificate in qualsiasi momento.

<br /><!-- -->Per effettuare il login, selezionare l'utente nel campo `Username` e inserire il codice di accesso dell'utente nel campo `PIN`. Infine, premere il pulsante `Login` per confermare l'accesso.

informazioni

Per modificare le credenziali di accesso, registrare nuovi utenti o modificarne i permessi, consultare la sezione [Utenti](/docs/server/utenti.md).

pericolo

Le credenziali di accesso sono personali e riservate, non condividerle con persone non autorizzate.<br /><!-- -->Chiunque abbia accesso al server con credenziali di amministratore può modificare le impostazioni del programma ed eliminare i dati della sagra, compresi gli ordini e la contabilità.
