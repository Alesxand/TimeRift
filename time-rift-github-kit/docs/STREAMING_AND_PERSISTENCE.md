# Streaming e persistenza

## Problema originale

Durante un gameplay continuo senza morte, il livello poteva non scaricarsi per molto tempo. I passaggi nei fortini potevano quindi bloccarsi durante lo swap Sandever↔The Beach o verso aree successive. La persistenza degli NPC era già stabile; il difetto riguardava unload e load delle mappe.

## Watchdog fortini

- Timeout: 40 secondi.
- Parte dall'interazione con la porta.
- Controlla mappa visibile, livelli caricati e destinazione attesa.
- In caso di stallo forza unload della sorgente e load della destinazione coerente.
- Non salva durante boot, unload o stato incompleto.

Comando diagnostico:

```lisp
(tr-gate-watchdog-status!)
```

Test eseguito: numerosi attraversamenti normali senza freeze. Il ramo di recovery non è stato stressato producendo artificialmente un blocco.

Patch: `RIFT_TR_GATE_Watchdog_V1.py`.

## Refresh dopo Saggio Blu

Per introdurre un refresh garantito durante la progressione:

- continuation `sandever-m03-refresh`;
- attivazione unica dopo ricompensa Saggio Blu;
- salvataggio M03;
- filmato `timerift_sdv_time_later.mp4`;
- rebuild completo con `bg-custom 'sandever-vis`;
- rientro a `X=-108.6400 Y=9.5821 Z=-510.6347`;
- missioni aperte preservate;
- obiettivo successivo `Explore the Beach`.

Patch: `RIFT_SDV_M03_Refresh_V1.py`.

Test pulito completato con successo: filmato, unload/rebuild, rientro, obiettivo e missione sindaco ancora aperta.

