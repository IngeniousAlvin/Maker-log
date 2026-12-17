# Maker-log
My daily log of learning electronics, Arduino and hardware security.
- Day 1: ran my first Arduino program and changed the blink speed.
  Changed the blink speed by adjusting the delay times in the loop on my Arduino Uno board. 
  delay() uses milliseconds; 10/10 blinks too fast to see.
- Day 2: Connected a 220Ω resistor and an LED to my Arduino Uno board and tested the blink function. Changed the wire configuration, and it turns out the cathode has to connect to GND.
- Day 3: I wrote and used code to do Morse code using the Arduino Uno and an LED
   https://github.com/IngeniousAlvin/Maker-log/blob/main/S.O.S%20Arduino%20Code
  
### Day 4: Ohm's law, I = V ÷ R; 220 Ω gives about 14 mA.

### Day 6 – Three-LED Traffic Light System 🚦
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



### Day 7 – Building a Blinking LED Circuit Using a Breadboard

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

### Day 8 – Button Inputs and Making the Arduino Listen

What I did:

I extended my Day 7 Arduino project by adding a pushbutton to the Arduino Uno while keeping the existing LED connected to pin 13. I connected one side of the button to digital pin 2 and the other side to GND.

I used `INPUT_PULLUP` to configure pin 2 as an input with the Arduino's built-in pull-up resistor. I then used `digitalRead(2)` to detect whether the button was pressed or released.

I programmed the LED to turn ON when the button was pressed and OFF when it was released.

What I learned:

I learned the difference between INPUT and OUTPUT pins. An OUTPUT pin sends a signal, while an INPUT pin reads a signal from an external component.

I also learned about floating pins, which can produce unpredictable readings when they are not connected to a defined HIGH or LOW state.

Using `INPUT_PULLUP` solves this problem by holding the input HIGH internally until the button connects it to GND.

I also learned about inverted logic:
- Button released = HIGH.
- Button pressed = LOW.

  void setup() {
  pinMode(2, INPUT_PULLUP);   // pin 2 READS the button (with the built-in resistor)
  pinMode(13, OUTPUT);        // pin 13 drives the LED
}

void loop() {
  int buttonState = digitalRead(2);   // read the button and store the answer

  if (buttonState == LOW) {           // LOW means pressed (inverted logic)
    digitalWrite(13, HIGH);           // pressed: LED on
  } else {
    digitalWrite(13, LOW);            // not pressed: LED off
  }
}



Exercise – Reversing the LED behaviour:

I changed the condition in my code so that the LED stays ON when the button is not pressed and turns OFF when the button is pressed.

void setup() {
  pinMode(2, INPUT_PULLUP);   // pin 2 READS the button (with the built-in resistor)
  pinMode(13, OUTPUT);        // pin 13 drives the LED
}

void loop() {
  int buttonState = digitalRead(2);   // read the button and store the answer

  if (buttonState == HIGH) {           // HIGH means pressed (inverted logic)
    digitalWrite(13, HIGH);           // pressed: LED on
  } else {
    digitalWrite(13, LOW);            // not pressed: LED off
  }
}


Security lens:

If a smart lock relied on a physical button, an attacker could potentially tamper with or manipulate the wires behind it. For example:
  -Faking a press: anyone who reaches the two wires behind the button can touch them together (with a paperclip, say). The Arduino sees LOW and thinks the button was pressed. If that button meant "unlock", the door opens,    with no code, key or app needed. This is a real attack on office doors that have an "exit" button inside: attackers reach the button's wiring and short it.
  -Cutting the wires: the button now does nothing. On a lock, that could stop someone opening the door from inside, which is a safety problem as well as a security one.
  -Tapping in: an attacker could connect their own device to the wires and send fake presses remotely.

The big lesson: the device trusted a simple signal without checking where it came from. Real designs defend against this by:
  -keeping security-critical wiring on the protected side (inside the house, not outside);
  -requiring authentication (a PIN, card or app) instead of a bare contact;
  -adding tamper detection, so the device notices if its case is opened or wires are cut.



Key takeaway: I now understand how an Arduino receives input from physical components, interprets button states and uses those readings to control outputs.

Screenshot: [Day 8 button](images/day-8-button-input.png)

