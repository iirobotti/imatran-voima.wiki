###Let´s create a setup which we can use as a installation operating system

i.e. When viewer comes to stand in front of installation, motor (etc.) starts to work.


You need:

-LDR

-5 jumper wires

-2N3904 transistor (if using small dc motor)

-2 x 1 K ohm resistors (brown, black, red)

-diode

<img src="https://s12.postimg.org/hyck628wt/ldr_motor_system.jpg">

```
int ldr = A0;  // analog pin used to connect the potentiometer
int val;    // variable to read the value from the analog pin
int motor = 3;

void setup()

{
pinMode(motor, OUTPUT);
Serial.begin(9600); //sets serial port for communication
}

void loop()

{
  val = analogRead(ldr); //read the value from the sensor
  Serial.println(val);
  val = map(val, 0, 1023, 0, 255); //map transforms 
  delay(100);
  
  if (val <= 50){
  digitalWrite(motor, HIGH);
}

else{
 digitalWrite(motor, LOW); 
}
}
```

Note that this project is actually two familiar setups together: ldr measurement and dc motor

<img src="https://s12.postimg.org/58d5gdly5/ldr_measure.jpg">

<img src="https://s12.postimg.org/l0gm7ua9p/dc_motor_transistor.jpg">