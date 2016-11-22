###Reading analog IN (LDR)
<img src="https://s16.postimg.org/ispql1iad/ldr_10k.jpg">

```
int ldr = A0;
int valueoflight = 0;

void setup(){
 Serial.begin(9600); 
}


void loop(){
  valueoflight = analogRead(ldr);
  Serial.println(valueoflight);
  delay(100);
}

```

```
int sensorPin = A0;    // select the input pin for the potentiometer
int led = 10;      // select the pin for the LED
int sensorValue = 0;  // variable to store the value coming from the sensor

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  sensorValue = analogRead(sensorPin);   // read the value from the sensor:
  digitalWrite(led, HIGH); // turn the ledPin on
  delay(sensorValue); // stop the program for <sensorValue> milliseconds:
  digitalWrite(led, LOW); // turn the ledPin off:
  delay(sensorValue);   // stop the program for for <sensorValue> milliseconds:
}
```
