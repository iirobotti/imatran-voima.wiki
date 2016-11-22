###Digital IN

10K ohm resistor

<img src="https://s22.postimg.org/751quk2ch/button_led.jpg">

```
int led = 10;
int button = 7;
int buttonstate = 0; //arvo 0 aluksi muuttujalle joka mittaa buttonin arvoa

void setup() {
  pinMode(led, OUTPUT);
  pinMode(button, INPUT);

}

void loop() {
  buttonstate = digitalRead(button); //luetaan komennolla digitalRead button pinnin (7) arvo ja maaritellaan sen olevan muuttujan arvo.

if(buttonstate == HIGH){ //jos buttonstate arvo osoittautuu olevan HIGH, sytytetaan valo
 digitalWrite(led, HIGH); 
}
else{
 digitalWrite(led, LOW); 
}

}
```

>###Change the code so that led blinks when button is pressed

