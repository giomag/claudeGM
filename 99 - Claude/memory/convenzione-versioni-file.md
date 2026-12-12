---
name: convenzione-versioni-file
description: Convenzione di Giovanni per versionare i file di lavoro: nuovo numero di versione + data aammgg, mai sovrascrivere
metadata:
  type: feedback
---

Quando aggiorno un file di lavoro (Excel, Word) nelle cartelle di Giovanni, devo **creare un nuovo file** con numero di versione incrementato e data nel formato **aammgg**, non sovrascrivere quello esistente. Esempio: `eredita v5b3 260815.xlsx` → `eredita v5b4 260817.xlsx`.

La data è quella di creazione del nuovo file, non quella copiata dal file sorgente.

**Why:** questi file sono allegati tecnici di accordi familiari con valore legale (vedi [[eredita-stato]]) e la storia delle versioni serve. Sovrascrivendo ho corrotto la storia del file `eredita v5b2 260815.xlsx` e ho creato un `v5b3 260817` in collisione con il `v5b3 260815` che Giovanni aveva prodotto lui stesso.

**How to apply:** prima di rigenerare un file, **elencare la cartella** per vedere se Giovanni ha creato versioni successive nel frattempo, e in quel caso ripartire dalla sua ultima versione, non dalla mia. Giovanni lavora sui file fra una sessione e l'altra e inserisce dati reali: rigenerare da un sorgente vecchio li distrugge. Utile inserire nello script di build un controllo che verifichi la presenza dei dati attesi nel file sorgente e si fermi se non li trova.
