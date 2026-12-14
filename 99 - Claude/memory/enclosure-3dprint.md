---
name: enclosure-3dprint
description: Progetto Contenitore schede (stampa 3D, ex Enclosure PCB) — FreeCAD 26.3, resina; i file stanno su G:\My Drive\gio\3dprint\oikos, fuori dal vault e da git; macro eseguibili da riga di comando; file tipo ricostruiti dai preset
metadata:
  type: project
---

Giovanni progetta un contenitore stampabile per schede Oikos (relè, Pico W, alimentazione) in **FreeCAD 26.3**, stampa su **Elegoo Saturn 4 16K** (resina), slicing in **Satellite**. Iniziato in una chat di Claude, ripreso in Claude Code il 12/12/2026. Hub: [[Contenitore schede (stampa 3D)]] (rinominata il 13/12/2026, prima "Enclosure PCB"; da qui il progetto si porta avanti in italiano, "contenitore" al posto di "enclosure").

**Dove:** `G:\My Drive\gio\3dprint\oikos`, fuori dal vault e fuori da git. `macro\` = `PCB_Board_Type.FCMacro`, `PCB_Enclosure_Layout.FCMacro`, `README.md`; `parts\` = distanziali master, `Type_*.FCStd`, layout. Il passaggio di consegne tecnico in `oikos\` (oggi `CLAUDE v2 261213.md`) è il riferimento: leggere quello, non ripeterlo qui.

**Perché è in questo vault:** progetto personale di Giovanni. Per errore era stato aggiunto prima al vault `claudeDev` (Meizon/Oikos, usato sul server di sviluppo); il 12/12/2026 è stato spostato qui. Non rimetterlo in `claudeDev`.

**Come applicare:**
- Le macro si importano da `FreeCADCmd.exe` (`SourceFileLoader` sul `.FCMacro`) e si usano `build_type(...)` e `build_layout(...)`. Provare sempre in una cartella temporanea, mai nella cartella su Drive. `PCB_Standoff_Base.FCMacro` (in `3dprint\macro\`) è la versione vecchia a foglio di calcolo: ignorarla.
- I `Type_Relay/PicoW/Power.FCStd` in `parts\` sono stati **ricostruiti dai preset di default** il 12/12/2026, non sono gli originali. Valori ritoccati prima possono essere persi.
- Distanziali, tipi e layout nella stessa cartella (link relativi); i distanziali master non si modificano.
- Macro, README e `CLAUDE.md` sono in **italiano** (12/12/2026); il codice è invariato. Non rinominare identificatori, nomi di oggetti o proprietà: i `.FCStd` esistenti li referenziano. Nella finestra "scheda personalizzata" le parole `round` e `flat` devono restare, il codice le usa. Originali inglesi in `Downloads\`.
- **Dal 13/12/2026 la macro di riferimento è `macro\PCB_Enclosure_Layout v2 261213.FCMacro`** (scatto a linguette, fascette, coperchio 2 mm; niente più coda di rondine). La v1 resta come storia: non sovrascriverla, nuove modifiche = nuova versione con data aammgg. Documenti correnti (13/12): `oikos\CLAUDE v2 261213.md` e `macro\README v2 261213.md`; `CLAUDE.md` e `README.md` sono la v1. Vedi la nota hub per scelte e numeri.
- **Collaudo delle macro:** `freecadcmd` non esegue il ramo `App.GuiUp`; il 13/12 la v2 è fallita alla prima esecuzione in GUI (`ShapeColor` su un `App::Link`). Per le parti con ViewObject usare anche `freecad.exe script.py` in cartella temporanea (script che scrive un log e termina con `os._exit(0)`). Sui ViewProvider dei link: niente `ShapeColor`/`Transparency`, si usa `OverrideMaterial` + `ShapeAppearance`. Altre due trappole trovate lo stesso giorno: `QFileDialog.getOpenFileNames` dà i file in ordine alfabetico, non di selezione (per l'ordine serve una finestra dedicata); un `App::Link` a un oggetto con `Placement` proprio (es. `PCB_Preview`) lo ignora se `LinkTransform` è False.
- **Distanziale rotondo (14/12/2026):** il master ha il collare saldato alle dita: dita troppo corte, si rompevano. Macro corrente dei tipi: `PCB_Board_Type v3 261214.FCMacro` (v2: collare tolto, sede = rialzo `Boss`, incavo, `FingerRootZ` 0,6 mm; v3: piedino piatto rinforzato, larghezza 6 mm, `HookOverhang` 0,7, `EdgeGap` 0,1); file tipo correnti `Type_* v3 261214.FCStd` in `parts\`. Il master `pcb_standoff_round.FCStd` non si modifica: la macro interviene sulla copia nel file tipo. In FreeCAD `Part::Tube` non esiste in modalità comando: usare tagli tra cilindri; `getObject("Params")` fallisce (il VarSet si chiama `VarSet`, `Params` è l'etichetta).
- **Fascette:** l'asola va a metà del diametro del cavo (la fascetta scavalca il cavo e serrandola lo blocca), sia ai passacavi sia sulle staffe sotto il pavimento. Pareti a 30 mm dal fondo, contenitore alto 32 mm (decisioni di Giovanni, 13/12/2026).
- (Superato dalla v2) Aperti: fermo del coperchio (scatto, gobba o vite) e prova di stampa del gioco della coda di rondine. Vedi [[Open Loops]].
