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
* Configure > [Sound Card](http://www.w1hkj.com/FldigiHelp-3.21/html/sound_card_configuration_page.html) 
  * Devices > PulseAudio

### SDR
* Install radio stuff.
```
$ sudo apt-get install gnuradio
$ sudo apt-get install rtl-sdr gr-osmosdr
$ sudo apt-get install gqrx-sdr
$ sudo apt-get install pavucontrol
```
* Configure audio routing.
```
$ pavucontrol
```
* Playback > Show: `All Streams`
* Start Fldigi
* Configure > [Sound Card](http://www.w1hkj.com/FldigiHelp-3.21/html/sound_card_configuration_page.html) 
  * Devices > PulseAudio
* [More Info](http://www.hamradioandvision.com/websdr-digital-modes/)

### WebSDR
* Go to http://www.websdr.org/
* Choose a station
* Set up audio stuff
```
$ sudo apt-get install pavucontrol
$ pavucontrol
```
* Playback > Show: `All Streams`
* Start Fldigi
* Configure > [Sound Card](http://www.w1hkj.com/FldigiHelp-3.21/html/sound_card_configuration_page.html) 
  * Devices > PulseAudio

## Mac
Install all of the above on a Mac: http://aaronscher.com/wireless_com_SDR/MacOSX_install_gnu_radio.html
