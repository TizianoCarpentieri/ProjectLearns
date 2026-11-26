# 01 — Un progetto software con documentazione disallineata

**Skill:** ProjectLearns (`project-learns`)  
**Autore del pattern:** Tiziano Carpentieri

Un piccolo servizio Python che funziona da mesi, ma il `README.md` descrive ancora la vecchia configurazione. Ogni nuova chat parte dal README, fa modifiche rotte e finisce per riscrivere cose già decise.

---

## Prima dell'adozione

```text
invoice-sync/
  README.md            # dice ancora "usa SQLite in locale, avvia con app.py"
  pyproject.toml       # usa PostgreSQL e CLI `invoice-sync`
  src/
    cli.py
    sync.py            # gestisce retry e idempotenza sui pagamenti
  tests/
    test_sync.py
  notes/
    deploy-checklist.md
```

## La richiesta

> Usa ProjectLearns su questa cartella. Collega i file esistenti senza spostarli, segnalando se la documentazione contraddice il codice.

## Cosa fa ProjectLearns

L'agente legge codice, configurazione, test e note **senza spostare nulla**. Trova un disallineamento concreto: `README.md` parla di SQLite e `app.py`, mentre `pyproject.toml` e `src/cli.py` usano PostgreSQL e il comando `invoice-sync`. Non riscrive di testa sua il README: segnala il drift con le prove e crea una mappa leggera.

Estratto di `PROJECT_INDEX.md`:

```markdown
# Project Index — invoice-sync

- [src/cli.py](src/cli.py) — punto di ingresso reale (`invoice-sync`).
- [src/sync.py](src/sync.py) — logica di sincronizzazione e idempotenza fatture.
- [tests/test_sync.py](tests/test_sync.py) — suite di verifica (`pytest`).
- [notes/deploy-checklist.md](notes/deploy-checklist.md) — passi di rilascio.
- **Disallineamento aperto:** [README.md](README.md) cita ancora SQLite e `app.py`, ma [pyproject.toml](pyproject.toml) usa PostgreSQL e `invoice-sync`.
```

## Dopo un errore verificato (modalità Learn)

Durante un lavoro successivo, una modifica a `src/sync.py` duplica una fattura quando l'API esterna risponde con un timeout dopo il commit. Il bug viene riprodotto e fissato con un test di regressione.

Invece di lasciare la scoperta sepolta nella cronologia di quella chat:
1. La causa e il contesto vengono annotati in `notes/decisions.md` (o nel file tecnico scelto dal progetto).
2. In `AGENTS.md` entra una regola corta, verificabile:

```markdown
- **Idempotenza sincronizzazione (`src/sync.py`):** ogni retry dopo timeout deve riusare la stessa `idempotency_key` salvata prima della chiamata. Prima di chiudere modifiche al flusso di sync, esegui `pytest tests/test_sync.py -k idempotency`.
```

## Alla sessione successiva

Una chat nuova si apre a freddo nella cartella, legge `AGENTS.md` e `PROJECT_INDEX.md`, sa subito quale comando lanciare, non si fida ciecamente del vecchio README e verifica il test di idempotenza prima di consegnare la modifica.
