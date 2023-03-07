Es folgen mögliche oder tatsächlich aufgetretene Probleme während der Installation und Nutzung der Crazyflie, des AIDecks u.a.

### Problem: Keine Installationen möglich

**Fehlermeldung:** grub-pc not installed --> grub-efi-amd64(-signed) is not configured

**Lösung**:
```console
sudo apt purge grub\*
sudo apt install grub-pc
sudo rm /var/lib/dpkg/info/grub-pc.postinst
sudo dpkg --configure -a
sudo apt install grub-efi-amd64
sudo rm /var/lib/dpkg/info/grub-*.postinst
sudo dpkg --configure -a
```

### Problem: Fehlermeldungen im Crazyswarm-Server-Terminal

**Fehlermeldung:** Latency too high

**Ursache:** Verbindung zu Vicon langsam/schlecht

**Lösung:** Einmalige Meldung bzw. kurzer Burst an Fehlermeldung ist ok. Drohne fliegt dadurch etwas unruhiger, da weniger Positionsdaten/Feedback 
von Vicon gesendet und erhalten wird.

=============================

**Fehlermeldung:** Linkquality low

**Ursache:** Probleme mit der Antenne der Crazyflie

**Lösung:** Neustart der Drohne