### Tavanomaiset servot

Servo on eräälainen vaihteistolla varustettu sähkömoottori, joka tietää oman asentonsa. Servoa voidaan siis ohjata tarkasti johonkin tiettyyn asentoon jossa se pyrkii pysymään. Servojen käyttöä varten on arduino-ohjelmassa valmis servo-kirjasto. Servo tietää mihin asentoon sen pitää mennä, kun sen ohjauspinniin syötetään pulssi. Kun pulssi on 75 mikrosekuntia, servo kääntyy toiseen äärilaitaan. Toiseen äärilaitaan servo kääntyy tyypillisesti 225 mikrosekunnin pulssilla. Arduinon kirjasto hoitaa nämä pulssitukset automaattisesti ohjelman taustalla. Sillä voidaan ohjata 12 servoa yhtäaikaisesti.

![Micro_servo](https://learn.adafruit.com/system/assets/assets/000/009/657/medium800/beaglebone_micro_servo.jpg?1396894817)

### Servon kytkeminen Arduinoon

Servo kytketään siten että:

1. ruskeaan tai mustaan reunassa olevaan johtimeen kytketään maa/GND

2. punaiseen keskellä olevaan johtimeen kytketään 5v-virta

3. reunassa olevaan valkoiseen tai keltaiseen johtimeen kytketään arduinon pinni jolla servoa ohjataan

Servolle kannataa kytkeä oma virtalähde, koska se vie paljon virtaa. Se tarvitsee virtaa enemmän kuin arduino pystyy antamaan. Silloin arduinon ja servon virtalähteen maat on kytkettävä yhteen.

![Servoconnection](http://farm3.staticflickr.com/2949/15320711629_2823cf35b8_b.jpg)

Seuraava koodi heiluttelee yhtä servoa asennosta toiseen:

    #include <Servo.h>

    Servo ekaServo; // luodaan servo-objekti nimeltä ekaservo

    void setup()

    {

    ekaServo.attach(9); //käynnistää ekaservo nimisen servo-objektin pinnissä 9

    ekaServo.write(90); // asettaa servon keskelle, 90 asteen kulmaan

    delay(1000); // servolle pitää antaa aikaa liikkua

    }

    void loop()

    {

    ekaServo.write(0); // käskee servon toiseen äärilaitaan, 0-asteen kulmaan

    delay(1000);

    ekaServo.write(180); // käskee servon vastakkaiseen äärilaitaan, 180 asteen kulmaan

    delay(1000);

    ekaServo.write(90); // takaisin keskelle ja odotellaan 5 sekuntia

    delay(5000);

    }

### Ympäri pyörivät servot

On olemassa myös 360 astetta kääntyviä eli ympäri pyöriviä (continuous rotation) servoja. Tällaisia servoja käytetään esim. robottiauton moottoreina tai muissa jatkuvaa pyörimisliikettä hyödyntävissä sovelluksissa. Esim. Parallax valmistaa tällaisia servoja http://www.parallax.com/sites/default/files/downloads/900-00008-Continuous-Rotation-Servo-Documentation-v2.2.pdf. Myös tavallisesta servosta voi tehdä ympäri pyörivän. Netin keskustelufoorumeilta löytyy ohjeita tähän: esimerkkinä http://www.ruuvipenkki.fi/foorumi/viewtopic.php?f=15&t=66

Ympäri pyörivän servon kytkeminen arduinoon tapahtuu samalla tavalla kuin tavanomaisen servon kytkentä. Pyörimissuunnan vaihto tapahtuu koodin avulla. Nyt on vain etsittävä pulssileveyttä vaihtamalla ja/tai potentiometristä säätämällä servon nollakohta, jossa servo pysyy paikallaan. Nollakohdan ylittävä tai alittava pulssileveys saa servon pyörimään jompaan kumpaan suuntaan. Servomoottorin huonona puolena on, että se tarvitsee jatkuvan ohjausvirran.

