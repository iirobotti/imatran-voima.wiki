Never connect DC motor straight to Arduino digital pins. To use DC motor, you always need a transistor. Good transistors are 2N3904 or 2N2222.

You need:

DC motor

2N3904 (200mA) or 2N222 (1A) transistor

1N4001 diode

270 ohm resistor

<img src="https://s12.postimg.org/l0gm7ua9p/dc_motor_transistor.jpg">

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

With PWM (pulse width modulation) you can change the speed of your DC motor. It works only with PWM pins (digital pins 11,10,9,6,5,3). You can edit the speed by changing the value of pwm signal (from 0 to 255).

PWM is created with analogWrite command.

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
