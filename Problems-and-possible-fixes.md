Es folgen mögliche oder tatsächlich aufgetretene Probleme während der Installation und Nutzung der Crazyflie, des AIDecks u.a.

### Problem: Fehlermeldungen im Crazyswarm-Server-Terminal

**Fehlermeldung:** Latency too high

**Ursache:** Verbindung zu Vicon langsam/schlecht

**Lösung:** Einmalige Meldung bzw. kurzer Burst an Fehlermeldung ist ok. Drohne fliegt dadurch etwas unruhiger, da weniger Positionsdaten/Feedback 
von Vicon gesendet und erhalten wird.

=============================

**Fehlermeldung:** Linkquality low

**Ursache:** Probleme mit der Antenne der Crazyflie

**Lösung:** Neustart der Drohne

=============================

**Fehler:** AIDeck baut keine Verbindung zum WLAN auf  

**Fehlermeldung:** (Console tab cfclient) GAP8 init AP  

**Lösung:** Neu flashen des AIDecks (nicht der Drohne)  
--> gelöst wenn in Console tab ausgegeben wird: *CPX: ESP32: WIFI got ip: 192.168.2.XX*