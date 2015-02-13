Arduinojen koodaaminen saattaa välillä tuntua työläältä ja monimutkaiselta. Koodaamisen ongelmiin löytyy apua mm. Johtokasasta kurssityöksi materiaalista (Karp & Pellinen 2015) http://arduino.karp.pw/

Seuraavasta kaaviosta saattaisi myös olla apua:

![Code model](http://farm8.staticflickr.com/7288/16515275651_c514b288d5_b.jpg)

Jos tuntuu vaikealta lähteä tekemään suoraan koodia, ohjelman kulku kannattaa muotoilla ensin vuokaavioksi, jossa kuvataan ohjelman eri vaiheet:

![Code model](http://farm8.staticflickr.com/7331/15894431504_efbc7c4db2_b.jpg)

###Tehtävä 1. a) ympyröi setup-osio b)neliöi pääohjelma c) piirrä sydän funktioiden ympärille d) yliviivaa kommentit e) selitä muutamalla sanalla mitä kukin ohjelman osa tarkoittaa f) alleviivaa muuttujat

    #include <LiquidCrystal.h>  // include the library code:

    LiquidCrystal lcd(12, 11, 5, 4, 3, 2);  // initialize the library with the numbers of the interface pins

    int potpin = 0;  // analog pin used to connect the potentiometer

    int val = 0;    // variable to read the value from the analog pin 

    int led = 13;  //variable to store number of pin for led


    void setup() 

    { 

    lcd.begin(16, 2);   // set up the LCD's number of columns and rows: 

    lcd.print("hello, world!");  // Print a message to the LCD.

    pinMode(led, OUTPUT);  // initialize the digital pin as an output.

    }

    void loop()

    {  

    val = analogRead(potpin);  // reads the value of the potentiometer (value between 0 and 1023) 

    doop(); // "visit" the function doop

      if(val < 500) // If value stored in val is smaller than 500 then go to function that flashes led.
      
      { 

      valot(); // "visit" the function valot 

      }

    }

    void valot()

    {

    digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
    delay(1000);               // wait for a second
    digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
    delay(1000);               // wait for a second

    }

    void doop()

    {
    lcd.setCursor(0, 1);      // set the cursor to column 0, line 1 (note: line 1 is the second row, since 

    counting begins with 0):

    lcd.print(val);  // print the value stored to val:

    }

###Tehtävä 2. Etsi virheet koodeista ja korjaa (1 virhe per koodi)


###a)
    int led = 13;


    void setup()

    {                

    Serial.begin(9600); 

    }

    void loop()

    {

    Serial.println(”Kukkuu!”;

    digitalWrite(led, HIGH); 
 
    delay(1000); 
              
    digitalWrite(led, LOW); 
   
    delay(1000);  
            
    }


###b)

    const int ledPin =  13;    

    int ledState = LOW; 
            
    long previousMillis = 0;        

    long interval = 1000;          

    void setup()

    {

    pinMode(ledPin, OUTPUT); 
     
    }

    void loop()

    {

    unsigned long currentMillis = millis();
 
  	if(currentMillis - previousMillis > interval)

 	{

   	previousMillis = currentMillis;   

    	if (ledState == LOW)

     	ledState = HIGH;

   	else

    	ledState = LOW;

    	digitalWrite(ledPin, ledState);
  	
    }

###Tehtävä 3. Kauanko pää-ohjelman yksi kierros kestää, kun muuttuja ”int val” saa arvokseen

###a) 100

###b) 500

###c) 1000

    Huomioon ei tarvitse ottaa komentoihin kuluvaa aikaa, vain delayt.

    int val = 0;

    int led = 13;

    int laskuri = 0;

    void setup() 

    { 
   
    pinMode(led,OUTPUT);  

    }

    void loop() 

    {
  
        if (val < 500)

        {

        delay(500);

        }
       
        if(val == 500)

        {

        digitalWrite(led, HIGH); 
  
        delay(val);  
             
        digitalWrite(led, LOW); 
   
        delay(val*2); 
  
        }  
        
        if (val > 500)

        {

        delay(1000);

        }
    
    }

###Tehtävä 5. Kauanko pää-ohjelman yksi kierros kestää, kun muuttuja ”int val” saa arvokseen

###a) 50

###b) 700

    int val = 0;

    int laskuri = 0;

    void setup() 

    { 
   
    }

    void loop() 

    {

	   if (val < 500)

	   {

	   delay(1000) ;

	   }

	   else

  	   {

   	   delay(2000);

   	   }

    while (laskuri <6)

    {

    delay(500);

    laskuri++;	//sama kuin ”laskuri = laskuri+1;

    }

    laskuri = 0;

    }

