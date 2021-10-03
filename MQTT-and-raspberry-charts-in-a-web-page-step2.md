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
*/15 * * * * /home/pi/Desktop/tempmon.sh
*/15 * * * * /home/pi/Desktop/mqttmon.sh
* https://github.com/ruimmpires/Random/blob/master/mqttmon.sh
* https://github.com/ruimmpires/Random/blob/master/tempmon.sh
1. subscribes to the 3 topics, one for each sensor.
2. upon each subscription outputs the values to a temporary file
3. strips and cleans the temporary file 
4. gets the date in the desired format
5. outputs to a new csv with <date>,<out temp>,<out hum>,<water temp>
6. kills mosquito sunscriber process (does not look good, but works fine)
Example:
`2020/10/23-19:45:16,13,91,38.3`

## 1.4 Rapberry CPU temperature
The raspberry is running in the crontab every 15 min a script:
*/15 * * * * /home/pi/Desktop/tempmon.sh
* https://github.com/ruimmpires/Random/blob/master/tempmon.sh
1. prints current temperature
2. gets the temperature from the command 
`pi@raspberrypi:~ $ vcgencmd measure_temp`\
`temp=75.0'C`
3. trims the output
4. turns on the fan if temp > 55ºC
5. exports to a csv file <date>,<temp>
`2020/09/07-15:43:08,43`

# 2 Use https://jscharting.com/ to display my CSVs
* https://github.com/ruimmpires/Random/blob/master/mqtt_raspberry_stats.html
The webpage runs three scripts:\
`<script src="https://code.jscharting.com/2.9.0/jscharting.js"></script>`\
`<script src="js/rasp.js"></script>` at  https://github.com/ruimmpires/Random/blob/master/rasp.js\
`<script src="js/mqtt.js"></script>` at https://github.com/ruimmpires/Random/blob/master/mqtt.js\
These scripts:\
1. download the csv (yes, this was not needed as the files are local, but it works fine)
2. transform the csv in a series
3. render the series in charts

Here is the result:

http://g0mesp1res.dynip.sapo.pt/mqtt_raspberry_stats.html

Detailed analysis at https://github.com/ruimmpires/Random/blob/master/mqtt_raspberry_stats.pdf