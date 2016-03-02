### LCD-näyttö I2C rajapinnalla

LCD näyttöön voidaan kytkeä I/O-expander moduuli, jolloin sen käyttö on yksinkertaisempaa ja vie vähemmän pinnejä mikrokontrollerista. Lisäksi moduuliin on  integroitu taustavalon virransyöttö ja kontrastinsäätö. Moduuli tottelee I2C-protokollaa. I2C-väylässä on kaksi johdinta( kello ja datalinja) ja laitteet viestivät vetämällä vuorotellen jännitteen alas datalinjassa kellopulssin tahdissa. I2C-väylään voidaan liittää useita laitteita koska jokaista laitetta kutsutaan omalla osoitteella.

![i2C_expander](http://farm8.staticflickr.com/7512/16080252319_efdddd1d25_b.jpg)

Eri valmistajilla on erilaisia ja eri kokoisia näyttöjä. Yllä olevassa kuvassa on YwRobot merkkinen I/O-expander moduulilla varustettu näyttö kuvattuna näytön kääntöpuolelta. Alla olevassa kuvassa on sama sinisellä taustavalolla varustettu 16 merkin 2 rivinen näyttö edestä kuvattuna.

![lcd-screen-blue](http://farm9.staticflickr.com/8635/16240485456_8e26094e71_b.jpg)

I2C-väylissä pitää olla AINA ylösvetovastukset, eli ne kytketään esim 4,7k vastuksilla käyttöjänniteeseen.  Alasvetovastukset on joillain elektroniikkavalmistajilla integroitu suoraan näytön tai I/O-expanderin piirilevyyn, jolloin niitä ei tarvitse lisätä kytkentään.

Näytön kytkeminen Arduinoon:

1.Kytke GND ja 5v jännite.

2.Kytke moduulien datapinnit (SDA) ja kellopinnit (SCL) yhteen kuvan mukaisesti.

3.Kytke kummastakin linjasta 4,7k vastukset 5v jännitteeseen. (Koululta löytyvissä näytöissä ei tarvita)

![LCDi2c](http://farm3.staticflickr.com/2874/10265116535_b59d85a5bd_o.png)

Kun kytkennät on tehty, on aika kokeilla näytön käyttöä. LCD näytön protokolla olisi työläs koodata itse, mutta arduinolle on olemassa valmiita **kirjastoja** (_library_), jotka tekevät vaikeasta helppoa. Arduino ohjelman mukana tulee monia kirjastoja, mutta I2C moduulin kautta LCD-näytön ohjaaminen vaatii ulkopuolisen kirjaston asentamista. Eri elektroniikkavalmistajilla I/O-expander moduuli on saatettu kytkeä eri tavoin LCD moduuliin. Sen vuoksi on tärkeää, että laitteelle löytyy sopiva kirjasto. Valmistajan nimellä voi Googlettaa laitteeseen sopivaa kirjastoa. Koulun näyttöihin kirjasto löytyy täältä: http://arduino-info.wikispaces.com/LCD-Blue-I2C

Kirjasto asennetaan seuraavasti: 

1.Pura kansio joka sisältää kirjaston arduinon ohjelmakansiossa olevaan "libraries"- kansioon. 

2.Kun nyt käynnistät arduino-ohjelman uudestaan, kirjasto on asennettuna. 

3.Kokeile näytön toimintaaseuraavan esimerkkikoodin avulla:



***

    #include <Wire.h> // Tämä tuo I2C-kirjaston käyttöön.

    #include <LiquidCrystal_I2C.h> // Ja tämä LCD-kirjaston.
    
    #define BACKLIGHT_PIN 13 // tässä määritellään taustavalopinni
   
    LiquidCrystal_I2C lcd(0x27, 2, 1, 0, 4, 5, 6, 7, 3, POSITIVE);  // Asettaa LCD näytön osoitteen 
    
    void setup()
    
    {  
   
    pinMode ( BACKLIGHT_PIN, OUTPUT ); // asettaa taustavalopinnin OUTPUTiksi

    digitalWrite ( BACKLIGHT_PIN, HIGH ); // sytyttää taustavalon
  
    lcd.begin(16,2);               // alustaa lcd-näytön

    }
   
    void loop()
    
    {

    lcd.print("Hello, world!");

    delay(2000);

    lcd.clear();    // tyhjentää näytön
       
    lcd.print(" Hello, Rauma!");
    
    delay(1000);
    
    lcd.setCursor(0,1);         // vaihtaa riviä

    lcd.print(" Hello, Pori!");      

    delay(1000);
    
    lcd.clear();

    }




Jokaiseen kirjastoon on liitetty vähintään yksi esimerkki ohjelma. Ne löytyvät polusta "File->Examples->kirjaston nimi". Lataa "Hello World" esimerkki arduinoon. Kokeile muuttaa teksti mieleiseksi. 




    #include <Wire.h> // Tämä tuo I2C-kirjaston käyttöön.

    #include <LiquidCrystal_I2C.h> // Ja tämä LCD-kirjaston.

    #define BACKLIGHT_PIN 13 // tässä määritellään taustavalopinni

    LiquidCrystal_I2C lcd(0x27, 2, 1, 0, 4, 5, 6, 7, 3, POSITIVE);  // Asettaa LCD näytön osoitteen 

    int echoPin = 11; // Määritellään, mihin Arduino pinniin echoPin yhdistetään

    int trigPin = 12; // Määritellään, mihin Arduino pinniin trigPin yhdistetään

    long kesto = 0; // Määritellään long-tyyppinen muuttuja nimeltä kesto

    long matka = 0; // Määritellään long-tyyppinen muuttuja nimeltä matka

    void setup()

    {  

    pinMode ( BACKLIGHT_PIN, OUTPUT ); // asettaa taustavalopinnin OUTPUTiksi

    digitalWrite ( BACKLIGHT_PIN, HIGH ); // sytyttää taustavalon

    lcd.begin(16,2);               // alustaa lcd-näytön

    Serial.begin (9600); // Avataan sarjaliikenne tietokoneelle nopeudella 9600 bps

    pinMode(trigPin, OUTPUT); // Määritellään trigPin outputiksi

    pinMode(echoPin, INPUT); // Määritellään echoPin inputiksi

    }
 
    void loop()

    {

    ultra(); // Määritellään ultra -niminen fuktio

    if (matka <30)

    {

    stop(); // Määritellään stop muuttuja

    }

    else 

    lcd.print("matka=");

    lcd.setCursor(0,1);         // vaihtaa riviä

    lcd.print(matka);

    delay(2000);

    lcd.clear();    // tyhjentää näytön

    }

    void ultra()  // Kutsutaan ultra 

    {

    digitalWrite(trigPin, HIGH);

    delayMicroseconds(10);

    digitalWrite(trigPin, LOW);

    kesto = pulseIn(echoPin, HIGH);

    matka = kesto/58.2; // Muuttujan matka arvo muutetaan senttimetreiksi ko. kaavalla

    return;

    }

    void stop()

    {

    lcd.clear();    // tyhjentää näytön

    lcd.print("seis");

    delay(1000);

    lcd.clear();    // tyhjentää näytön

    return;

    }


### KEHITTYNYT KOODIVERSIO

    #include <Wire.h> // Tämä tuo I2C-kirjaston käyttöön.

    #include <LiquidCrystal_I2C.h> // Ja tämä LCD-kirjaston.

    #define BACKLIGHT_PIN 13 // Määritellään taustavalopinni

    #define SUMMERI_PIN 8  // Määritellään summerille pinni

    LiquidCrystal_I2C lcd(0x27, 2, 1, 0, 4, 5, 6, 7, 3, POSITIVE);  // Asettaa LCD näytön osoitteen

    int echoPin = 11; // Määritellään, mihin Arduino pinniin echoPin yhdistetään

    int trigPin = 12; // Määritellään, mihin Arduino pinniin trigPin yhdistetään

    long kesto = 0; // Määritellään long-tyyppinen muuttuja nimeltä kesto

    long matka = 0; // Määritellään long-tyyppinen muuttuja nimeltä matka

    void setup()

    {  

    pinMode ( BACKLIGHT_PIN, OUTPUT ); // Asettaa taustavalopinnin OUTPUTiksi

    digitalWrite ( BACKLIGHT_PIN, HIGH ); // Sytyttää taustavalon

    lcd.begin(16,2); // Alustaa lcd-näytön

    Serial.begin (9600); // Avataan sarjaliikenne tietokoneelle nopeudella 9600 bps

    pinMode(trigPin, OUTPUT); // Määritellään trigPin outputiksi

    pinMode(echoPin, INPUT); // Määritellään echoPin inputiksi

    pinMode(13, OUTPUT); // Määrittää LEDin outputiksi

    pinMode(SUMMERI_PIN, OUTPUT); 

    }

    void loop()

    {

    if (matka < 30) // Jos matka alle 30 cm...

    {

    digitalWrite(SUMMERI_PIN, HIGH);   // LED syttyy
   
    lcd.print("STOP"); // LCD Näytöllä lukee STOP

    delay(1000); // Sekuntin viive

    lcd.clear(); // Näyttö nollautuu

    }

    else // Muuten...

    {

    digitalWrite(SUMMERI_PIN, LOW);    // LED ei ole päällä
   
    lcd.print("MATKA (CM)"); // Näytöllä lukee MATKA (CM)

    lcd.setCursor(0,1);     // Vaihtaa riviä

    lcd.print(matka); // Toisella rivillä lukee etäisyys

    delay(1000); // Sekuntin viive

    lcd.clear(); // Näyttö nollautuu

    }

    ultra(); //Määritellään ultra -niminen fuktio
  
    delay(50);

    }

    void ultra()  // Kutsutaan ultra funktio

    {

    digitalWrite(trigPin, HIGH);

    delayMicroseconds(10);

    digitalWrite(trigPin, LOW);

    kesto = pulseIn(echoPin, HIGH);

    matka = kesto/58.2; // Muuttujan matka arvo muutetaan senttimetreiksi ko. kaavalla

    return;

    }




### NOKIA 3310/5110 näyttö, SPI-väylällä

![Nokia](http://farm9.staticflickr.com/8673/16153082599_2f258a460e_b.jpg)

Nokian eräs yleinen näyttömalli on erittäin suosittu harrastajien parissa. Se maksaa halvimmillaan pari euroa ja siihen on olemassa hyvät teksti ja grafiikkakirjastot. Kytke alla olevan kuvan mukaisesti. Muista liittää Nokia näytön VCC Arduinon 3,3 V jännitteeseen. Valitse kytkimellä Arduino Nanolle 3,3 V jännitealue, tai käytä esim. Unossa jännitteen tason muunninta (Voltage level converter):

![Nokia LCD](http://farm6.staticflickr.com/5505/10389025073_1ebb7661f6_b.jpg)

Kun kytkennät on tehty, on aika kokeilla näytön käyttöä. Tämänkin LCD näytön protokolla olisi työläs koodata itse, mutta arduinolle on olemassa valmiita **kirjastoja** (_library_), jotka tekevät vaikeasta helppoa. Arduino ohjelman mukana tulee monia kirjastoja, mutta Nokian näytön  ohjaaminen vaatii kahden eri ulkopuolisen kirjaston asentamista.

Kirjasto asennetaan seuraavasti: 

1. Pura kansiot jotka sisältävät kirjastot arduinon ohjelmakansiossa olevaan "libraries"- kansioon. 

2. Leikaa ja siirrä "robot control" kirjasto pois "libraries"-kansiosta koska se sisältää uusien kirjastojen kanssa ristiriitaisia tiedostoja.

3. Kun nyt käynnistät arduino-ohjelman uudestaan, kirjastot ovat asennettuna. 

4. Kokeile kirjastoa. Jokaiseen kirjastoon on liitetty vähintään yksi esimerkki ohjelma. Ne löytyvät polusta "File->Examples->kirjaston nimi". Lataa esimerkki arduinoon.  Alla oleva kommentoitu koodi selittää miten kirjastoa käytetään. Siinä tulostetaan pelkkää tekstiä:



***

    #include <Adafruit_GFX.h> //näillä komennoilla lisätään kirjastot.

    #include <Adafruit_PCD8544.h>

    Adafruit_PCD8544 display = Adafruit_PCD8544(7, 6, 5, 4, 3);  // määritellään pinnit joita käytetään.

    void setup() 

    {

    display.begin();  // aloittaa kirjaston käytön.

    display.setContrast(50); // tällä arvolla voi säätää kontrastia.

    display.display(); // päivittää näytön.

    delay(2000);

    display.clearDisplay();  // tyhjentää näytön.

    display.setTextSize(1); // fontin koko.

    display.setTextColor(BLACK); //tekstin väri.

    display.setCursor(0,0);  // mistä kirjoitus alkaa

    display.println("Hello, world!"); // tähän tulee jokin muuttuja tai teksti mikä tulostetaan.

    display.display();  //päivittää näytön.
   
    delay(2000);

    display.clearDisplay();

    }

    void loop() 

    {

    //Tässä kirjoitetaan vuorotellen kaksi ystävyyden tekstiä...

    display.clearDisplay();

    display.setCursor(0,0);

    display.println("Hello, Rauma!");

    display.display();

    delay(1000);

    display.clearDisplay();

    display.setCursor(0,0);

    display.println("Hello, Pori!");

    display.display();

    delay(1000);

    }


   