# Jak 3 Time Rift

Repository operativo della megamod Time Rift per Jak 3 e OpenGOAL.

## Come orientarsi

Un agente deve leggere, nell'ordine:

1. `AGENTS.md`
2. `docs/CURRENT_STATUS.md`
3. soltanto il documento relativo al lavoro richiesto

Il Project Memory cumulativo completo è conservato in `archive/`. Non deve essere caricato integralmente nel contesto: va interrogato con una ricerca mirata quando nei documenti brevi manca un dettaglio storico.

## Documenti operativi

| File | Contenuto |
|---|---|
| `docs/CURRENT_STATUS.md` | Stato corrente, verifiche e prossime attività |
| `docs/PROJECT_OVERVIEW.md` | Visione narrativa, mappe e struttura generale |
| `docs/PIPELINE_AND_BUILD.md` | Percorsi, build, patch e regole tecniche |
| `docs/SANDEVER_GAMEPLAY.md` | Missioni e correzioni Sandever |
| `docs/THE_BEACH.md` | Stato e lavori The Beach |
| `docs/STREAMING_AND_PERSISTENCE.md` | Fortini, watchdog e refresh livelli |
| `docs/CINEMATICS.md` | Player MP4, video e convenzioni |
| `docs/characters/JINX.md` | Sostituzione Osmo, asset e animazioni Jinx |
| `docs/DUNGEON_SD1.md` | Dungeon SD1, bestiario, memoria e lighting |
| `docs/ARTIFACTS.md` | Patch e asset recenti da preservare |
| `CHANGELOG.md` | Cronologia sintetica delle modifiche |

## Regola di aggiornamento

Ogni intervento concluso deve aggiornare:

- il documento tematico interessato;
- `docs/CURRENT_STATUS.md` se cambia lo stato corrente;
- `CHANGELOG.md` con data, file coinvolti e risultato del test.

Il cumulativo in `archive/` resta la memoria storica e viene sostituito soltanto da una nuova versione cumulativa completa, senza cancellare la precedente.

