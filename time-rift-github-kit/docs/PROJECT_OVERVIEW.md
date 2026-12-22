# Panoramica del progetto

Time Rift è una megamod narrativa di Jak 3 costruita su OpenGOAL. Il progetto combina mappe custom, aree native rielaborate, filmati MP4, sistemi di missione, costumi, nemici provenienti da più giochi della serie e una nuova progressione basata sulle Power Cell.

## Struttura narrativa corrente

- Guerra e crisi nella città.
- Apertura del Time Rift.
- Dead Town e Sandever alternativo.
- The Beach con Keira e il Saggio Verde.
- Dungeon SD1 su cinque piani, inclusa una città sotterranea sprofondata.
- Prigione con circa dieci fasi stealth.
- Spargus.
- Kras City.
- Ritrovamento di Daxter.

La roadmap narrativa resta modificabile; le implementazioni già collaudate hanno priorità rispetto alle vecchie idee presenti nell'archivio.

## Mappe e nomi principali

- Test Zone: `TSZ.DGO`
- Sandever: prefisso `sdv`
- The Beach: prefisso `tbh` / `bch` secondo il sottosistema
- Dungeon principale: `SD1`, livello `sanddung1`

## Principi di design

- Progressione leggibile con obiettivi visivi e God Rod dinamiche.
- Difficoltà alleggerita dove il primo gameplay risultava inutilmente punitivo.
- Filmati e HUD originali preservati quando non richiedono modifiche.
- Refresh e transizioni narrative usati anche per mantenere stabile lo streaming.
- Riutilizzo controllato degli actor nativi, evitando collegamenti fragili fra DGO quando un clone custom è più sicuro.

## Fonte storica

Il file in `archive/` contiene l'intera evoluzione del progetto dal primo prototipo Dead Town fino agli aggiornamenti correnti. Include anche tentativi scartati e diagnosi superate: prima di riutilizzare una soluzione storica, confrontarla con `docs/CURRENT_STATUS.md`.

