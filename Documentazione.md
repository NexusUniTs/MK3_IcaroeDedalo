# MK3 – Icaro e Dedalo: documentazione

Progetto Nexus Robotics


## 1. Descrizione del progetto

MK3 è il terzo progetto del club: due bracci robotici a 5 gradi di libertà più pinza (6 totali), collegati in sistema master–slave.

- **Dedalo** (master): mosso a mano dall'operatore tramite un'impugnatura (joystick).
- **Icaro** (slave): copia in tempo reale i movimenti di Dedalo e usa una pinza per afferrare oggetti.

Il progetto è ispirato al braccio open source SO-100: [SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100).

## 2. Funzionamento

1. I sei servomotori di Dedalo vengono mossi a mano dall'operatore.
2. Il programma legge la posizione di ogni servo di Dedalo (valore raw da 0 a 4095, cioè 4096 passi per 360°).
3. Le posizioni vengono convertite in angoli dei giunti, usando la calibrazione di Dedalo.
4. Gli angoli vengono riconvertiti in posizioni per i servo di Icaro, usando la calibrazione di Icaro e controllando i limiti di ogni giunto.
5. Le posizioni vengono inviate ai servo di Icaro, che riproduce il movimento.
6. Il ciclo si ripete in continuo.

Poiché i due bracci hanno zeri meccanici e versi di rotazione diversi, lo stesso angolo corrisponde a posizioni raw diverse sui due robot: per questo ogni braccio ha la propria calibrazione (vedere sezione 7).

## 3. Componenti

### Componenti non progettati

| **Componente** | **Modello** | **Quantità** | **Fornitore/Link** | **Costo per unità** |
| --- | --- | --- | --- | --- |
| Servomotori | Feetech ST3215 (12V, bus seriale) | 12 (6 per braccio) | kit SO-100 (Hugging Face) | €13 |
| Flange | Flange metalliche per albero principale e albero secondario | incluse con i servo | kit SO-100 | incluse |
| Scheda di controllo | Waveshare Bus Servo Adapter (USB–seriale) | 2 (1 per braccio) | kit SO-100 | €12 |
| Alimentatore | Alimentatore 12V, almeno 5A | 2 (1 per braccio) | kit SO-100 | €13 |
| Cavi | Cavo USB-C | 2 | kit SO-100 | €4 |
| Unità di controllo | Computer (Windows) | 1 | — | — |
| Bulloneria | Viti M3 di varie lunghezze | q.b. | — | €5 in totale |
| Filamento | PLA, circa 0,5 kg | 1 bobina | — | €10 |

**Costo totale del progetto: ~€240**

> *Nota: i costi sono stime indicative.*

> **Attenzione:** i servo ST3215 usati in questo progetto funzionano a **12V**. Il kit SO-100 standard usa servo da 7,4V con alimentatori da 5V: verificare sempre il voltaggio dell'alimentatore prima di collegarlo.
> 


### Componenti progettati

Le parti strutturali sono uguali per i due bracci, tranne l'appendice finale. Ogni braccio è composto da:

- 1 base di sostegno
- 2 giunti, che cambiano l'asse di rotazione del braccio tra verticale e orizzontale
- 2 braccia, che mantengono l'asse di rotazione del motore precedente
- 2 parti per l'appendice finale: pinza (slave) oppure joystick (master)

## 4. Schema elettronico

Lo schema è disponibile nella cartella `Elettronica/`:

- [`MK3_Schema_elettronico.pdf`](Elettronica/MK3_Schema_elettronico.pdf) – schema da consultare o stampare
- `MK3_Schema_elettronico.kicad_sch` – file sorgente, modificabile con KiCad

Componenti coinvolti nel cablaggio:

- 6 servo ST3215 per braccio, collegati in serie tra loro (daisy chain) sullo stesso bus
- 1 scheda di controllo per braccio, collegata al computer via USB
- 1 alimentatore 12V per braccio

### Tabella dei collegamenti

Ogni braccio è cablato allo stesso modo:

