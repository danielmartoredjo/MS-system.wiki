Een afstandbestuurbare auto wordt bestuurd door de persoon met de controller in zijn hand. De controller stuurt de instructies naar de auto met een radio signaal. Deze instructies zijn respectievelijk links en rechts sturen, en voor en achteruit rijden. Wat vaak vergeten wordt is dat de controller ook signalen verstuurt voor het stationair stil blijven staan zonder te sturen.

![](https://github.com/danielmartoredjo/MS-system/blob/064c9c0c4b0553773159344bea6c6d4eee206b89/wiki-images/1302221_ZB_00_FB.EPS_1000.jpg)

De signalen worden door de ontvanger op de auto vertaald naar een PWM signaal zodat de auto er wat mee kan. Dit PWM signaal zorgt voor de insructies. Er zijn twee channels waarop instructies worden gestuurd, channel 1 voor het sturen en channel 2 voor het gasgeven en acheruit rijden. Een PWM signaal heeft een bepaald tijd voor de hoge waarde (+- 3V) en de lage waarde (0 V). Wij kijken nu naar de duur van de hoge waarde, deze verteld ons wat de instructie is. Zo kan de instructie nagebootst worden met de Raspberry pi. De fase van het signaal moet hetzelfde blijven, dus als het signaal langer hoog is, is deze minder lang laag. Tijd hoog plus tijd laag is dus altijd hetzelfde! 

![](https://github.com/danielmartoredjo/MS-system/blob/064c9c0c4b0553773159344bea6c6d4eee206b89/wiki-images/pwm-duty.png)

Dit betekent dat in plaats van het hoge signaal er ook alleen naar het lage signaal kan worden gekeken.
De tijden voor het hoge signaal staan in de tabel hieronder.

![](https://github.com/danielmartoredjo/MS-system/blob/064c9c0c4b0553773159344bea6c6d4eee206b89/wiki-images/tabeltijden.jpg)
Tabel 1: Tijden hoog signaal (met een fase van 16 ms)

Motor stationary pulsewidth threshold:  
- max: 1560 us
- min: 1480 us

Motor driving on slow speed. Schmitt trigger. Start on 1600 pwm and decrease to 1580. 1580 is absolute minimum. 

Wheel Axis pulse width vs angle.

In verband met de ESC bij de throttle moet er eerst een 1.52 ms signaal gestuurd worden bij startup, daarna kan een ander signaal gestuurd worden. Wordt dit niet gedaan dan werkt de hele throttle niet.

***
Project: MS-system | Author: Max | Version: 1.0 | Date: 06/10/2017 
***