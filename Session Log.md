---
type: log
tags:
  - log
---

# Session Log

> Log delle sessioni di lavoro con AI. Le entry piu' recenti stanno in cima.

## 2026-12-21 — Contenitore: tipi v5 e layout

**Fatto:**
- Giovanni ha stampato i provini v6 e scelto **HookGap 0,40 mm** e **dente 0,35 mm**; poi ha provato direttamente col PCB vero: "va bene così". Distanziali rotondi chiusi.
- Nuova macro **`PCB_Board_Type v5 261221`**: Relay dente 0,30 -> 0,35 mm (Pico W già 0,35), `HookGap` 0,40 per entrambi; file `Type_Relay/PicoW/Power v5 261221.FCStd` in `parts\`. Validi; stime (trave, non FEM) Relay 2,5% e 1,4 N, Pico W 2,9% e 1,5 N.
- Layout rigenerato con i tipi v5: `parts\Contenitore_Layout v5 261221.FCStd` (Power, Pico W, Relay), valido, base e coperchio senza interferenza, 160,2 x 46,5 mm, perni Relay fino a 8,0 mm dal fondo. Non guardato in GUI.
- Controllo linguette di scatto sul Relay: distanza minima 7,3 mm in verticale dal PCB (linguette da 14 mm in su, PCB a 6,7 mm), ma stanno sul bordo lungo (PCB a y = ±19,2, linguetta da 19,1).
- Aggiornati `CLAUDE v2`, `README v2`, nota del progetto, Open Loops, memoria. Commit d5e25fb (v5) pushato.

**Prossima sessione:**
- Giovanni controlla che sui bordi lunghi del Relay, al centro della scheda (da circa 7,6 mm a sinistra a 2,4 mm a destra del centro), nessun componente superi 7,3 mm sopra il PCB; altrimenti spostare o accorciare le linguette.
- Guardare il layout v5 in FreeCAD; stampa dell'incastro del coperchio con tre valori di gioco e prova delle fascette vere.
- Eventuali misure col calibro di perno e foro (tolleranza) se emergono problemi: il PCB vero va bene, quindi nessuna correzione prevista.

## 2026-12-20 — Contenitore: tipi v4

**Fatto:**
- Esito provini v3 (Giovanni): vince il perno **A** (integrato, con fessura e foro laterale); il perno separato B è abbandonato (complica e crea un punto di apertura).
- Causa del Relay che non bloccava: il PCB reale è **1,6 mm**, nei file tipo v2/v3 e nei provini era 1,0 mm (fessura sotto il dente 1,2 mm: il PCB non entrava). Pico W 1,0 mm giusto ma teneva poco (gioco totale 0,2 mm).
- Nuova macro **`PCB_Board_Type v4 261220`**: il distanziale rotondo è il perno A parametrico (Body del master tolto dalla copia, resta il VarSet), nuovo parametro `HookGap` 0,4 mm, preset Relay 1,6 mm, dente Relay 0,30 / Pico W 0,35 mm, fessura 1,2 / 0,7 mm, niente foro di scarico. File `Type_* v4 261220.FCStd` in `parts\`. Collaudo da riga di comando: tipi validi, layout valido e identico nelle quote. Stime (trave, non FEM): Relay 2,1% e 1,2 N, Pico W 2,9% e 1,5 N.
- Provino di verifica **`PCB_Provino_Perni v4 261220`** (solo A: denti 0,25/0,30/0,35 x HookGap 0,30/0,40/0,50, PCB con spessore reale), poi **v5**: i finti PCB stampati avevano i fori troppo stretti (resina), quindi fori allargati di `pcb_hole_extra` 0,2 mm sul diametro. File in `oikos\provini\`.
- **v6**: aggiunte tacche di riconoscimento sulla piastra (bordo davanti: 1/2/3 tacche = colonna 1/2/3, dente 0,25/0,30/0,35; bordo sinistro: 1/2/3 tacche = riga 1/2/3, gioco 0,30/0,40/0,50), `mark_depth` 0,5 mm; macro `PCB_Provino_Perni v6 261220`, file in `provini\\`. Verificate con sonde, non viste in GUI. Il provino da stampare è il v6.
- Aggiornati `CLAUDE v2`, `README v2`, nota del progetto, Open Loops, memoria. Commit bd2f920 (v4) pushato.

**Decisioni prese:**
- Più gioco è preferibile a un PCB non bloccato (Giovanni): `HookGap` separato da `tolerance`.
- Perno B fuori da macro e provini.

**Prossima sessione:**
- Giovanni stampa i provini v5 e riferisce quale dente/gioco blocca bene per Relay e Pico W; misurare con il calibro un perno e un foro (i perni potrebbero uscire più grossi: in tal caso correggere `tolerance`).
- Poi fissare i preset della macro, rigenerare i tipi e il layout in `parts\`, guardare a occhio in GUI (v4 non visto in GUI né stampato).
- Restano aperti: ingombro linguette sul Relay, stampa incastro coperchio e fascette, "rinforzo originale" = `Boss` (ora superato dal perno A).

## 2026-12-18 — Contenitore: provini perni

**Fatto:**
- Esito stampa di prova (Giovanni): Power (piedino piatto v3) molto bene; Pico abbastanza (i dentini tengono il PCB sul collare); Relay no (dentini saldati al collare in alcuni piedi, in altri non bloccano il PCB).
- Proposte quattro soluzioni per il distanziale con blocco; Giovanni ha scelto di approfondire la 1 (perno integrato con fessura diametrale) e la 2 (perno separato con flangia, inserito dal basso). Disegnato uno schema.
- Scritta la macro **`PCB_Provino_Perni`** in tre versioni (v1, v2, v3, tutte 261218): genera un provino A (4 perni integrati, denti 0,25|0,35, fessure diverse) e un provino B (4 perni separati), con finto PCB, `.FCStd` e `.stl`. Output in `oikos\provini\` per Relay (foro 3,1) e Pico W (foro 2,1).
- Dopo i dubbi di Giovanni (collare troppo rigido, dente che si spezza) ho rifatto il calcolo a trave a sezione variabile: il mio modello v1/v2 contava tutta la fessura come libera, ma il rialzo largo 5 mm rendeva le due metà blocchi rigidi (v2 come costruito: circa 5,6–8,4% di sforzo, 16 N). Giovanni aveva ragione.
- Provini **v3**: foro laterale (cilindro con asse parallelo alla fessura, raggio = raggio rialzo − cerniera 0,7 mm) e rialzo più stretto. Stime (non FEM): Relay A 2,2–3,5%, 1,5–2,5 N per metà (dente 0,35 al limite); Pico W A 2,1–3,3%; B 0,6–1,6%.
- Aggiornati `CLAUDE v2 261213.md`, `README v2 261213.md`, nota del progetto, Open Loops, memoria.

**Decisioni prese:**
- Soluzioni 3 e 4 (PCB tenuto dal coperchio, vite) scartate da Giovanni.
- Il tipo macro non cambia finché non si stampano i provini v3 e si sceglie la combinazione.

**Prossima sessione:**
- Giovanni stampa i provini v3 (A con PCB, B con perni sciolti; Relay e Pico W) e riferisce: saldature, forza di inserimento, tenuta del PCB, rotture, posizione del perno.
- Poi portare la soluzione vincente in `PCB_Board_Type` (nuova versione), rigenerare i `Type_*` e il layout.
- Restano aperti: layout da rigenerare e guardare, ingombro linguette sul Relay, stampa dell'incastro del coperchio e delle fascette, conferma di "rinforzo originale" = `Boss`.


**Fatto:**
- Giovanni ha segnalato che il collare dei distanziali rotondi era troppo alto e che le dita a scatto si rompevano. Misurato sul file tipo: le dita partivano dalla cima del collare (3,0 mm) e lavoravano su 1,2 mm fino al gancio (deformazione stimata circa 23%).
- Rifatto il distanziale rotondo nella nuova macro **`PCB_Board_Type v2 261214.FCMacro`**: collare tolto, sede del PCB sul bordo del rialzo (`Boss`) alla stessa quota, incavo attorno alle dita, dita libere da `FingerRootZ` 0,6 mm (lunghezza libera 3,6 mm, sforzo stimato circa 2,6%). Il master non viene toccato: la macro interviene sulla copia nel file tipo.
- Poi Giovanni ha segnalato che il piedino piatto (scheda Power) era debole e non tratteneva il PCB. Nuova macro **`PCB_Board_Type v3 261214.FCMacro`**: larghezza 6 mm, gancio `HookOverhang` 0,7 mm indipendente dallo spessore (la macro toglie il vincolo Equal dallo schizzo della copia), gioco `EdgeGap` 0,1 mm. Stima: forza di inserimento da circa 0,56 N a circa 2,0 N, rottura alla radice da circa 1,0 N a circa 3,1 N, sforzo da 1,7% a 2,0%. Un rinforzo conico alla radice è stato scartato (la mensola rigida sposta lo sforzo sopra).
- Generati in `oikos\parts\` i file `Type_Relay/PicoW/Power v2 261214.FCStd` e poi `v3 261214.FCStd`; i file del 12/12 e i v2 restano come storia, i `.FCBak` creati da me sono stati tolti.
- Collaudo da riga di comando e con `freecad.exe` (GUI), in cartella temporanea: file tipo validi, un solido ciascuno; layout coi tipi v3 valido (160,2 x 46,5 x 32 mm), nessuna interferenza, nessun avviso sui fori di scarico; caso `Boss` disattivato valido; immagini di confronto prima/dopo.
- Aggiornati `CLAUDE v2 261213.md` (sezioni "Distanziale rotondo v2" e "Piedino piatto v3"), `README v2 261213.md`, la nota del progetto, Open Loops e la memoria.

**Decisioni prese:**
- "Rinforzo originale" interpretato come il rialzo (`Boss`): da confermare con Giovanni.
- Piedino: la larghezza è la leva giusta (stesso sforzo nel materiale, forza e rottura x3); il gusset è scartato.
- Nuova versione di macro e file tipo a ogni correzione (v2, poi v3), senza sovrascrivere; per il layout si usano i file v3.

**Prossima sessione:**
- Rigenerare il layout con i file tipo v3 (`Contenitore_Garage.FCStd` e `Contenitore_Layout.FCStd` in `parts\` sono precedenti) e guardarlo a occhio.
- Stampa di prova: un distanziale rotondo (dita v2), un piedino piatto (v3), l'incastro a scatto del coperchio con tre valori di gioco, le fascette vere. Se si rompono ancora: gancio del distanziale a 0,3 mm (richiede una copia del master), `FingerRootZ` più basso, più dita; per il piedino più gioco/sporgenza o spessore 0,6.
- Verificare l'ingombro delle linguette di scatto (punta a 14 mm dal fondo) sui componenti alti della scheda relè.
- Controllare se nella chat erano stati ritoccati valori nei file tipo (`tolerance`, `BossDia`, `DrainDepth`).
- Lo stesso difetto `ShapeColor` e le anteprime spostate sono ancora nella macro di layout v1 e nella `PCB_Board_Type.FCMacro` del 12/12: non toccate.

## 2026-12-13 — Contenitore: macro v2 a scatto

**Fatto:**
- Nota rinominata da "Enclosure PCB (stampa 3D)" a [[Contenitore schede (stampa 3D)]] (`git mv`); da qui il progetto prosegue in italiano. Aggiornati wikilink, Open Loops, memoria.
- Concordate tre revisioni con Giovanni: via la coda di rondine, coperchio da 2 mm che poggia sulle pareti con linguette di scatto **dentro** le pareti e asole di sgancio nella parete (cacciavite piatto dall'esterno); fascetta da 3 mm ai passacavi su entrambe le testate; due coppie di asole sotto il pavimento per fascette da 4–5 mm che legano il contenitore a un cavo da 8–10 mm.
- Scritta la macro **`PCB_Enclosure_Layout v2 261213.FCMacro`** come nuovo file (la v1 è intatta) e collaudata: da riga di comando e poi con `freecad.exe` (GUI vera). Esempio Relay + Pico W + Power: 160 x 46,5 mm, un solido valido per base e coperchio, nessuna interferenza.
- Prime esecuzioni di Giovanni in FreeCAD, tre difetti corretti: `ShapeColor` su un `App::Link` (il ramo GUI non era collaudato con `freecadcmd`); ordine delle schede alfabetico invece che scelto (ora finestra "Sposta su/giù"); schede fantasma spostate (`LinkTransform`). La base del Power (piedini fuori dal bordo del PCB) risulta giusta.
- Rifiniture richieste da Giovanni: asola delle linguette dei cavi a metà del diametro del cavo (linguette da 11 a 6,45 mm, parametro `CableStrapSlotZ`); stessa cosa per le staffe sotto il pavimento (`BackStrapSlotZ`, linguette da 13,3 a 7,1 mm); pareti a 30 mm dal fondo (`WallHeight` 28 mm), contenitore alto 32 mm.
- Scritti `oikos\CLAUDE v2 261213.md` e `oikos\macro\README v2 261213.md` (i file v1 restano come storia).
- Rotazione del log: l'entry di agosto 2026 spostata in `08 - Archivio/Session Logs/Session Log 2026-08.md`.

**Decisioni prese:**
- Convenzione file: niente sovrascritture, nuova versione con data aammgg (v2 261213). Eccezione dichiarata: la macro v2 è stata corretta sul posto perché non aveva mai girato fino in fondo.
- Linguette di scatto da 16 mm (non 14) con il rilievo vicino alla punta, per tenere bassa la deformazione (circa 1,2%) in resina tipo ABS.
- Asola della fascetta a metà del diametro del cavo: la fascetta scavalca il cavo e serrandola lo blocca.
- Staffe sul retro a ±42 mm (a ±40 tagliavano un foro di scarico del Pico W); la macro avvisa se succede.

**Prossima sessione:**
- Guardare la v2 a occhio nella GUI e rigenerare il layout (`Contenitore_Garage.FCStd` in `parts\` è stato generato prima delle correzioni).
- Verificare che le linguette di scatto (punta a 14 mm dal fondo, 2,3 mm verso l'interno, a x = ±40 mm) non tocchino i componenti alti della scheda relè.
- Stampa di prova dell'incastro con tre valori di gioco; calibrare `tolerance`; provare le fascette vere.
- Controllare se nella chat erano stati ritoccati valori nei file tipo (`tolerance`, `BossDia`, `DrainDepth`).
- Lo stesso difetto `ShapeColor` è nella v1: non toccato.

## 2026-12-12 — Enclosure PCB: ripreso da chat

**Fatto:**
- Ripreso il progetto [[Contenitore schede (stampa 3D)]] (contenitore per schede Oikos, FreeCAD 26.3, resina su Elegoo Saturn 4 16K, slicing Satellite) da un passaggio di consegne della chat. I file di progetto stanno fuori dal vault, in `G:\My Drive\gio\3dprint\oikos`.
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
