Alkuperäinen Arduino Pro Mini on ATMega168 mikropiiriin perustuva kehitysalusta (suunnittelu ja valmistus: SparkFun Electronics), jossa on 14 digitaalista input/output pinniä (6 kpl PWM) sekä 8 analogista input pinniä. Alustalla ei ole omaa ohjelmointiin tarvittavaa USB piiriä tai liitäntää, vaan se tarvitsee erillisen Sparkfun USB-ohjainlevyn. Pro mini Arduinoa valmistetaan 3,3V/8MHz ja 5V/16 MHz versioina.

Vastaavaa Pro Mini alustaa tehdään myös erilaisina rinnakkaistuotteina muiden elektroniikkavalmistajien toimesta. Näissä eri versioissa on vaihtelua levyn rakenteen ja ominaisuuksien suhteen. Mikropiirinä käytetäänkin esimerkiksi ATMega328 tyyppistä piiriä tai luultavammin sen kopiota. Meillä käytössä olevissa levyissä on Atmel Mega 328P AU1434 piiri. USB -ohjainlevyn sovitinpiirinä on SILABS  CP2102 DCF052 1429+ ...tätä varten tietokoneeseen on ladattava sopiva ajuri, joka löytyy esimerkiksi SILICON LABS www-sivustolta: http://www.silabs.com/products/mcu/pages/usbtouartbridgevcpdrivers.aspx 

Ohjelmoitaessa Arduino Pro Mini levyä USB-hjainlevy on kytkettävä siihen seuraavalla tavalla:

![ProMini_usb](http://farm9.staticflickr.com/8399/15518992290_b028861417_b.jpg)

Alla olevassa kuvassa havainnollistetaan vielä koekytkentälevyllä ja johtimilla tapahtuvaa kytkentää:

![BBR2](http://farm8.staticflickr.com/7556/15518477618_a92e714a07_b.jpg)

 