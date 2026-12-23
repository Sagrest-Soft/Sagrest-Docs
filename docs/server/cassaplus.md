# Fiscalizzazione con CassaPlus

Sagrest può emettere gli **scontrini fiscali** (documenti commerciali) tramite il servizio in cloud CassaPlus. Quando la fiscalizzazione è attiva, ogni ordine pagato in cassa genera uno scontrino; resi e annulli generano i relativi documenti.

warning

Obblighi fiscali e aliquote IVA dipendono dal tipo di ente e di evento. Verificarli con il proprio commercialista prima di attivare la funzione.

## Requisiti per la fiscalizzazione[​](#requisiti-per-la-fiscalizzazione "Link diretto a Requisiti per la fiscalizzazione")

* Un account CassaPlus con la fiscalizzazione **operativa** e almeno una cassa fiscale in servizio
* Un token API CassaPlus con i permessi `sales:read`, `sales:write`, `sales:void` e `sales:refund`
* Una connessione a Internet stabile: **senza connessione non è possibile emettere scontrini**
* Almeno una [stampante fiscale](/docs/server/stampanti.md#stampante-fiscale) configurata in Sagrest

## Attivare la fiscalizzazione[​](#attivare-la-fiscalizzazione "Link diretto a Attivare la fiscalizzazione")

### 1. Controllare prodotti e metodi di pagamento[​](#1-controllare-prodotti-e-metodi-di-pagamento "Link diretto a 1. Controllare prodotti e metodi di pagamento")

* Impostare l'aliquota [IVA di ogni prodotto](/docs/server/prodotti.md#aliquota-iva). CassaPlus accetta solo **0, 4, 5, 10 e 22%**.
* Per ogni [metodo di pagamento](/docs/server/metodiPagamento.md), scegliere `Contanti` o `Carta` nel campo `Metodo pagamento CassaPlus`.

### 2. Collegare l'account CassaPlus[​](#2-collegare-laccount-cassaplus "Link diretto a 2. Collegare l'account CassaPlus")

1. Aprire [Amministrazione di sistema](/docs/server/amministrazione.md) e premere `Gestisci integrazioni`.
2. Nella sezione `Fiscalizzazione CassaPlus`, inserire il token e premere `Aggiungi account`.
3. Selezionare la cassa fiscale da usare e premere `Seleziona cassa`.



Al termine, lo stato fiscale deve essere `operative` e deve comparire la cassa selezionata.



informazioni

È possibile configurare un solo account CassaPlus. Se compare la dicitura `sandbox`, l'account è di prova: gli scontrini emessi **non hanno valore fiscale**.

### 3. Configurare la stampante fiscale[​](#3-configurare-la-stampante-fiscale "Link diretto a 3. Configurare la stampante fiscale")

Creare o modificare una stampante e attivare `Stampante fiscale?`. Poi associarla al dispositivo reale nelle [impostazioni di ogni cassa](/docs/client/introduzione.md#impostazioni-della-cassa).

### 4. Abilitare l'opzione[​](#4-abilitare-lopzione "Link diretto a 4. Abilitare l'opzione")

Nella pagina [Opzioni](/docs/server/opzioni.md), attivare `Abilita fiscalizzazione in cloud` e premere `Modifica`. Sagrest controlla account, cassa, permessi del token e stampante: se manca qualcosa, mostra il motivo e non attiva la funzione.

Questa opzione si può modificare anche con le casse connesse.

## Emissione dello scontrino[​](#emissione-dello-scontrino "Link diretto a Emissione dello scontrino")

Lo scontrino viene emesso quando il cassiere conclude il pagamento. L'ordine viene salvato solo dopo la conferma di CassaPlus.

* **Contanti**: l'importo versato è obbligatorio, perché sullo scontrino compare anche il resto. Non può essere inferiore al totale né superarlo di oltre 100 €.
* **Sconti**: vengono ripartiti tra le righe dello scontrino.
* **Omaggi**: un ordine scontato del 100% resta sullo scontrino con prezzo e IVA, ma con importo da pagare pari a zero.
* **Pacchetti**: ogni prodotto scelto compare su una riga separata, con la propria aliquota IVA.

warning

Nei momenti di rallentamento del servizio, l'emissione può richiedere più tempo. **Attendere fino a 3 minuti senza ripetere l'operazione**, seguendo le indicazioni della cassa.

## Resi e annulli[​](#resi-e-annulli "Link diretto a Resi e annulli")

Un ordine con scontrino non può più essere modificato liberamente: in cassa compare `SCONTRINO EMESSO: SOLO RESI o ANNULLO`.

| Operazione               | Come si esegue in cassa                                                    | Documento emesso            |
| ------------------------ | -------------------------------------------------------------------------- | --------------------------- |
| **Reso parziale**        | Richiamare l'ordine, ridurre le quantità, confermare e scegliere il motivo | Reso                        |
| **Annullo**              | Richiamare l'ordine e premere `ANNULLA ORDINE`                             | Annullo                     |
| **Annullo dopo un reso** | Come sopra                                                                 | Reso dell'importo rimanente |

Limiti da conoscere:

* Non si possono aggiungere prodotti: per venderne altri, creare un nuovo ordine.
* Non si possono cambiare le scelte di un pacchetto, ma solo rendere il pacchetto intero.
* Un omaggio non si può rendere singolarmente: occorre annullare l'ordine e registrarlo di nuovo.

Dopo l'operazione la cassa indica **come restituire il denaro**: in contanti, dal POS oppure in automatico sulla carta tramite [SumUp](/docs/server/sumup.md#rimborsi-su-carta).

## Consultare i documenti fiscali[​](#consultare-i-documenti-fiscali "Link diretto a Consultare i documenti fiscali")

Scontrini, resi e annulli si trovano nella scheda [Documenti fiscali degli ordini](/docs/server/ordini.md#documenti-fiscali). I totali e il riepilogo IVA sono nella pagina [Report](/docs/server/report.md#fiscalizzazione).

## Disattivare la fiscalizzazione[​](#disattivare-la-fiscalizzazione "Link diretto a Disattivare la fiscalizzazione")

Disattivare `Abilita fiscalizzazione in cloud` nella pagina [Opzioni](/docs/server/opzioni.md). I nuovi ordini non avranno lo scontrino; i documenti già emessi restano consultabili.

Per rimuovere l'account CassaPlus, disattivare prima la fiscalizzazione.

pericolo

Con la fiscalizzazione attiva non è possibile eliminare i menù, perché si perderebbero i documenti fiscali degli ordini.

## Errori comuni di CassaPlus[​](#errori-comuni-di-cassaplus "Link diretto a Errori comuni di CassaPlus")

| Messaggio                                                                     | Cosa fare                                                                                             |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `La chiave API CassaPlus non ha i permessi necessari`                         | Creare una chiave con i quattro permessi indicati nei [requisiti](#requisiti-per-la-fiscalizzazione). |
| `La fiscalizzazione CassaPlus non è operativa`                                | Controllare la configurazione fiscale su CassaPlus.                                                   |
| `La cassa CassaPlus selezionata non è più in servizio`                        | Verificare su CassaPlus lo stato della cassa.                                                         |
| `Aliquota IVA non supportata per il prodotto`                                 | Correggere l'IVA del prodotto indicato.                                                               |
| `Configurare il metodo CassaPlus per il pagamento`                            | Modificare il metodo di pagamento indicato.                                                           |
| `Impossibile contattare CassaPlus`                                            | Verificare la connessione a Internet del server.                                                      |
| `Per abilitare la fiscalizzazione deve esistere almeno una stampante fiscale` | Attivare `Stampante fiscale?` su una stampante.                                                       |
