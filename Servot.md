### Tavanomaiset servot

Servo on eräälainen vaihteistolla varustettu sähkömoottori, joka tietää oman asentonsa. Servoa voidaan siis ohjata tarkasti johonkin tiettyyn asentoon jossa se pyrkii pysymään. Servojen käyttöä varten on arduino-ohjelmassa valmis servo-kirjasto. Servo tietää mihin asentoon sen pitää mennä, kun sen ohjauspinniin syötetään pulssi. Kun pulssi on 75 mikrosekuntia, servo kääntyy toiseen äärilaitaan. Toiseen äärilaitaan servo kääntyy tyypillisesti 225 mikrosekunnin pulssilla. Arduinon kirjasto hoitaa nämä pulssitukset automaattisesti ohjelman taustalla. Sillä voidaan ohjata 12 servoa yhtäaikaisesti. Arduino Mega kehitysalustaa ja PWM pulssitusta käytettäessä voidaan ohjata jopa 48 servoa yhtä aikaa.

![Micro_servo](https://learn.adafruit.com/system/assets/assets/000/009/657/medium800/beaglebone_micro_servo.jpg?1396894817)

Tavanomaisen servon liike vaihtelee yleensä 0 ja 180 asteen välillä. Ohjelmakoodissa arvo 0 saa servon liikkumaan toiseen ääriasentoon, arvo 90 keskelle ja arvo 180 toiseen ääriasentoon. Erityisesti mikroservoissa liike saattaa kuitenkin olla pienempi. Käyttäessäsi mikroservoa aseta tämän vuoksi aluksi servon toisen ääripään maksimiarvo pienemmäksi kuin 180 (esim. 165). Tällöin myös servon keskiasennon arvo on pienempi kuin 90.

### Servon kytkeminen Arduinoon

Servo kytketään siten että :

1. ruskeaan tai mustaan reunassa olevaan johtimeen kytketään maa/GND

2. punaiseen johtimeen kytketään 5v-virta

3. reunassa tai keskellä olevaan valkoiseen, keltaiseen tai oranssiin johtimeen kytketään arduinon output pinni, jolla servoa ohjataan

Pienet servot voi testikäytössä liittää suoraan Arduinon +5 Volttiin.

![Servo-conn](http://farm8.staticflickr.com/7572/15728480062_045e8d31a1_b.jpg)

Isommalle servolle tai useammalle pikkuservolle kannataa kytkeä oma virtalähde, koska ne vievät virtaa enemmän kuin Arduino pystyy antamaan. Silloin Arduinon ja servon virtalähteen maat on kytkettävä yhteen.

![Servo_battery](http://farm4.staticflickr.com/3955/15107041024_ae527d392d_b.jpg)

Seuraava koodi heiluttelee yhtä servoa asennosta toiseen. Arvot on tässä koodissa asetettu pienille servoille sopiviksi:

    #include <Servo.h>

    Servo ekaServo; // luodaan servo-objekti nimeltä ekaServo

    void setup()

    {

    ekaServo.attach(9); //käynnistää ekaServo nimisen servo-objektin pinnissä 9

    ekaServo.write(77); // asettaa servon keskelle, 90 asteen kulmaan

    delay(1000); // servolle pitää antaa aikaa liikkua

    }

    void loop()

    {

    ekaServo.write(0); // käskee servon toiseen äärilaitaan, 0-asteen kulmaan

    delay(1000);

    ekaServo.write(161); // käskee servon vastakkaiseen äärilaitaan, 180 asteen kulmaan

    delay(1000);

    ekaServo.write(77); // takaisin keskelle ja odotellaan 5 sekuntia

    delay(5000);

    }

### Ympäri pyörivät servot

On olemassa myös 360 astetta kääntyviä eli ympäri pyöriviä (continuous rotation) servoja. Tällaisia servoja käytetään esim. robottiauton moottoreina tai muissa jatkuvaa pyörimisliikettä hyödyntävissä sovelluksissa. Esim. Parallax valmistaa tällaisia servoja http://www.parallax.com/sites/default/files/downloads/900-00008-Continuous-Rotation-Servo-Documentation-v2.2.pdf. Myös tavallisesta servosta voi tehdä ympäri pyörivän. Netin keskustelufoorumeilta löytyy ohjeita tähän: esimerkkinä http://www.ruuvipenkki.fi/foorumi/viewtopic.php?f=15&t=66

Ympäri pyörivän servon kytkeminen arduinoon tapahtuu samalla tavalla kuin tavanomaisen servon kytkentä. Pyörimissuunnan vaihto tapahtuu koodin avulla. Nyt on vain etsittävä koodin parametrejä vaihtamalla ja/tai potentiometristä säätämällä servon nollakohta, jossa servo pysyy paikallaan. Käskyllä ekaServo.write(90) eli käskyn parametrilla 90 servon pitäisi pysyä paikallaan. Nollakohdan ylittävä tai alittava arvo saa servon pyörimään jompaan kumpaan suuntaan. Servomoottorin huonona puolena on, että se tarvitsee jatkuvan ohjausvirran.

![Servo-battery](http://farm4.staticflickr.com/3955/15107041024_ae527d392d_b.jpg)

### Tehtävä 1: 

Kokeile oheista koodia: tämän koodin avulla servon pitäisi pysyä kahdeksan sekuntia paikallaan ja pyörähtää sitten yhden sekunnin ajan toiseen suuntaan. Sen jälkeen servon tulisi taas pysyä kahdeksan sekuntia paikallaan ja sitten pyöriä yhden sekunnin ajan vastakkaiseen suuntaan. Jos servo on jatkuvassa pienessä liikkeessä myös oletetun tauon aikana, käännä varovasti pienen ruuvitaltan kärjellä servon sisällä olevaa trimmeriä jompaan kumpaan suuntaan. Säädä trimmeri sellaiseen asentoon, että servo pysyy paikallaan ohjelman mukaisesti.

<pre>
#include&nbsp;&lt;<span style="color: #CC6600;">Servo</span>.h&gt;

<span style="color: #CC6600;">Servo</span> ekaServo; <span style="color: #7E7E7E;">// luodaan servo-objekti nimelt&#228; ekaServo</span>

<span style="color: #CC6600;">void</span> <span style="color: #CC6600;"><b>setup</b></span>()

{

ekaServo.<span style="color: #CC6600;">attach</span>(9); <span style="color: #7E7E7E;">//k&#228;ynnist&#228;&#228; ekaServo nimisen servo-objektin pinniss&#228; 9</span>

}

<span style="color: #CC6600;">void</span> <span style="color: #CC6600;"><b>loop</b></span>()

{

ekaServo.<span style="color: #CC6600;">write</span>(90); <span style="color: #7E7E7E;">// k&#228;skee servon pysy&#228; paikallaan</span>

<span style="color: #CC6600;">delay</span>(8000);

ekaServo.<span style="color: #CC6600;">write</span>(80); <span style="color: #7E7E7E;">// k&#228;skee servon py&#246;ri&#228; toiseen suuntaan</span>

<span style="color: #CC6600;">delay</span>(1000);

ekaServo.<span style="color: #CC6600;">write</span>(90); <span style="color: #7E7E7E;">// k&#228;skee servon pysy&#228; paikallaan </span>

<span style="color: #CC6600;">delay</span>(8000);

ekaServo.<span style="color: #CC6600;">write</span>(100); <span style="color: #7E7E7E;">// k&#228;skee servon py&#246;ri&#228; vastakkaiseen suuntaan </span>

<span style="color: #CC6600;">delay</span>(1000);

}

</pre>

### Tehtävä 2:

Yritä luoda kytkentä, jossa ultraäänianturi toimii etäisyysmittarina, ja saa ympäri pyörivän servon pyörimissuunnan muuttumaan tietyllä etäisyydellä. Kokeile tätä ensin yhdellä servolla ja sitten kahdella servolla. Kun saat tehtävän ratkaistua, mieti kuinka tehtävää voisi soveltaa itse liikkuvaan robottiautoon, joka osaa väistää esteitä.
