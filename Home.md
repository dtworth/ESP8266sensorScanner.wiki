Welcome to the ESP8266sensorScanner wiki!

This project has evolved from a scheme to track a train around a layout (described here: [https://sites.google.com/site/wifiblockdetection/](https://sites.google.com/site/wifiblockdetection/) ) into one where I control the motor and lighting on a Faller Road System Vehicle using a web interface.

The FallerVehicle fork contains a sketch that runs on an ESP-01 and uses all four available GPIO pins to do the following:
* Control the speed of the motor using GPIO1 PWM output via a 2N3906 transistor.
* Control the right turn LED signal using GPIO0 and the left turn signal LED using GPIO4.  Because there are a limited number of pins available, these two pins vary brightness of both LEDs to simulate brake lights.
* Cause the motor to stop when a sufficient infrared level is detected using an IR Phototransistor via GPIO3.  The source of the IR signal can be a pair of infrared LEDs on the rear of a vehicle or a stand-alone LED used as a stop signal at an intersection or construction site.



