### Arduino microcontroller

  Open Software/Hardware

  Prototyping platform

  Interaction design and physical computing
  
<img src="https://cdn.instructables.com/F6R/IPAP/HQF9H5IO/F6RIPAPHQF9H5IO.MEDIUM.jpg">

  5V/3.3V (can be powered via usb-port or external powersupply i.e. batteries)

  ATMega328 chip as "the brain/post office"

  14 Digital IN/OUT pins (pins 0-13)

    Max. current 30mA

  6 Analogue OUT pins (pins 3,5,6,9,10,11)

    analogWrite values from 0-255

  6 Analogue IN pins (pins 0-5)

    analogRead values from 0-1023
  

### Arduino IDE (software)

<img src="https://upload.wikimedia.org/wikipedia/en/d/d9/Arduino_1.0_IDE,_Ubuntu_11.10.png">


### Connecting with protoboard and electronical actuators
<img src="https://s12.postimg.org/b9r3t738d/led_basics_bb.jpg">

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

### Code setup w Function and Variable
```
//VARIABLE
int led =  10;

//SETTING UP PINOUTS FOR ARDUINO TO WORK WITH
void setup() {
  pinMode(led, OUTPUT); 
}

//THIS IS THE BASIC LOOP THAT RUNS
void loop() {
blink(); //call for function
delay(1000);
blink2();
delay(1000);
}

//FUNCTION
void blink() { //function for blink is declared here
  digitalWrite(led, HIGH);  
  delay(1000);              
  digitalWrite(led, LOW);    
  delay(1000);
}

//FUNCTION 2
void blink2() {
  digitalWrite(led, HIGH);  
  delay(500);              
  digitalWrite(led, LOW);    
  delay(500);
}
```
