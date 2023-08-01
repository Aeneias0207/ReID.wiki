## Installation
```console
git clone https://github.com/umlaeute/v4l2loopback
make && sudo make install
sudo depmod -a
```

## Ausführen
```console
sudo modprobe v4l2loopback
```
## Verfügbare Devices anzeigen:
```console
ls -1 /sys/devices/virtual/video4linux
```
> Ausgabe: videoX  
> Devicenr. -> X
