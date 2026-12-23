---
sidebar_position: 9
---

# Opzioni
![](/img/server/options.png)
Attraverso questa sezione è possibile configurare le impostazioni interne del server e le informazioni della sagra.

## Modifica delle impostazioni
Per modificare le impostazioni, modificare il campo desiderato nella colonna `Valore` e premere il pulsante `Modifica` per confermare le modifiche.  
![](/img/server/options_update.gif)

***Importante***: alcune impostazioni possono influenzare il funzionamento del programma. Modificare solo le impostazioni di cui si è sicuri.

:::info
Con le casse connesse è possibile modificare solo il menù online, il tempo di eliminazione degli ordini online, i messaggi della pagina online e la fiscalizzazione. Per le altre opzioni, [disconnettere prima le casse](amministrazione.md#gestione-client-connessi).
:::

## Evento e ordini
| Opzione | Descrizione |
|---|---|
| **Nome dell'evento** | Stampato sullo scontrino e presente nei report. |
| **Organizzatore dell'evento** | Stampato sullo scontrino e presente nei report. |
| **Usa numero di tavolo** | Mostra in cassa il campo per il tavolo: `yes` obbligatorio, `optional` facoltativo, `no` nascosto. |
| **Usa nome del cliente** | Mostra in cassa il campo per il nome del cliente, con gli stessi valori. |

## Ordini online
| Opzione | Descrizione |
|---|---|
| **URL server online** e **Token di accesso server online** | Dati di collegamento forniti dal supporto tecnico. |
| **Abilita ordinazione online** | Attiva il collegamento al server degli ordini online. |
| **ID menu ordini online** | Menù mostrato online. È più semplice sceglierlo dalla pagina [Amministrazione di sistema](amministrazione.md#menù-selezionato). |
| **Elimina ordini online non conclusi** | Minuti dopo i quali vengono eliminati gli ordini online non pagati in cassa. `0` disattiva l'eliminazione. |
| **Messaggio barra superiore** e **inferiore** | [Messaggi personalizzati](amministrazione.md#messaggi-personalizzati-nella-pagina-di-ordinazione-online) nella pagina di ordinazione. |

## Intelligenza artificiale
| Opzione | Descrizione |
|---|---|
| **AI Chatbot** | Attiva [SagrestAI](sagrestai.md) e l'importazione dei menù da foto. Richiede anche `Abilita MCP`. |
| **Abilita MCP** | Permette a SagrestAI e agli [assistenti esterni](mcp.md) di accedere ai dati di Sagrest. |

## Fiscalizzazione in cloud
`Abilita fiscalizzazione in cloud` attiva l'emissione degli scontrini. Prima di attivarla, completare la [configurazione di CassaPlus](cassaplus.md#attivare-la-fiscalizzazione).

## Connessione a Internet
`Limita utilizzo di connessione a internet` è utile quando si usa una connessione a consumo, ad esempio una SIM dati:
- `no`: nessuna limitazione.
- `limited`: lo stato dei lettori SumUp viene aggiornato meno spesso e gli aggiornamenti non vengono scaricati.
- `essentials_only`: vengono disattivati anche il controllo degli aggiornamenti e l'invio delle statistiche.

Ordini online, pagamenti SumUp, SagrestAI e fiscalizzazione continuano a richiedere Internet.

## Sicurezza
`Chiave segreta per autenticazione` protegge gli accessi al server. **Non modificarla e non condividerla**, salvo indicazioni del supporto tecnico.
