# Sandever gameplay

## Missione Krimzi iniziale

- Obiettivo ridotto da 50 a 30 invasori.
- Vittoria corretta al trentesimo.
- Obiettivi in alto a destra e richiamo L3 funzionanti.
- Aggiornamento dell'obiettivo successivo e morte/retry verificati.
- HUD originale non ridisegnato.

## Dead Town

- God Rod 6 collegata a un filmato dedicato.
- Teleport successivo direttamente sotto la Power Cell.
- Portale nella vecchia capanna di Samos al posto della PlayStation 2.
- VFX portale nativo: ID `2856`, `group-rift-import-2856-vol-holo-halo`.
- Obiettivo: `Follow the path and reach Samos's old hut.`

| Uso | X | Y | Z |
|---|---:|---:|---:|
| God Rod 6 | 988.9584 | 35.9975 | -485.1113 |
| Teleport Power Cell | 1015.2155 | 35.9975 | -512.8984 |
| Trigger finale | 1052.7448 | 50.1366 | -550.5427 |
| Spawn portale | 1073.7772 | 52.7810 | -559.9091 |

Video concordato: `Time Rift M2 Rod 6.mp4`.

## Geologa

Teleport post-filmato sulla Power Cell:

`X=-5.7270 Y=2.0332 Z=-562.5546`

## Sindaco

- Prezzo 250→80 Precursor Orbs.
- God Rod attiva fino alla consegna reale delle 80 Orbs.
- Movimento orizzontale originale conservato; corretta soltanto la quota.
- Filmato eseguito da worker separato per evitare stack overflow nel processo `sdv-mayor`.

| Uso | X | Y | Z |
|---|---:|---:|---:|
| Sindaco | -67.7311 | 9.3121 | -434.5014 |
| Batteria e teleport | -95.4237 | 9.6013 | -428.0307 |

## Saggio Blu

- God Rod dinamica.
- Posizione: `X=-123.9776 Y=9.8576 Z=-520.1608`.
- Dopo la ricompensa parte il refresh M03.
- Rientro vicino al Saggio: `X=-108.6400 Y=9.5821 Z=-510.6347`.
- Obiettivo successivo: `Explore the Beach`.

## Pescatore

- Timer 5→8 e 10→13 secondi.
- Retry dal primo anello senza filmato.
- Cancel con teleport vicino al pescatore.
- Checkpoint verificato.
- God Rod delle missioni aperte ripristinate al termine.
- Percorso ridotto da 28 a 27 ring.
- Vecchio ring 25 eliminato perché dentro un muro.
- Nuovi ring 25 e 26 alzati di 4 metri.
- Ring 24 spostato di +2,5 metri in X.

| Ring | X native | Y native | Z native |
|---|---:|---:|---:|
| 24 | -293582.9375 | 56652.5039 | -1897336.2500 |
| 25 | -384362.0864 | 54585.3440 | -1869326.7456 |
| 26 | -375819.0592 | 55356.6208 | -1709082.6240 |
| 27 | -166636.8750 | 48232.0820 | -1653328.8750 |

## Sorgenti principali

- `sdv-fisher-race.gc`
- `sdv-fisher.gc`
- `sdv-mission-master.gc`
- `sdv-bluesage.gc`
- `sdv-mayor.gc`
- `level-info.gc`

