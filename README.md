# Keel starter

Template per avviare ogni nuovo prodotto (MVP) con il [framework Keel](https://github.com/simocontini/Keel).
Template to start every new product (MVP) with the Keel framework.

## Inizia qui / Start here

> **[Keel v0.9.0](https://github.com/simocontini/Keel/releases/tag/v0.9.0)** · Il pacchetto e il marketplace di Claude Code usano lo stesso tag. / The package and the Claude Code marketplace use the same release tag.
>
> Se hai già installato Keel, verifica che Claude Code mostri il plugin 0.9.0 e riapri la sessione. / If you already have Keel installed, check that Claude Code shows plugin 0.9.0 and reopen the session.

**Con Claude Code** (consigliato se è la prima volta) / **With Claude Code** (recommended if this is your first time):

1. Crea una cartella vuota e apri Claude Code al suo interno. / Create an empty folder and open Claude Code in it.
2. Installa il plugin Keel / Install the Keel plugin:
   ```
   /plugin marketplace add simocontini/Keel
   /plugin install keel@keel
   ```
3. Scrivi `/keel-new` seguito da cosa vuoi costruire. Claude crea il progetto da questo template, ti fa qualche domanda
   e apre la prima pull request. / Type `/keel-new` followed by what you want to build: Claude creates the project from
   this template, asks a few questions and opens the first pull request.

Se hai già creato il repository dal template, aprilo in Claude Code e usa `/keel-new` per configurarlo. Claude propone il plugin quando accetti la fiducia nella cartella.

If you already created the repository from the template, open it in Claude Code and use `/keel-new` to set it up. Claude offers the plugin when you trust the folder.

## Dopo la configurazione / After setup

Descrivi la modifica in linguaggio naturale, per esempio «Aggiungi alla lista un pulsante per esportare i risultati filtrati». Prima di chiederti conferma, l’agente mostra il piano completo con file, attività, dipendenze, rischi, ripristino e una prova per ogni criterio. Puoi correggerlo o annullarlo. Rispondi «Approvo» per avviare lo sviluppo. Dopo i controlli ricevi le prove e una PR in bozza o un riepilogo locale. Revisione e rilascio restano a una persona.

Describe the change in plain language, for example “Add a button to export the filtered results”. Before asking for approval, the agent shows the complete plan with files, tasks, dependencies, risks, rollback and a proof for each criterion. You can revise or cancel it. Say “Approved” to start development. After verification you get evidence and a draft PR or local handoff. A person reviews and releases.

Dopo il consenso l’agente salva la stessa revisione nella specifica della funzionalità. Se il perimetro cambia, ti mostra le differenze e richiede una nuova conferma. Un’attività aperta, un criterio senza prova o un file fuori piano bloccano la consegna. [Formato e aggiornamento](.framework/methodology/workflow.it.md#piani-verificabili).

After approval the agent saves the same revision in the feature spec. Scope changes require a visible diff and fresh consent. An open task, an uncovered criterion or an unplanned file blocks handoff. [Format and upgrade](.framework/methodology/workflow.en.md#verified-plans).

| Claude Code | Italiano | English |
|---|---|---|
| `/keel-plan` | Solo piano, senza modifiche | Plan only, no edits |
| `/keel-research`, `/keel-design` | Ricerca o confronto di soluzioni | Research or design options |
| `/keel-build` | Esegui il piano concordato | Execute the agreed plan |
| `/keel-feature`, `/keel-fix` | Nuova funzione o correzione | Feature or fix |
| `/keel-verify`, `/keel-review` | Verifica o revisione | Verification or review |
| `/keel-done`, `/keel-help` | Consegna o stato | Handoff or status |

La modalità predefinita è `balanced`, con staging disattivato. Esegui `pnpm exec keel workflow` per leggere la configurazione. [Modalità e verifiche](.framework/methodology/workflow.it.md#modifiche-guidate).

The default mode is `balanced` with staging off. Run `pnpm exec keel workflow` to inspect the policy. [Modes and verification](.framework/methodology/workflow.en.md#guided-changes).

Con altri agenti (Codex, Cursor, Replit Agent) segui le sezioni qui sotto. / With other agents, follow the sections below.

## Per gli agenti AI / For AI agents

Se ti hanno chiesto di usare questo template / If you were asked to use this template:

1. Lavora nella radice del progetto dell'utente. Se la radice è già una repository creata da questo template
   (contiene `AGENTS.md` e `package.json` con nome `keel-starter`), passa al punto 2. Se è vuota, esegui
   `npx --yes --package github:simocontini/Keel keel new`: copia lo starter e installa le dipendenze. Git, il commit
   di partenza e il branch li gestisce la skill `bootstrap-mvp`. Se contiene altri file, fermati e chiedi all'utente di creare un repository
   con **Use this template** (o di partire da una cartella vuota). Non clonare questa repository in una
   sottocartella e non usarla solo come riferimento. / Work in the user's project root. If it already is a
   repository created from this template (`AGENTS.md` plus a `package.json` named `keel-starter`), go to step 2.
   If it is empty, run `npx --yes --package github:simocontini/Keel keel new` there; the `bootstrap-mvp` skill then sets
   up Git, the baseline commit and the branch. If it holds
   other files, stop and ask the user to create a repository from the template or start from an empty folder.
2. Esegui `pnpm install`, poi leggi `AGENTS.md` e segui `.agents/skills/bootstrap-mvp/SKILL.md` passo per passo.
   / Run `pnpm install`, then follow `AGENTS.md` and the `bootstrap-mvp` skill step by step.
3. Fai all'utente tutte le domande della skill, senza proporre nome, descrizione o prima funzione.
   Chiedi sempre se ha un design system da caricare, prima delle domande su colore, logo e lingua.
   Non copiare componenti dal repository del framework: li installa `keel bootstrap`.
   / Ask every question in the skill, including whether the user has a design system to load. Never copy components from the framework repository: `keel bootstrap` installs them.

## Come si usa

1. Su GitHub premi **Use this template** e dai alla nuova repository il nome del prodotto.
2. Apri la nuova repository nel tuo agente (Claude Code, Codex, Cursor o Replit Agent).
3. L'agente legge `AGENTS.md`, non trova `.framework/project.json` ed esegue la skill `bootstrap-mvp`:
   ti chiede cosa costruire, se hai un design system (altrimenti usa Keel Admin UI) e i dati del brand,
   poi lancia `keel bootstrap`, verifica i controlli e apre la prima PR.

Il framework è pubblico e si installa via HTTPS dal tag indicato in `package.json`. Non servono chiavi SSH,
deploy key o secret. Vedi la [guida](https://github.com/simocontini/Keel/blob/main/docs/getting-started.it.md).

## How to use it

1. On GitHub choose **Use this template** and name the new repository after the product.
2. Open the new repository in your coding agent.
3. The agent reads `AGENTS.md`, finds no `.framework/project.json` and runs the `bootstrap-mvp` skill.

The framework is public and installs over HTTPS from the release tag pinned in `package.json`, with no SSH key, deploy key or secret.

## Prompt pronti / Ready prompts

Da una cartella vuota (nuova app Replit, nuova cartella per Claude Code):

```text
Esegui `npx --yes --package github:simocontini/Keel keel new` nella radice del progetto, poi fai quello che stampa.
Voglio una dashboard admin per <chi la usa>.
```

Da un repository creato con **Use this template** e aperto nell'agente (Replit: Import from GitHub):

```text
Leggi AGENTS.md e segui la skill bootstrap-mvp. Voglio una dashboard admin per <chi la usa>.
```

## Licenza / Licence

Keel e questo template sono distribuiti con licenza MIT; il testo è in `.framework/LICENSE`. Il file non sta nella radice perché il codice del prodotto che crei è tuo e la sua licenza la scegli tu. Conserva `.framework/LICENSE` e i `NOTICE.md`.

Keel and this template are released under the MIT licence; the text is in `.framework/LICENSE`. It is not in the root because the code of the product you create is yours, and you choose its licence. Keep `.framework/LICENSE` and the `NOTICE.md` files.

## Manutenzione del template

Questa repository si rigenera con `keel init` dal framework. Per aggiornarla: cambia il riferimento
del framework in `package.json` (tag `#vX.Y.Z` o SHA completo) e nella voce di `.framework/approved-dependencies.json`, esegui `pnpm install` e `pnpm exec keel sync`, controlla anche `AGENTS.md` e i template della specifica e della PR, che restano di proprietà del progetto. Apri una PR.
Non sviluppare prodotti qui.
