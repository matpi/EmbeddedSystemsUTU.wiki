![7 segmentin näyttö](https://farm2.staticflickr.com/1498/24820009163_b215475c57_m.jpg)

Seitsemän segmentin näytöt (seven-segment display, SSD), ovat elektronisia näyttökomponentteja,jotka soveltuvat erityisesti numeronäytöiksi. Niitä käytetään digitaalisissa kelloissa, mittareissa, laskimissa ja muissa numeroarvojen ilmaisemista vaativissa käyttökohteissa. Seitsemän segmentin näytöt voivat perustua ledeihin, tai ne voivat olla nestekidenäyttöjä (liquid crystal display, LCD). Myös muunlaisia valoa tuottavia teknologioita käytetään ilmaisemaan segmenttejä.

Yksittäisessä ledeihin perustuvassa 7 segmentin näytössä ledien katodit (yhteiskatodikytkentä) tai anodit (yhteisanodikykentä) ovat kytkettynä yhteen. Yksittäisen näytön ohjaamiseen tarvitaan siis 7 mikrokontrollerin output pinniä. Lisäksi mahdollinen desimaalipiste vaatii oman ohjauspinnin. Ohjauspiiriä (esim. MAX 7221) käytettäessä tarvittavien ohjauspinnien määrä voidaan rajoittaa kolmeen. Tällaisten ohjainpiirien avulla voidaan ohjata useita näyttöjä samanaikaisesti kolmella output pinnillä. Näytön segmentit on nimetty seuraavalla tavalla:
![7-segmentin näytön segmentit](https://upload.wikimedia.org/wikipedia/commons/thumb/0/02/7_segment_display_labeled.svg/330px-7_segment_display_labeled.svg.png)

    Digit
                  a   b   c   d   e   f   g
    0 0×3F 0×7E  on  on  on  on  on  on  off 
    1 0×06 0×30  off on  on  off off off off 
    2 0×5B 0×6D  on  on  off on  on  off on 
    3 0×4F 0×79  on  on  on  on  off off on 
    4 0×66 0×33  off on  on  off off on  on 
    5 0×6D 0×5B  on  off on  on  off on  on 
    6 0×7D 0×5F  on  off on  on  on  on  on 
    7 0×07 0×70  on  on  on  off off off off 
    8 0×7F 0×7F  on  on  on  on  on  on  on 
    9 0×6F 0×7B  on  on  on  on  off on  on 
    A 0×77 0×77  on  on  on  off on  on  on 
    b 0×7C 0×1F  off off on  on  on  on  on 
    C 0×39 0×4E  on  off off on  on  on off 
    d 0×5E 0×3D  off on  on  on  on  off on 
    E 0×79 0×4F  on  off off on  on  on  on 
    F 0×71 0×47  on  off off off on  on  on 


Max7221 piirin datasheet: http://pdf1.alldatasheet.com/datasheet-pdf/view/73758/MAXIM/MAX7221.html

Arduino sivuston ohjeet Max221 piirin liittämiseksi näyttösegmentteihin ja Arduinolle:
http://playground.arduino.cc/Main/LEDMatrix

Kytkentäkaaviot löytyvät täältä:
http://playground.arduino.cc/Main/MAX72XXHardware

Hyvä sivusto: http://duino4projects.com/a-arduino-library-for-the-max7221-and-max7219/

![Seven segment screen](http://farm2.staticflickr.com/1607/24774754964_0048e420ed_b.jpg)

Testikoodi:

    //We always have to include the library
    #include "LedControl.h"

    /*
    Now we need a LedControl to work with.
    ***** These pin numbers will probably not work with your hardware *****
    pin 12 is connected to the DataIn 
    pin 11 is connected to the CLK 
    pin 10 is connected to LOAD 
    We have only a single MAX72XX.
    */
    LedControl lc=LedControl(12,11,10,1);

    /* we always wait a bit (now 1000 milliseconds between updates of the display */
    unsigned long delaytime=1000;

    void setup() {
    /*
    The MAX72XX is in power-saving mode on startup,
    we have to do a wakeup call
    */
    lc.shutdown(0,false);
    /* Set the brightness to a medium values */
    lc.setIntensity(0,8);
    /* and clear the display */
    lc.clearDisplay(0);
    }


    /*
    This method will display the characters for the
    word "Arduino" one after the other on digit 0. 
    */
    void writeArduinoOn7Segment() {
    lc.setChar(0,0,'a',false);
    delay(delaytime);
    lc.setRow(0,0,0x05);
    delay(delaytime);
    lc.setChar(0,0,'d',false);
    delay(delaytime);
    lc.setRow(0,0,0x1c);
    delay(delaytime);
    lc.setRow(0,0,B00010000);
    delay(delaytime);
    lc.setRow(0,0,0x15);
    delay(delaytime);
    lc.setRow(0,0,0x1D);
    delay(delaytime);
    lc.clearDisplay(0);
    delay(delaytime);
    } 

    /*
    This method will scroll all the hexa-decimal
    numbers and letters on the display. You will need at least
    four 7-Segment digits. otherwise it won't really look that good.
    */
    void scrollDigits() {
    for(int i=0;i<13;i++) {
    lc.setDigit(0,3,i,false);
    lc.setDigit(0,2,i+1,false);
    lc.setDigit(0,1,i+2,false);
    lc.setDigit(0,0,i+3,false);
    delay(delaytime);
    }
    lc.clearDisplay(0);
    delay(delaytime);
    }

    void loop() { 
    writeArduinoOn7Segment();
    scrollDigits();
    }

