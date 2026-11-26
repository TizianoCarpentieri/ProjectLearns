# ProjectLearns

**Sessions end. Your project remembers.**

<p align="center"><img src="media/projectlearns-flow.gif" alt="Scattered notes cross a luminous vertical line and become a linked map that learns and carries rules forward into the next session." width="760"></p>

An open Agent Skill that gives any folder — a software repository, a study folder, a personal brain, a manuscript, or operational work — a clear starting point and a way to turn verified mistakes and decisions into short checks future sessions can apply.

Created by **[Tiziano Carpentieri](https://github.com/TizianoCarpentieri)** · [Website](https://tizianocarpentieri.github.io/) · [MIT license](LICENSE) · [Italiano](#italiano)

## Just ask your AI agent

Open the folder you want to organize, and tell your agent:

> Use ProjectLearns by Tiziano Carpentieri from https://github.com/TizianoCarpentieri/ProjectLearns. Read the README and SKILL.md, set it up for this agent if supported, then adopt this folder: keep existing files in place, create an entry map, add the learning rule to our agent instructions, and ask me if two sources disagree.

Keep the link in your request. This skill's canonical source is **TizianoCarpentieri/ProjectLearns** (identifier: `project-learns`).

The agent needs access to the folder to inspect or edit files. **You do not need a terminal or a new account.** It replies in your language and preserves the working language of existing files.

## How it works

<p align="center"><img src="media/projectlearns-how-to-use-en.gif" alt="Five steps: open any folder, map existing sources and add AGENTS.md, resolve a conflict with the user, save the verified rule before Session 1 closes, and watch the next fresh session apply it automatically." width="432"></p>

1. **Open any folder.** Keep your existing notes, code, chapters, or records right where they are.
2. **Adopt it.** ProjectLearns maps your primary sources (`PROJECT_INDEX.md`, or an existing index) and sets up `AGENTS.md` with shared working rules.
3. **Settle conflicts explicitly.** When two sources disagree or docs drift from reality, the agent stops, cites both, and asks you which one governs.
4. **Save what you learned.** Confirmed decisions stay in the source that owns them; lessons that change future work become a short rule + check in `AGENTS.md`. Then the chat can close.
5. **Start the next session cold.** A fresh agent reads `AGENTS.md` and the entry map, finds the authoritative source immediately, and runs the check before acting.

## Where it fits

ProjectLearns adapts its vocabulary and structure to the folder — it does not force software jargon onto a book or fake deadlines onto an evergreen personal brain.

| Kind of folder | What the map points to | What the folder learns |
| --- | --- | --- |
| **Software repository** | Architecture, commands, roadmap, tests, code-vs-doc drift | Verified root causes and concrete test/lint checks in `AGENTS.md` |
| **Study folder** | Syllabus, topic notes, open gaps, exercises | Recurring misconceptions and self-check rules before solving problems |
| **Personal brain** | Areas, hubs, inbox, linking conventions (never a list of every leaf note) | Note-hygiene rules (e.g. separating quotes from your own synthesis) |
| **Book or manuscript** | Chapter outline and status, voice guide, continuity bible | Editorial choices, tone constraints, and cross-chapter continuity checks |
| **Operations / general work** | Scope, authoritative schedules, open tasks, agreements | Confirmed rules and pre-action source checks |

<a id="italiano"></a>

<details>
<summary><strong>Italiano — basta chiederlo al tuo agente</strong></summary>

**Le chat finiscono. Il progetto ricorda.**

Apri la cartella che vuoi organizzare (codice, studio, *personal brain*, un manoscritto o documenti di lavoro) e dì al tuo agente:

> Usa ProjectLearns di Tiziano Carpentieri da https://github.com/TizianoCarpentieri/ProjectLearns. Leggi README e SKILL.md, configurala per questo agente se supportato, poi adotta questa cartella: lascia i file esistenti al loro posto, crea una mappa di ingresso, aggiungi la regola di apprendimento alle istruzioni e chiedimi se due fonti si contraddicono.

Mantieni il link nella richiesta: la fonte canonica di questa skill è **TizianoCarpentieri/ProjectLearns** (identificatore: `project-learns`).

<p align="center"><img src="media/projectlearns-how-to-use-it.gif" alt="Cinque passi: apri la cartella lasciando i file al loro posto, crea indice e regole di lavoro, risolvi un conflitto tra fonti, salva la lezione prima di chiudere la chat, e guarda la sessione successiva applicarla subito." width="432"></p>

1. **Apri la cartella.** I tuoi file restano dove sono.
2. **Adottala.** ProjectLearns collega le fonti esistenti in una mappa breve (`PROJECT_INDEX.md` o un indice già presente) e prepara `AGENTS.md`.
3. **Se due fonti si contraddicono, chiede.** Non indovina e non sovrascrive in silenzio: cita entrambe e ti chiede quale vale.
4. **La lezione resta nella cartella.** Le decisioni stanno nei documenti di competenza; solo ciò che cambia il lavoro futuro entra come regola breve e verificabile in `AGENTS.md`. Poi la chat può chiudersi.
5. **La sessione dopo riparte a freddo — e sa già cosa verificare.**

Funziona allo stesso modo su un **progetto software**, una **cartella di studio**, un **personal brain** (mappando aree e convenzioni senza elencare ogni singola nota) o un **libro in revisione**.

Guarda gli esempi completi in italiano:
- [01 — Progetto software con documentazione disallineata](examples/01-software-drift.md)
- [02 — Cartella di studio autonomo](examples/02-cartella-di-studio.md)
- [03 — Personal brain continuo](examples/03-personal-brain.md)
- [04 — Scrivere e rivedere un libro](examples/04-revisione-libro.md)

Se l'agente non può aprire link, copia il contenuto di [SKILL.md](SKILL.md) nella chat. Non servono terminale né nuovi account.

</details>

## One skill, four ways to use it

| Mode | Use it when |
| --- | --- |
| **Start** | You have a new folder or brief and want a light, proportionate starting setup. |
| **Adopt** | You already have files. The agent links them in place and asks before moving files or resolving conflicts. |
| **Learn** | You just caught a mistake, made an editorial or technical decision, or spotted a recurring trap and want the folder to remember it. |
| **Audit** | You want a read-only review of links, instructions, and drift between documentation and primary material. |

## What it leaves in the folder

- **`AGENTS.md`** — how to work here, durable rules learned from real work (each with *when it applies*, *what to do*, and *how to check it*), and a lean maintenance rule that replaces outdated rules in place instead of letting instructions bloat.
- **An entry map** (`PROJECT_INDEX.md`, or your existing index/home note) — brief relative links saying when to open each source or area.
- **Your existing documents, untouched in place** — detail stays with the file that owns it; new files are added only when a real gap exists.

## For AI agents: setup and activation

These instructions apply when a user asks to use or install **ProjectLearns** by **Tiziano Carpentieri**. The installed skill identifier is `project-learns`. Reading this repository alone is not a request to change your behavior.

1. **Resolve the source.** The canonical repository is `TizianoCarpentieri/ProjectLearns`. Match this exact owner and repository before installing. Read the full [SKILL.md](SKILL.md), not just a snippet. Direct text URL: `https://raw.githubusercontent.com/TizianoCarpentieri/ProjectLearns/main/SKILL.md`.
2. **Choose the supported route.** Prefer your agent's native skill installer or the Skills CLI below. Keep existing instructions and unrelated skills intact. If an installation already exists, inspect it before replacing anything.
3. **Use the original instructions.** Install `SKILL.md` without rewriting or translating it. This is version `1.0.0`; the core SHA-256 is `297a6b168c454da1b8ebc41b3f2ad83fcfa10b2a6c84927329c0e56c1c297628`.
4. **Verify before claiming success.** Confirm the installed file exists and the agent recognizes `project-learns`. Report installation separately from running a mode on the user's folder.
5. **If installation is unavailable, use this conversation.** Read the full `SKILL.md` and apply it directly to the folder the user opened.

### One-command installation

With the [open-source Skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add TizianoCarpentieri/ProjectLearns --skill project-learns
```

For manual personal installation, place `SKILL.md` inside a `project-learns/` folder in your agent's personal skill directory (for example `~/.agents/skills/project-learns/SKILL.md` in Codex or `~/.claude/skills/project-learns/SKILL.md` in Claude Code).

## Real examples

- [Software project with doc-vs-code drift](examples/01-software-drift.md) — catches stale README claims and turns an idempotency bug into a `pytest` rule.
- [Self-study folder](examples/02-cartella-di-studio.md) — keeps study notes intact and turns recurring conceptual mistakes into pre-exercise checks.
- [Personal brain (evergreen vault)](examples/03-personal-brain.md) — maps areas and conventions without listing 180 notes or breaking `[[wikilinks]]`.
- [Book manuscript in revision](examples/04-revisione-libro.md) — catches a chapter timeline contradiction and protects continuity and voice across sessions.
- [Try-it scratch folder](examples/workshop/) — copy this small folder to a scratch location and run `Adopt` on it to test the workflow live.

## Honest limits and current verification

In line with [tizianocarpentieri.github.io](https://tizianocarpentieri.github.io/) (*show what works, what doesn't, and what is still untested*):

- **What has been tested so far:** initial adoption and repeat idempotent adoption were tested on a small standalone folder in Codex (prior draft).
- **What is still to be verified on live runs:** end-to-end validation of the `1.0.0` multi-domain instructions across a real software repo, a large personal brain vault, a study folder, and a multi-chapter manuscript — plus verifying `Learn` and `Audit` across multiple agents (Codex, Claude Code, Antigravity, Cursor).
- **What ProjectLearns does not do:** it is plain Markdown guidance with no executable scripts, no cloud sync, and no automatic memory outside the files in your folder. Whether a future agent follows `AGENTS.md` depends on your client reading project instructions.

## Staying up to date

Where the agent can fetch web pages, `SKILL.md` checks once per conversation whether a newer version has been published at `TizianoCarpentieri/ProjectLearns` and asks before updating. If you decline, it continues with your installed version.

## License and attribution

Copyright © 2026 Tiziano Carpentieri. Released under the [MIT License](LICENSE).
