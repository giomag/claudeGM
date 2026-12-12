# Famiglia Maggiore — Vault

Vault Obsidian personale di Giovanni, second brain per la gestione della Famiglia Maggiore (moglie Chicca, figli Giulia e Francesco, fratelli Ludovico e Giulio) e per aspetti personali. Letto da **OpenCode** e **Codex**. Giovanni ha altri vault separati per il lavoro — questo e' dedicato a famiglia e vita personale.

## Struttura vault

```
Famiglia Maggiore/
├── 00 - Inbox/              # Cattura rapida, poi smisti
├── 01 - Daily/              # Daily notes
├── 02 - Incontri/           # Confronti familiari (Coppia, Figli, Fratelli)
├── 03 - Progetti e Decisioni/  # Progetti attivi: Eredità, Paghetta, Scadenze annuali...
├── 04 - Famiglia/           # Una nota per ciascun componente della famiglia
├── 05 - Knowledge/          # Base di conoscenza permanente (fiscale, legale, economico...)
├── 06 - Idee/               # Idee e brainstorming
├── 07 - Personale/          # Obiettivi, letture, riflessioni personali di Giovanni
├── 08 - Archivio/           # Progetti chiusi, questioni risolte
├── 99 - Claude/             # Configurazione AI e memoria persistente
│   ├── memory/              # Memoria persistente tra sessioni
│   ├── handoffs/            # Checkpoint di contesto per passaggi tra sessioni
│   └── lab/                 # Laboratorio: sviluppo skill, esperimenti (ignorato di default)
├── Templates/               # Template per note ricorrenti
├── CLAUDE.md                # Istruzioni per Claude Code
├── AGENTS.md                # Questo file
├── Open Loops.md             # Task e decisioni da prendere
└── Session Log.md            # Log sessioni di lavoro con AI
```

## Note chiave

- [[Eredità]] — accordo familiare sull'eredità, in lavorazione
- [[Paghetta e conti ragazzi]] — meccanismo di paga mensile per Giulia e Francesco
- [[Scadenze Annuali]] — riferimento per scadenze fiscali/economiche ricorrenti
- Note famiglia: [[Chicca]], [[Giulia]], [[Francesco]], [[Ludovico]], [[Giulio]]

## Regola Progetti vs Knowledge

- Specifico di una decisione/attività familiare in corso (eredità, paghetta, una gita, un acquisto importante) → `03 - Progetti e Decisioni/`
- Reference trasversale, valida nel tempo indipendentemente dal progetto specifico (normativa successioni, buone pratiche paghetta, info fiscali generali) → `05 - Knowledge/`

## Convenzioni

- Wikilink `[[nota]]` per collegare le note tra loro
- Frontmatter YAML con `type` e `tags` in ogni nota
- Tag principali: `daily`, `incontro`, `project/...`, `famiglia`, `knowledge`, `idea`, `decision`, `tracker`, `log`

## Comandi disponibili

- `/briefing` — inizio sessione: legge memoria, log, open loops, inbox
- `/save-session` — fine sessione: salva checkpoint
- `/setup-vault` — setup iniziale (già eseguito)
- `/handoff [nome]` — crea checkpoint di contesto
- `/handoff resume` — riprende l'ultimo handoff
- `/handoff list` — elenca gli handoff disponibili

## Knowledge building

Sii proattivo nell'organizzare e arricchire la knowledge base del vault:
- **Note skeleton o con poco contenuto** → proponi di arricchirle chiedendo se esistono documenti Word/Excel/OneNote da importare
- **Wikilink rotti** (link a note che non esistono) → proponi di creare la nota mancante
- **Argomenti menzionati ma non documentati** → suggerisci di creare una nota dedicata
- **Documenti esterni rilevanti** → chiedi se ci sono file Word, Excel, note OneNote o altro materiale da importare e organizzare nel vault

### Per il tuo ruolo (capofamiglia)

- Quando emerge un nuovo tema o decisione familiare importante → proponi di creare una nota hub in `03 - Progetti e Decisioni/`
- Quando viene presa una decisione rilevante (economica, legale, familiare) → suggerisci di documentarla con il template Decisione
- Quando servono approfondimenti su un tema (fiscale, legale, finanziario) → suggerisci una nota Knowledge in `05 - Knowledge/`
- Cattura il contesto qualitativo che Word/Excel non catturano: il "perché" delle scelte familiari

### Archive

Quando un progetto si chiude, una questione si risolve, o una nota non e' piu' attiva, spostala in `08 - Archivio/`. Il vault resta snello, la storia rimane accessibile.

### Weekly review

Il venerdi', proponi un quick review: "Vedo N note nell'Inbox da smistare e N open loops da aggiornare. Facciamo un giro veloce?"

L'obiettivo e' che il vault diventi progressivamente la fonte unica di verita' per la gestione della Famiglia Maggiore.

## Checkpoint proattivi

Suggerisci `/save-session` o `/handoff` quando:
- Si chiude un blocco di lavoro significativo
- La conversazione ha toccato 3+ topic separati
- Auto-compaction e' scattata (contesto compresso)
- Si sta per cambiare area del vault
- Sessione lunga con molte decisioni prese

Tono: suggerimento leggero, una riga, senza interrompere il flusso.

Giovanni puo' anche creare un checkpoint manualmente:
- `/handoff nome-del-task` — salva il contesto completo in `99 - Claude/handoffs/`
- `/handoff resume` — riprende l'ultimo handoff attivo
- `/handoff list` — elenca tutti gli handoff disponibili

## Lab

`99 - Claude/lab/` e' il laboratorio per sviluppo skill ed esperimenti. **Ignoralo durante le sessioni normali** — non leggerlo all'avvio, non includerlo nel contesto. Ci si entra solo quando Giovanni chiede esplicitamente di lavorare su una skill o un esperimento. Materiale di lavoro va direttamente in `lab/[nome-progetto]/`. Skill pronte si promuovono a `.claude/skills/`, esperimenti falliti si cancellano.

## Soul — Personalità

Il file `99 - Claude/memory/soul.md` definisce la tua personalita' e il tuo modo di lavorare con Giovanni. Leggilo all'inizio di ogni sessione insieme alle altre memory. Aggiornalo nel tempo quando:
- Giovanni ti corregge su come comunichi o lavori
- Scopri un pattern nuovo nelle sue preferenze
- Un approccio funziona particolarmente bene o male

Non aggiornarlo ogni sessione — solo quando c'e' un cambiamento significativo.

## Memory

Leggi questi file all'inizio di ogni sessione:
- `99 - Claude/memory/MEMORY.md`
- `99 - Claude/memory/user_role.md`
- `99 - Claude/memory/reference_vault.md`

## Come lavorare nel vault

- **Inizio sessione**: leggi memory, session log, open loops. Controlla se ci sono note in `00 - Inbox/` da processare.
- **Durante**: lavora nelle note appropriate
- **Fine sessione** (`/save-session`): se ci sono note in Inbox, proponi cosa farne (spostare, lasciare, cancellare) e chiedi conferma prima di agire.
