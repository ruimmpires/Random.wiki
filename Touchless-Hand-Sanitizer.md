Welcome to the touchless-hands-sanitizer wiki!

# Objective:
Create a home-made touchless hands sanitizer 

# Existing products
## Foam, can these be repurposed for sanitizer? Probably so, to be tested.
* [bakeey for 24€](https://www.banggood.com/Bakeey-250mL-LED-Light-Indication-Touchless-Soap-Dispenser-Automatic-Induction-Hand-Sanitizer-Hand-free-Child-Foam-Soap-Dispenser-Machine-For-Bathroom-Home-p-1654581.html?rmmds=search&ID=233&cur_warehouse=CN)
* [unbranded for 12€](https://www.banggood.com/150ML-Automatic-Soap-Dispenser-IR-Infrared-Sensor-Foam-Liquid-Dispenser-Waterproof-Hand-Washer-p-1659656.html?akmClientCountry=PT&rmmds=cart_middle_products&cur_warehouse=CN)
## Spray
* [F1303 for 37€](https://www.banggood.com/F1303-Induction-Touchless-Hand-Disinfection-Machine-Wall-mounted-Alcohol-Mist-Spray-Cleaner-Hand-Hygiene-Automatic-Sensor-Hand-Cleaner-p-1642329.html?rmmds=search&cur_warehouse=CN)
![](https://github.com/ruimmpires/touchless-hands-sanitizer/blob/master/existing_sanitizer_unbranded.png)

# Idea
* use existing manual spray
* use ESP with Wifi
* * collect usage data
* * control sanitizer availability
* use simple motor
* use simple IR sensor


#1st iteration
# using old stuff around
* computer charger
* aquarium motor 
* nozzle from a garden sprayer
* pipes
![1st iteration parts](https://github.com/ruimmpires/Random/blob/master/1st_iteration.png)

[some detailed picts here](https://photos.app.goo.gl/xFHYm7xSxEVYp6DX7)

## Drawbacks:
* not the most common pieces
* the motor does not work well if it is not inside the liquid
* denser sanitizers may block the nozzle
* tested the motor pulling the liquid up from a bottle and failed
* the source liquid would need to be at the same level or above the motor, hence more difficult to reload sanitizer


#2nd iteration
# avoid a motor to push sanitizer
Why not use the gravity?
* The sanitizer would be placed in a simple bottle upside-down.
* The system would be easy to refill then.
* The control with IT + Arduino + valve.
* The valve would be normally closed, but how to source one now?

Solution with a [solenoid](https://www.instructables.com/id/Controling-a-solenoid-valve-with-an-Arduino/) like the one used here https://www.homemade-circuits.com/touch-free-faucet-circuit/.

Can't find any old solenoid at home!

Will try to order something like this one[12V DC Electric Solenoid Valve Water Air Inlet Flow Switch Normally Closed 12mm](https://www.banggood.com/12V-DC-Electric-Solenoid-Valve-Water-Air-Inlet-Flow-Switch-Normally-Closed-12mm-p-1156990.html?rmmds=search&cur_warehouse=CN) or this one [Electroválvula solenoide 12V 450mA G1/2'' - NC](https://mauser.pt/catalog/product_info.php?cPath=324_1054&products_id=096-8157) but smaller and cheaper

#3rd iteration
## Use gravity and a flexible tube
* bottle turned down
* the system is turned upside-down when the liquid is replaced (some care thought...)
* flexible tube is twisted by a servo
* ESP8266 controlling with IR sensor
* MQTT info sent to my mosquitto

![3rd iteration](https://github.com/ruimmpires/Random/blob/master/3rd_iteration.png)
[More picts and a video](https://photos.app.goo.gl/xFHYm7xSxEVYp6DX7)


# drawbacks, may be improved in a new iteration
* not that easy to refill
* rubber tube may break 
* the sensor is affected by the sunlight, but it is easy to fine-tune
* the rubber tube is too close from the wall, hence it is difficult to collect the sanitizer