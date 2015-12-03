Digispark on pieni mikrokontrollerialusta, joka on ohjelmoitavissa Arduino ohjelmointiympäristössä. Alkuperäiseen Digispark alustaan on integroitu normaali USB liitin, joten ohjelmointikaapelia ei tarvita. Digisparkista on kuitenkin kehitetty kloonimalleja, joissa on mikro USB liitin. 

![Digispark](https://upload.wikimedia.org/wikipedia/commons/thumb/5/58/Digispark.agr.jpg/150px-Digispark.agr.jpg)

https://commons.wikimedia.org/wiki/File:Digispark.agr.jpg

![Micro USB Digispark](http://i.ebayimg.com/images/g/UbEAAOSwd4tUBocK/s-l300.jpg)

http://www.play-zone.ch/en/gy-tiny-85-digispark-clone.html

Digispark www-sivusto: http://digistump.com/

Ohjeet Digisparkin asennukseen ja ohjelmointiin

https://digistump.com/wiki/digispark/tutorials/connecting

### Ötökän kytkentä

![Otokka](http://farm1.staticflickr.com/751/22865108183_69150b3285_b.jpg)

Jännitteenjako Wikipedia: https://fi.wikipedia.org/wiki/J%C3%A4nnitteen-_ja_virranjakos%C3%A4%C3%A4nt%C3%B6

    int analoginput1 = 2; // LDR1 kytketään pinniin 2
    int analoginput2 = 4; // LDR2 kytketään pinniin 4


    int arvo1 = 2; // jännitteen arvo tallentaan arvo1 -nimiseen muuttujaan
    int arvo2 = 4; // jännitteen arvo tallentaan arvo2 -nimiseen muuttujaan
    // the setup routine runs once when you press reset:
    void setup() {                
    // initialize the digital pin as an output.

    Serial.begin(9600);

    pinMode(0, OUTPUT); //MOOTT1 
    pinMode(1, OUTPUT); //MOOTT2
    pinMode(2, INPUT); //LDR1
    pinMode(4, INPUT); //LDR2    
    }

    // the loop routine runs over and over again forever:
    void loop() {


    arvo1 = analogRead(analoginput1);

    arvo2 = analogRead(analoginput2);




    // Tulostetaan saalis sarjaporttiin:

    Serial.print("Jännite1 = " );

    Serial.println(arvo1); // "Serial.println" komento vaihtaa riviä tulostuksen jälkeen

    // pieni tauko:

    delay(100);

    Serial.print("Jännite2 = " );

    Serial.println(arvo2); // "Serial.println" komento vaihtaa riviä tulostuksen jälkeen

    // pieni tauko:

    delay(100);

   }