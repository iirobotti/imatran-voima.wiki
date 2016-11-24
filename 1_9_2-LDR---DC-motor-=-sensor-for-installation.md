###Let´s create a setup which we can use as a installation operating system

i.e. When viewer comes to stand in front of installation, motor (etc.) starts to work.


You need:

-LDR

-5 jumper wires

-2N3904 transistor (if using small dc motor)

-2 x 220 ohm resistors (brown, black, red)

-diode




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