| **Da** | **A** | **Collegamento** |
| --- | --- | --- |
| Alimentatore 12V (+12V / GND) | Scheda di controllo (VIN / GND) | Alimentazione |
| Scheda di controllo (uscita bus servo) | Servo ID 1 | Cavo a 3 poli (V+, dati, GND) |
| Servo ID 1 | Servo ID 2 → … → Servo ID 6 | Cavo a 3 poli, da un servo al successivo |
| Scheda di controllo (USB-C) | Computer | Cavo USB-C |


## 5. Progettazione meccanica

I componenti sono stati progettati e stampati in 3D in PLA, con una stampante Bambu Lab, dal reparto Design e Struttura. Per i due bracci servono circa 0,5 kg di filamento. I file `.stl` sono nella cartella `Progettazione meccanica/STL/`.


### Elenco dei pezzi

Nei nomi dei file, **M** indica i pezzi del master (joystick) e **S** quelli dello slave (pinza). Per la convenzione completa vedere `Progettazione meccanica/Nomenclatura.pdf`.

| **File** | **Componente** | **Funzione** |
| --- | --- | --- |
| `DS-MK3.1-001-base` | Base | Pezzo appoggiato al terreno che mantiene stabile il braccio |
| `DS-MK3.1-002-joint` | Giunto | Cambia l'asse di rotazione tra motore di ingresso e di uscita |
| `DS-MK3.1-003-arm (corto)` | Braccio | Mantiene l'asse di rotazione del motore di ingresso |
| `DS-MK3.1-004-arm (corto)` | Braccio | Mantiene l'asse di rotazione del motore di ingresso |
| `DS-MK3.1-005-joint` | Giunto | Cambia l'asse di rotazione tra motore di ingresso e di uscita |
| `DS-MK3.1-006S-gripper`, `DS-MK3.1-007S-gripper` | Pinza (slave) | Afferrare oggetti |
| `DS-MK3.1-006M-gripper`, `DS-MK3.1-007M-gripper` | Joystick (master) | Impugnatura per muovere il braccio a mano |

Per costruire i due bracci stampare due volte i pezzi da 001 a 005, una volta i pezzi `S` e una volta i pezzi `M`.

### Vincoli di progetto

Forma e dimensioni dei pezzi dipendono dai motori:

- **Servo Feetech ST3215**: 45,23 × 36,5 × 24,73 mm
- **Flangia dell'albero principale**: Ø 19,95 mm, 4 fori M3, attacco 25 denti
- **Flangia dell'albero secondario**: Ø 19,95 mm, 4 fori M3

### Lezioni apprese durante la progettazione

Prima della versione finale sono stati provati diversi design. Gli errori principali corretti sono stati:

- **Spigoli vivi**, che portavano a cedimenti dei pezzi
- **Braccia troppo lunghe**, che sbilanciavano il braccio

## 6. Assemblaggio

Il montaggio è manuale, con viti M3.

1. Stampare tutti i pezzi (vedere sezione 5).
2. **Prima di montare i servo, assegnare a ciascuno un ID univoco da 1 a 6** con `setup_change_id.py`, collegando **un solo motore alla volta** (vedere sezione 8).
3. Montare le flange metalliche (i dischetti in metallo del kit) sui servo, prima di fissare i servo ai pezzi stampati.
4. Assemblare il braccio dal basso verso l'alto, seguendo la numerazione dei pezzi (001 → 007).
5. Collegare i servo in serie tra loro e alla scheda di controllo.
6. Ripetere per il secondo braccio, montando il joystick sul master e la pinza sullo slave.

## 7. Calibrazione dei giunti

Ogni braccio ha i propri parametri di calibrazione, nel dizionario `JOINTS` dei file `dedalo_joint_conversion.py` e `icaro_joint_conversion.py`. Per ogni giunto:

| **Campo** | **Significato** |
| --- | --- |
| `zero_raw` | Posizione raw che corrisponde all'angolo 0° |
| `direction` | Verso di rotazione (`+1` oppure `-1`) |
| `min_angle`, `max_angle` | Limiti del giunto in gradi |
| `forbidden_raw` | (opzionale) Intervallo raw vietato, per le zone di fine corsa meccanica |

