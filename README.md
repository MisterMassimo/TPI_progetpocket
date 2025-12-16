# Progetto Pocket - Pianificatore di Viaggio

Un'applicazione web che ti aiuta a pianificare i tuoi viaggi salvando e gestendo i luoghi che vuoi visitare su una mappa interattiva.

## Cosa fa

- # Mappa interattiva
Visualizza OpenStreetMap dove puoi cliccare per aggiungere nuovi punti
- # Salva i tuoi luoghi
Quando clicchi sulla mappa, puoi dare un nome al punto e salvarlo. Viene automaticamente rilevato il paese
- # Traccia lo stato
Marca ogni luogo come "raggiunto" (rosso) o "non raggiunto" (blu)
- # Ricerca
Cerca i tuoi luoghi per nome che tu hai salvati
- # Filtra
Visualizza solo i luoghi raggiunti, non raggiunti o tutti
- # Note personali
Aggiungi feedback a ogni luogo (es: descrizione, note di viaggio)
- # Gestione
Modifica lo stato e elimina i luoghi quando vuoi

## Requisiti

- Browser web moderno
- PocketBase in esecuzione su `http://127.0.0.1:8090`

## Setup

1. Installa le dipendenze: `npm install`
2. Avvia PocketBase
3. Esegui l'app con: `npm run dev`
