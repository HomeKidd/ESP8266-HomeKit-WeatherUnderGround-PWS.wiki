# Welcome to the  HomeKit WeatherUnderGround PWS wiki!
<img src="https://icons.wxug.com/i/o/redesign/logo.gif" class="center" width="300"/>

------
[![Instagram URL](https://img.shields.io/twitter/url/https/www.instagram.com/homekidd?label=Follow&logo=instagram&style=social)](https://www.instagram.com/homekidd) [![FaceBook URL](https://img.shields.io/twitter/url/https/www.facebook.com/HomeKiid?label=Like&logo=facebook&style=social)](https://www.facebook.com/HomeKiid) [![YouTube URL](https://img.shields.io/twitter/url/https/www.youtube.com/channel/UCkqC_6j1uyYVv7SO3jPe7KA?label=Follow&logo=youtube&style=social)](https://www.youtube.com/channel/UCkqC_6j1uyYVv7SO3jPe7KA)
------


**Features:**

* Temperature Sensor
* Humidity Sensor
* Dew Point _(only when uploading to WunderGround)_
* UV Index _(only in 3rd party HomeKit apps!)_
* Light intensity _(Lux)_
* Solar Radiation _(Watt/m2)_
* Leak Sensor (_aka Rain detection)_
* Barometric Pressure Measuring _(only in 3rd party HomeKit apps!)_
* Daily and Hourly Rain in mm _(only in 3rd party HomeKit apps!)_
* Custom characteristic for detecting your altitude _(used for proper barometric calculation)_
* Custom characteristic for Temperature Sensor Offset _(only in 3rd party HomeKit apps!)_
* Upload data to [Weather Underground](https://www.wunderground.com)
* Reset button 
 

## [Bosch BME280](http://s.click.aliexpress.com/e/uTY0Z6C) Temperature, Humidity, Barometric Pressure Sensor

Bosch BME280 sensor is the most important sensor in this project, because it used for Temperature, Humidity, Pressure and Dew Point measuring. **Without that sensor the PWS won't work. BMP280 and BMP180 are NOT suitable for this project!**
Also I have to mention, BME280 is a very sensitive sensor and you will definitely need a proper [Radiation Shield](https://www.google.com/search?q=radiation+shield). 


## [VEML6075](https://s.click.aliexpress.com/e/_dUdeNIj) UV Index Sensor 

This [sensor](https://cdn.sparkfun.com/assets/3/c/3/2/f/veml6075.pdf) is capable of detecting UV-A and UV-B intensity and also calculate the UV Index.

## [BH1750](https://s.click.aliexpress.com/e/_dTwkemh) Light Sensor

BH1750FVI Light sensor is used for reading Lux values within HomeKit, but Solar Radiation values are also calculated based on this sensor. Point the BH1750 sensor towards the sky, but **avoid direct sunlight** hitting the sensor!


## [MISOL Rain Gauge](https://s.click.aliexpress.com/e/_dYOWPMF)

The calculations used for the rain accumulation are based on the **exact same** MISOL sensor! If You use other (or DIY) Rain Gauge / Tipping Bucket the readings will be incorrect! Also please note that currently the daily / hourly rain measurements reseted via a simple timer. You may have problems like rain readings will reset only the next day, not 00:00! 

# Filtered Measurements

All the measurements are smoothened with [EWMA filter](https://en.wikipedia.org/wiki/Moving_average). More about that [here](https://www.megunolink.com/articles/coding/3-methods-filter-noisy-arduino-measurements/).

<img src="https://github.com/HomeKidd/ESP8266-HomeKit-WeatherUnderGround-PWS/raw/master/images/EWMA_filter.jpg" class="center" width="450"/>