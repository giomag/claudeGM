---
name: save-session
description: "Salva il checkpoint della sessione corrente: aggiorna daily note, Open Loops, Session Log e memory. Usala quando l'utente scrive /save-session o chiede di salvare lo stato della sessione."
---

# Save Session — Checkpoint di fine sessione

Esegui queste operazioni in sequenza per salvare lo stato della sessione corrente.

## 1. Session Log (con rotazione mensile)

### 1a. Rotazione

Prima di scrivere, controlla le date delle entry in `Session Log.md`:
- Se ci sono entry di **mesi precedenti** rispetto a quello corrente, spostale in `08 - Archive/Session Logs/Session Log YYYY-MM.md` (es. `Session Log 2026-03.md`)
- Il file archivio ha lo stesso frontmatter del Session Log e le entry in ordine cronologico inverso
- In `Session Log.md` restano solo le entry del mese corrente
- Se non ci sono entry di mesi precedenti, salta questo step

### 1b. Nuova entry

Aggiungi in cima (dopo il frontmatter) una nuova entry con:

```markdown
## [DATA ODIERNA] — [Titolo breve della sessione, max 5 parole]

**Fatto:**
- [bullet list di cosa abbiamo fatto in questa sessione]

**Decisioni prese:**
- [decisioni chiave, se ce ne sono — altrimenti ometti la sezione]

**Prossima sessione:**
- [cosa resta da fare, contesto necessario per riprendere, domande aperte]
```

Le entry piu' recenti devono stare in cima al file (ordine cronologico inverso).

## 2. Daily Note

Leggi o crea la daily note di oggi in `01 - Daily/[DATA].md` (usa il template Daily Note). Aggiorna la sezione "## Note" con un riassunto breve di cosa abbiamo fatto. Non sovrascrivere contenuto esistente, aggiungi in append.

## 3. Open Loops

Leggi `Open Loops.md` nella root del vault. Aggiorna:
- Segna come completati (`- [x]`) i task che abbiamo effettivamente finito in questa sessione
- Aggiungi nuovi task emersi durante la sessione nella sezione appropriata
- Se un task e' stato spostato o e' cambiato contesto, aggiornalo

## 4. Inbox

Controlla se ci sono note in `00 - Inbox/`. Se ce ne sono, mostra all'utente l'elenco e per ognuna proponi cosa farne:
- **Spostare** nella cartella giusta (o integrare in una nota esistente)
- **Lasciare** in Inbox se non e' stata ancora lavorata
- **Cancellare** se non serve piu' (gia' processata, superata)

Chiedi conferma all'utente prima di spostare o cancellare qualsiasi file dall'Inbox.

## 5. Memory

I memory files si trovano in `99 - Claude/memory/` nel vault (NON in ~/.claude/projects/).
L'indice e' `99 - Claude/memory/MEMORY.md`.

Valuta se durante la sessione sono emersi:
- **Nuovi fatti stabili** sull'utente, sul progetto o sul team → aggiorna/crea memory files in `99 - Claude/memory/`
- **Feedback** su come lavorare → salva come feedback memory
- **Riferimenti esterni** → salva come reference memory

Aggiorna solo se ci sono informazioni nuove e durature. Non creare memory per cose gia' salvate o per dettagli effimeri.
Quando crei un nuovo file memory, aggiorna anche l'indice `99 - Claude/memory/MEMORY.md`.

## 6. Conferma

Mostra all'utente un riepilogo conciso di cosa hai salvato:
- Quante entry nel session log
- Task completati e nuovi in Open Loops
- Memory aggiornate (se presenti)
