### Arduino Unon keskeiset toiminnot ja osien sijoittelu levyllä

Arduino Uno on mikrokontrollerikehitysalusta, joka perustuu ATmega328 mikroprosessoriin. Arduino Uno:ssa on 14 digitaalista input/output pinniä, joista 6 kpl on PWM eli pulssileveysmodulaatio-ohjauksen mahdollistavia outputteja. Laitteessa on 6 analogista input pinniä, 16 MHz:n keraaminen resonaattori, USB liitin, ulkoisen virtalähteen liitin, ICSP liitin ja reset kytkin. 


![Uno](https://c2.staticflickr.com/4/3929/15232240858_41bce7ec94_m.jpg)

1 Mikroprosessori ATmega328

2 USB-liitin, jolla Arduino kytketään mikrotietokoneeseen

3 Virtaliitin, jolla syötetään tarvittaessa käyttöjännite

4 Regulaattori, jolla käyttöjännite 7 – 12 V reguloidaan mikroprosessorille ja muille komponenteille sopivaksi

5 Virransyöttöliittimet

6 Analogiatulo liittimet

7 Digitaalitulo ja -lähtö liittimet

8 Virran merkkivalo ledi

9 Merkkivalo ledit (TX ja RX) ja D13 lähtöön kytketty ledi (L)

### Yhteenveto ominaisuuksista:

Mikrokontrolleri:	        ATmega328

Toimintajännite:                5V

Input jännite (suositus):	7-12V

Input jännite (mahdollinen):	6-20V

Digitaaliset I/O pinnit:        14 kpl (6 kpl PWM output)

Analogiset input pinnit:        6 kpl

DC virta (I/O pinni):	        40 mA

DC virta (3.3V pinni): 	        50 mA

Flash muisti:	                32 KB (ATmega328) josta 0.5 KB bootloaderia varten

SRAM:	                        2 KB (ATmega328)

EEPROM:	                        1 KB (ATmega328)

Kellotaajuus:	                16 MHz

Mitat:                           53,34 mm x 68,58 mm

[Arduino: valmistajan www-sivut: http://arduino.cc/en/Main/ArduinoBoardUno](http://arduino.cc/en/Main/ArduinoBoardUno)

[Arduino Uno -artikkeli Ruuvipenkki foorumilla](http://www.ruuvipenkki.fi/foorumi/viewtopic.php?f=15&t=905)


