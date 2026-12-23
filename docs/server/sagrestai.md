# SagrestAI

**SagrestAI** è l'assistente integrato nella dashboard. Risponde a domande scritte in linguaggio naturale e può eseguire alcune operazioni al posto dell'utente.



## Cosa può fare SagrestAI[​](#cosa-può-fare-sagrestai "Link diretto a Cosa può fare SagrestAI")

* Creare e modificare **categorie, prodotti, pacchetti e menù**
* Ricavare un menù dalla **foto di un listino**
* Rispondere a domande sulle **vendite**, ad esempio "Quali sono i prodotti più venduti?"
* Spiegare come utilizzare Sagrest, consultando questa documentazione

SagrestAI utilizza i **permessi dell'utente collegato**: chi non può modificare i prodotti dalla dashboard non può farlo nemmeno tramite l'assistente.

## Attivare SagrestAI[​](#attivare-sagrestai "Link diretto a Attivare SagrestAI")

SagrestAI è attivo in modo predefinito e richiede una connessione a Internet. Per disattivarlo, spegnere `AI Chatbot` nella pagina [Opzioni](/docs/server/opzioni.md).

Se il pulsante `Apri SagrestAI` non compare, verificare che `AI Chatbot` e `Abilita MCP` siano attivi.

## Usare la chat[​](#usare-la-chat "Link diretto a Usare la chat")

1. Premere `Apri SagrestAI` in fondo alla pagina.
2. Scrivere la richiesta e premere `Invio`. Per andare a capo, premere `Maiusc + Invio`.
3. Per allegare immagini, premere il pulsante con la graffetta.

Più la richiesta è precisa, migliore è il risultato. Ad esempio:

* "Aggiungi il prodotto Casoncelli a 8 euro nella categoria Primi"
* "Quanti Casoncelli abbiamo venduto sabato sera?"
* "Come si duplica un menù?"

I pulsanti in alto permettono di mostrare i dettagli tecnici delle operazioni eseguite, ingrandire la finestra e chiuderla. Dopo la prima risposta compaiono anche `Nuova conversazione` ed `Esporta PDF`.

## Importare un menù da una foto[​](#importare-un-menù-da-una-foto "Link diretto a Importare un menù da una foto")

1. Aprire la pagina [Menù](/docs/server/menu.md) e premere `Importa menù con AI`.
2. Selezionare una o più immagini del listino. Devono essere nitide e leggibili.
3. Confermare con `Sì, importa`.
4. Seguire la conversazione e rispondere alle eventuali domande.

warning

Al termine, controllare **nomi, prezzi, IVA e categorie** prima di utilizzare il menù.

## Limiti e riservatezza[​](#limiti-e-riservatezza "Link diretto a Limiti e riservatezza")

* **L'IA può commettere errori.** Verificare sempre i dati importanti e le modifiche eseguite.
* Per la contabilità, fare riferimento alla pagina [Report](/docs/server/report.md).
* Messaggi e immagini vengono elaborati da un servizio AI esterno: non inserire dati personali, PIN o token. Le conversazioni vengono inviate anche a Sentry, il servizio di diagnostica usato per migliorare Sagrest.
* Ogni messaggio può contenere al massimo 7500 caratteri. In una conversazione vengono conservate le ultime 10 immagini inviate.
