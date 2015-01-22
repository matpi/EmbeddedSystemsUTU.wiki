##ADXL345 kiihtyvyysanturi

![Acceleration1](http://farm8.staticflickr.com/7582/16131922697_7fc53dc879_b.jpg)

-Digitaalinen kiihtyvyysanturi, aistii kiihtyvyyttä kolmella akselilla (x,yz)

-Luetaan ja ohjataan I2C-väylällä, joten tarvitsee vain kaksi datalinjaa

-I2C-väylän vaatimat ylösvetovastukset ovat valmiina moduulissa

-käyttöjännite 3.3v

- Ominaisuuksiin kuuluu että laite tunnistaa koputuksia, vapaapudotuksen yms.

-Englanninkielinen tutorial: http://bildr.org/2011/03/adxl345-arduino/

###1. Ladatkaa arduino-ohjelmasta löytyvä koodi arduino nanoon ja asettakaa arduino 3.3v käyttöjännitteelle, kytkekää laite i2c-väylään ja 3.3v käyttöjäänitteeseen. Kokeilkaa laitetta.

###2. Kokeilkaa alla olevia koodeja ja tutkikaa miten ne toimivat

***

Esimerkki 1:

    //Arduino 1.0+ Only!

    //Arduino 1.0+ Only!

    #include <Wire.h>

    #include <ADXL345.h>

    ADXL345 adxl; //alustetaan kirjasto objekti

    void setup()

    {

    Serial.begin(9600);

    adxl.powerOn(); // sensori päälle

    }

    void loop()

    {
  
    //Boring accelerometer stuff  
 
    int x,y,z;  // luodaan int-muuttujat jokaiselle kiihtyvyyssuunnalle

    adxl.readAccel(&x, &y, &z); //luetaan kiihtyvyydet ja tallenetaan ne muuttujiin  x,y,z

    // Output x,y,z values - Commented out

    Serial.print("X=");

    Serial.print(x);

    Serial.print("Y=");

    Serial.print(y);

    Serial.print("Z=");

    Serial.println(z);

    }

###3. Tehkää joku oma sovellus jossa hyödynnätte kiihtyvyysdataa tai anturin muita ominaisuuksia


***
***
***

##Numeronäppäimistö

![Keyboard](http://farm8.staticflickr.com/7471/16131904380_97db8a274f_b.jpg)

-Näppäimistö josta en ymmärrä miten se toimii mutta se toimii! 

- Ei maata, ei virtaa, vain suoraan yksi datapinni jokaista riviä ja saraketta kohti

- Laite tunnistaa napin painalluksen, ei sitä onko nappi pohjassa vai ylhäällä- Näpäimistöä on siis luettava
 tiheästi että saadaan painallukset talteen.

###1. Käyttäkää arduino-ohjelmasta löytyvää esimerkkiä ja kokeilkaa näppäimistöä. Tutkikaa miten koodi toimii.
###2. Tehkää oma sovellus jossa ohjaatte jotakin toista laitetta tai näyttöä näppäimistöllä

***
***
***



##RFID tunnistus

![Rfid](http://farm8.staticflickr.com/7528/16133510707_69625aa6c6_b.jpg)

-Rfid-tunnnistin osaa lukea sähkökenttäänsä tulevan lätkän ID-numeron ja mahdollisesti myös kirjoittaa lätkään tietoa ja lukea sitä.

-Tämä malli toimii 3.3v käyttöjännitteellä ja sen kanssa pitää käyttää arduino nanoa 3.3v jännittellee asetettuna.

###1. Ladatkaa arduino-ohjelmasta löytyvä mallikoodi arduino nanoon ja kyke laite koodin alussa kuvatulla tavalla. Huom. SS pinni onkin tässä moduulissa merkitty SDA, eli arduinon pinni 10 siihen kiinni.

###2. Kun saatte malliesimerkin toimimaan, ladatkaa ja kokeilkaa alla oleva koodi. Tehkää siitä oma sovellus jossa ohjaatte jotakin laitetta rfid-lätkällä.

***
***
***


Oled näyttö

![Oled](http://farm8.staticflickr.com/7547/15696982644_c0254bc146_b.jpg)
- Oled tekniikkalla saadaan kirkkaita ja vähävirtaisia näyttöjä joissa on laaja katselukulma.

- Tämä näyttö käyttää I2C-väylää, siinä on valmiina ylösvetovastukset ja se on 5v yhteensopiva.

- Näytöllä voi näyttää grafiikaa

###1. Ladatkaa Goif2cOLED kirjaston joku esimerkki, kytkekää näyttö ja testatkaa toimiiko.

###2. Kokeilkaa alla olevaa pelkistettyä koodia, muokatkaa sitä.

###3. Tehkää jokin oma sovellus jossa hyödynnätte näyttöä.

***
***
***

Nokia -näyttö

![Nokia](http://farm9.staticflickr.com/8673/16153082599_2f258a460e_b.jpg)


- Perinteinen kännykän lcd-näyttö. Varsin vähävirtainen ja suosittu projekteissa

-Pystyy näyttämään grafiikkaa

-3.3v käyttöjännite ja datalinjat, käyttäkää arduino nanoa 3.3v jännitteellä.

- Erillinen taustavalo joka kytketään maahan


###1. Wikin "näytöt"- ivulla on ohjeet näytön kytkemiseen ja mallikoodi. Kokeilkaa myös arduino-ohjelmasta löytyvää mallikoodia jossa näkyy grafiikoita.

###2. Muokatkaa ja soveltakaa mallin koodia.

***
***
***

##Ilmanpainemittari

![Air Pressure Sensor](http://farm8.staticflickr.com/7547/16149185850_094ce1d281_b.jpg)

- Aistii kapasitiivisesti vallitsevan ilmanpaineen. Toimii 300 metriä merenpinnan alla ja 3000 metriä yläpuolella välillä.

-Käyttää I2c väylää ja 3.3v jännitettä. 

-voidaan käyttää korkeuden havaitsemiseen noin 0,5 metrin tarkkuudella. 

###1. Ladatkaa arduino-ohjelman BMP85-kirjaston esimerkkikoodi, kytkekää moduuli ja testatkaa sitä. Kalibroikaa korkeuslukema hyödyntäen ilmatieteenlaitoksen säädataa.

###2. Tehkää jokin oma sovellus hyödyntäen esimerkkikoodia ja muita koodeja.


##Nunchuk ohjain

Käyttösovellus Nunchuck ohjaimella toteutettuna: http://hacknmod.com/hack/real-time-diy-pan-tilt-camera-with-arduino-wii-nunchuck/

Moottoriohjaus shield

![Motorshield](http://farm8.staticflickr.com/7582/16153168049_d41d5a23ea_b.jpg)

http://www.ebay.com/itm/Arduino-Motor-Controller-Shield-L298N-Drive-2-Motors-/330521096218

Lego-kotelo Arduinoon: http://scuola.arduino.cc/courses/lessons/view/gQ7noDN


Toimiiko?