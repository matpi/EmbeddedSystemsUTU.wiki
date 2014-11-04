HC-SR04 on halpa, täysin toimiva ultraäänisensori, jonka antama n.3- 300 cm. Sitä on helppo käyttää. Kun trig-pinniin annetaan n.10 mikrosekunnin pulssi, sensori lähtettää ultraääntä. Kun ääni heijastuu takasin, sensori laittaa echo-pinnin päälle merkiksi. Äänen kulkema matka voidaan laskea ajasta joka sillä kului matkalla. Sensori kytketään Arduinoon oheisen kuvan mukaisesti:

![HC-SR04](https://camo.githubusercontent.com/6c4972d5bd7faedd5831ab0fdc24596a3adf5d0e/687474703a2f2f7777772e6c656574686f73742e636f6d2f6c696e6b5f706963732f32776972655f62622e706e67)

Alla olevassa koodissa on erotettu ultraäänisensorin lukeminen ja matkan laskeminen omaan aliohjelmaansa eli funktioon.



    int echoPin = 7;

    int trigPin = 8;

    long kesto = 0;

    long matka = 0;

    void setup()

    {

    Serial.begin (9600);

    pinMode(trigPin, OUTPUT);

    pinMode(echoPin, INPUT);

    }

    void loop()

    {

    ultra();

    Serial.println(matka);

    delay(50);

    }

    void ultra()

    {

    digitalWrite(trigPin, HIGH);

    delayMicroseconds(10);

    digitalWrite(trigPin, LOW);

    kesto = pulseIn(echoPin, HIGH);

    matka = kesto/58.2;

    return;

    }


