### Analogiset inputit

Mikrokontrollerin input pinni ottaa vastaan piirille tulevaa informaatiota. Inputeilla luetaan pinniin kytketyn jännitteen taso. Analogiset inputit käyttävät erillista muunninpiiriä, joka muuntaa pinniin tulevan jännitteen arduinolle ymmärrettäväksi lukemaksi. Arduinolla pystyy lukemaan jännitettä välillä 0-5V. Digitaaliset inputit puolestaan tunnistavat vain kaksi tilaa; jännite joko on (1) tai ei ole (0).

Kokeile ensin analogista inputtia: Kytke potentiometri kuvan mukaisesti ja lataa alla oleva koodi. Avaa sitten arduinon sarjaliikenneterminaali, johon arduino tulostaa inputilla lukemansa jännitteen arvon. Arvojen pitäisi vaihdella, kun vääntelet potentiometria.

![Potentiometri](http://farm3.staticflickr.com/2947/15311199937_b5979711fb_b.jpg)

![Uno_pot_diagram](http://farm6.staticflickr.com/5608/15311308447_bc5c5a8b4a_b.jpg)

Jos käytät Arduino Nano boardia, kytke potentiometri vastaavalla tavalla. Alkuperäisen Arduino Nanon pinnijärjestys saattaa poiketa muilla tuotemerkeillä valmistettujen vastaavien boardien pinnien järjestyksestä.

![Nano_Potentiometri](http://farm4.staticflickr.com/3943/15506246652_9456da2604_b.jpg)

// Aluksi koodiin kirjoitetaan alustus, jossa määritellään mm. input/output pinnit ja nimetään muuttujat

    int analoginput = A0; // Potentiometrin keskimmäinen jalka kytketään pinniin a0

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

    arvo = analogRead(analoginput);

    // Tulostetaan saalis sarjaporttiin:

    Serial.print("Jännite = " );

    Serial.println(arvo); // "Serial.println" komento vaihtaa riviä tulostuksen jälkeen

    // pieni tauko:

    delay(100);

    }   

### Digitaaliset inputit

Digitaalista inputtia käytetään silloin kun halutaan tietää vain tuleeko pinniin jännitettä vai ei. Esimerkkinä tästä voisi olla liikesensori. Kun liikesensori tunnistaa jonkun liikkuvan, se antaa signaalin siihen yhdistettyyn digitaaliseen input pinniin. Lisäksi digitaalisella inputilla voidaan lukea tarkasti pulssin pituus tai taajuus. 

Voimme kokeilla digitaalista inputtia potentiometrin avulla. Muokkaa edellistä koodia seuraavasti.

1. Lisää ohjelman alkuun: **int digitalinput = 4; ja int digiarvo = 0;**

2. Lisää setup-osioon **pinMode(digitalinput,INPUT);**

3. Lisää loop-osioon koodin arvo = analogRead(analoginput); jälkeen

   **digiarvo = digitalRead(digitalinput);**

4. Lisää vastaavat tulostuskomennot digiarvolle kuin arvolla on jo koodissa.

5. Pidennä taukoa loop-osion lopussa.

Nyt voit sarjaportista katsoa missä vaiheessa jännitteen muuttumista digitaalinen input kytkeytyy päälle. Analogiset arvot vaihtelevat välillä 0 - 1023, koska nämä luvut voi esittää muunninpiirin kymmenellä bitillä. Miten muunnamme nämä arvot jännitteeksi? Tiedämme että jännite vaihtelee välillä 0v-5v. Seuraava koodi skaalaa analogisen arvon tälle välille:

**float voltit = arvo * (5.0 / 1024.0);** 

Tarvitaan float tyyppinen muuttuja, joka pystyy tallentamaan desimaalilukuja. Lisää tämä rivi ja tulostuskomento voltit-muuttujalle. Huomaa että muuttujia pystyy luomaan missä tahansa kohdin koodia, mutta nämän ovat vain sen ohjelman osan käytettävissä missä ne luodaan.
