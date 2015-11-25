Dallas lämpötila-anturi on edullinen sensori, jossa on VCC, GND sekä signaalijohdin. Dallas lämpötila-anturi antaa lukeman suoraa Celsius asteina (toiminta-alue n.-45 - +125 C astetta).

![Dallas temperature sensor](http://cdn.instructables.com/FZC/RZ8F/GTUY9ZY1/FZCRZ8FGTUY9ZY1.MEDIUM.jpg)

Kuva: http://www.instructables.com/id/Temperature-with-DS18B20/

Ohjeita ja testikykentöjä Arduinolle löytyy runsaasti, mm. osoitteista:

http://web.djodjo.org/article/articles/electrical/arduino/general/ds18b20

tai

http://www.hacktronics.com/Tutorials/arduino-1-wire-tutorial.html

Vaihtoehtoinen kytkentäesimerkki (parasite connection) löytyy täältä: 

http://www.hobbytronics.co.uk/ds18b20-arduino

Kokeile tätä koodia:


    //  This Arduino sketch reads DS18B20 "1-Wire" digital
    //  temperature sensors.
    // This code has been “hacked”, using the original code of Mark McComb …
    //Copyright (c) 2010 Mark McComb, hacktronics LLC
    //  License: http://www.opensource.org/licenses/mit-license.php (Go crazy)
    //  Tutorial:
    //  http://www.hacktronics.com/Tutorials/arduino-1-wire-tutorial.html

    #include <OneWire.h>
    #include <DallasTemperature.h>

    // Data wire is plugged into pin 3 on the Arduino
    #define ONE_WIRE_BUS 2

    // Setup a oneWire instance to communicate with any OneWire devices
    OneWire oneWire(ONE_WIRE_BUS);

    // Pass our oneWire reference to Dallas Temperature. 
    DallasTemperature sensors(&oneWire);

    // Assign the addresses of your 1-Wire temp sensors.
    // See the tutorial on how to obtain these addresses:
    // http://www.hacktronics.com/Tutorials/arduino-1-wire-address-finder.html

    void setup(void)
    {
    // start serial port
    Serial.begin(9600);
    // Start up the library
    sensors.begin();
 
    }

    void loop(void)
    {

    float tempC = sensors.getTempCByIndex(0);
    delay(2000);
    Serial.print("Getting temperatures...");
    sensors.requestTemperatures();
    Serial.print(">");
    Serial.print(tempC); 
    Serial.println("<");
    delay(1);
  
    }