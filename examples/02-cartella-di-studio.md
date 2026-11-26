# 02 — Una cartella di studio autonomo

**Skill:** ProjectLearns (`project-learns`)  
**Autore del pattern:** Tiziano Carpentieri

Appunti sparsi per studiare statistica e valutazione dei modelli. Ogni volta che apri una chat nuova per farti interrogare o chiarire un dubbio, devi rispiegare che cosa hai già studiato, quali notazioni stai usando e quali errori continui a ripetere.

---

## Prima dell'adozione

```text
studio-ml/
  programma.md                 # lista di 8 moduli, alcuni segnati "fatto"
  appunti/
    01-probabilita.md
    02-metriche-classificazione.md
    03-cross-validation.md
  esercizi/
    foglio-metriche.md         # esercizi svolti con due correzioni a mano
```

## La richiesta

> Usa ProjectLearns per organizzare questa cartella di studio. Lascia i miei appunti dove sono, aiutami a capire cosa è ancora aperto e tieni traccia degli errori che faccio spesso.

## Cosa fa ProjectLearns

Non introduce gergo da azienda software ("deliverable", "deployment", "processo operativo"). Adatta la struttura allo studio:
- crea `PROJECT_INDEX.md` come mappa del percorso (moduli coperti, focus attuale, dove stanno gli esercizi);
- aggiunge `AGENTS.md` con il modo in cui vuoi studiare (esempi numerici prima delle formule, domande brevi di verifica) e la regola di manutenzione;
- riusa `programma.md` per lo stato e propone un unico file leggero `appunti/errori-ricorrenti.md` solo perché non esisteva ancora un posto dove raccogliere i falsi amici concettuali.

Estratto di `PROJECT_INDEX.md`:

```markdown
# Mappa di studio — studio-ml

- [programma.md](programma.md) — stato dei moduli e argomento in corso (cross-validation).
- [appunti/02-metriche-classificazione.md](appunti/02-metriche-classificazione.md) — definizioni e notazione usata.
- [esercizi/foglio-metriche.md](esercizi/foglio-metriche.md) — esercizi svolti e dubbi da riprendere.
- [appunti/errori-ricorrenti.md](appunti/errori-ricorrenti.md) — concetti che confondo spesso e controesempi.
```

## Dopo un errore ricorrente

In due sessioni diverse emerge lo stesso inciampo: invertire il denominatore di *precision* e *recall* quando le classi sono sbilanciate, e fare scaling dei dati prima dello split train/test.

1. In `appunti/errori-ricorrenti.md` resta l'esempio numerico che ti ha chiarito il concetto una volta per tutte.
2. In `AGENTS.md` entra una regola breve di verifica:

```markdown
- **Metriche e data leakage:** quando lavoriamo su esercizi di classificazione o pipeline di validazione, prima di passare alla formula verifica con me il denominatore (`FP` vs `FN`, vedi `appunti/02-metriche-classificazione.md`) e controlla che ogni trasformazione sia stimata solo sul training fold.
```

## Alla sessione successiva

Apri una chat nuova una settimana dopo per fare esercizi sul modulo 4. Non devi rispiegare nulla: l'agente sa a che punto sei del programma, usa la tua stessa notazione e ti mette subito alla prova proprio sui due punti in cui sbagliavi.
