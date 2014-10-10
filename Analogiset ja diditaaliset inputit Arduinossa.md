Mikrokontrollerin input pinni ottaa vastaan piirille tulevaa informaatiota. Inputeilla luetaan pinniin kytketyn jännitteen taso. Analogiset inputit käyttävät erillista muunninpiiriä, joka muuntaa pinniin tulevan jännitteen arduinolle ymmärrettäväksi lukemaksi. Arduinolla pystyy lukemaan jännitettä välillä 0-5V. Digitaaliset inputit puolestaan tunnistavat vain kaksi tilaa; jännite joko on (1) tai ei ole (0).

Kokeile ensin analogista inputtia: Kytke potentiometri kuvan mukaisesti ja lataa alla oleva koodi. Avaa sitten arduinon sarjaliikenneterminaali, johon arduino tulostaa inputilla lukemansa jännitteen arvon. Arvojen pitäisi vaihdella, kun vääntelet potentiometria.

![Potentiometri](http://farm3.staticflickr.com/2947/15311199937_b5979711fb_b.jpg)

![Uno_pot_diagram](http://farm6.staticflickr.com/5608/15311308447_bc5c5a8b4a_b.jpg)

// Aluksi koodiin kirjoitetaan alustus, jossa määritellään mm. input/output pinnit ja nimetään muuttujat

    int analogInput = A0; // Potentiometrin keskimmäinen jalka kytketään pinniin a0

    int arvo = 0; // jännitteen arvo tallentaan arvo -nimiseen muuttujaan 
    
// Tämän jälkeen seuraa setup-osio, joka tehdään aina koodiin yhden kerran

    void setup()
   
    {

    // Seuraava komento avaa sarjaliikenteen tietokoneelle nopeudella 9600 bps:

    Serial.begin(9600);

    }

 // Lopuksi kirjoitetaan loop-osio, jonka mukaiset toiminnot ohjelma suorittaa yhä uudelleen ja uudelleen

    void loop()
   
    {

    // Sitten luetaan jännite analogisesta inputista:

    arvo = analogRead(analogInput);

    // Tulostetaan saalis sarjaporttiin:

    Serial.print("Jännite = " );

    Serial.println(arvo); // "Serial.println" komento vaihtaa riviä tulostuksen jälkeen

    // pieni tauko:

    delay(100);

    }   