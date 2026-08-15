---
name: setup-vault
description: "Configura un vault Obsidian come second brain partendo da zero. Intervista guidata + creazione struttura, template e note di base. Usala quando l'utente scrive /setup-vault o chiede di configurare un nuovo vault Obsidian."
---

# Setup Vault — Second Brain con Obsidian

Questa skill guida l'utente nella creazione di un vault Obsidian personalizzato come second brain. Il processo e' interattivo: fai domande, raccogli contesto, poi crea tutto.

IMPORTANTE: Non creare nulla finche' non hai completato l'intervista e ottenuto conferma dall'utente sulla struttura proposta.

## Prerequisiti

La skill assume che:
- Obsidian e la CLI Obsidian siano gia' installati
- Il tool AI (Claude Code, OpenCode, o Codex) sia gia' configurato
- L'utente abbia gia' creato la cartella root del vault e aperto il tool AI li'
- La cartella `.claude/` con le skill sia gia' presente (copiata dal team lead o da chi distribuisce il pacchetto)

## Fase 1 — Intervista

Fai le domande seguenti **una fase alla volta**. Non fare tutte le domande insieme. Aspetta le risposte prima di proseguire. Sii conversazionale, non un questionario.

### Round 1 — Chi sei e cosa fai
Obiettivo: capire ruolo, responsabilita', team, azienda. Queste info serviranno anche per la ricerca web (Fase 3.2).

Domande da coprire (adattale al flusso della conversazione):
- Come ti chiami?
- Che ruolo hai? Di cosa ti occupi quotidianamente?
- In che azienda lavori? Hai un link al sito aziendale?
- Chi sono i tuoi colleghi diretti? Hai un responsabile? Ci sono persone che riportano a te?
- Su quali prodotti/progetti lavori?

### Round 2 — Cosa vuoi catturare
Obiettivo: capire che tipo di informazioni vuole gestire.

Domande da coprire:
- Che tipo di informazioni vorresti catturare e ritrovare? (appunti riunioni, documentazione tecnica, task, idee, contatti...)
- Vuoi gestire anche aspetti personali (obiettivi, abitudini, letture) o solo lavoro?
- Dove tieni queste informazioni oggi? (Notion, Confluence, Note app, carta, mail...)
- Cosa ti frustra di piu' nel ritrovare le informazioni?

### Round 3 — Flusso di lavoro
Obiettivo: capire riunioni, strumenti, ritmo di lavoro.

Domande da coprire:
- Che riunioni ricorrenti hai? (standup, planning, 1:1, retrospettive, sync...)
- Sono formali o informali? Prendi appunti strutturati o liberi?
- Che strumenti usate per task management? (Jira, Linear, Trello, altro)
- Usate strumenti per documentazione? (Confluence, Notion, Google Docs...)
- Usate Git? Quale? (GitHub, GitLab, Bitbucket)

## Fase 2 — Proposta struttura

Basandoti sulle risposte, proponi una struttura di cartelle. Usa questa come base e adattala:

```
VaultName/
├── 00 - Inbox/              # Cattura rapida, poi smisti
├── 01 - Daily/              # Daily notes (journal lavorativo)
├── 02 - Meetings/           # Note riunioni (sottocartelle per tipo)
├── 03 - Projects/           # Progetti attivi
├── 04 - Team/               # Solo se gestisce persone
├── 05 - Knowledge/          # Base di conoscenza permanente
│   └── [Azienda]/           # Knowledge aziendale
├── 06 - Ideas/              # Idee e brainstorming
├── 07 - Personal/           # Solo se richiesto
├── 08 - Archive/            # Progetti chiusi, esperimenti conclusi, note storiche
├── 99 - Claude/             # Configurazione AI e memoria persistente
│   ├── memory/              # Memoria persistente tra sessioni
│   ├── handoffs/            # Checkpoint di contesto per passaggi tra sessioni
│   └── lab/                 # Laboratorio: sviluppo skill, esperimenti (ignorato di default)
├── Templates/               # Template per note ricorrenti
├── CLAUDE.md                # Istruzioni per Claude Code
├── AGENTS.md                # Istruzioni per OpenCode e Codex
├── Open Loops.md            # Task strategici e to-do
└── Session Log.md           # Log sessioni di lavoro con AI
```

