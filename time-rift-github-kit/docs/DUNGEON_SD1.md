# Dungeon SD1

## Struttura

`sanddung1` è il dungeon principale su cinque piani:

- due livelli iniziali;
- città sotterranea sprofondata;
- due livelli successivi;
- boss finale.

## Grafica approvata

- AO SD1 al 50%.
- Static Ambient SD1 al 50%.
- Emissive Legacy V1 approvato, saturazione indicativa 400–500%.
- Selective Bloom V1: emissive 500, strength 75, radius 96.
- Dark Light V1 e Actor Lighting V1 approvati.
- Lighting Studio V2 FINAL con Persistence V1.1.

Bake luci registrato:

`rift-light-v1-82b90f8c9a86f77a.bin`

Dimensione registrata: 2.865.390 byte; caricamento istantaneo.

## Bestiario

- `j2-tomb-baby-spider`
- `j2-metalmonk`
- `j2-hopper`
- `j2-ginsu`
- `j2-centipede`
- `j2-flying-spider`
- scorpione SD1 con offset Y -0,3 m e richiesta scala dimezzata

Cloni nativi disponibili: anti-jak, grunt e grenadier.

Comandi di riferimento:

- `rift-bestiary-spawn!`
- `rift-bestiary-kill!`

## Memoria

Extended Memory V2/V2A/V2B:

- GLOBAL CAP: 803.996.384
- GLOBAL USED: 440.468.326
- SD1 CAP: 61.931.520
- SD1 USED: 24.524.592

Prima di modificare heap, art group o bestiario, cercare nell'archivio le sezioni `Extended Memory`, `BESTIARY` e `Lighting Studio`.

