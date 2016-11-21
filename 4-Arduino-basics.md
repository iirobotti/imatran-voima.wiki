[url=https://postimg.org/image/vjkc1ht25/][img]https://s22.postimg.org/y0w38rcyp/led_basics_bb.jpg[/img][/url][url=https://postimage.org/]image upload no size limit[/url]

###Led on
````
void setup() { //setup for Arduino´s pinouts. "starting the engine"
  pinMode(13, OUTPUT); 
}

void loop() { //what to do with Arduino? "driving the car"
  digitalWrite(13, HIGH);   
}
```

###Led blink ver.1.
````
void setup() {
  pinMode(13, OUTPUT); 
}

void loop() {
  digitalWrite(13, HIGH); 
  delay(1000);
  digitalWrite(13, LOW);
  delay(1000);
}
```

###Led blink ver.2.
```

const int led =  10; //muuttuja joka on kokonaisluku ja pysyvasti sama (led pinniss 10),
//variable, constantly integer (led on pin 10)


void setup() {
  pinMode(led, OUTPUT); //viitataan edelliseen muuttujaan nimella "led"
}


void loop() {
  digitalWrite(led, HIGH);  
  delay(1000);              
  digitalWrite(led, LOW);    
  delay(1000);
}
```

###Led blink ver.3. FUNCTIONS
```
const int led =  10;


void setup() {
  pinMode(led, OUTPUT); 
}


void loop() {
blink(); //call for fuction
}


void blink() { //function for blink is declared here
  digitalWrite(led, HIGH);  
  delay(1000);              
  digitalWrite(led, LOW);    
  delay(1000);
}
```
