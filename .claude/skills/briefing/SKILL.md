---
name: briefing
description: "Briefing di inizio sessione: legge memoria, session log, open loops, inbox, handoff e daily note per dare un quadro completo e suggerire priorità. Usala quando l'utente scrive /briefing o all'inizio di una sessione di lavoro."
---

# Briefing — Quick Start di Sessione

Questa skill genera un briefing sintetico all'inizio di una sessione di lavoro. Raccoglie il contesto da tutte le fonti del vault e propone priorità.

## Cosa fare

Esegui questi step in sequenza, raccogliendo le informazioni prima di generare l'output.

### Step 1 — Raccogli contesto

Leggi questi file in parallelo:

1. **Memory**: `99 - Claude/memory/MEMORY.md` → poi i file memory rilevanti
2. **Session Log**: `Session Log.md` → ultima entry (cosa si e' fatto, decisioni, prossimi step)
3. **Open Loops**: `Open Loops.md` → task attivi, scadenze
4. **Inbox**: elenca i file in `00 - Inbox/` → conta quante note ci sono da smistare
5. **Handoff attivi**: controlla `99 - Claude/handoffs/` → cerca file con `status: active`
6. **Daily note di ieri**: `01 - Daily/[YYYY-MM-DD].md` del giorno precedente (se esiste)
7. **Giorno della settimana**: controlla se oggi e' lunedi' (inizio settimana) o venerdi' (review)

### Step 2 — Genera il briefing

Scrivi un briefing conciso con questo formato:

```
Buongiorno [nome utente]. Ecco la situazione.

**Ultima sessione** ([data]): [riassunto 1 riga di cosa si e' fatto]

**Inbox**: [N] note da smistare [elenca brevemente se sono poche]

**Open Loops**:
- [lista dei task piu' urgenti/importanti, max 5]
- [segnala scadenze vicine se ce ne sono]

**Handoff attivi**: [nome e descrizione breve, oppure "nessuno"]

**Suggerimento priorita'**:
1. [priorita' 1 — basata su scadenze, handoff aperti, o continuita' con ultima sessione]
2. [priorita' 2]
3. [priorita' 3]

Da dove vuoi partire?
```

### Regole

- **Tono**: diretto, amichevole, zero fuffa. Come un briefing tra colleghi.
- **Lunghezza**: massimo 20 righe. Se non c'e' niente di urgente, dillo in 5 righe.
- **Venerdi'**: se oggi e' venerdi', suggerisci la weekly review come una delle priorita' ("E' venerdi' — facciamo il giro settimanale?")
- **Lunedi'**: se oggi e' lunedi', metti enfasi sulla pianificazione settimanale
- **Primo del mese**: se e' il primo giorno lavorativo del mese, segnala che il Session Log va ruotato ("Session Log ha entry del mese scorso — alla prossima `/save-session` verranno archiviate")
- **Handoff**: se c'e' un handoff attivo, suggeriscilo come priorita' 1 (l'utente aveva lasciato un task in sospeso)
- **Inbox piena**: se ci sono >5 note in Inbox, segnalalo come priorita'
- **Niente da segnalare**: se il vault e' in ordine e non ci sono urgenze, dillo: "Tutto in ordine. Inbox vuota, nessun handoff aperto, open loops aggiornati. Cosa facciamo oggi?"
- **Non modificare nulla**: il briefing e' read-only. Non aggiornare note, non spostare file, non creare nulla. Solo lettura e report.
- **Non leggere il lab**: `99 - Claude/lab/` viene ignorato come da regola vault.
