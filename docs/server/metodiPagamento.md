---
sidebar_position: 5
---

# Metodi di pagamento
![](/img/server/paymentMethods.png)
In questa sezione è possibile gestire i metodi di pagamento registrati all'interno del gestionale.  
In questa pagina è possibile abilitare o disabilitare i metodi di pagamento, applicando la modifica istantaneamente a tutte le casse connesse: in questo modo, se per qualche motivo non fosse più possibile accettare pagamenti con un determinato metodo, è possibile disabilitarlo in modo rapido e semplice.

## Creare un nuovo metodo di pagamento
![](/img/server/paymentMethods_add.png)  
Per creare un nuovo metodo di pagamento, premere il pulsante `Aggiungi metodo di pagamento` e compilare il form con i dati richiesti:
- **Nome**: inserire il nome del metodo di pagamento, mostrato sul pulsante in cassa
- **Usa POS**: attivarlo se il pagamento deve essere inviato a un lettore di carte collegato a Sagrest [(vedi SumUp)](sumup.md)
- **Metodo pagamento CassaPlus**: scegliere `Contanti` o `Carta`. Viene utilizzato per la [fiscalizzazione](cassaplus.md)
- **Metodo stampato sullo scontrino fiscale**: inserire il testo da stampare dopo la parola "Pagamento", ad esempio "elettronico"

:::warning
Il nome dei metodi di pagamento deve essere **univoco**. Non è possibile creare due metodi di pagamento con lo stesso nome.
:::

:::info
Il metodo di pagamento, una volta aggiunto, è già **attivo** di default.
:::

## Quale configurazione scegliere
| Situazione | Usa POS | Metodo CassaPlus |
|---|---|---|
| Contanti | No | Contanti |
| Carta con lettore SumUp collegato a Sagrest | Sì | Carta |
| Carta con un terminale non collegato a Sagrest | No | Carta |

Questa scelta determina anche come vengono gestiti i [resi degli ordini con scontrino](cassaplus.md#resi-e-annulli): in contanti, in automatico sulla carta oppure manualmente dal terminale.

## Attivare/Disattivare un metodo di pagamento
Per attivare o disattivare un metodo di pagamento, premere il pulsante di attivazione/disattivazione _(interruttore)_ nella riga corrispondente al metodo di pagamento che si intende attivare o disattivare. È possibile farlo anche con le casse connesse.

## Cambiare l'ordine dei metodi di pagamento
Trascinare le righe utilizzando il simbolo `☰`. Per aggiungere, modificare, eliminare o riordinare i metodi di pagamento, le casse devono essere disconnesse.

## Modificare un metodo di pagamento
Per modificare un metodo di pagamento, premere il pulsante di modifica _(matita stilizzata)_ nella riga corrispondente al metodo di pagamento che si intende modificare.  
Compilare il form con i dati richiesti e premere il pulsante `Salva modifiche` per confermare le modifiche.

## Eliminare un metodo di pagamento
Per eliminare un metodo di pagamento, premere il pulsante di eliminazione _(cestino stilizzato)_ nella riga corrispondente al metodo di pagamento che si intende eliminare.

:::warning
Non è possibile eliminare l'ultimo metodo di pagamento, né uno già utilizzato in un ordine. In questo caso, **disattivarlo**.
:::
