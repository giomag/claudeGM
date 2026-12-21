---
type: project
tags:
  - project/contenitore-3d
---

# Contenitore schede (stampa 3D)

> Rinominata il 13/12/2026 (era "Enclosure PCB"): da qui il progetto prosegue in italiano.

## Cos'è
Progetto di design e stampa 3D di un contenitore per alloggiare più schede elettroniche (una scheda relè, un Raspberry Pi Pico W e una scheda di alimentazione) in un unico box. Progettazione parametrica in **FreeCAD 26.3**, stampa in resina su **Elegoo Saturn 4 16K**, slicing con **Satellite**.

Il progetto è nato in una chat di Claude (progetto "Chat") e il 12/12/2026 è stato ripreso qui in Claude Code. Le schede sono hardware del progetto Oikos, ma il lavoro di design è personale e vive in questo vault.

## Dove sono i file
Tutto sta fuori dal vault, su `G:\My Drive\gio\3dprint\oikos`:

- `macro\` — le due macro FreeCAD e il README
  - `PCB_Board_Type.FCMacro`: crea il file di un tipo di scheda (base sottile da 0,1 mm + distanziali per quel modello di PCB)
  - `PCB_Enclosure_Layout.FCMacro`: affianca più tipi su un pavimento comune con pareti, li fonde in un solido unico (`EnclosureBases`) e costruisce il coperchio (versione 12/12, con coda di rondine)
  - `PCB_Enclosure_Layout v2 261213.FCMacro`: la versione con scatto, fascette e coperchio da 2 mm (vedi "Macro v2")
- `parts\` — distanziali master (`pcb_standoff_round.FCStd`, `pcb_foot_flat.FCStd`), i tre `Type_*.FCStd` e il layout `Enclosure_Layout (1).FCStd`
- `CLAUDE v2 261213.md` — il passaggio di consegne tecnico completo (parametri, preset delle schede, note di stampa). **È il riferimento**: qui non lo ripeto. (`CLAUDE.md` è la versione v1 del 12/12; `macro\README v2 261213.md` la documentazione utente corrente.)

Lingua: macro, README e `CLAUDE.md` sono **in italiano** (tradotti il 12/12/2026; il codice è identico, cambiano solo commenti, testi delle finestre e descrizioni delle proprietà). Gli originali in inglese restano in `Downloads\` (`PCB_Board_Type.FCMacro`, `PCB_Enclosure_Layout.FCMacro`, `README.md`, `CLAUDE.md`). I file `.FCStd` già esistenti conservano le descrizioni in inglese; quelli creati d'ora in poi dalle macro le avranno in italiano.

Regola: distanziali, tipi e layout devono stare nella **stessa cartella** (i collegamenti sono relativi). I distanziali master non vanno mai modificati.

## Come è fatto (versione 12/12, in revisione: vedi sotto)
- Due tipi di scheda: **round** (scheda con fori, 4 distanziali a scatto) e **flat** (senza fori, 4 piedini che agganciano il bordo).
- Pavimento unico da 2 mm, due pareti lunghe, coperchio traslucido da 3 mm che scende dall'alto tra le pareti, guidato da incastri a coda di rondine verticali.
- Fori passacavo sulle testate, aperti verso il basso.
- Esempio costruito: circa 143,6 x 46,5 x 37 mm esterni.
- Stampa inclinata di 15–30°, supporti sotto il pavimento, nessuno su dita a scatto, collari e ganci. Coperchio in resina traslucida.

## Stato (12/12/2026)
Le macro funzionano in FreeCAD 26.3 anche da riga di comando: ricostruiscono i tre tipi e il layout (un solido valido, dimensioni come da esempio). I tre `Type_*.FCStd` in `parts\` sono stati **ricostruiti dai preset di default** perché gli originali della chat non sono arrivati; il layout esistente li trova e si ricalcola senza errori. Eventuali valori ritoccati nella chat (`tolerance`, `BossDia`, `DrainDepth`) potrebbero essere andati persi.

## Revisione del 13/12/2026 — decisioni di Giovanni
Tre cambi rispetto alla versione del 12/12. Sono decisioni di indirizzo: la geometria dettagliata è ancora da concordare prima di toccare le macro.

1. **Via la coda di rondine, al suo posto incastri a scatto a sbalzo.** Il coperchio **poggia sopra le pareti** (con la tolleranza giusta) e ha **linguette che scendono** lungo le pareti; sul bordo lungo della base ci sono rilievi che entrano in sedi ricavate nelle linguette. Spessore del coperchio **2 mm** (era 3). Le linguette devono avere uno spessore adeguato per non spezzarsi. Materiale: resina traslucida tipo ABS (compromesso tra flessibilità e tenacia). *Perché:* la coda di rondine non convince (chiavi da 0,8–1,4 mm, gioco al limite di ciò che la stampa a resina garantisce). Lo scatto fa anche da **fermo del coperchio**, quindi chiude il vecchio punto aperto n. 1 e rende superflua la prova di stampa della coda di rondine.
2. **Fascetta al passacavo, su entrambe le testate** (hanno entrambe il foro). Il cavo passa sul pavimento; ai suoi lati due **linguette con asola** parallela al cavo, per una fascetta piccola da **3 mm**: la fascetta passa nelle due asole sopra il cavo e, serrata, lo blocca e scarica lo sforzo dai connettori. Conseguenza: più spazio tra testata e PCB più vicini (cresce `EndMargin`).
3. **Fissaggio del contenitore a un cavo.** Il cavo (diametro **8–10 mm**) corre dietro il lato lungo. Due fascette da **4–5 mm** lo legano al contenitore: **due coppie di asole**, sul lato opposto alle schede, cioè **all'esterno, sotto il pavimento**.

## Geometria concordata (13/12/2026)
Misure di partenza da tarare con la stampa di prova; i valori diventano parametri del VarSet `Layout`.

- **Quote esterne:** circa 160 x 46,5 x 37 mm. Larghezza e altezza restano quelle di prima: le pareti si abbassano di 2 mm (33 mm sopra il pavimento) e il coperchio da 2 mm poggia sul loro bordo, con 0,2–0,3 mm di gioco. La lunghezza cresce per via delle fascette ai passacavi.
- **Coperchio:** spessore 2 mm, testate tra le pareti con i passacavi come ora, piano superiore largo quanto l'esterno.
- **Linguette di scatto:** sul lato **interno** delle pareti, 2 per lato (a un quarto e tre quarti della lunghezza), spessore 2 mm, larghezza 8 mm, lunghezza libera 12–14 mm. Rilievo di 0,6 mm sulla parete (rampa di ingresso circa 30°, fianco di ritenuta circa 45°), sede = finestra passante nella linguetta. Deformazione stimata circa 1,2%. Le linguette rientrano di circa 2,3 mm (più 0,6 di flessione) nella fascia alta dell'interno, da circa 19 mm di altezza in su: verificare con l'altezza dei componenti della scheda relè.
- **Sgancio (deciso):** un'asola passante nella parete, subito sotto ogni rilievo, per infilare dall'esterno un cacciavite piatto; la punta spinge la linguetta verso l'interno e la sgancia dal rilievo. Il foro nel piano del coperchio non va bene: il cacciavite finirebbe sul bordo della parete, non dietro la linguetta.
- **Fascetta al passacavo (3 mm), su entrambe le testate:** due linguette verticali dal pavimento ai lati del cavo (distanza interna 8,4 mm, spesse 2 mm, lunghe circa 7,4 mm lungo il cavo, alte circa 11 mm), con asola 3,6 x 1,5 mm a 7,5–9 mm dal pavimento, parallela al cavo. **Rivisto dopo la prova (13/12):** l'asola va a metà del diametro del cavo (4 mm dal pavimento), così la fascetta scavalca il cavo e serrandola lo blocca; linguette alte 6,45 mm. Nuovo parametro `CableStrapSlotZ`. `EndMargin` circa 11–12 mm per lato.
- **Fissaggio al cavo (fascette 4–5 mm):** due coppie di linguette sotto il pavimento, cavo di 8–10 mm lungo X e **centrato** (Y = 0), a un quarto e tre quarti della lunghezza. Distanza interna 10,5 mm, spesse 2 mm, lunghe circa 8 mm, alte circa 13 mm, asole 5,6 x 1,8 mm sotto il cavo. Controllare i fori di scarico dei distanziali.
- **Parametri:** i `Dovetail*` escono.

## Macro v2 (13/12/2026)
Scritta come **nuovo file** `macro\PCB_Enclosure_Layout v2 261213.FCMacro`; la v1 (`PCB_Enclosure_Layout.FCMacro`) è rimasta com'è. I `Dovetail*` non ci sono più; nel VarSet `Layout` ci sono i gruppi nuovi "5 Scatto del coperchio" e "6 Fascette".

Collaudo da riga di comando in una cartella temporanea (FreeCAD 26.3, file tipo Relay + Pico W + Power): nessun oggetto non valido; `EnclosureBases` e `Cover` sono un solido valido ciascuno; **160,0 x 46,5 mm**, coperchio alto fino a 37,0 mm sul pavimento (le linguette sul retro scendono fino a -13,3 mm); nessuna interferenza tra coperchio e base (volume in comune 0). Controllati con punti di prova: rilievi sulle pareti, finestre e punte delle linguette, asole di sgancio, asole delle fascette, testate e passacavi. Provati anche con una sola scheda e con due.

Scelte fatte in costruzione, da conoscere:
- Il coperchio è un cappello: piano superiore sulle pareti, testate che chiudono le estremità a 0,2 mm dal pavimento. Le pareti sono più corte di 2 x (2 + 0,2) mm per far posto alle testate; gli angoli arrotondati sono concentrici a quelli del coperchio.
- Il piano superiore **poggia** sul bordo delle pareti a contatto (gioco 0); il gioco di 0,2 mm sta su testate, linguette e finestre.
- Linguette di scatto: 2 mm x 10 mm x 16 mm, rilievo 0,5 mm (rampa di ingresso 1,2 mm, tratto piano 0,6, fianco di ritenuta 0,5 a 45 gradi), finestra con 0,3 mm di gioco. Con rilievo a 10,2 mm dal bordo la deformazione stimata è circa 1,2%. *Perché 16 e non 14 mm:* con il rilievo vicino alla punta la leva è più lunga e lo sforzo nel materiale scende.
- Asola di sgancio nella parete: 6 x 2 mm, centrata a 14,4 mm dal bordo, davanti alla punta della linguetta.
- Linguette passacavo: `EndMargin` esce a 11,2 mm (testata 2 + gioco 0,2 + linguette 7 + 2 liberi fino alla scheda).
- Linguette sul retro a ±42 mm (un quarto della lunghezza più 2 mm): a ±40 la linguetta di destra tagliava un foro di scarico del Pico W. La macro ora avvisa se una linguetta interseca uno scarico.

### Prima esecuzione in GUI (13/12/2026)
Giovanni ha eseguito la macro in FreeCAD e ha trovato un errore: `'Gui.ViewProviderLink' object has no attribute 'ShapeColor'`. Il ramo GUI (colore delle schede fantasma, che sono `App::Link`) non era coperto dai collaudi da riga di comando. Corretto con `OverrideMaterial` + `ShapeAppearance`, poi riprovato con `freecad.exe` in cartella temporanea: nessun errore. Il difetto è presente anche nella v1 (mai eseguita in GUI dopo l'import dalla chat). *Lezione:* provare le macro anche con la GUI vera, non solo con `freecadcmd`. Il file incompleto `parts\Contenitore-garage.FCStd` (1,7 KB) viene dal tentativo fallito.

Seconda prova (stesso giorno): (1) l'ordine delle schede era alfabetico, non quello scelto, perché il selettore file di Qt non conserva l'ordine di selezione; ora c'è una finestra per ordinarle. (2) Le schede fantasma verdi comparivano spostate (angolo nel centro della base): i link a `PCB_Preview` ignoravano il suo `Placement`; corretto con `LinkTransform`. Giovanni sospettava la base del Power: misurata, è giusta (pareti dei piedini 0,5 mm **fuori** dal bordo del PCB, mensola sotto la scheda, gancio che la copre di 0,45 mm). Il layout `Contenitore_Garage.FCStd` generato prima delle correzioni ha l'ordine sbagliato: va rigenerato.

Terza revisione (13/12, su indicazione di Giovanni): (1) anche le **staffe sotto il pavimento** hanno l'asola a metà del diametro del cavo (`BackStrapSlotZ` = `BackCableDia` / 2 = 5 mm sotto il fondo), linguette alte 7,1 mm invece di 13,3 mm; (2) **pareti a 30 mm dal fondo** (`WallHeight` 28 mm sopra il pavimento, era 33): con il coperchio da 2 mm il contenitore è alto 32 mm, non più 37. La punta delle linguette di scatto scende da 19 a 14 mm dal fondo: controllare i componenti alti della scheda relè vicino ai bordi (le linguette stanno a x = ±40 mm, cioè sopra la scheda relè). Le quote 160 x 46,5 e le misure di scatto non cambiano; le quote di altezza nel testo sopra ("37 mm", "33 mm") sono quelle di prima.

## Distanziali rotondi: dita che si rompevano (14/12/2026)
Giovanni ha segnalato che il collare dei piedini rotondi era troppo alto e che le dita a scatto non si flettevano e si rompevano. Causa misurata: il distanziale (tubo da 0,5 mm con due dita da 90° e gancio da 0,45 mm) ha le dita saldate al collare, che sta a 3,0 mm, e il rialzo pieno ci arriva sotto: la parte flessibile era lunga 1,2 mm (deformazione stimata circa 23%). **Scelta:** togliere il collare, usare il rialzo (il "rinforzo" già presente) come sede del PCB alla stessa quota, scavare un incavo attorno alle dita e farle partire da 0,6 mm: lunghezza libera 3,6 mm, stima circa 2,6% (circa 9 volte meno; è una stima su lama piana, non un calcolo a elementi finiti). Fatta come **nuova macro `PCB_Board_Type v2 261214.FCMacro`** e tre nuovi file `Type_* v2 261214.FCStd` in `parts\`; il master del distanziale e i file del 12/12 non sono toccati. Il layout va rigenerato con i nuovi tipi. Se si rompono ancora: gancio da 0,3 mm, `FingerRootZ` più basso, più dita. Interpretazione da confermare: ho inteso "rinforzo originale" come il rialzo (`Boss`).

## Piedino piatto debole (14/12/2026)
Giovanni ha segnalato che il piedino piatto (scheda Power) era molto debole e non tratteneva il PCB; da rinforzare mantenendolo flessibile. Misurato: parete 0,5 mm, larga 2 mm, gancio 0,5 mm legato allo spessore, scheda a contatto con la parete. **Scelta:** larghezza 6 mm (stesso sforzo nel materiale, 3 volte la forza e il carico di rottura), gancio 0,7 mm indipendente dallo spessore, gioco 0,1 mm dal bordo (flesso richiesto e trattenuta 0,6 mm); stima circa 2,0 N per inserire e circa 3,1 N di rottura contro 0,56 N e 1,0 N prima (modello a lama, non elementi finiti). Un rinforzo conico alla radice è stato scartato: la mensola sotto la scheda è rigida e sposterebbe lo sforzo sopra. Fatta come **nuova macro `PCB_Board_Type v3 261214.FCMacro`** e tre file `Type_* v3 261214.FCStd` in `parts\` (Relay e Pico W identici alla v2); il layout diventa 160,2 mm perché il footprint del Power cresce di 0,2 mm. Da verificare con una stampa di prova.

## Esito prova di stampa e provino perni (18/12/2026)
Prova di stampa v2/v3: Power molto bene; Pico abbastanza bene (i dentini bloccano il PCB appoggiato sul collare); Relay no (dentini saldati al collare in alcuni piedi, in altri presa insufficiente). Per il distanziale con blocco del PCB si provano due soluzioni: perno a taglio diametrale (fessura larga, un solo vuoto) e perno separato con flangia, inserito dal basso. Preparata la macro `PCB_Provino_Perni v1 261218.FCMacro` e i provini in `oikos\provini\` (fessura 0,8/1,0 x dente 0,3/0,4 mm, per foro Relay e Pico W). Da stampare e scegliere; poi la soluzione vincente entra nella macro dei tipi.

Giovanni ha temuto il provino v1 troppo rigido (e la parte sottile del piedino a rischio rottura); confermato dal ricalcolo sulla sezione reale (Relay circa 4% di sforzo con fessura 0,8 e dente 0,4). Alleggerire la base del rialzo scartato. **Provino v2** (`PCB_Provino_Perni v2 261218.FCMacro`, file in `oikos\provini\`): fessure piu' larghe (Relay 1,0/1,4, Pico W 0,6/0,8), denti 0,25/0,35, fessura fino alla piastra con fondo tondo. Giovanni li stampa tutti.

Giovanni: anche il v2 non si flette (il collare e' rigido, il dente si spezzerebbe); propone un foro laterale lungo la fessura. Ricalcolo a sezione variabile: il v2 era a circa 5,6–8,4% di sforzo (errore del mio modello, che contava libera tutta la fessura). **Provino v3** (`PCB_Provino_Perni v3 261218.FCMacro`, `oikos\provini\`): foro laterale (cerniera 0,7 mm) e rialzo stretto: Relay A circa 2,2–3,5%, 1,5–2,5 N. Decisione: si stampano v3 (A e B) e si sceglie.

## Aperto
- Stampare un piedino piatto di prova (v3) e un distanziale rotondo di prova (v2).
- Stampare un distanziale rotondo di prova (dita v2) e verificare che si fletta senza rompersi.
- Guardare la v2 nella GUI di FreeCAD (ora gira senza errori; manca la verifica a occhio).
- Documenti aggiornati il 13/12/2026 come nuovi file: `oikos\CLAUDE v2 261213.md` e `oikos\macro\README v2 261213.md`. `CLAUDE.md` e `README.md` originali (v1) restano come storia. Da rileggere dopo la verifica nella GUI.
- Stampa di prova dell'incastro a scatto: prima di fidarsi, verificare lo scatto con più valori di gioco, prima della post-polimerizzazione. Calibrare anche `tolerance`.
- Controllare se nella chat erano stati ritoccati valori nei file tipo (vedi sopra).

## Tipi v4 e provino di verifica (20/12/2026)

- **Esito provini v3:** vince il perno **A** (integrato, con fessura e foro laterale); il perno separato B è abbandonato (Giovanni: complica e crea un punto di apertura che preferisce evitare).
- **Causa del Relay che non bloccava:** il PCB reale è **1,6 mm**, mentre i file tipo v2/v3 (e i provini) usavano 1,0 mm: la fessura sotto il dente era 1,2 mm e il PCB non entrava. Il Pico W (1,0 mm) tiene poco: gioco totale 0,2 mm e dente piccolo.
- **Decisione:** gioco più generoso, perché un PCB non bloccato è peggio di qualche decimo di mm di aria. Nuovo parametro `HookGap` (0,4 mm, aria tra PCB e dente), indipendente da `tolerance`.
- Nuova macro **`PCB_Board_Type v4 261220`**: il distanziale rotondo diventa il perno A parametrico (fessura, foro laterale, rialzo stretto, dente su fascia); preset Relay 1,6 mm, dente Relay 0,30 / Pico W 0,35 mm, fessura 1,2 / 0,7 mm; stime Relay 2,1% e 1,2 N, Pico W 2,9% e 1,5 N (trave, non FEM). File `Type_* v4 261220.FCStd` in `oikos\parts\`.
- Provino di verifica **`PCB_Provino_Perni v4 261220`** (solo A, PCB con spessore reale; denti 0,25/0,30/0,35 x gioco 0,30/0,40/0,50) in `oikos\provini\`. Da stampare.


**Provino v5 (20/12/2026):** i finti PCB stampati avevano i fori troppo stretti (resina). Macro `PCB_Provino_Perni v5 261220`: fori del finto PCB allargati di `pcb_hole_extra` = 0,2 mm sul diametro (perni invariati); file `provini\Provino_Perni Relay/PicoW v5 261220`. I v4 restano come storia.


**Provino v6 (20/12/2026):** tacche per riconoscere i perni. Bordo davanti (Y negativo): 1, 2 o 3 tacche sotto le colonne 1, 2, 3 (da sinistra); bordo sinistro: 1, 2 o 3 tacche accanto alle righe 1, 2, 3 (da davanti). Tacche 0,8 x 1,4 mm, profonde 0,5 mm (`mark_depth`). Macro `PCB_Provino_Perni v6 261220`, file `provini\Provino_Perni Relay/PicoW v6 261220`. I v5 restano come storia.


## Tipi v5: scelta dal provino (21/12/2026)

Dal provino stampato Giovanni sceglie **HookGap 0,40 mm** (riga intermedia) e **dente 0,35 mm** (il più grande). Macro `PCB_Board_Type v5 261221` (v4 intatta): Relay `HookOverhang` 0,30 -> 0,35, Pico W già 0,35, `HookGap` 0,40 per entrambi; fessura 1,2 / 0,7 mm. Stime a trave (non FEM): Relay 2,5% e 1,4 N per metà, Pico W 2,9% e 1,5 N. File `parts\Type_Relay/PicoW/Power v5 261221.FCStd` (Power invariato); validi, layout valido. Da fare: rigenerare il layout in `parts\` con i tipi v5 e guardarlo a occhio.

**Conferma con PCB vero (21/12/2026):** Giovanni ha provato direttamente con il PCB reale e il perno A con HookGap 0,40 e dente 0,35 mm "va bene così". Distanziali rotondi chiusi; i tipi `v5 261221` sono quelli di riferimento.


**Layout con tipi v5 (21/12/2026):** `parts\Contenitore_Layout v5 261221.FCStd` (ordine Power, Pico W, Relay; macro layout v2, parametri di default, pareti 28 mm). Valido: base e coperchio un solido ciascuno, senza interferenza tra loro, 160,2 x 46,5 mm. Perni del Relay fino a 8,0 mm dal fondo. Linguette di scatto a x = ±35..45 mm, y = ±19,1..21,1 mm, da z = 14 mm in su: distanza minima dal PCB del Relay 7,3 mm in verticale (PCB a 6,7 mm), ma stanno sul bordo lungo del Relay (il PCB arriva a y = ±19,2 mm, la linguetta a 19,1): da controllare che sui bordi lunghi del Relay, al centro della scheda, nessun componente superi 7,3 mm sopra il PCB. Non guardato in GUI.
