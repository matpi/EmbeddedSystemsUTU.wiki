### Standard servot

Servo (standard) on eräälainen vaihteistolla varustettu sähkömoottori, joka tietää oman asentonsa. Servoa voidaan siis ohjata tarkasti johonkin tiettyyn asentoon jossa se pyrkii pysymään. Servojen käyttöä varten on arduino-ohjelmassa valmis servo-kirjasto. Servo tietää mihin asentoon sen pitää mennä, kun sen ohjauspinniin syötetään pulssi. Kun pulssi on 75 mikrosekuntia, servo kääntyy toiseen äärilaitaan. Toiseen äärilaitaan servo kääntyy tyypillisesti 225 mikrosekunnin pulssilla. Arduinon kirjasto hoitaa nämä pulssitukset automaattisesti ohjelman taustalla. Sillä voidaan ohjata 12 servoa yhtäaikaisesti.

![Micro_servo](https://learn.adafruit.com/system/assets/assets/000/009/657/medium800/beaglebone_micro_servo.jpg?1396894817)