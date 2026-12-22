# Cinematiche Time Rift

## Sistema MP4

Il progetto dispone di un player MP4 nativo con:

- decoding video HEVC e audio AAC;
- rendering OpenGL;
- riproduzione audio miniaudio;
- sincronizzazione audio video;
- freeze gameplay;
- mute e ripristino audio Jak;
- stop sicuro dal thread GOAL;
- skip opzionale;
- controller generico richiamabile da GOAL.

Funzioni storiche principali:

- `time-rift-start-movie`
- `time-rift-play-movie`

Consultare l'archivio con `rg -n "TIME RIFT MP4|time-rift-start-movie|time-rift-play-movie" archive` prima di modificare il bridge.

## Convenzioni correnti

- Font cutscene: Midwinter Fire Regular.
- Il cartello di refresh Sandever usa `timerift_sdv_time_later.mp4`.
- Video God Rod 6 concordato: `Time Rift M2 Rod 6.mp4`.
- Gli altri nomi video già collegati non vanno cambiati quando Morgan sostituisce soltanto il contenuto.

## Filmati pendenti

- Filmato definitivo Sindaco.
- Filmato definitivo Saggio Blu.

La generazione è sospesa fino al ripristino dei crediti XField/Higgsfield; il gameplay è già funzionante senza rinominare i collegamenti esistenti.

