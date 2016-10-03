jmlkjlkj

![kytkentä](http://farm9.staticflickr.com/8548/30083609965_801de89b32_b.jpg)

Koodi

    int nappi = A5;
    int pun = 9;
    int sini = 10;
    int vihr = 11;

    int painallukset = 0;
    int napintila = 0;
    int edellinentila=0;


    void setup() {
    // put your setup code here, to run once:
    pinMode(nappi,INPUT_PULLUP);
    pinMode(pun,OUTPUT);
    pinMode(sini,OUTPUT);
    pinMode(vihr,OUTPUT);
    Serial.begin(9600);  // 9600 baudia

    }

    void loop() {
    // put your main code here, to run repeatedly:
    napintila = digitalRead(nappi); // napintila nimiseen muuuttujaan tallennetaan painallukset
    if (napintila != edellinentila){
    if(napintila == LOW){ //muista PULLUP, siksi LOW
      painallukset++;
      Serial.println("Paalla");
      Serial.print("Napin painallluksia:   ");
      Serial.println(painallukset);
    }
    else {
      Serial.println("Pois paalta");
    }
    delay(100);
    }
     edellinentila = napintila;

    if (painallukset == 1) {
    digitalWrite(pun, HIGH);
     digitalWrite(sini, LOW);
      digitalWrite(vihr, LOW);
    }
     else if (painallukset == 2) {
    digitalWrite(pun, LOW);
     digitalWrite(sini, HIGH);
      digitalWrite(vihr, LOW);
     }
    else if (painallukset == 3) {
    digitalWrite(pun, LOW);
     digitalWrite(sini, LOW);
      digitalWrite(vihr, HIGH);
    }
    else if (painallukset == 4) {
    digitalWrite(pun, HIGH);
     digitalWrite(sini, HIGH);
      digitalWrite(vihr, HIGH);
    }
    else if (painallukset > 4) {
    digitalWrite(pun, LOW);
     digitalWrite(sini, LOW);
      digitalWrite(vihr, LOW);
      painallukset =0;
    }    
    }
