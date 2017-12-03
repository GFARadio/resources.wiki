## Equipment
* Raspberry Pi 2 or 3
* Keyboard, monitor, mouse, wifi adapter
* [USB Audio Adapter](https://www.amazon.com/Virtual-Channel-Audio-Adapter-Notebook/dp/B00M3UWE3Q/)
* Radio (either a transceiver with audio output, SDR dongle, or WebSDR)

### Pi Software
* Install Raspbian
```
$ sudo apt–get update
$ sudo apt–get dist-upgrade
```

### [Fldigi](http://www.w1hkj.com/)
* Raspberry Icon > Preferences > Add/Remove Software
* Search for fldigi
* Install `libflxmlrpc`, `fldigi`, `flrig`

### Radio Transceiver
* Start Fldigi
* Configure > [Rig Control](http://www.w1hkj.com/FldigiHelp-3.21/html/rig_control_page.html)
* Configure > [Sound Card](http://www.w1hkj.com/FldigiHelp-3.21/html/sound_card_configuration_page.html) > Devices 
 * Devices > PulseAudio