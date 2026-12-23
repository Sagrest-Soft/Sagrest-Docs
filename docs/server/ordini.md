---
sidebar_position: 6.5
---

# Ordini
Da questa pagina è possibile consultare gli ordini registrati in un menù, con i relativi documenti fiscali.

Per aprirla, andare alla pagina [Menù](menu.md) e premere il pulsante azzurro _(forchetta e coltello)_ nella riga del menù desiderato. È necessario il permesso `Leggi ordini`.

![Elenco degli ordini di un menù](/img/server/orders.png)

## Elenco degli ordini
Per ogni ordine sono indicati progressivo, data e ora, totale, sconto e metodo di pagamento. Le altre colonne sono:
- **Origine**: la cassa che ha registrato l'ordine e l'indicazione `ONLINE` se è arrivato dal sito.
- **Battuto da**: il cassiere che ha registrato l'ordine.
- **Modificato da**: l'ultimo cassiere che lo ha modificato.
- **Tavolo** e **Cliente**: visibili se attivati nelle [Opzioni](opzioni.md#evento-e-ordini).
- **Scontrino**: visibile se il menù contiene documenti fiscali.

La dicitura `Ordine non riscattato` indica un ordine online non ancora pagato in cassa.

## Dettagli di un ordine
Premere il pulsante a destra nella riga dell'ordine per vedere i prodotti, le scelte effettuate nei pacchetti e gli eventuali documenti fiscali.

![Dettagli di un ordine](/img/server/orders_details.png)

:::info
Dalla dashboard gli ordini si possono solo consultare. Per modificarli, eliminarli o effettuare un reso, utilizzare la [cassa](/docs/client/introduzione#modificare-o-eliminare-un-ordine).
:::

## Documenti fiscali
Se è stata utilizzata la [fiscalizzazione CassaPlus](cassaplus.md), la scheda `Documenti fiscali` elenca scontrini, resi e annulli del menù.

![Elenco dei documenti fiscali](/img/server/orders_fiscal_documents.png)

I riquadri in alto mostrano il totale di ogni tipo di documento e il netto fiscalizzato, cioè scontrini meno resi e annulli. È possibile filtrare per tipo e cercare per numero di documento, codice AdE o progressivo dell'ordine.

I dettagli di un documento comprendono righe, riepilogo IVA, pagamenti e documenti collegati. Se CassaPlus lo mette a disposizione, è presente anche il pulsante `Apri / scarica documento`.

![Dettagli di un documento fiscale](/img/server/orders_fiscal_document_details.png)
