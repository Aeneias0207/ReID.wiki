Für ein detailliertes Tutorial siehe [Bitrcraze - Building and Flashing](https://www.bitcraze.io/documentation/repository/crazyflie-firmware/master/building-and-flashing/build/)

## Installation der Toolchain
Ubuntu 18.04
```console
sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa
sudo apt-get update
sudo apt install gcc-arm-embedded
```
Ubuntu 20.04 & 22.04
```console
sudo apt-get install make gcc-arm-none-eabi
```

## Setup Crazyflie FW und AIDeck
```console
git clone https://github.com/bitcraze/crazyflie-firmware.git
cd crazyflie-firmware
make menuconfig
	support AI Deck (enabled)
		choose: Act as Access Point
		Credentials for Access Point (WiFi ID and password)
make
cfloader flash cf2.bin stm32-fw -w radio://0/88/1M/E7E7E7E7XX
```
'radio://0/88/1M/E7E7E7E7XX', ist dem CFClient zu entnehmen.
```console
cfclient
```
XX ist, normalerweise, die ID der Drohne im Hexadezimalsystem.

## Flashen des AIDecks
- AIDeck mit Drohne verbinden
- AIDeck mit JTAG-Connector an USB-Slot anschließen
- weiter s. [README](https://github.com/bitcraze/aideck-gap8-bootloader#building)

## Neuinbetriebnahme AIDeck/Zurücksetzen

![Connect NINA JTAG](https://github.com/Aeneias0207/ReID/blob/main/documentation/images/IMG-20230524-WA0000.jpg)
1. ESP flashen
    - JTAG mit NINA JTAG verbinden (s. Bild oben)
    - [AIDeck ESP Firmware](https://github.com/bitcraze/aideck-esp-firmware)
    - VORSICHT: When building and flashing the dockerfile (docker run command) try 'bitcraze/builder' else use 'bitcraze/aideck'


![Connect GAP8 JTAG](https://github.com/Aeneias0207/ReID/blob/main/documentation/images/IMG-20230524-WA0001.jpg)
1. GAP8 Bootloader flashen  
    - JTAG mit GAP8 JTAG verbinden (s. Bild oben)  
    - [AIDeck GAP8 Bootloader](https://github.com/bitcraze/aideck-gap8-bootloader)  
    - VORSICHT: When building and flashing the dockerfile (docker run command) try 'bitcraze/builder' else use 'bitcraze/aideck'  


1. wifi image streamer flashen (getting images from the camera to the socket)
    - [Guide WiFi Image Streamer](https://www.bitcraze.io/documentation/repository/aideck-gap8-examples/master/simple-examples/wifi-streamer/#building-and-flashing-the-example)


