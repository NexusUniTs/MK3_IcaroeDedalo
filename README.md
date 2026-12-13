# MK3 – Icaro e Dedalo

![MK3 – Icaro e Dedalo](Foto%20e%20video/robot.jpg)

Questo repository contiene la documentazione e i file relativi al terzo progetto del club Nexus Robotics: due bracci robotici a 5 gradi di libertà più pinza (6 totali), in sistema master–slave. L'operatore muove a mano il braccio master tramite un'impugnatura e il braccio slave ne copia i movimenti in tempo reale, usando una pinza per afferrare oggetti.

Il nome richiama il mito di Dedalo e Icaro: Dedalo apre la strada e Icaro lo segue in volo. Allo stesso modo Dedalo è il braccio master e Icaro è il braccio slave, che lo segue.

**Stato del progetto:** completato · **Anno:** 2026

## Funzionamento

Ogni braccio è mosso da sei servomotori seriali Feetech ST3215 (cinque giunti più la pinza o il joystick). Il programma legge in continuo le posizioni dei servo di Dedalo, le converte in angoli dei giunti e invia gli stessi angoli ai servo di Icaro. Poiché i due bracci hanno zeri meccanici e versi di rotazione diversi, ogni braccio ha la propria calibrazione, che traduce gli angoli nelle posizioni dei suoi servo.


## Struttura del repository
- `Progettazione meccanica/` – File `.stl` dei componenti stampati in 3D e `Nomenclatura.pdf`, con la convenzione dei nomi dei file
- `Programmazione/` – Codice del progetto
  - `RobotArm/` – Teleoperazione Dedalo → Icaro, calibrazione dei giunti e modello cinematico (vedere il `README.md` della cartella)
    - `design_tools/` – Script di configurazione (`setup_*`), collaudo (`test_*`) ed esempi (`demo_*`)
  - `RaspberryAPI/` – Server Django con le API per comandare il braccio dal Raspberry Pi
  - `Server/` – Server Django principale
- `Archivio/` – Prima versione della dashboard web con simulatore, non più in uso

## Componenti principali

- 12 servomotori seriali Feetech ST3215 (12V), 6 per braccio, con flange metalliche
- Schede di controllo per bus servo (dal kit dei motori), una per braccio
- Alimentatore 12V per i servomotori
- Computer o Raspberry Pi
- Parti stampate in 3D, identiche per i due bracci tranne l'appendice finale (pinza per lo slave, joystick per il master)

Per l'elenco completo vedere la [documentazione](Documentazione.md#3-componenti).

## Documentazione

La procedura completa di progettazione, assemblaggio, calibrazione e utilizzo è in [Documentazione.md](Documentazione.md).

## Licenza

Distribuito con licenza MIT. Vedere il file [LICENSE](LICENSE).