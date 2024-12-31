# WORKING MODE
U3,U1,U6 decode addresses to generate the proper chip select. The chip select latches data bus on the U4 output till U5(sound chip) completes reading process.
J2 jumper set the device address to $a7fe or $a7ff for MO series and to $e7fe or $e7ff for TO series computers, this also permits to mount two soundcards.
U2,U1, Y1 generate the sound chip clock that is enabled by U7 at the first chip select and disabled by the master reset. This is was necessary because at power on the SN76489AN starts immediately generating the default sound. The led light on when sound chip is enable. 
## LAST SCHEMATIC VERSION
![](https://github.com/dinoflorenzi/THOMSON-MO-TO-SOUNDCARD/blob/main/SN76489AN/SN76489_MOTO.png)
## LAST VERSION BUILT
![](https://github.com/dinoflorenzi/THOMSON-MO-TO-SOUNDCARD/blob/main/SN76489AN/sn76489_REV2.jpg)
## 3D CARD VIEW
![](https://github.com/dinoflorenzi/THOMSON-MO-TO-SOUNDCARD/blob/main/SN76489AN/SN76489_MOTO_3D.jpg)
## TEST PROGRAM
In [SOFTWARE](https://github.com/dinoflorenzi/THOMSON-MO-TO-SOUNDCARD/tree/main/SN76489AN/SOFTWARE) folder you can download a MO/TO test program. The result must be like the video below.
https://youtu.be/IMvVPOscqNE

## first version built

Because of some mistakes, this built version has cuttracks and jumpers.
![](https://github.com/dinoflorenzi/THOMSON-MO-TO-SOUNDCARD/blob/main/SN76489AN/IMG_20210108_192748.jpg)
## Thomson TO8 Video Demo
Sound track realized by ADNZ.<br/>
[![](https://github.com/dinoflorenzi/THOMSON-MO-TO-SOUNDCARD/blob/main/SN76489AN/61901a118f727-fbutube-adnz.jpeg)](https://oxustudio.com/to8/forum/audios/SN76489-TO8.mp4)
## Video Demo
[![VIDEO DEMO](https://github.com/dinoflorenzi/THOMSON-MO-TO-SOUNDCARD/blob/main/SN76489AN/6190174954979-fbutube-68747470733a2f2f696d672e796f75747562652e636f6d2f76692f6a7777616a724e703954732f302e6a7067.jpg)](https://youtu.be/jwwajrNp9Ts)
## First prototype card
![](https://github.com/dinoflorenzi/THOMSON-MO-TO-SOUNDCARD/blob/main/SN76489AN/IMG_20201115_202511.jpg)