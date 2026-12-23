---
sidebar_position: 8
---

# Utenti
![](/img/server/users.png)
In questa sezione è possibile gestire gli utenti registrati all'interno del gestionale. Gli stessi utenti possono accedere alla dashboard e alle [casse](/docs/client/introduzione#accesso-alla-cassa).

## Creare un nuovo utente
![](/img/server/users_add.png)  
Per creare un nuovo utente, premere il pulsante `Aggiungi utente` e compilare il form con i dati richiesti:
- **Username**: inserire il nome utilizzato per il login
- **Nome**: inserire il nome dell'utente
- **Cognome** *(opzionale)*: inserire il cognome dell'utente
- **PIN**: inserire il codice di accesso dell'utente, composto da **4 a 20 cifre**
- **Permessi**: selezionare i privilegi assegnati all'utente  
Ognuno di questi sarà diviso per categorie, raggruppando le varie funzioni del programma, e comprendono tutte le azioni possibili, dall'aggiunta dei prodotti alla gestione dei report e delle impostazioni.

:::warning
**Assegnare i permessi con attenzione.** Gli utenti con permessi di amministratore possono modificare le impostazioni del programma e eliminare i dati della sagra, compresi gli ordini e la contabilità.  
In caso di dubbio, consultare l'installatore del programma.
:::

:::warning
Lo username degli utenti deve essere **univoco**. Non è possibile creare due utenti con lo stesso username.
:::

:::tip
Creare un utente per ogni cassiere: negli [ordini](ordini.md) sarà indicato chi li ha registrati e modificati.
:::

## Permessi
`Tutti i permessi` rende l'utente amministratore. Per gli altri utenti, scegliere solo i permessi necessari:

| Permesso | A cosa serve |
|---|---|
| **Leggi**, **Modifica**, **Elimina** | Disponibili per ogni sezione: prodotti, menù, ordini, utenti, ecc. |
| **Visualizza report**, **Esporta report** | Consultare i [report](report.md) e scaricarli |
| **Visualizza amministrazione di sistema** | Aprire la pagina [Amministrazione di sistema](amministrazione.md) |
| **Visualizza** e **Gestione integrazioni di pagamento** | Vedere o configurare [SumUp](sumup.md) e [CassaPlus](cassaplus.md) |
| **Gestione pagamenti elettronici** | Avviare o annullare pagamenti sui lettori dalla dashboard |
| **Gestione opzioni** | Modificare le [opzioni](opzioni.md) |
| **Disconnetti client** | Disconnettere le casse |
| **Esporta database** | Scaricare una copia completa dei dati |

I permessi valgono anche per le operazioni richieste a [SagrestAI](sagrestai.md) e per i [token MCP](mcp.md) creati dall'utente.

## Modificare un utente *(e reset del PIN)*
Per modificare un utente, premere il pulsante di modifica _(matita stilizzata)_ nella riga corrispondente all'utente che si intende modificare.  
Compilare il form con i dati richiesti e premere il pulsante `Salva` per confermare le modifiche.

:::info
Se non si vuole aggiornare il PIN dell'utente, lasciare il campo vuoto.  
Se si vuole resettare il PIN dell'utente, inserire il nuovo PIN nel campo `PIN` e premere il pulsante `Salva`.
:::

:::warning
Cambiando il PIN o lo username, l'utente viene **scollegato dalle casse** e deve accedere di nuovo. Evitare di farlo durante il servizio.
:::

## Eliminare un utente
Per eliminare un utente, premere il pulsante di eliminazione _(cestino stilizzato)_ nella riga corrispondente all'utente che si intende eliminare.

:::warning
**Non è possibile eliminare l'ultimo utente amministratore**, né togliergli `Tutti i permessi`. Per farlo, assegnare prima questo permesso a un altro utente.

L'utente eliminato viene scollegato dalle casse e i suoi token MCP smettono di funzionare. Gli ordini registrati restano, ma senza il nome del cassiere.
:::
