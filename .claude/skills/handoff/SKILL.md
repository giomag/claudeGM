---
name: handoff
description: "Crea un checkpoint di contesto per passare un task a una sessione nuova. Usala quando l'utente scrive /handoff o quando la conversazione e' troppo lunga e serve un passaggio pulito. Supporta anche il resume: /handoff resume."
---

# Handoff — Passaggio di contesto tra sessioni

Questa skill gestisce il passaggio di contesto quando la finestra di conversazione si riempie o quando l'utente vuole continuare un task in una sessione fresca.

## Modalita'

### 1. CREATE (default): `/handoff` o `/handoff [topic]`

Crea una nota di handoff strutturata in `99 - Claude/handoffs/`.

**Step:**

1. **Identifica il topic.** Se l'utente ha passato un argomento (es. `/handoff migrazione-api`), usalo come topic. Altrimenti, inferiscilo dalla conversazione corrente. Se non e' chiaro, chiedi.

2. **Genera la nota handoff.** Crea il file `99 - Claude/handoffs/handoff-[YYYY-MM-DD]-[topic-slug].md` con questo formato:

```markdown
---
type: handoff
status: active
created: [YYYY-MM-DD HH:mm]
topic: [topic name]
tags:
  - handoff
---

# Handoff: [Topic]

## Contesto
[1-3 frasi: cosa stavamo facendo e perche']

## Stato attuale
[Dove siamo arrivati. Sii specifico: cosa e' stato fatto, cosa e' a meta'.]

## Decisioni prese
- [Decisione 1 — NON riaprire questa discussione]
- [Decisione 2]
[Se non ci sono decisioni, ometti la sezione]

## Approcci tentati (non funzionanti)
- [Cosa abbiamo provato e perche' non ha funzionato]
[Se non ci sono, ometti la sezione]

## File rilevanti
| File | Descrizione |
|------|-------------|
| `[path assoluto]` | [breve descrizione] |
| `[[wikilink]]` | [breve descrizione] |

## Prossimi step
1. [Step 1 — il piu' immediato]
2. [Step 2]
3. [Step 3]

## Domande aperte
- [Cose da decidere o verificare]
[Se non ce ne sono, ometti la sezione]
```

3. **Principi di scrittura:**
   - **Compatto.** Questa nota verra' caricata in un context window fresco. Ogni parola deve contare.
   - **Actionable.** Chi legge deve sapere esattamente cosa fare, non dover ricostruire il contesto.
   - **Path assoluti.** Per i file importanti, includi sia il path assoluto (per `Read`) che il wikilink (per Obsidian). Questo permette alla nuova sessione di leggere i file immediatamente.
   - **No fluff.** Niente premesse, niente riassunti ridondanti. Vai dritto al punto.
   - **Decisioni chiuse.** Le decisioni gia' prese vanno marcate chiaramente per evitare di riaprirle.

4. **Conferma.** Mostra all'utente un riepilogo: "Handoff creato per [topic]. Nella prossima sessione, di' 'riprendi handoff' o '/handoff resume' per continuare."

### 2. RESUME: `/handoff resume`

Riprende un handoff attivo.

**Step:**

1. **Cerca handoff attivi.** Leggi i file in `99 - Claude/handoffs/` e filtra quelli con `status: active`.

2. **Se ce n'e' uno solo**, leggilo e procedi. **Se ce ne sono piu' di uno**, elencali e chiedi all'utente quale riprendere. **Se non ce ne sono**, comunica che non ci sono handoff attivi.

3. **Carica il contesto.** Leggi la nota di handoff, poi leggi i file elencati nella tabella "File rilevanti" (almeno quelli piu' critici).

4. **Aggiorna lo status** della nota handoff: cambia `status: active` → `status: resumed` e aggiungi `resumed: [YYYY-MM-DD HH:mm]`.

5. **Briefing.** Presenta all'utente un riepilogo ultra-conciso (3-5 righe max):
   - Cosa stavamo facendo
   - Dove eravamo rimasti
   - Prossimo step suggerito

   Poi chiedi: "Riprendiamo da qui?"

### 3. LIST: `/handoff list`

Elenca tutti gli handoff in `99 - Claude/handoffs/`, raggruppati per status (active, resumed).

## Pulizia

- Gli handoff con status `resumed` possono essere archiviati in `08 - Archive/` quando non servono piu' (proponi durante `/save-session` se ce ne sono).
- Non cancellare mai handoff senza conferma dell'utente.

## Quando suggerire proattivamente /handoff

Se durante una sessione di lavoro noti che:
- La conversazione e' molto lunga e il contesto sta diventando frammentato
- Stiamo lavorando su un task complesso che richiedera' piu' sessioni
- L'utente sembra voler cambiare argomento dopo un lavoro lungo

Suggerisci: "La conversazione si sta allungando. Vuoi che faccia un /handoff su [topic] prima di continuare in una sessione fresca?"
