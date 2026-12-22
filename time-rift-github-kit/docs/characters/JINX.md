# Jinx custom

## Uso corrente

Il Jinx attuale sostituisce soltanto l'aspetto di Osmo a The Beach. Tutta la missione continua a usare l'identità tecnica `tbh-osmo`.

## Costruzione

- Corpo e rig del Jinx gameplay animato.
- Testa del modello high-resolution.
- Collo corretto manualmente.
- UV e materiali rielaborati.
- Maglietta separata durante il lavoro UV e poi reintegrata.
- Shape Keys `target_0`–`target_23` rimosse dalla copia gameplay.
- Scheletro finale: 34 ossa.

## Percorsi

- Nativo: `goal_src\jak3\dgos\ljinx.gd`
- Controller: `goal_src\jak3\levels\the-beach\tbh-osmo.gc`
- GLB attivo: `custom_assets\jak3\models\custom_levels\tbh-osmo.glb`
- DGO: `custom_assets\jak3\levels\the-beach\the-beach.gd`

Conservare tutti i backup, inclusi `tbh-osmoBAKUP.glb` e quelli timestampati.

## Art group

- 35 slot totali.
- Slot 0: joint geometry.
- Slot 1: merc controller.
- Slot 2–34: 33 animazioni da 34 joint.
- Slot 2: `tbh-osmo-idle`.
- Slot 15: `jinx-idle1`.
- Slot 29: `jinx-run0`.
- Slot 34: `jinx-walk0`.

L'elenco completo degli slot è nel Project Memory archiviato, sezione `THE BEACH — SOSTITUZIONE VISIVA OSMO CON JINX CUSTOM`.

## Asset V4

- File: `RIFT_TBH_Osmo_Asset_V4.glb`
- SHA-256: `27851bc86168abef5e518764bd814df586bcf92dbb40f5219b138420b93e2fbe`
- Installer: `RIFT_TBH_Osmo_Asset_Refresh_V3.py`

Correzione cinghia:

- pesi trasferiti e miscelati su 256 vertici;
- massimo 3 influenze per vertice;
- 98 frame verificati sulle due idle;
- separazione minima da `-0.00628` a `+0.00196`.

La verifica numerica è positiva; manca la conferma visiva finale in OpenGOAL.

## Preview runtime

```lisp
(tbh-osmo-spawn-test)
(tbh-osmo-anim 15)
(tbh-osmo-anim-next)
(tbh-osmo-stop)
```

Velocità:

```lisp
(tbh-osmo-speed 0.5)
(tbh-osmo-idle-speed 0.5)
```

Intervallo previsto: `0.05`–`2.0`.

## Problema corrente

L'idle nativa deforma e scala troppo il torace. Morgan creerà una nuova idle semplice e tranquilla. Non considerare definitiva l'animazione attuale.

## Futuro

- Jinx prigioniero come actor separato con materiali dedicati.
- Possibile fuga con Jak in moto o automobile.
- Possibile companion globale richiamabile.

Queste sono idee di design, non funzioni implementate.