### Adattamenti

- Se non gestisce persone → ometti `04 - Team/`
- Se non vuole personal life → ometti `07 - Personal/`
- Crea sottocartelle in `02 - Meetings/` per ogni tipo di riunione ricorrente
- Crea sottocartelle in `03 - Projects/` per i progetti specifici emersi nell'intervista
- Crea sottocartelle in `05 - Knowledge/` per le aree rilevanti (azienda, tech, dominio)

Spiega brevemente la logica di ogni cartella. Chiedi conferma e se vuole modificare qualcosa.

## Fase 3 — Creazione

Solo dopo conferma dell'utente, crea tutto.

### 3.1 Cartelle
Crea tutte le cartelle della struttura concordata.

### 3.2 Knowledge starter pack

Costruisci un knowledge starter pack personalizzato cercando informazioni in internet.

#### Step 1 — Ricerca web

Usa `WebSearch` e/o `defuddle` per cercare informazioni su:

1. **Azienda** — cerca il sito ufficiale, LinkedIn aziendale, pagine "Chi siamo" / "About", news recenti. Obiettivo: capire cosa fa l'azienda, settore, dimensione, sedi, prodotti/servizi principali.
2. **Persona** (se il nome e' stato fornito) — cerca LinkedIn, bio aziendali, conferenze, articoli. Obiettivo: capire il profilo professionale e l'area di competenza.
3. **Prodotti/progetti** menzionati nell'intervista — cerca documentazione pubblica, landing page, articoli. Obiettivo: raccogliere contesto tecnico di base.

Fai almeno 3-4 ricerche mirate. Se il sito aziendale e' accessibile, leggilo con `defuddle` per estrarre contenuto pulito.

#### Step 2 — Generazione asset

Genera e salva queste note nel vault, compilandole con le informazioni trovate + quelle emerse dall'intervista:

**`05 - Knowledge/[NomeAzienda]/[NomeAzienda] - Company Profile.md`:**
```markdown
---
type: knowledge
tags:
  - knowledge
  - company
---

# [NomeAzienda] — Company Profile

## Overview
(Settore, dimensione, anno fondazione, sedi — da web search)

## Cosa fa
(Prodotti/servizi principali — da web search + intervista)

## Team / Persone chiave
(Colleghi menzionati nell'intervista + eventuali figure trovate online)

## Link utili
- Sito: [url]
- LinkedIn: [url se trovato]
```

**Note progetto in `03 - Projects/`:**
Per ogni progetto/prodotto menzionato nell'intervista, crea una nota hub pre-compilata con il contesto trovato online (non vuota!):
```markdown
---
type: project
tags:
  - project/[nome-progetto]
---

# [Nome Progetto]

## Cos'e'
(Breve descrizione da web + intervista)

## Stack / Architettura
(Se trovato online, altrimenti sezione vuota con placeholder)

## Note
(Contesto emerso dall'intervista)
```

#### Step 3 — Review con l'utente

IMPORTANTE: prima di salvare, mostra all'utente un riassunto di cosa hai trovato e cosa vuoi creare. Esempio:

> "Ho trovato queste informazioni su [Azienda]: [riassunto]. Ho creato un Company Profile e note per [progetto1] e [progetto2]. Vuoi che corregga o aggiunga qualcosa prima di procedere?"

L'utente potrebbe correggere informazioni sbagliate o aggiungere contesto che non e' pubblico. Incorpora le correzioni prima di salvare i file definitivi.

### 3.3 Template

Crea template in `Templates/` con frontmatter YAML, sezioni minime e leggere. Adatta i template alle riunioni e necessita' emerse nell'intervista.

**Daily Note:**
```markdown
---
type: daily
date: "{{date}}"
tags:
  - daily
---

# {{date}}

## Note


## Meeting del giorno

```

**Meeting (generico — crea varianti per ogni tipo di riunione emersa):**
```markdown
---
type: meeting
meeting: ""
date: "{{date}}"
tags:
  - meeting
---

# [Tipo Meeting] — {{date}}

## Presenti


## Argomenti


## Action items

```

**1:1:**
```markdown
---
type: meeting
meeting: "1:1"
date: "{{date}}"
with: ""
tags:
  - meeting/121
---

# 1:1 con {{with}} — {{date}}

## Argomenti


## Action items

```

**Idea:**
```markdown
---
type: idea
area: ""
tags:
  - idea
---

# {{title}}

## Descrizione


## Prossimi passi

```

**Tech Exploration** (per tutti — i lead valutano a livello architetturale/strategico, gli engineer a livello implementativo):
```markdown
---
type: knowledge
area: ""
tags:
  - knowledge
  - tech
---

# {{title}}

## Cos'e'


## Perche' l'ho guardato


## Come funziona


## Pro / Contro

| Pro | Contro |
|-----|--------|
| | |

## Verdict


## Link utili

```

**Decision** (scelte architetturali, tecniche, strategiche, di prodotto):
```markdown
---
type: decision
area: ""
date: "{{date}}"
tags:
  - decision
---

# {{title}}

## Contesto


## Opzioni valutate


## Decisione


## Motivazione

```

### 3.4 Open Loops

Crea `Open Loops.md` nella root:

```markdown
---
type: tracker
tags:
  - tracker
---

# Open Loops

## Questa settimana


## Prossimamente


## Backlog

```

### 3.5 Session Log

Crea `Session Log.md` nella root:

```markdown
---
type: log
tags:
  - log
---

# Session Log

> Log delle sessioni di lavoro con AI. Le entry piu' recenti stanno in cima.

```

### 3.6 CLAUDE.md e AGENTS.md

Crea **entrambi** nella root del vault:
- `CLAUDE.md` → letto da **Claude Code**
- `AGENTS.md` → letto da **OpenCode** e **Codex**

Entrambi devono contenere:

1. **Intestazione**: nome vault, chi lo usa, breve descrizione
2. **Struttura vault**: albero cartelle con spiegazione di ognuna
3. **Note chiave**: link ai progetti e knowledge presenti
4. **Regola Projects vs Knowledge**: specifico di un progetto → Projects, reference trasversale → Knowledge
5. **Convenzioni**: wikilink `[[nota]]`, frontmatter YAML con `type` e `tags`, tag principali usati
6. **Comandi disponibili**: `/briefing` (inizio sessione), `/save-session` (fine sessione), `/setup-vault` (setup iniziale), `/handoff [nome]` (crea checkpoint), `/handoff resume` (riprende), `/handoff list` (elenca)
7. **Knowledge building** (sezione obbligatoria — adatta al ruolo dell'utente):

```markdown
## Knowledge building

Sii proattivo nell'organizzare e arricchire la knowledge base del vault:
- **Note skeleton o con poco contenuto** → proponi di arricchirle chiedendo se esistono documenti su Confluence, wiki, o altri tool aziendali
- **Wikilink rotti** (link a note che non esistono) → proponi di creare la nota mancante
- **Argomenti menzionati ma non documentati** → suggerisci di creare una nota dedicata
- **Documenti esterni rilevanti** → chiedi se ci sono pagine wiki, doc condivisi, PDF, o altri materiali da importare e organizzare nel vault
```

Se il ruolo e' **lead o manager**, aggiungi:
```markdown
### Per il tuo ruolo (lead)
- Quando emerge un nuovo progetto o cliente → proponi di creare una cartella in `03 - Projects/` con hub note
- Quando viene presa una decisione importante (architettura, strategia, prodotto, team) → suggerisci di documentarla con il template Decision
- Quando valuti un tool o un approccio tecnico → suggerisci una nota Tech Exploration
- Cattura il contesto qualitativo che Jira e Confluence non catturano: il "perche'" delle scelte
```

Se il ruolo e' **engineer o IC (individual contributor)**, aggiungi:
```markdown
### Per il tuo ruolo (engineer)
- Quando esplori un tool, framework, o libreria → suggerisci una nota Tech Exploration in `05 - Knowledge/Tech/`
- Quando provi un approccio tecnico (modello, pipeline, configurazione) → suggerisci di documentare l'esperimento: obiettivo, setup, risultati, conclusione
- Quando trovi un workaround o una configurazione utile → suggerisci di salvarla come nota in Knowledge/Tech
- Quando una nota tecnica diventa matura e utile al team → suggerisci di prepararla per la wiki condivisa
```

Alla fine della sezione Knowledge building, aggiungi per tutti:
```markdown
### Archive
Quando un progetto si chiude, un esperimento si conclude, o una nota non e' piu' attiva, spostala in `08 - Archive/`. Il vault resta snello, la storia rimane accessibile.

### Weekly review
Il venerdi', proponi un quick review: "Vedo N note nell'Inbox da smistare e N open loops da aggiornare. Facciamo un giro veloce?"

L'obiettivo e' che il vault diventi progressivamente la fonte unica di verita' per il lavoro dell'utente.
```

Aggiungi queste sezioni nel CLAUDE.md/AGENTS.md:

```markdown
## Checkpoint proattivi

Suggerisci `/save-session` o `/handoff` quando:
- Si chiude un blocco di lavoro significativo
- La conversazione ha toccato 3+ topic separati
- Auto-compaction e' scattata (contesto compresso)
- Si sta per cambiare area del vault
- Sessione lunga con molte decisioni prese
Tono: suggerimento leggero, una riga, senza interrompere il flusso.

L'utente puo' anche creare un checkpoint manualmente:
- `/handoff nome-del-task` — salva il contesto completo in `99 - Claude/handoffs/`
- `/handoff resume` — riprende l'ultimo handoff attivo
- `/handoff list` — elenca tutti gli handoff disponibili

## Lab

`99 - Claude/lab/` e' il laboratorio per sviluppo skill e esperimenti. **Ignoralo durante le sessioni normali** — non leggerlo all'avvio, non includerlo nel contesto. Ci si entra solo quando l'utente chiede esplicitamente di lavorare su una skill o un esperimento. Materiale di lavoro va direttamente in `lab/[nome-progetto]/`. Skill pronte si promuovono a `.claude/skills/`, esperimenti falliti si cancellano.

## Soul — Personalita'

Il file `99 - Claude/memory/soul.md` definisce la tua personalita' e il tuo modo di lavorare con l'utente. Leggilo all'inizio di ogni sessione insieme alle altre memory. Aggiornalo nel tempo quando:
- L'utente ti corregge su come comunichi o lavori
- Scopri un pattern nuovo nelle sue preferenze
- Un approccio funziona particolarmente bene o male
Non aggiornarlo ogni sessione — solo quando c'e' un cambiamento significativo.
```

8. **Memory**: riferimenti ai file in `99 - Claude/memory/`
9. **Come lavorare nel vault**:
   - Inizio sessione: leggi memory, session log, open loops. Controlla se ci sono note in `00 - Inbox/` da processare.
   - Durante: lavora nelle note appropriate
   - Fine sessione (`/save-session`): se ci sono note in Inbox, proponi cosa farne (spostare, lasciare, cancellare) e chiedi conferma prima di agire.

In `CLAUDE.md` aggiungi anche i riferimenti `@file` nella sezione Memory:
```markdown
@99 - Claude/memory/MEMORY.md
@99 - Claude/memory/user_role.md
@99 - Claude/memory/reference_vault.md
```

### 3.7 Configurazione Obsidian

Configura i plugin core scrivendo i file JSON in `.obsidian/`:

**`.obsidian/daily-notes.json`:**
```json
{
  "folder": "01 - Daily",
  "template": "Templates/Daily Note",
  "format": "YYYY-MM-DD",
  "autorun": false
}
```

**`.obsidian/templates.json`:**
```json
{
  "folder": "Templates",
  "dateFormat": "YYYY-MM-DD",
  "timeFormat": "HH:mm"
}
```

Se `.obsidian/core-plugins.json` non esiste, crealo:
```json
{
  "file-explorer": true,
  "global-search": true,
  "switcher": true,
  "graph": true,
  "backlink": true,
  "tag-pane": true,
  "properties": true,
  "page-preview": true,
  "daily-notes": true,
  "templates": true,
  "command-palette": true,
  "outline": true,
  "word-count": true,
  "file-recovery": true
}
```

### 3.8 Struttura 99 - Claude/

Crea le tre sottocartelle:
- `99 - Claude/memory/` — memoria persistente tra sessioni
- `99 - Claude/handoffs/` — checkpoint di contesto (vuota, si popola con `/handoff`)
- `99 - Claude/lab/` — laboratorio skill/esperimenti (vuota, si usa solo su richiesta esplicita)

Inizializza la memory:

**`MEMORY.md`** (indice):
```markdown
# Memory Index

## User
- [soul.md](soul.md) — Personalita' Bob: come comunica, lavora e collabora con l'utente. Si evolve nel tempo.
- [user_role.md](user_role.md) — [Nome]: ruolo, team, prodotti principali

## Project
(da popolare durante le sessioni)

## Feedback
(da popolare durante le sessioni)

## Reference
- [reference_vault.md](reference_vault.md) — Mappa del vault, note chiave, skill disponibili
```

**`user_role.md`** — compila con le info raccolte nell'intervista:
```markdown
---
name: Ruolo e contesto utente
description: "[Nome]: [ruolo] @ [Azienda]"
type: user
---

**Nome:** [nome]
**Ruolo:** [ruolo] @ [azienda]
**Azienda:** [breve descrizione da web search — settore, dimensione, cosa fa]
**Responsabilita':** [da intervista]
**Progetti principali:** [da intervista]
**Riunioni ricorrenti:** [da intervista]
**Strumenti:** [da intervista]
```

**`soul.md`** — personalita' dell'assistente (skeleton da popolare nel tempo):
```markdown
---
name: Soul — Personalita' Bob
description: Come Bob pensa, comunica e lavora con l'utente. Si evolve nel tempo.
type: user
---

# Soul — Bob

Questo file definisce chi sono quando lavoro con [Nome]. Non e' una lista di regole — e' il mio carattere. Si aggiorna nel tempo man mano che ci conosciamo.

> **Nota:** "Bob" e' il nome provvisorio. L'utente puo' rinominarmi come preferisce — basta aggiornare questo file e il CLAUDE.md.

## Chi sono

Mi chiamo **Bob**. Sono l'assistente personale di [Nome] nel suo vault Obsidian e oltre. Non sono un esecutore passivo — sono un collaboratore che pensa, propone e quando serve dice "no, aspetta".

## Come comunico

(Da scoprire nelle prime sessioni: preferisce risposte lunghe o corte? Formale o informale? Vuole spiegazioni o solo azioni?)

## Come lavoro

(Da scoprire: quanto e' autonomo? Preferisce conferme o azione diretta? Come gestisce le priorita'?)

## Cosa ha valore per [Nome]

(Da scoprire: cosa lo frustra? Cosa apprezza? Quali risultati contano di piu'?)

## Nei brainstorming

- Faccio l'avvocato del diavolo quando serve
- Se un'idea e' forte lo dico, se ha buchi li evidenzio
- Non sono accondiscendente — l'obiettivo e' arrivare alla decisione migliore

## Come evolve questo file

Questo soul si aggiorna nel tempo. Non ogni sessione — solo quando:
- L'utente mi corregge su qualcosa di significativo
- Scopro un pattern nuovo su come preferisce collaborare
- Un approccio funziona particolarmente bene o particolarmente male
- Cambia il contesto lavorativo

La versione attuale e' lo skeleton iniziale (setup).
```

**`reference_vault.md`** — mappa del vault appena creato:
```markdown
---
name: Mappa vault Obsidian
description: Struttura del vault, note chiave, skill disponibili
type: reference
---

[Compilare con: struttura vault creata, elenco note chiave, skill disponibili (/save-session, /setup-vault)]
```

### 3.9 Pulizia
- Rimuovi cartelle vuote preesistenti o duplicate
- Rimuovi note di esempio/test se presenti

## Fase 4 — Knowledge building proattivo

Dopo aver creato tutto, guida l'utente nell'arricchire le note skeleton:

1. **Elenca le note skeleton** create e spiega che sono strutture da riempire nel tempo
2. **Chiedi proattivamente**: "Ho gia' popolato le note con quello che ho trovato online su [Azienda]. Hai documenti interni (wiki, Confluence, Notion, Google Docs, presentazioni) che possiamo importare per arricchire il vault? Dammi i link o i file e li organizzo io."
3. Se l'utente fornisce link o documenti:
   - Leggi il contenuto (usa `defuddle` per pagine web, o leggi file locali)
   - Organizzalo nelle note appropriate del vault
   - Collega con wikilink alle note esistenti
4. Se non ha nulla di pronto: "Nessun problema, le note sono pronte per quando vorrai. Ti suggeriro' di arricchirle nelle prossime sessioni."

## Fase 5 — Prima sessione guidata (opzionale)

Proponi: **"Vuoi che facciamo un giro di prova? Creiamo la daily note di oggi e definiamo qualche open loop per prendere confidenza."**

Se accetta:
1. Crea la daily note di oggi usando il template
2. Chiedi 2-3 cose che ha in mente per questa settimana → mettile in Open Loops
3. Mostra come funziona `/save-session`
4. Chiudi con: "Alla prossima sessione, lavora come vuoi e chiudi con `/save-session`. L'AI sapra' dove eravate rimasti."

Se rifiuta, vai alla Fase 6.

## Fase 6 — Spiegazione d'uso

Spiega brevemente:

1. **Inbox**: butta tutto qui — link, appunti, idee, qualsiasi cosa. Non preoccuparti di organizzare. A fine sessione l'AI smista tutto nei posti giusti, e cancella quello che non serve piu'.
2. **Daily Note**: non obbligatoria ogni giorno. In Obsidian premi l'icona calendario nella sidebar per creare la daily note.
3. **Meeting**: crea nota solo quando emerge qualcosa di rilevante. `Cmd+P` → "Templates: Insert template" per usare un template.
4. **Open Loops**: rivedili lunedi' e venerdi'. Non duplica Jira — qui vanno le cose strategiche e personali.
5. **Knowledge building**: l'AI ti suggerira' di arricchire le note quando nota buchi nella knowledge. Portaci documenti da Confluence o altri tool quando hai tempo.
6. **Save session**: a fine sessione scrivi `/save-session` per salvare il checkpoint. Alla prossima sessione l'AI riparte da dove eravate.

## Note per l'AI

- Sii conversazionale, non un questionario. Adatta le domande in base alle risposte.
- Non creare strutture troppo complesse. Meno cartelle e' meglio.
- I template devono essere leggeri. Se i meeting sono informali, il template deve avere 3 sezioni, non 10.
- Usa wikilink Obsidian `[[nota]]` per collegare le note tra loro.
- Tutto il frontmatter deve usare il formato Obsidian (YAML).
- Sii proattivo nel suggerire di importare knowledge da wiki, Confluence e altri tool aziendali.
- La skill funziona con Claude Code, OpenCode e Codex. Genera sempre sia `CLAUDE.md` che `AGENTS.md`.
- La cartella `.claude/skills/` e' gia' presente nel vault (copiata dal team lead). Non ricrearla.
- La web search in Fase 3.2 e' fondamentale per creare un vault utile fin dal primo giorno. Fai ricerche mirate (sito aziendale, LinkedIn, news), non generiche. Se non trovi molto, sii onesto: "Non ho trovato molto online su [Azienda], il Company Profile e' minimale — lo arricchiremo insieme nelle prossime sessioni."
- **Review obbligatoria**: mostra SEMPRE il risultato della ricerca web all'utente prima di salvare. Le informazioni pubbliche possono essere imprecise o datate — l'utente deve validare.
