# Istruzioni per gli agenti

## Lettura minima obbligatoria

Prima di intervenire:

1. leggere `README.md`;
2. leggere `docs/CURRENT_STATUS.md`;
3. leggere soltanto il modulo tematico necessario;
4. usare `rg` sull'archivio completo solo se manca un dettaglio.

Non caricare tutto `archive/Project-Memory-*.md` se non è indispensabile.

## Ambiente

- Root progetto Windows: `C:\OpenGOAL\OG-Mod-Base-main`
- Output patch: `C:\Users\themo\Desktop\ChatGptOUTPUT`
- Download: `C:\Users\themo\Downloads`
- Linguaggio gameplay: GOAL
- Engine e bridge nativi: C++
- Installer e automazioni: Python
- Dati livello: `.gd`, `.gp`, JSON e JSONC secondo il sottosistema

## Regole inderogabili

- Tutti i comandi PowerShell forniti a Morgan devono stare su una sola riga.
- Non cancellare backup, GLB storici o cartelle `_RIFT_BACKUPS` e `_rift_patch_backups`.
- Non reinstallare una patch vecchia sopra un hotfix incrementale successivo.
- Prima di modificare un sorgente, controllare lo stato reale del file e gli eventuali cambiamenti locali.
- Le patch Python devono includere preflight, backup, controllo concorrenza, scrittura verificata e rollback.
- Distinguere sempre fra: implementato, compilato, testato in runtime e soltanto pianificato.
- Non dichiarare concluso un fix non verificato da Morgan o da un test riproducibile.
- Preservare filmati, HUD e ricompense originali quando la richiesta riguarda solo valori o obiettivi.
- Per art group custom rispettare la build in due passaggi quando richiesta dal progetto.
- Aggiornare la documentazione dopo ogni modifica conclusa.

## Metodo per risparmiare contesto

Esempi di ricerca mirata:

```powershell
rg -n "Jinx|tbh-osmo|art group" .\docs .\archive
rg -n "watchdog|fortino|streaming" .\docs .\archive
rg -n "pescatore|fisher|ring 27" .\docs .\archive
```

Quando il comando viene fornito all'utente, deve essere convertito in una singola riga PowerShell.

## Chiusura di un intervento

Registrare:

- problema e causa;
- file modificati;
- patch/backup generati;
- comando di rollback;
- test effettuato e risultato;
- ciò che rimane pendente.

