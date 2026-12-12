---
type: project
tags:
  - project/enclosure-3d
---

# Enclosure PCB (stampa 3D)

## Cos'è
Progetto di design e stampa 3D di un contenitore per alloggiare più schede elettroniche (una scheda relè, un Raspberry Pi Pico W e una scheda di alimentazione) in un unico box. Progettazione parametrica in **FreeCAD 26.3**, stampa in resina su **Elegoo Saturn 4 16K**, slicing con **Satellite**.

Il progetto è nato in una chat di Claude (progetto "Chat") e il 12/12/2026 è stato ripreso qui in Claude Code. Le schede sono hardware del progetto Oikos, ma il lavoro di design è personale e vive in questo vault.

## Dove sono i file
Tutto sta fuori dal vault, su `G:\My Drive\gio\3dprint\oikos`:

- `macro\` — le due macro FreeCAD e il README
  - `PCB_Board_Type.FCMacro`: crea il file di un tipo di scheda (base sottile da 0,1 mm + distanziali per quel modello di PCB)
  - `PCB_Enclosure_Layout.FCMacro`: affianca più tipi su un pavimento comune con pareti, li fonde in un solido unico (`EnclosureBases`) e costruisce il coperchio
- `parts\` — distanziali master (`pcb_standoff_round.FCStd`, `pcb_foot_flat.FCStd`), i tre `Type_*.FCStd` e il layout `Enclosure_Layout (1).FCStd`
- `CLAUDE.md` — il passaggio di consegne tecnico completo (parametri, preset delle schede, note di stampa). **È il riferimento**: qui non lo ripeto.

Lingua: macro, README e `CLAUDE.md` sono **in italiano** (tradotti il 12/12/2026; il codice è identico, cambiano solo commenti, testi delle finestre e descrizioni delle proprietà). Gli originali in inglese restano in `Downloads\` (`PCB_Board_Type.FCMacro`, `PCB_Enclosure_Layout.FCMacro`, `README.md`, `CLAUDE.md`). I file `.FCStd` già esistenti conservano le descrizioni in inglese; quelli creati d'ora in poi dalle macro le avranno in italiano.

Regola: distanziali, tipi e layout devono stare nella **stessa cartella** (i collegamenti sono relativi). I distanziali master non vanno mai modificati.

## Come è fatto
- Due tipi di scheda: **round** (scheda con fori, 4 distanziali a scatto) e **flat** (senza fori, 4 piedini che agganciano il bordo).
- Pavimento unico da 2 mm, due pareti lunghe, coperchio traslucido da 3 mm che scende dall'alto tra le pareti, guidato da incastri a coda di rondine verticali.
- Fori passacavo sulle testate, aperti verso il basso.
- Esempio costruito: circa 143,6 x 46,5 x 37 mm esterni.
- Stampa inclinata di 15–30°, supporti sotto il pavimento, nessuno su dita a scatto, collari e ganci. Coperchio in resina traslucida.

## Stato (12/12/2026)
Le macro funzionano in FreeCAD 26.3 anche da riga di comando: ricostruiscono i tre tipi e il layout (un solido valido, dimensioni come da esempio). I tre `Type_*.FCStd` in `parts\` sono stati **ricostruiti dai preset di default** perché gli originali della chat non sono arrivati; il layout esistente li trova e si ricalcola senza errori. Eventuali valori ritoccati nella chat (`tolerance`, `BossDia`, `DrainDepth`) potrebbero essere andati persi.

## Aperto
1. **Fermo del coperchio.** Oggi il coperchio si sfila dritto verso l'alto. Serve un fermo: scatto/dente, gobba a pressione o vite. Non ancora scelto.
2. **Prova di stampa della coda di rondine.** Le chiavi sono larghe solo 0,8–1,4 mm e il gioco misurato è circa 0,14–0,2 mm. Stampare un pezzo di prova con più valori di `DovetailClearance` e tarare dal risultato.
3. Controllare se nella chat erano stati ritoccati valori nei file tipo (vedi sopra).

Calibrare `tolerance` con una stampa di prova e verificare l'incastro a scatto prima della post-polimerizzazione.
