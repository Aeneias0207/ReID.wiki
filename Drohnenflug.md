# Setup
* **@Vicon-PC**  
    * Vicon Tracker starten
    * Minimale Anzahl an benötigten Objekten auswählen (darauf achten, dass Vicon 'LIVE' ist)
* Drohne mit Akku ausstatten

# Drohnenflug
**@Drohnen-PC**  
Drei Terminals öffnen im folgenden Verzeichnis:
```console
cd /Dokumente/crazyswarm_reid_demo/crazyswarm
```  
**Terminal 1**
```console

. jump_to_scripts
python3 pyvicon/mqtt_broker.py
```  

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
```console
cd ~/Dokumente/NAME_DES_REPOS
python3 ai_deck_connector.py
```
# Konversion in Video notwendig?
***Im find_signature.py nachschauen ob Frederik auf Dartagnan bereits die find_signature.py umgeschrieben hat, also die Konversion der Bilder in ein Video mitaufgenommen hat. Ansonsten hier noch create_video.py
ergänzen***


# Identifikation der Palettenklötzchen und Ausgabe als annotiertes Video
```console
cd ~/Dokumente/NAME_DES_REPOS/re-id_starterpack/aideck_palletid
code .
```
@find_signature.py
```python
VARIABLE = 'HIER_ORDNERNAMEN_EINFÜGEN'
```
```console
conda activate torchreid
python find_signature.py
```