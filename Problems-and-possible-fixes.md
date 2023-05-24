*Es folgen mögliche oder tatsächlich aufgetretene Probleme während der Installation und Nutzung der Crazyflie, des AIDecks u.a.*

### Problem: Fehlermeldungen im Crazyswarm-Server-Terminal

**Fehlermeldung:** Latency too high

**Ursache:** Verbindung zu Vicon langsam/schlecht

**Lösung:** Einmalige Meldung bzw. kurzer Burst an Fehlermeldung ist ok. Drohne fliegt dadurch etwas unruhiger, da weniger Positionsdaten/Feedback 
von Vicon gesendet und erhalten wird.

=============================

**Fehlermeldung:** Linkquality low

**Ursache:** Probleme mit der Antenne der Crazyflie

**Lösung:** Neustart der Drohne

## Andere Fehler(-meldungen)

**Fehler:** AIDeck baut keine Verbindung zum WLAN auf  

**Fehlermeldung:** (Console tab cfclient) GAP8 init AP  

**Lösung:** Neu flashen des AIDecks (nicht der Drohne)  
--> gelöst wenn in Console tab ausgegeben wird: *CPX: ESP32: WIFI got ip: 192.168.2.XX*

=============================

**Fehler:** Fehler beim flashen der Crazyflie-Firmware/ Flashen nicht erfolgreich/ Flash läuft nicht bis 100% durch

**Fehlermeldung:** ---

**Lösung:** 
- Drohne in Bootloader versetzen (ausschalten, dann 3s Powerbutton drücken bis beide blauen Lichter an sind)
- Im Verzeichnis der Firmware --> make cload
