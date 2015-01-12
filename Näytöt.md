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


Jokaiseen kirjastoon on liitetty vähintään yksi esimerkki ohjelma. Ne löytyvät polusta "File->Examples->kirjaston nimi". Lataa "Hello World" esimerkki arduinoon. Kokeile muuttaa teksti mieleiseksi. Alla oleva kommentoitu koodi selittää miten kirjastoa käytetään.
