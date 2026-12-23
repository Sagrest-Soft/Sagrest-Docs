---
sidebar_position: 12
title: Token MCP
---

# Collegare assistenti AI esterni con MCP
**MCP** (*Model Context Protocol*) permette ad assistenti AI esterni di lavorare con i dati di Sagrest. Offre gli stessi strumenti di [SagrestAI](sagrestai.md): categorie, prodotti, pacchetti, menù e report.

Questa funzione è pensata per utenti esperti. Per l'uso quotidiano è sufficiente SagrestAI.

## Creare un token MCP
1. Nella pagina [Opzioni](opzioni.md), verificare che `Abilita MCP` sia attivo.
2. Premere `Token di accesso MCP` in fondo alla pagina.
3. Inserire un nome che identifichi il programma, ad esempio `Claude Desktop`, e premere `Genera token`.
4. Premere `Copia token` e conservarlo in un luogo sicuro.

![Pagina Token MCP](/img/server/mcp_tokens.png)

:::danger
Il token viene mostrato **una sola volta** e dà accesso a Sagrest con i permessi dell'utente che lo ha creato. Non condividerlo. Per limitare le operazioni possibili, crearlo da un [utente](utenti.md) con pochi permessi.
:::

## Configurare il programma esterno
| Impostazione | Valore |
|---|---|
| Indirizzo | `https://sagrest.local/mcp` |
| Trasporto | HTTP |
| Intestazione | `Authorization: Bearer <token>` |

Il programma deve trovarsi nella stessa rete del server e considerare attendibile il suo certificato HTTPS.

## Revocare un token MCP
Premere `Revoca` nella riga del token. Il programma che lo utilizza non potrà più accedere. La colonna `Ultimo utilizzo` aiuta a riconoscere i token non più usati.

Ogni utente vede e può revocare solo i propri token.
