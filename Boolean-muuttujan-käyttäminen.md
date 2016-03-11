### Esimerkkikoodi

    #include <Servo.h>
    int analoginput = A2;     // the number of the analog LDR pin
    int lediPin =  13;      // the number of the LED pin
    int LDRarvo = 0; 
    boolean lediTila = false;  
    boolean servoTila = false;  

    Servo ekaServo; // luodaan servo-objekti nimeltä ekaServo

    void setup()
    { 
    ekaServo.attach(9); //käynnistää ekaServo nimisen servo-objektin pinnissä 9
    ekaServo.write(90); // asettaa servon pysymään paikallaan
    delay(1000); // servolle pitää antaa aikaa liikkua
  
    pinMode(lediPin, OUTPUT);
    Serial.begin(9600);  // Komento avaa sarjaliikenteen tietokoneelle nopeudella 9600 bps
    } 
    void loop()
    {
   
    LDRarvo = analogRead(analoginput); // Luetaan jännite analogisesta inputista:
    delay(50); //
 
    Serial.print("LDRarvo = " ); // Tulostetaan saalis sarjaporttiin
    Serial.println(LDRarvo); // "Serial.println" komento vaihtaa riviä tulostuksen jälkeen
    delay(100); // pieni tauko
  
    if(LDRarvo <= 500 && lediTila == false &&  servoTila == false)   //tähän if lauseeseen mennään vain jos LDRarvo
    // <= 500 ja ledi on sammuksissa
    {
    digitalWrite(lediPin, HIGH); // turn LED on:
    ekaServo.write(70); // käskee servon kääntyä
    delay(1000);
    ekaServo.write(90); // käskee servon pysähtyä ja jäädä paikoilleen
    delay(1000);
    lediTila = true;
    servoTila = true;
 
    } 
    if (LDRarvo > 500 && lediTila == true && servoTila == true)  // tähän if lauseeseen mennään vain jos kytkin on pois
    // ja ledi on päällä
    {
    digitalWrite(lediPin, LOW);  // turn LED off:
    ekaServo.write(110); // käskee servon kääntyä
    delay(1000);
    ekaServo.write(90); // käskee servon pysähtyä ja jäädä paikoilleen
    delay(1000);
   
    lediTila = false;
    servoTila = false; 
    }
    }
