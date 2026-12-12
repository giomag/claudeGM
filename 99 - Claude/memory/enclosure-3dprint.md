---
name: enclosure-3dprint
description: Progetto Enclosure PCB (stampa 3D) — FreeCAD 26.3, resina; i file stanno su G:\My Drive\gio\3dprint\oikos, fuori dal vault e da git; macro eseguibili da riga di comando; file tipo ricostruiti dai preset
metadata:
  type: project
---

Giovanni progetta un contenitore stampabile per schede Oikos (relè, Pico W, alimentazione) in **FreeCAD 26.3**, stampa su **Elegoo Saturn 4 16K** (resina), slicing in **Satellite**. Iniziato in una chat di Claude, ripreso in Claude Code il 12/12/2026. Hub: [[Enclosure PCB (stampa 3D)]].

**Dove:** `G:\My Drive\gio\3dprint\oikos`, fuori dal vault e fuori da git. `macro\` = `PCB_Board_Type.FCMacro`, `PCB_Enclosure_Layout.FCMacro`, `README.md`; `parts\` = distanziali master, `Type_*.FCStd`, layout. Il `CLAUDE.md` in `oikos\` è il passaggio di consegne tecnico: leggere quello, non ripeterlo qui.

**Perché è in questo vault:** progetto personale di Giovanni. Per errore era stato aggiunto prima al vault `claudeDev` (Meizon/Oikos, usato sul server di sviluppo); il 12/12/2026 è stato spostato qui. Non rimetterlo in `claudeDev`.

**Come applicare:**
- Le macro si importano da `FreeCADCmd.exe` (`SourceFileLoader` sul `.FCMacro`) e si usano `build_type(...)` e `build_layout(...)`. Provare sempre in una cartella temporanea, mai nella cartella su Drive. `PCB_Standoff_Base.FCMacro` (in `3dprint\macro\`) è la versione vecchia a foglio di calcolo: ignorarla.
- I `Type_Relay/PicoW/Power.FCStd` in `parts\` sono stati **ricostruiti dai preset di default** il 12/12/2026, non sono gli originali. Valori ritoccati prima possono essere persi.
- Distanziali, tipi e layout nella stessa cartella (link relativi); i distanziali master non si modificano.
- Macro, README e `CLAUDE.md` sono in **italiano** (12/12/2026); il codice è invariato. Non rinominare identificatori, nomi di oggetti o proprietà: i `.FCStd` esistenti li referenziano. Nella finestra "scheda personalizzata" le parole `round` e `flat` devono restare, il codice le usa. Originali inglesi in `Downloads\`.
- Aperti: fermo del coperchio (scatto, gobba o vite) e prova di stampa del gioco della coda di rondine. Vedi [[Open Loops]].
