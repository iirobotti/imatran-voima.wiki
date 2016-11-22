43-50

55-59

60-65

66-67

68-69


+Arduino:
If/else, For, (brightness <= 0 || brightness >= 255), Boolean jne.

Sound

Vibra, Dc-motor, servo, h-bridge

Relay

```
//PWM
int ledPin = 9;    

void setup() {
}

void loop() {
    analogWrite(ledPin, 5); //PWM frequency 0-255 (square wave)
}
```
