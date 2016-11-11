Welcome to the imatran-voima wiki!

GitWiki shows all important stuff during the course at Saimaan AMK

Teacher: Iiro Tujula, iiro@kasityokoulurobotti.fi
#1. Getting to know the basics

#2. First prototypes

#3. Writing your first code


```
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin 13 as an output.
  pinMode(13, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(13, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);              // wait for a second
  digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);              // wait for a second
}
```

Testi
