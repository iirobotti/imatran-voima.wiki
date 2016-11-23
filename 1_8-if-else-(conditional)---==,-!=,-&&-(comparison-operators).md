https://www.arduino.cc/en/Reference/If
###IF/ELSE

Idea of using if else condition is here:
```
if (button = HIGH)
{
  // action A
}
else
{
  // action B
}
```

In practice:



###Comparison methods
```
a == b      // Tests if a is eqaul to b. Note you must use TWO equal signs
 
a != b      //Tests if a in not equal to b.
a < b      //Tests if a is less than b
a > b     //Tests if a is greater than b
a <= b   //Tests if a is less than or equal to b
a >= b  //Tests if a is greater than or equal to b

```

You can combine more than one condition by using the logical operators “and” or “or”. In arduino the symbol for “and” operation is && and the symbol for “or” operator is ||. (This is the symbol above the backslash on the keyboard). So you could have a condition where a is greater than b AND a is greater than c. This would look like:
```
if (a>b && a>c) {

put your commands here

}
```


