## Making an Arduino project to learn about loops
**The project consists of five leds and a potentiometer. I will write code to run a loop that blinks the leds in a pattern that doesn't overlap one another. The potentiometer will speed up the pattern and slow down when you physically turn the knob.**

9/23/26: I've set up the hardware and the setup code. I'm leaving all the coding logic for tomorrow since it will be a challenge.

9/24/26: Writing the coding logic. Running into some bugs.
         Finished the project! 
         I had an idea of expanding that project into a volume slider and finished that project the same day.

**Here's the working code.**

const int ledPins[] = {2, 3, 4, 5, 6};
 const int ledCount = 5;
 const int potPin = A0;

void setup() {
  // put your setup code here, to run once:
 for(int i = 0; i < ledCount; i++) {
  pinMode(ledPins[i], OUTPUT);
 }
 Serial.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:
 int reading = analogRead(potPin);
 int result = map(reading, 0, 1023, 0, 5);

 if (result == 0) {
  digitalWrite(6, LOW);
  digitalWrite(5, LOW);
  digitalWrite(4, LOW);
  digitalWrite(3, LOW);
  digitalWrite(2, LOW);
 }
 else if (result == 1) {
  digitalWrite(6, LOW);
  digitalWrite(5, LOW);
  digitalWrite(4, LOW);
  digitalWrite(3, LOW);
  digitalWrite(2, HIGH);
 }
 else if (result == 2) {
  digitalWrite(6, LOW);
  digitalWrite(5, LOW);
  digitalWrite(4, LOW);
  digitalWrite(3, HIGH);
  digitalWrite(2, HIGH);
 }
 else if (result == 3) {
  digitalWrite(6, LOW);
  digitalWrite(5, LOW);
  digitalWrite(4, HIGH);
  digitalWrite(3, HIGH);
  digitalWrite(2, HIGH);
 }
 else if (result == 4) {
  digitalWrite(6, LOW);
  digitalWrite(5, HIGH);
  digitalWrite(4, HIGH);
  digitalWrite(3, HIGH);
  digitalWrite(2, HIGH);
 }
 else {
  digitalWrite(6, HIGH);
  digitalWrite(5, HIGH);
  digitalWrite(4, HIGH);
  digitalWrite(3, HIGH);
  digitalWrite(2, HIGH);
 }
}
