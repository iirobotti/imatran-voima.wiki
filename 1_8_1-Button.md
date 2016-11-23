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

>###Assignment: 1. Change the code so that led blinks when button is pressed
>### 2. Create a system where another led is on when button is not pressed and another led goes on when button is pressed.

###Fading light

```
int led = 10;
int fading = 0; //variable for fading led

void setup() {
pinMode(led, OUTPUT);
}

void loop() {
for (fading = 0; fading <=255; fading+1){ //++?
  analogWrite(led, fading);
  delay(10);
}
for (fading = 255; fading > 0; fading-1){ //--?
 analogWrite(led, fading);
 delay(10); 
}
}
```

###Pushbutton + fading light

```

int led = 10;
int button = 7;
int buttonstate = 0; //arvo 0 aluksi muuttujalle joka mittaa buttonin arvoa
int fading = 0; //variable for fading led

void setup() {
  pinMode(led, OUTPUT);
  pinMode(button, INPUT);

}

void loop() {
  buttonstate = digitalRead(button); //luetaan komennolla digitalRead button pinnin (7) arvo ja maaritellaan sen olevan muuttujan arvo.

if(buttonstate == HIGH){ //jos buttonstate arvo osoittautuu olevan HIGH, sytytetaan valo
 for (fading = 0; fading <=255; fading+1){
  analogWrite(led, fading);
  delay(10);
}
for (fading = 255; fading > 0; fading-1){
 analogWrite(led, fading);
 delay(10); 
} 
}
else{
 digitalWrite(led, LOW); 
}

}
```
