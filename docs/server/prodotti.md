---
sidebar_position: 2
---

# Prodotti
![](/img/server/products.png)
In questa sezione è possibile gestire i prodotti registrati all'interno del gestionale. Il campo `Cerca` permette di trovare rapidamente un prodotto.

:::info
Le modifiche sono bloccate finché ci sono casse connesse. Per disconnetterle, vedi [Amministrazione di sistema](amministrazione.md#gestione-client-connessi).
:::

## Creare un nuovo prodotto
![](/img/server/products_add.png)  
Per creare un nuovo prodotto, premere il pulsante `Aggiungi prodotto` e compilare il form con i dati richiesti:
- **Nome**: inserire il nome del prodotto
- **Prezzo**: inserire il prezzo del prodotto, IVA inclusa
- **IVA (%)**: inserire l'aliquota IVA del prodotto [(vedi sezione dedicata)](#aliquota-iva)
- **Categoria**: selezionare la categoria a cui appartiene il prodotto. Se non esiste una categoria adatta, è possibile crearne una nuova premendo il pulsante con il simbolo del `+`.

:::warning
Il nome dei prodotti deve essere **univoco**. Non è possibile creare due prodotti con lo stesso nome.
:::

:::info
Se il prezzo di un prodotto è intero, non è necessario inserire i decimali.
:::

## Aliquota IVA
L'aliquota IVA viene riportata sugli scontrini fiscali e nel riepilogo IVA dei report. Il valore proposto per i nuovi prodotti è 4%: **controllarlo sempre**.

Modificare l'aliquota non cambia il prezzo pagato dal cliente, perché i prezzi comprendono già l'IVA.

:::warning
Con la [fiscalizzazione CassaPlus](cassaplus.md) sono accettate solo le aliquote **0, 4, 5, 10 e 22%**. Un ordine che contiene un prodotto con un'aliquota diversa viene rifiutato. In caso di dubbi sull'aliquota corretta, rivolgersi al proprio commercialista.
:::

## Modificare un prodotto
Per modificare un prodotto, premere il pulsante di modifica _(matita stilizzata)_ nella riga corrispondente al prodotto che si intende modificare.  
Compilare il form con i dati richiesti e premere il pulsante `Salva modifiche` per confermare le modifiche.

## Eliminare un prodotto
Per eliminare un prodotto, premere il pulsante di eliminazione _(cestino stilizzato)_ nella riga corrispondente al prodotto che si intende eliminare.

:::danger
Per eliminare un prodotto, **non deve essere presente in alcun menù**. In caso contrario, viene mostrato un messaggio di errore e il prodotto non viene eliminato.  
Un prodotto già ordinato non può essere tolto dal menù, e quindi non può essere eliminato.
:::
