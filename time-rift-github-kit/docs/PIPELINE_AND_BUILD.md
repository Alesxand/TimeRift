# Pipeline tecnica e build

## Repository e strumenti

- Root: `C:\OpenGOAL\OG-Mod-Base-main`
- Modellazione preferita: Maya; Blender con keymap Industry Compatible quando necessario.
- Editor abituale: Notepad++.
- Script di installazione: Python con preflight e rollback.

## Linguaggi

- GOAL per gameplay, actor, processi e logica OpenGOAL.
- C++ per engine, rendering e bridge nativi.
- Python per patch, installer, Blender e verifiche meccaniche.
- `.gd` e `.gp` per composizione DGO e build actor.
- JSON/JSONC per dati e oggetti livello nei sistemi che li usano.

## Patch Python

Ogni installer deve:

1. risolvere la root in modo esplicito;
2. verificare firme e contesto prima della scrittura;
3. rifiutare sorgenti inattesi;
4. creare un backup completo;
5. registrare hash prima e dopo;
6. scrivere atomicamente;
7. verificare il contenuto scritto;
8. stampare il comando di rollback.

I backup non vanno cancellati.

## Build art group in due passaggi

Quando un asset custom deve rigenerare il proprio art group:

1. preservare il `.gd` e il GLB esistenti;
2. rimuovere temporaneamente dal `.gd` il relativo `.o` già generato;
3. compilare per generare il nuovo art group;
4. ripristinare il riferimento `.o`;
5. ricompilare il livello completo;
6. verificare gli slot runtime.

Per `tbh-osmo`, il riferimento si trova in:

`custom_assets\jak3\levels\the-beach\the-beach.gd`

Voce:

`"tbh-osmo.o"`

## Export personaggi GLB

Baseline nota del progetto:

- scheletro coerente con l'actor di destinazione;
- joint e animazioni esportati in Pose Position, non Rest Position;
- azioni nominate esplicitamente;
- influenze per vertice mantenute entro i limiti della pipeline;
- nomi art group e clip coerenti con il controller GOAL.

Un export in Rest Position può generare correttamente il modello ma lasciare tutte le clip apparentemente statiche.

## Diagnostica

Prima di patchare, cercare con `rg` i simboli, i file `.gd`, le entry `.gp` e i nomi art group. Non dedurre il percorso da ricordi o nomi simili.

