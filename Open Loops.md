---
type: tracker
tags:
  - tracker
---

# Open Loops

## Questa settimana


## Prossimamente
- **[[Eredità]] — sospesa in attesa del consulente Fineco.** In attesa di conferma su fattibilità e procedura di cambio beneficiario delle polizze vita di mamma (per destinarne la maggior parte a Giulio). Riprendere da lì: modello già pronto (`eredita v5b4 260817.xlsx`) per simulare la ripartizione una volta note le opzioni reali.
- **[[Contenitore schede (stampa 3D)]] — macro v2 fatta e provata da Giovanni in FreeCAD (13/12/2026).** Coperchio a scatto da 2 mm, fascette ai passacavi e sul retro con asola a metà del diametro del cavo, pareti a 30 mm dal fondo (altezza totale 32 mm). Documenti `CLAUDE v2 261213.md` e `README v2 261213.md` aggiornati. **14/12: distanziali rotondi rifatti** (collare tolto, dita più lunghe) **e piedino piatto rinforzato** (larghezza 6 mm, gancio 0,7 mm; macro `PCB_Board_Type v3 261214.FCMacro`, file `Type_* v3 261214.FCStd`): stampare un distanziale e un piedino di prova. **18/12:** esito prova v2/v3 (Power ok, Pico abbastanza, Relay no); preparati i provini perni v3 in `oikos\provini\` (macro `PCB_Provino_Perni v3 261218`, foro laterale; v1 e v2 troppo rigidi): stamparli e scegliere la combinazione. Restano: (1) rigenerare il layout in `parts\` con i nuovi tipi (`Contenitore_Garage.FCStd` è precedente alle correzioni) e guardarlo a occhio; (2) verificare l'ingombro delle linguette di scatto sulla scheda relè (punta a 14 mm dal fondo, x = ±40 mm); (3) stampa di prova dell'incastro con tre valori di gioco e prova delle fascette vere; (4) controllare se nella chat erano stati ritoccati valori nei file tipo (`tolerance`, `BossDia`, `DrainDepth`), perché quelli in `parts\` sono ricostruiti dai preset.

## Backlog

