Welcome to the imatran-voima wiki!

GitHubWiki shows all important stuff during the course at Saimaan AMK

Teacher: Iiro Tujula, iiro@kasityokoulurobotti.fi, 0505450454

##Interaction/Vuorovaikutus

##During the course you will learn basics of working with electronics. You´ll get familiar with electronical/technological ##nvironment. Goal is to gain **technological fluency**.








#X. Arduino codes: FOR
https://www.arduino.cc/en/Reference/For
https://www.arduino.cc/en/Tutorial/ForLoopIteration (knight rider)

#X. Dallas temperature sensor
Dallas lämpötila-anturi on edullinen sensori, jossa on VCC, GND sekä signaalijohdin. Dallas lämpötila-anturi antaa lukeman suoraa Celsius asteina (toiminta-alue n.-45 - +125 C astetta). Ohjeita ja testikykentöjä Arduinolle löytyy runsaasti, mm. osoitteista:

http://web.djodjo.org/article/articles/electrical/arduino/general/ds18b20

http://www.tweaking4all.com/hardware/arduino/arduino-ds18b20-temperature-sensor/

http://www.hacktronics.com/Tutorials/arduino-1-wire-tutorial.html

Vaihtoehtoinen kytkentäesimerkki (parasite connection) löytyy täältä:

http://www.hobbytronics.co.uk/ds18b20-arduino

Liitä Dallas lämpötila-anturi Arduinolle kuvan mukaisesti: lisäksi kytke signaalijohdin DQ 4,7 kΩ vastuksen avulla Arduinon +5 volttiin.

<img src="https://camo.githubusercontent.com/9e17b1dec840fb45f3d52be001b58e2d01b9556d/687474703a2f2f6661726d392e737461746963666c69636b722e636f6d2f383739362f33303031303730373431315f346636383062653037625f622e6a7067">

```
//  This Arduino sketch reads DS18B20 "1-Wire" digital
//  temperature sensors.
// This code has been “hacked”, using the original code of Mark McComb …
//Copyright (c) 2010 Mark McComb, hacktronics LLC
//  License: http://www.opensource.org/licenses/mit-license.php (Go crazy)
//  Tutorial:
//  http://www.hacktronics.com/Tutorials/arduino-1-wire-tutorial.html

#include <OneWire.h>
#include <DallasTemperature.h>

// Data wire is plugged into pin 2 on the Arduino
#define ONE_WIRE_BUS 2

// Setup a oneWire instance to communicate with any OneWire devices
OneWire oneWire(ONE_WIRE_BUS);

// Pass our oneWire reference to Dallas Temperature. 
DallasTemperature sensors(&oneWire);

// Assign the addresses of your 1-Wire temp sensors.
// See the tutorial on how to obtain these addresses:
// http://www.hacktronics.com/Tutorials/arduino-1-wire-address-finder.html

void setup(void)
{
// start serial port
Serial.begin(9600);
// Start up the library
sensors.begin();

}

void loop(void)
{

int tempC = sensors.getTempCByIndex(0);
delay(2000);
Serial.print("Getting temperatures...");
sensors.requestTemperatures();
Serial.print(">");
Serial.print(tempC); 
Serial.println("<");
delay(1);

}
```

#X. Relay

#X. Motor & H-bridge