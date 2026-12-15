# Maker-log
My daily log of learning electronics, Arduino and hardware security.
- Day 1: ran my first Arduino program and changed the blink speed.
  Changed the blink speed by adjusting the delay times in the loop on my Arduino Uno board. 
  delay() uses milliseconds; 10/10 blinks too fast to see.
- Day 2: Connected a 220Ω resistor and an LED to my Arduino Uno board and tested the blink function. Changed the wire configuration, and it turns out the cathode has to connect to GND.
- Day 3: I wrote and used code to do Morse code using the Arduino Uno and an LED
   https://github.com/IngeniousAlvin/Maker-log/blob/main/S.O.S%20Arduino%20Code
  
- Day 4: Ohm's law, I = V ÷ R; 220 Ω gives about 14 mA.

- Day 6 – Three-LED Traffic Light System 🚦
Project overview

A three-LED traffic light simulation built using an Arduino Uno. The system cycles through red, red + amber, green, and amber, using timed intervals to simulate a real traffic light.

Wiring
Pin 11 → 220 Ω resistor → Red LED → GND.
Pin 13 → 220 Ω resistor → Amber LED → GND.
Pin 12 → 220 Ω resistor → Green LED → GND.
Arduino code
cpp
void setup() {
  pinMode(11, OUTPUT);   // Red LED
  pinMode(13, OUTPUT);   // Amber LED
  pinMode(12, OUTPUT);   // Green LED
}

void loop() {
  digitalWrite(11, HIGH);
  digitalWrite(13, LOW);
  digitalWrite(12, LOW);
  delay(4000);

  digitalWrite(11, HIGH);
  digitalWrite(13, HIGH);
  digitalWrite(12, LOW);
  delay(1000);

  digitalWrite(11, LOW);
  digitalWrite(13, LOW);
  digitalWrite(12, HIGH);
  delay(4000);

  digitalWrite(11, LOW);
  digitalWrite(13, HIGH);
  digitalWrite(12, LOW);
  delay(1000);
}

What I learned

I learned how to control three independent output pins and combine pinMode(), digitalWrite(), and delay() to create a timed sequence.

One important lesson was to explicitly set each pin at every step, so no LED is accidentally left on from the previous state.

Security thought

An attacker could manipulate a real traffic light system to display green when it should be red, potentially causing accidents.

Defences include access controls, secure communication, continuous monitoring, and independent fail-safe mechanisms.

Real traffic controllers can also use hardware conflict monitors to detect unsafe signal combinations and trigger a safe response independently of the main software.

This demonstrates an important security principle: never blindly trust software to protect a safety-critical system.

Project evidence
Wokwi simulation: https://wokwi.com/projects/482751236926511105



-Day 7 – Building a Blinking LED Circuit Using a Breadboard

What I did:

I built a blinking LED circuit in Wokwi using an Arduino Uno, a half breadboard, a 220 Ω resistor and an LED. I connected Arduino pin 13 to the resistor, then connected the resistor to the LED's anode (A). I connected the cathode (C) to the negative rail, which was connected to Arduino GND.

I used my Blink code to make the LED turn ON and OFF every 1000 milliseconds.

What I learned:

I learned how the breadboard's internal connections work. Holes within the same numbered strip (a–e) are electrically connected, while different numbered strips are isolated unless connected by a wire or component.

I also learned why a resistor is needed in series with an LED to limit the current and protect it from damage.

Mistake I identified:

If both LED legs are placed in the same numbered strip, the anode and cathode become electrically connected through the breadboard. This bypasses the LED's intended circuit path, so it will not light up properly.

Key takeaway: I now understand how to use breadboard rows to create electrical connections and build a simple external LED circuit controlled by an Arduino.

Screenshot:  [Day 7 Circuit](images/day-7-blinking-led-circuit.png)
