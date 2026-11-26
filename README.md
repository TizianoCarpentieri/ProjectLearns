# ProjectLearns

**Solid foundations. Great projects.**

<p align="center"><img src="https://tizianocarpentieri.github.io/assets/projectlearns-flow.gif" alt="Scattered notes cross a luminous vertical line and become a linked map that learns and carries rules forward." width="760"></p>

An open Agent Skill that gives any folder — a software repository, a study folder, a personal brain, a manuscript, or operational work — a clear starting point and lean working rules in place, so the project keeps growing regardless of harness, sessions, agent count, or LLM.

Created by **[Tiziano Carpentieri](https://github.com/TizianoCarpentieri)** · [Website](https://tizianocarpentieri.github.io/projectlearns/) · [LinkedIn](https://www.linkedin.com/in/tiziano-carpentieri-pmroma/) · [MIT license](LICENSE) · [Italiano](#italiano)

## Just ask your AI agent

Open the folder you want to organize, and tell your agent:

> Use ProjectLearns by Tiziano Carpentieri from https://github.com/TizianoCarpentieri/ProjectLearns. Read the README and SKILL.md, set it up for this agent if supported, then adopt this folder: keep existing files in place, create an entry map, add the learning rule to our agent instructions, and ask me if two sources disagree.

Keep the link in your request. This skill's canonical source is **TizianoCarpentieri/ProjectLearns** (identifier: `project-learns`).

The agent needs access to the folder to inspect or edit files. **You do not need a terminal or a new account.** It replies in your language and preserves the working language of existing files.

## How it works

<p align="center"><img src="https://tizianocarpentieri.github.io/assets/projectlearns-how-to-use-en.gif" alt="Five steps: without foundations builds stall early; ProjectLearns lays an entry map and working rules over existing files in place; verified lessons reinforce the foundations; different harnesses, agents, and LLMs build in parallel without starting over; the project grows in order session after session." width="432"></p>

1. **Without foundations, projects stall early.** Scattered files and forgotten context force every new session to guess or start over.
2. **Order in place.** ProjectLearns keeps your existing files where they are and anchors two plain-Markdown foundations over them: an entry map (`PROJECT_INDEX.md`, or an existing index) and shared rules in `AGENTS.md`.
3. **Every verified lesson reinforces the foundations.** When two sources disagree or a verified mistake changes how future work should run, the agent asks explicitly, records the reason in its owning source, and locks a short rule + check into `AGENTS.md`.
4. **Switch harness, LLMs, or agent count — nobody starts over.** A single agent or several agents in parallel, on different harnesses and models, read the same map and rules immediately.
5. **Grow in order across sessions.** Session after session, the project scales up while outdated rules are replaced in place so instructions stay lean.

The [project page](https://tizianocarpentieri.github.io/projectlearns/) shows these steps as an interactive film.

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

**Fondamenta solide. Grandi progetti.**

Pagina del progetto: [tizianocarpentieri.github.io/it/projectlearns](https://tizianocarpentieri.github.io/it/projectlearns/) · [LinkedIn](https://www.linkedin.com/in/tiziano-carpentieri-pmroma/)

Apri la cartella che vuoi organizzare (codice, studio, *personal brain*, un manoscritto o documenti di lavoro) e dì al tuo agente:

> Usa ProjectLearns di Tiziano Carpentieri da https://github.com/TizianoCarpentieri/ProjectLearns. Leggi README e SKILL.md, configurala per questo agente se supportato, poi adotta questa cartella: lascia i file esistenti al loro posto, crea una mappa di ingresso, aggiungi la regola di apprendimento alle istruzioni e chiedimi se due fonti si contraddicono.

Mantieni il link nella richiesta: la fonte canonica di questa skill è **TizianoCarpentieri/ProjectLearns** (identificatore: `project-learns`).

<p align="center"><img src="https://tizianocarpentieri.github.io/assets/projectlearns-how-to-use-it.gif" alt="Cinque passi: senza fondamenta i progetti si fermano presto; ProjectLearns ordina i file sul posto con mappa e regole; ogni errore verificato rinforza le fondamenta; harness, LLM e numero di agenti possono cambiare senza ripartire da zero; il progetto cresce con ordine sessione dopo sessione." width="432"></p>

1. **Senza fondamenta, ogni progetto si ferma presto.** File sparsi e contesto dimenticato costringono ogni nuova sessione a indovinare o ripartire da capo.
2. **Metti ordine sul posto.** I tuoi file restano dove sono; ProjectLearns vi ancora sopra una mappa d'ingresso (`PROJECT_INDEX.md` o un indice già presente) e le regole condivise in `AGENTS.md`.
3. **Ogni errore verificato rinforza le fondamenta.** Se due fonti si contraddicono si ferma e chiede; solo le lezioni verificate che cambiano il lavoro futuro diventano una regola breve e verificabile in `AGENTS.md`.
4. **Cambia harness, LLM o numero di agenti: nessuno riparte da zero.** Uno o più agenti in parallelo, su harness e modelli diversi, leggono subito la stessa mappa e le stesse regole.
5. **Sessione dopo sessione, il progetto cresce senza perdere ordine.** Le regole superate si sostituiscono sul posto, così le istruzioni restano snelle mentre il progetto diventa grande.

La [pagina del progetto](https://tizianocarpentieri.github.io/it/projectlearns/) mostra questi passi in un filmato interattivo.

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
