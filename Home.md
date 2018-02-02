Welcome to the esp8266_aquarium_controller wiki!

Aquarium controller with LCD i2c 16x2, servo motor for food feeder, 2 temperature sensors (DS18B20) and 4 relays.
Web interface using bootstrap.

Pin used on ESP8266:
* LCD(SDA) - 4
* LCD(SCL) - 5
* Relay1(LED Lights) - 13 
* Relay2(Air pump) - 12
* Relay3(Heater) - 14
* Relay4(Empty) - 
* DS18B20 - 0
* Servo(Feeder) - 15
* 3 Buttons - A0 (START, FOOD ON/OFF, LCD Back Light)

Default times:
* First LED on;
* After 5 min feeding on;
* After 15 min Air pump on;
* After 60 min Air pump off;
* After 30 min LED off;

Delay time between runs is 5 min.

Used libraries:
* LCD screen - https://github.com/lucasmaziero/LiquidCrystal_I2C