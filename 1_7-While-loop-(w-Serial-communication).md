Sometimes you want everything in the program to happen while a given condition is true. You can do this using a while loop. While loop can be used in similar ways to for loop.

```

//VARIABLE
int led =  10;
int led2 = 9;

void setup() {
  pinMode(led, OUTPUT); 
  pinMode(led2, OUTPUT);
  Serial.begin(9600);      // open the serial port at 9600 bps
} 


void loop() {
  
int x=1; //we create variable "x" and give it a value of 1. We can create variables also here.
while (x<=5) {     // Start while loop. Define it will be running while this condition is true "x is smaller or equal to 5".
    Serial.print("   You are on Blink: "); //lets get familiar with Serial communication :)
    Serial.println(x);
    blink2(); //call for function2
    x=x+1;    //this is important! always add some value.
}
Serial.println("The Red LED is on");
blink(); //after while loop play function "blink" once
}

//FUNCTION
void blink() { //function for blink is declared here
  digitalWrite(led, HIGH);  
  delay(1000);              
  digitalWrite(led, LOW);    
  delay(1000);
}

void blink2(){
  digitalWrite(led2, HIGH);  
  delay(500);              
  digitalWrite(led2, LOW);    
  delay(500);
}

```
                       