**Procedura:**

1. Portare il giunto nella posizione di zero e leggerne il valore raw con `get_position.py`.
2. Riportare il valore in `zero_raw`.
3. Verificare il verso di rotazione e correggere `direction` se necessario.
4. Individuare i limiti meccanici e impostare `min_angle`, `max_angle` ed eventuale `forbidden_raw`.
5. Se serve un limite hardware, scriverlo nella memoria del servo con `setup_angle_limits.py`.

> La calibrazione va ripetuta ogni volta che un servo viene smontato o rimontato.
> 

## 8. Software

Il codice è scritto in Python ed è nella cartella `Programmazione/`.

### Setup del progetto

1. Installare Python 3.9 o superiore.
2. Installare le dipendenze:

```bash
pip install numpy pyserial spatialmath-python roboticstoolbox-python
```

3. Collegare le schede di controllo dei due bracci al computer via USB.
4. Impostare le porte seriali in `main.py` (di default Dedalo su `COM3` e Icaro su `COM5`). Su Linux e macOS usare percorsi come `/dev/ttyUSB0`.

### Avvio

Gli script vanno eseguiti dalla cartella `Programmazione/` come moduli:

```bash
cd Programmazione
python -m RobotArm.main
```

### Script di configurazione e collaudo

Gli script sono in `Programmazione/RobotArm/design_tools/`:

- **`setup_*`** – configurazione dei servo (ID, limiti angolari). Scrivono in modo permanente nella memoria del servo: controllare ID e valori prima di eseguirli.
- **`test_*`** – collaudo di un servo, di più servo o della teleoperazione giunto per giunto.
- **`demo_*`** – esempio del modello cinematico, con grafici e traiettoria.

Prima di lanciare uno script controllare la porta e l'ID del servo impostati nel file.

### Interfaccia web

Un'interfaccia web per comandare il braccio non è ancora disponibile. Le cartelle `RaspberryAPI/` e `Server/` contengono una prima base per svilupparla in futuro e non sono necessarie per la teleoperazione.

## 9. Attivazione

1. **Verificare l'assemblaggio**: controllare che tutti i servo siano fissati e collegati in serie alla scheda di controllo.
2. **Collegare l'alimentazione 12V** alle schede di controllo dei due bracci.
3. **Collegare le schede al computer** via USB e verificare le porte seriali (vedere sezione 8).
4. **Posizionare i due bracci** in una posizione di partenza simile, lontano da ostacoli.
5. **Avviare il programma** con `python -m RobotArm.main`.
6. **Muovere lentamente Dedalo** e verificare che Icaro lo segua.

## 10. Test

- **Test singolo servo**: verificare che ogni servo risponda e si muova (`test_servo_ping.py`, `test_servo_angle.py`)
- **Test più servo**: verificare il movimento dei sei servo di un braccio (`test_multi_servo.py`, `test_multi_servo_angle.py`)
- **Test giunto per giunto**: verificare la teleoperazione su un giunto alla volta (`test_teleop_joint.py`)
- **Test completo**: verificare che Icaro copi correttamente tutti i movimenti di Dedalo

## 11. Risoluzione problemi

| **Problema** | **Possibile causa e soluzione** |
| --- | --- |
| Il programma non trova i servo | Porta seriale errata o scheda non alimentata: controllare la porta in `main.py` e l'alimentazione 12V. |
| Un servo non risponde | ID duplicato o errato: riassegnarlo con `setup_change_id.py`, collegando un solo motore alla volta. |
| Un giunto di Icaro si muove al contrario | `direction` errato nella calibrazione di Icaro o di Dedalo (sezione 7). |
| Errore `ValueError` durante il movimento | Angolo fuori dai limiti impostati: controllare `min_angle`, `max_angle` e `forbidden_raw` (sezione 7). |
| `ModuleNotFoundError: RobotArm` | Script non avviato dalla cartella `Programmazione/` come modulo (sezione 8). |
