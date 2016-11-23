FOR command is used to do something certain amount. i.e. 5 times. We declare that by telling what value will the function get (and create a function), how many times something is done by defining how long the condition should be true, and by creating the sentence which tells how counter works.  

for (int times=1; times<=5; times=times+1 ){


function(); //call for function


}


```
//VARIABLE
const int led =  10;
const int led2 =  9;

void setup() {
  pinMode(led, OUTPUT); 
}

void loop() {
  for (int times=1; times<=5; times=times+1 ){
blink(); //call for function 5 times
}
blink2(); //call for function2 after FOR command is done
}

//FUNCTION
void blink() { 
  digitalWrite(led, HIGH);  
  delay(1000);              
  digitalWrite(led, LOW);    
  delay(1000);
}

//FUNCTION2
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