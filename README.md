# Maker-log
My daily log of learning electronics, Arduino and hardware security.
- Day 1: ran my first Arduino program and changed the blink speed.
  Changed the blink speed by adjusting the delay times in the loop on my Arduino Uno board. 
  delay() uses milliseconds; 10/10 blinks too fast to see.
- Day 2: Connected a 220Ω resistor and an LED to my Arduino Uno board and tested the blink function. Changed the wire configuration and turns out the wiring has to connect the cathode to the GND.
- Day 3: I wrote and used code to do Morse code using the Arduino Uno and an LED
  void setup() {
  pinMode(13, OUTPUT);       // pin 13 will send power out
}

void loop() {
  // --- S: three short flashes ---
  digitalWrite(13, HIGH);    // LED on
  delay(200);                // short flash
  digitalWrite(13, LOW);     // LED off
  delay(200);                // gap

  digitalWrite(13, HIGH);
  delay(200);
  digitalWrite(13, LOW);
  delay(200);

  digitalWrite(13, HIGH);
  delay(200);
  digitalWrite(13, LOW);
  delay(200);

  // --- O: three LONG flashes ---
  digitalWrite(13, HIGH);    // LED on
  delay(600);                // long flash
  digitalWrite(13, LOW);     // LED off
  delay(200);                // gap

  digitalWrite(13, HIGH);
  delay(600);
  digitalWrite(13, LOW);
  delay(200);

  digitalWrite(13, HIGH);
  delay(600);
  digitalWrite(13, LOW);
  delay(200);
  // --- S again ---
  digitalWrite(13, HIGH);    // LED on
  delay(200);                // short flash
  digitalWrite(13, LOW);     // LED off
  delay(200);                // gap

  digitalWrite(13, HIGH);
  delay(200);
  digitalWrite(13, LOW);
  delay(200);

  digitalWrite(13, HIGH);
  delay(200);
  digitalWrite(13, LOW);
  delay(200);
  // --- pause before repeating the word --
  delay(2000);
}

- Day 4: Ohm's law, I = V ÷ R; 220 Ω gives about 14 mA.
