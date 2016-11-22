```
//VARIABLE
const int led =  10;
const int led2 =  9;

void setup() {
  pinMode(led, OUTPUT); 
}

void loop() {
  for (int times=1; times<=5; times=times+1 ){
blink(); //call for fuction
}
blink2();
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
  digitalWrite(led2, HIGH);  
  delay(500);              
  digitalWrite(led2, LOW);    
  delay(500);

}
```