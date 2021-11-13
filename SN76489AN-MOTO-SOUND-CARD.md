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
## first version built
Because of some mistakes, this built version has cuttracks and jumpers.
![](https://github.com/dinoflorenzi/THOMSON-MO-TO-SOUNDCARD/blob/main/SN76489AN/IMG_20210108_192748.jpg)
[VIDEO DEMO](https://youtu.be/jwwajrNp9Ts)

[TO8 VIDEO DEMO] (https://video-mxp1-1.xx.fbcdn.net/v/t42.1790-2/244743468_735484564520813_3305156095287614883_n.mp4?_nc_cat=105&ccb=1-5&_nc_sid=985c63&efg=eyJ2ZW5jb2RlX3RhZyI6InN2ZV9zZCJ9&_nc_ohc=2_f0q0SRAx8AX_VIxfM&tn=Eidez7NNc7iUrLet&_nc_ht=video-mxp1-1.xx&oh=94ac9e0c2556a39e6689c781c3136253&oe=618FB2B6)

![](https://img.youtube.com/vi/jwwajrNp9Ts/0.jpg)
## First card prototype
![](https://github.com/dinoflorenzi/THOMSON-MO-TO-SOUNDCARD/blob/main/SN76489AN/IMG_20201115_202511.jpg)