### Day 9 – Potentiometers, Analog Inputs and the Serial Monitor

**What I did:**

I extended my Arduino Uno project by adding a potentiometer while keeping the LED connected to digital pin 13. I connected the potentiometer's VCC leg to 5V, GND to Arduino GND and SIG to analog pin A0.

I used `analogRead(A0)` to read the potentiometer's position and display the readings through the Serial Monitor at a baud rate of 9600.

As I turned the potentiometer, I observed the values changing between 0 and 1023.

**What I learned:**

I learned the difference between digital and analog signals.

- Digital signals have two possible states: HIGH or LOW.
- Analog inputs measure a range of values rather than just two states.

I also learned that the Arduino Uno converts the voltage measured at an analog input into a number between 0 and 1023. This is because its 10-bit ADC (Analog-to-Digital Converter) provides 1024 possible reading levels.

The Serial Monitor allows me to see what the Arduino is reading in real time, making it useful for testing and debugging code.

I also learned the purpose of `Serial.begin(9600)`, which establishes serial communication between the Arduino and the computer.

**Exercise – Controlling the LED with the potentiometer:**

I modified my code using an `if/else` statement and the greater-than (`>`) comparison operator.

The LED turns ON when the potentiometer reading is above 512 and turns OFF when the reading is 512 or below.

**Key takeaway:** I now understand how an Arduino reads changing analog values, converts voltage into digital numbers, and uses those readings to control physical components. I also learned how to use the Serial Monitor to observe and debug a program while it is running.

This is the code you need for the exercise. It combines the potentiometer reading, Serial Monitor output, and LED control.

void setup() {
  Serial.begin(9600);
  pinMode(13, OUTPUT);
}

void loop() {
  int knobValue = analogRead(A0);

  Serial.println(knobValue);

  if (knobValue > 512) {
    digitalWrite(13, HIGH);
  } else {
    digitalWrite(13, LOW);
  }

  delay(100);
}

### Circuit Screenshot

Here is my Arduino potentiometer circuit showing the analog readings in the Serial Monitor.

![Day 9 - Potentiometer and Serial Monitor](images/day-9-potentiometer.png)

### Day 10 – Reading Datasheets, LED Specifications and UART Security

**What I did:**

I learned how to read electronic component datasheets, which are documents provided by manufacturers explaining a component's specifications, operating conditions and limitations.

I explored the key specifications of a red LED, including forward voltage (V_F), forward current (I_F) and absolute maximum current.

I also learned why it is important to check a component's datasheet before using it in a circuit, rather than relying on assumptions about its electrical requirements.

**What I learned:**

I learned the meaning of three important LED specifications:

- **Forward voltage (V_F):** The voltage required across an LED for it to operate. A typical red LED has a forward voltage of approximately 1.8–2.2 V.
- **Forward current (I_F):** The current flowing through the LED during normal operation. A typical value is around 20 mA.
- **Absolute maximum ratings:** The electrical limits that must not be exceeded because doing so could damage the component.

I also learned that LED colour affects forward voltage. Blue and white LEDs generally require a higher forward voltage, approximately 3 V, compared with red LEDs.

**Task 2 – Calculating a resistor for a blue LED:**

I applied Ohm's Law to calculate the resistor required when connecting a blue LED to a 5 V Arduino output.

- Supply voltage = 5 V.
- Blue LED forward voltage = 3 V.
- Desired current = 15 mA (0.015 A).
- Voltage across the resistor = 5 V − 3 V = 2 V.
- Calculated resistance = 2 V ÷ 0.015 A = approximately 133.3 Ω.

I learned that 150 Ω is a suitable standard resistor value because it is higher than the calculated resistance and keeps the current below the desired 15 mA.

**Security lens – UART debug ports:**

I learned that UART debug ports are communication interfaces commonly found on electronic circuit boards. They use connections such as TX, RX and GND to allow engineers to communicate directly with a device during development and troubleshooting.

These ports can also create security risks if they are accessible to unauthorised people.

An attacker with physical access to a device could potentially use an exposed UART port to observe debug messages, retrieve sensitive information or interact with the device's internal system.

Manufacturers can reduce these risks by disabling debug interfaces in production, restricting access through authentication, removing unnecessary debug functionality and protecting exposed connection points.

.
