###Light theremin adafruit
```
int speakerPin = 12;
int photocellPin = 0;
 
void setup()
{
}
 
void loop()
{
  int reading = analogRead(photocellPin);
  int pitch = 100 + reading / 2;
  tone(speakerPin, pitch);
}
```

<img src="https://cdn-learn.adafruit.com/assets/assets/000/002/302/original/learn_arduino_fritzing2.jpg?1396781513">

###Light theremin 1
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
###map 

Re-maps a number from one range to another. That is, a value of fromLow would get mapped to toLow, a value of fromHigh to toHigh, values in-between to values in-between, etc.

We need map to calibrate AnalogIN pin´s values (0-1023) with Digital pin´s values (0-255)

```
map(value, fromLow, fromHigh, toLow, toHigh) //i.e. value from 0, 1023, 0, 255. 
```


###Map example with Serial connection

```
int ldr = 0;  // analog pin used to connect the potentiometer
int val;    // variable to read the value from the analog pin
int summeri=12;

void setup()

{
pinMode(summeri,OUTPUT);
Serial.begin(9600);
}


void loop()

{
  val = analogRead(ldr);
  val = map(val, 0, 1023, 0, 255); //map transforms 
  tone(summeri, val); 
  Serial.println(val); //"ln" writes val on new line
  delay(100);
}
```

>###Assignment: Use servo that moves interaction with light
Tip: use 10K ohm resistor connected to ldr

###map with led HIGH on specific light

```
int ldr = 0;  // analog pin used to connect the potentiometer
int val;    // variable to read the value from the analog pin
int summeri=12;
int led = 13;

void setup()

{
pinMode(summeri,OUTPUT);
Serial.begin(9600);
pinMode(led, OUTPUT);
}


void loop()

{
  val = analogRead(ldr);
  val = map(val, 0, 1023, 0, 255); //map transforms 
  tone(summeri, val); 
  Serial.println(val); //"ln" writes val on new line
  delay(100);
  
  if (val >= 100 && val <=120){ //here we declare that the led is HIGH when light value is between 100 & 120
  digitalWrite(led, HIGH);
}

else{
 digitalWrite(led, LOW); 
}
}
```
