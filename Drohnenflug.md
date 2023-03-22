#Setup
##@Vicon-PC:
Vicon Tracker starten
Minimale Anzahl an benötigten Objekten auswählen (darauf achten, dass Vicon 'LIVE' ist)

Drohne mit Akku ausstatten

#Drohnenflug
##@Drohnen-PC:
Drei Terminals öffnen jeweils mit dem Pfad
```console
cd /Dokumente/crazyswarm_reid_demo/crazyswarm
```
### Terminal 1
```console

. jump_to_scripts
python pyvicon/mqtt_broker.py
```

###Terminal 2
```console
. jump_to_scripts
. start_server_uncontrolled.sh
```

###Terminal 3