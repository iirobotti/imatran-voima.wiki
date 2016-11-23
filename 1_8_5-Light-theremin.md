###Light theremin
```
int ldr = 0;  // analog pin used to connect the potentiometer
int val;    // variable to read the value from the analog pin
int summeri=3;

void setup()

{
pinMode(summeri,OUTPUT);
}


void loop()

{
  val = analogRead(ldr);
  val = map(val, 0, 1023, 0, 255);
  tone(summeri, val); 
  delay(15);
}
```
