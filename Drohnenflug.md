# Setup
### @Vicon-PC
1. Vicon Tracker starten
2. Minimale Anzahl an benötigten Objekten auswählen (darauf achten, dass Vicon 'LIVE' ist)  

Anschließend Drohne mit Akku ausstatten

# Drohnenflug
### @Drohnen-PC  
Drei Terminals öffnen im folgenden Verzeichnis:
```console
cd /Dokumente/crazyswarm_reid_demo/crazyswarm
```  
**Terminal 1**
```console
. jump_to_scripts.sh
python3 pyvicon/mqtt_broker.py
```  
Werden alle notwendigen "Positionen" vom MQTT-Broker übertragen?
  
**Terminal 2**
```console
. jump_to_scripts.sh
. start_server_uncontrolled.sh
```  
  
**Terminal 3**
```console
. jump_to_scripts.sh
python3 reid_calib.py
```
(Anstatt reid_calib.py beliebiges anderes Flugskript ausführen, bspw. reid_demo.py)

# Aufnahme mit Drohne
**Terminal 4**
```console
cd /Dokumente/crazyswarm_reid_demo/crazyswarm
. jump_to_scripts.sh
python3 ai_deck_connector.py
```  

# Identifikation der Palettenklötzchen und Ausgabe als annotiertes Video
```console
conda activate torchreid
python3 ~/Dokumente/NAME_DES_REPOS/re-id_starterpack/aideck_palletid/find_signature.py
```