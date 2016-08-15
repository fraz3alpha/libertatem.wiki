# Telemetry 

## Systems
Two systems will be employed:
- Live telemetry
- Data logging

## Live Telemetry
Live streaming of important metrics will be crucial to determine if anything untoward is occurring. Transmission will be my means of radio link

## Data Logging
Logging all data to an SD card will allow operation parameters to be debugged at length. Data may be acquired by a on-board system, such as an Arduino with connected SD card, or alternatively a more fully fledged computer such as a Raspberry Pi [Zero]

## Metrics
- Battery Voltage (per battery)
- Motor driver current (per motor/driver/IC)
- Input signals (Channel 1 80%, etc...)
- Derived signals (Forward 80%, etc...)
- Current operation angle of any 'weapon' moving parts
- Full 10 Degrees of Freedom sensor data (accelerometer, magnetometer, gyroscope, pressure)
- Derived Attitude, Heading, etc...

## Video?
Whilst not technically a metric, we may have the opportunity to record live video if we are using a Raspberry Pi or similar with its camera adapter or via USB

# Specifics
### LiPo Battery sensor
* Voltage divider to bring 1-6s battery pack 22.2v nominal (18-25.2v) into the 0-5v range. 
* 5mV resolution via 6x divisor, therefore 2 units per 2nd decimal place reading
* [FrSky FLVSS](http://www.frsky-rc.com/download/view.php?sort=&down=130&file=Manual-FLVSS) sensor has equivalent specs.
* Can use small Atmel chip, needs 6 ADC inputs (328 is suitable for prototyping), or 1 + multiplexer.