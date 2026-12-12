---
type: log
tags:
  - log
---

# Session Log

> Log delle sessioni di lavoro con AI. Le entry piu' recenti stanno in cima.

## 2026-12-12 — Enclosure PCB: ripreso da chat

**Fatto:**
- Ripreso il progetto [[Enclosure PCB (stampa 3D)]] (contenitore per schede Oikos, FreeCAD 26.3, resina su Elegoo Saturn 4 16K, slicing Satellite) da un passaggio di consegne della chat. I file di progetto stanno fuori dal vault, in `G:\My Drive\gio\3dprint\oikos`.
- Le due macro attuali (`PCB_Board_Type`, `PCB_Enclosure_Layout`) non erano sul PC: Giovanni le ha esportate dalla chat. Copiate in `oikos\macro\` insieme al README; il `CLAUDE.md` di consegna è in `oikos\`.
- Collaudo da riga di comando (FreeCAD 26.3, in una cartella temporanea): ricostruiti i tipi Relay, PicoW e Power e il layout. `EnclosureBases` è un solido valido di 143,6 x 46,5 x 37,0 mm (come da consegna), `CoverPrint` un solido valido di 143,6 x 42,1 x 35,0 mm.
- I tre `Type_*.FCStd` non erano stati esportati: **ricostruiti dai preset** e messi in `oikos\parts\`. Il layout esistente `Enclosure_Layout (1).FCStd` li trova, si ricalcola senza oggetti non validi e con le stesse dimensioni. Non salvato.
- Tradotti in italiano, su richiesta di Giovanni, le due macro (docstring, commenti, testi delle finestre, descrizioni delle proprietà), `README.md` e `CLAUDE.md`. Verificato che il codice non cambia: stessa struttura (AST) con le stringhe mascherate, e ricostruzione completa dei tre tipi e del layout con macro inglesi e italiane: 201 oggetti identici per espressioni, valori e volumi (`EnclosureBases` 34108,308 mm³, un solo solido). Cambiano solo i nomi dei gruppi di proprietà nei nuovi VarSet.

**Decisioni prese:**
- I file tipo stanno in `parts\`, accanto ai distanziali master, così i collegamenti relativi funzionano.
- File di progetto in italiano: gli identificatori (nomi di oggetti, proprietà, parametri, `round`/`flat`) restano in inglese, perché i file FreeCAD esistenti li referenziano; nelle voci della finestra "scheda personalizzata" le parole `round` e `flat` vanno lasciate, perché il codice le usa per riconoscere il tipo.
- Il progetto vive in questo vault (personale), non in `claudeDev`: per errore era stato aggiunto lì, lo spostamento è stato fatto lo stesso giorno.

**Prossima sessione:**
- Scegliere da dove partire: **fermo del coperchio** (scatto, gobba a pressione o vite; oggi si sfila dritto verso l'alto) oppure **prova di stampa della coda di rondine** (chiavi 0,8–1,4 mm, gioco misurato circa 0,14–0,2 mm; un pezzo di prova con più valori di `DovetailClearance` risolverebbe il punto).
- Chiedere a Giovanni se nella chat aveva ritoccato valori nei file tipo (`tolerance`, `BossDia`, `DrainDepth`): quelli ricostruiti sono di default.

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

