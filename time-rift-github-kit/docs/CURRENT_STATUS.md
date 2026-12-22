# Stato corrente Time Rift

Aggiornato al 22 dicembre 2026.

## Stato generale

La fase artistica principale di Sandever è sostanzialmente conclusa. Il lavoro corrente è concentrato sulla pulizia sistematica del gameplay, sulla stabilità dello streaming e sui personaggi di The Beach.

## Completato e verificato

- Missione Krimzi iniziale ridotta a 30 invasori con obiettivi HUD e retry funzionanti.
- Dead Town guidata verso la Power Cell, portale nella capanna di Samos e obiettivo L3.
- Geologa con teleport post-filmato sulla Power Cell.
- Pescatore con 27 ring, timer alleggeriti, Retry/Cancel, checkpoint e ripristino God Rod.
- Sindaco a 80 Orbs, God Rod fino al pagamento, quota corretta e fix del worker cinematografico.
- Saggio Blu con refresh completo di Sandever e prosecuzione `Explore the Beach`.
- Attraversamenti normali dei fortini stabili con watchdog attivo a 40 secondi.
- Modello Jinx custom inserito sotto l'identità tecnica `tbh-osmo`.
- Art group `tbh-osmo` verificato con 35 slot totali e 33 animazioni.

## Installato ma non completamente stressato

- Ramo di recupero forzato del watchdog: non è stato provocato intenzionalmente un vero freeze.
- Asset Jinx V4: correzione automatica dei pesi verificata numericamente, conferma visiva finale in OpenGOAL ancora necessaria.
- Preview e controllo velocità animazioni Jinx disponibili per i test.

## Pendente

- Creare una nuova idle custom per Jinx: quella nativa respira e scala il torace in modo sgradevole.
- Verificare singolarmente le altre animazioni di Jinx.
- Generare o sostituire i filmati mancanti di Sindaco e Saggio Blu quando tornano disponibili i crediti video.
- Prossima revisione gameplay probabile: missione degli ubriaconi, `One Drink Too Many`, a The Beach.
- Futuro Jinx prigioniero e sistema companion globale: design approvato, non implementato.

## Prossimo punto di ripresa consigliato

1. Creare ed esportare l'idle custom di Jinx.
2. Rigenerare `tbh-osmo-ag.go` con la pipeline in due passaggi.
3. Verificare clipping della cinghia e velocità in OpenGOAL.
4. Passare alla revisione della missione degli ubriaconi.

