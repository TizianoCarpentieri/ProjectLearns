# 03 — Un personal brain (base di conoscenza continua)

**Skill:** ProjectLearns (`project-learns`)  
**Autore del pattern:** Tiziano Carpentieri

Un vault Markdown personale (per esempio Obsidian o cartelle locali) con oltre 180 note accumulate in due anni: libri, articoli, idee di lavoro, progetti personali. Non ha una "data di fine" — cresce ogni settimana — e il rischio più grande con gli agenti AI è che creino duplicati, rompano i wikilink o mescolino citazioni altrui con pensieri tuoi.

---

## Prima dell'adozione

```text
brain/
  00-Inbox/            # 24 note grezze da smistare
  10-Aree/             # lettura, lavoro, salute, finanza
  20-Progetti/         # 3 progetti attivi
  30-Fonti/            # estratti da libri e articoli (90+ file)
  40-Note/             # note permanenti con [[wikilink]] (70+ file)
  Home.md              # indice parziale fermo a sei mesi fa
```

## La richiesta

> Adotta questo personal brain con ProjectLearns. Non elencare tutte le note e non spostare file: voglio una mappa chiara delle aree e regole semplici perché gli agenti rispettino il mio modo di prendere appunti.

## Cosa fa ProjectLearns

Un personal brain è **continuo**, non un progetto a scadenza. ProjectLearns:
- **riusa `Home.md`** come mappa di ingresso (non impone `PROJECT_INDEX.md` se c'è già un hub naturale) e mappa **aree, inbox e convenzioni**, mai l'elenco di tutte le 180 note;
- lascia intatti tutti i `[[wikilink]]`, tag e cartelle esistenti;
- segnala i punti aperti reali (per esempio: in `Home.md` compaiono due progetti ormai conclusi, e in `30-Fonti/` ci sono sia riassunti tuoi sia testi copiati senza distinzione).

Estratto di `AGENTS.md`:

```markdown
# Come lavorare in questo personal brain

Prima di creare o modificare note, leggi [Home.md](Home.md) e rispetta la struttura delle cartelle esistenti. Non spostare o rinominare file senza conferma: molti `[[wikilink]]` dipendono dai nomi attuali.

## Regole apprese

- **Citazioni vs parole mie (`30-Fonti/` e `40-Note/`):** separa sempre le citazioni letterali in blocco `>` dalla sintesi scritta con parole mie. Prima di spostare una nota da `00-Inbox/` a `40-Note/`, verifica che abbia almeno due righe di sintesi personale e un collegamento a un'area o nota esistente.
- **Niente note orfane:** quando proponi una nuova nota in `40-Note/`, controlla prima se esiste già una nota sullo stesso concetto cercando per sinonimi e wikilink.
```

## Come cresce nel tempo

Un mese dopo ti accorgi che i tag `#idea` e `#spunto` stanno frammentando la ricerca. Decidi di tenere solo `#spunto` e aggiorni la convenzione:
- ProjectLearns registra la scelta nella sezione convenzioni di `Home.md`,
- aggiorna sul posto la regola in `AGENTS.md` (senza accumulare vecchie regole contraddittorie).

La cartella resta leggera, coerente con il tuo modo di pensare e utilizzabile da qualsiasi agente in sessioni future.
