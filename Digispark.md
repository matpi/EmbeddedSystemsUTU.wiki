Digispark on pieni mikrokontrollerialusta, joka on ohjelmoitavissa Arduino ohjelmointiympäristössä. Alkuperäiseen Digispark alustaan on integroitu normaali USB liitin, joten ohjelmointikaapelia ei tarvita. Digisparkista on kuitenkin kehitetty kloonimalleja, joissa on mikro USB liitin. 

![Digispark](https://upload.wikimedia.org/wikipedia/commons/thumb/5/58/Digispark.agr.jpg/150px-Digispark.agr.jpg)

https://commons.wikimedia.org/wiki/File:Digispark.agr.jpg

![Micro USB Digispark](http://i.ebayimg.com/images/g/UbEAAOSwd4tUBocK/s-l300.jpg)

http://www.play-zone.ch/en/gy-tiny-85-digispark-clone.html

Digispark www-sivusto: http://digistump.com/

Ohjeet Digisparkin asennukseen ja ohjelmointiin

https://digistump.com/wiki/digispark/tutorials/connecting

### Valo-ohjautuvan ötökän kytkentä

![Otokka](http://farm1.staticflickr.com/751/22865108183_69150b3285_b.jpg)

Jännitteenjako Wikipedia: https://fi.wikipedia.org/wiki/J%C3%A4nnitteen-_ja_virranjakos%C3%A4%C3%A4nt%C3%B6

### DigitalWrite käsky Digisparkissa

    void setup() {

    pinMode(0, OUTPUT); // 0 vastaa pinniä P0, 1 vastaa pinniä P1, 2 vastaa pinniä P2, jne.

     // Digisparkissa kaikki pinnit voivat toimia Digitaalisina output-pinneinä. Pinni P5 
     // on High tilassa kuitenkin 3V (ei 5V kuten muissa pinneissä)
     // Digitalisissa output-pinneissä fyysisten pinnien numerot ja digitaalisten 
     // output-pinnien numerot vastaavat toisiaan - toisin kuin analogisissa input pinneissä.

    }

    void loop() {

    digitalWrite(0,HIGH); // asettaa pinnin 0 HIGH tilaan (5 V)
    delay(1000);
    digitalWrite(0,LOW); // asettaa pinnin 0 LOW tilaan (0 V, GND)
    delay(1000);

    }

            Lähde:   https://digistump.com/wiki/digispark/tutorials/basics

### DigitalRead käsky Digisparkissa

    int sensorValue = 0;

    void setup() {

    // Kaikki pinnit voivat toimia digitaalisina input-pinneinä.

    pinMode(0, INPUT); //0 vastaa pinniä P0, 1 vastaa pinniä P1, 2 vastaa pinniä P2, jne. 

    // - toisin kuin analogisissa input-pinneissä, digitaalisten input pinnien ja
    // fyysisten pinnien numerot vastaavat toisiaan.

    }

    void loop() {
    sensorValue = digitalRead(1); // SensorValue arvo on joko HIGH tai LOW
                                  // (tosi tai epätosi / 1 tai 0).

    }

                  Lähde:   https://digistump.com/wiki/digispark/tutorials/basics