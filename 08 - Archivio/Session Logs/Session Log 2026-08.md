---
type: log
tags:
  - log
---

# Session Log 2026-08

> Archivio delle sessioni di agosto 2026. Le entry piu' recenti stanno in cima.

## 2026-08-17 — Eredità: modello di calcolo e usufrutto

**Fatto:**
- Setup remote Git (`origin` → github.com/giomag/claudeGM), push rimandato.
- Ricostruita la cronologia completa di [[Eredità]] dai documenti in `G:\My Drive\famiglia\eredità` (accordo storico 2015-2016, donazione indivisa, prestito a papà, scomparsa di papà il 9/1/2026, liquidazione polizza vita).
- Ristrutturato il modello Excel di ripartizione patrimoniale (portafoglio consolidato, polizze aggiornate, registro movimenti per fratello). Passato per più iterazioni (v5b2 → v5b4) per un errore di processo: ho rigenerato dal sorgente sbagliato sovrascrivendo un file e creando una collisione di versione con un v5b3 che Giovanni aveva prodotto autonomamente nel frattempo, con dati reali (liquidità c/c, anticipo Ludovico rettificato). Recuperato ripartendo dal v5b3 di Giovanni; i due file difettosi sono stati eliminati su sua richiesta.
- Registrato l'incontro tra fratelli del 17/08 (nota in `02 - Incontri/Fratelli/`): tre decisioni — differenziare i beneficiari delle polizze di mamma a favore di Giulio, soglia minima titoli per abilitare la successione, opzioni su usufrutto/pensione di reversibilità.
- Creata cartella Excel `usufrutto e reversibilità` per confrontare scenari (attuale / rinuncia totale / selettiva), corretta la formula della base imponibile IRPEF dopo aver scritto la nota Knowledge.
- Creata nota Knowledge "Reversibilità, redditi da immobili e cedolare secca".

**Decisioni prese:**
- Le note del vault su Eredità riportano solo descrizioni qualitative, non importi (le cifre restano nei file Excel su G:).
- Convenzione di versionamento file: nuovo file con versione incrementata + data `aammgg`, mai sovrascrivere — salvata in memoria persistente.
- Progetto Eredità sospeso in attesa di conferma dal consulente Fineco sul cambio beneficiario delle polizze di mamma.

**Prossima sessione:**
- Riprendere da [[Eredità]] appena arriva il riscontro Fineco. Modello pronto (`eredita v5b4 260817.xlsx`) per simulare la ripartizione differenziata.
- Se emergono i dati reali (pensione, redditi di mamma, canoni per cespite), compilare `usufrutto e reversibilità v2 260817.xlsx`.
