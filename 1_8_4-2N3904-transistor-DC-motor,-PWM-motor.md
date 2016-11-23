DC motor

2N3904 (200mA) or 2N222 (1A) transistor

1N4001 diode

270 ohm resistor

<img src="https://cdn-learn.adafruit.com/assets/assets/000/002/346/original/learn_arduino_breadboard.jpg?1396782072">

```

int motor = 3;

void setup() {                
  pinMode(motor, OUTPUT);     
}


void loop() {
  
  digitalWrite(motor, HIGH);   // turn the motor on
  delay(1000);               
  digitalWrite(motor, LOW);    
  delay(1000);     

}
```

###PWM motor

```
analogWrite(motorPin, speed); //motor needs to be connected to pwm pin. Speed value between 0-255

```

###PWM code example
```
int motor = 3;

void setup() {                
  pinMode(motor, OUTPUT);     
}


void loop() {
  
  analogWrite(motor, 150);   // turn the motor on. Value between 0-255
  delay(5000);               
  digitalWrite(motor, 0);    
  delay(1000);     

}
```
