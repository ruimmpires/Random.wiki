Now I did something different:
# 1 Collect MQTT to a CSV
I tried several solutions to have the MQTT in a csv with date.
## 1.1 Environment
I have 3 sensors at the moment:
- outdoor temperature 
- outdoor humidity
- water boiler temperature
## 1.2 Arduino
All these 3 are being collected in the same arduino ESP8266. The code is below:
* https://github.com/ruimmpires/Random/blob/master/Hum_Temp__DS18B20_and_DHT11_mqtt_v3.ino
* https://github.com/ruimmpires/Random/blob/master/DS18B20.cpp
* https://github.com/ruimmpires/Random/blob/master/DS18B20.h
## 1.3 MQTT broker
Mosquito running in a raspberry. The raspberry is running in the crontab every 15 min a script:
*/15 * * * * /home/pi/Desktop/mqttmon.sh
* https://github.com/ruimmpires/Random/blob/master/mqttmon.sh
1. subscribes to the 3 topics, one for each sensor.
2. upon each subscription outputs the values to a temporary file
3. strips and cleans the temporary file 
4. gets the date in the desired format
5. outputs to a new csv with <date>,<out temp>,<out hum>,<water temp>
Example:
`2020/10/23-19:45:16,13,91,38.3`

# 2 Use https://jscharting.com/ to display my CSVs
The webpage runs three scripts:\
`<script src="https://code.jscharting.com/2.9.0/jscharting.js"></script>`\
`<script src="js/rasp.js"></script>`\
`<script src="js/mqtt.js"></script>`\
