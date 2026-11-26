# 04 — Scrivere e rivedere un libro (manoscritto)

**Skill:** ProjectLearns (`project-learns`)  
**Autore del pattern:** Tiziano Carpentieri

Un manoscritto di dodici capitoli in revisione. Quando lavori con un agente su un capitolo, ti aiuta bene sul singolo paragrafo — ma nella chat successiva dimentica la voce del libro, cambia il registro o reintroduce dettagli che avevi già modificato tre capitoli prima.

---

## Prima dell'adozione

```text
libro-officina/
  scaletta.md
  voce-e-tono.md
  capitoli/
    01-arrivo.md
    02-il-banco.md
    03-primo-inverno.md
    04-la-fiera.md
    05-ritorno.md
  appunti/
    personaggi-e-date.md
    tagli-e-idee.md
```

## La richiesta

> Usa ProjectLearns su questo manoscritto. Lascia tutti i capitoli intatti, crea una mappa chiara di stato e continuità, e aiutami a non perdere le scelte fatte durante le revisioni.

## Cosa fa ProjectLearns

Legge scaletta, appunti di voce, cronologia e capitoli reali (non solo la scaletta). Mentre legge i capitoli scopre un conflitto concreto:
- `capitoli/02-il-banco.md` colloca la consegna del tornio a **ottobre** (pioggia e luce bassa),
- `appunti/personaggi-e-date.md` e `capitoli/05-ritorno.md` parlano ancora di **maggio**.

ProjectLearns non riscrive alcun capitolo di nascosto. Crea `PROJECT_INDEX.md` con lo stato reale dei capitoli e lascia il conflitto ben visibile finché l'autore non decide.

Estratto di `PROJECT_INDEX.md`:

```markdown
# Mappa del manoscritto — libro-officina

- [scaletta.md](scaletta.md) — struttura e stato di revisione dei capitoli.
- [voce-e-tono.md](voce-e-tono.md) — scelte di stile, ritmo e lessico da preservare.
- [appunti/personaggi-e-date.md](appunti/personaggi-e-date.md) — bibbia di continuità (nomi, luoghi, cronologia).
- **Continuità da decidere:** la consegna del tornio è in ottobre in [capitoli/02-il-banco.md](capitoli/02-il-banco.md) e in maggio in [capitoli/05-ritorno.md](capitoli/05-ritorno.md) e [appunti/personaggi-e-date.md](appunti/personaggi-e-date.md).
```

## Dopo la decisione dell'autore

L'autore conferma: *"Resta ottobre. La luce autunnale serve al tono del capitolo 2, quindi va riallineato il capitolo 5. E durante le revisioni non voglio aperture generiche o riassuntive all'inizio delle scene."*

ProjectLearns:
1. Aggiorna `appunti/personaggi-e-date.md` con la scelta confermata (ottobre) e il perché, e segna il capitolo 5 come "da riallineare su stagione/luce" in `scaletta.md`.
2. Aggiunge due controlli precisi in `AGENTS.md`:

```markdown
- **Continuità cronologica:** prima di modificare scene nei capitoli 3–7, verifica date, stagione e riferimenti atmosferici contro `appunti/personaggi-e-date.md` (consegna del tornio fissata a ottobre).
- **Attacco delle scene:** durante la revisione, non inserire frasi introduttive riassuntive; controlla che ogni scena si apra su un'azione o un dettaglio concreto (vedi `voce-e-tono.md`).
```

## Alla sessione successiva

Due settimane dopo apri una nuova chat per rivedere `capitoli/05-ritorno.md`. Prima ancora di toccare una riga, l'agente conosce voce, cronologia confermata e i punti precisi da verificare: la revisione resta coerente dall'inizio alla fine del libro.
