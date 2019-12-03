The user altitude feature is designed to track current user altitude to determine the exact location when user can be on the different floors of the building.

# Without internet connection at all
## using phone GPS sensor in the open air
### + Advantages
* accurate
### - Disadvantages
* does not work if you have roof/impediment above you
* slow, because GPS sensor must get at least 10 satellites - it takes time
* high battery drain

## using smartwatch altimeter
### + Advantages
accurate
* fast integration, because already implemented in smartwatch by vendor
* low battery drain
### - Disadvantages
* only high-end smartwatch devices have altimeter sensor
* vendor specific and proprietary API can be the impediment for scalability

## using phone barometric sensor
### + Advantages
* no internet connection required
* scalability, mostly all the Android phones have a barometric sensor and integrated GMS
* fast implementation, due to GMS and AOSP services usage
### - Disadvantages
* accuracy is about 70% because sensor shows absolute values with no geolocation binding

# With internet connection
## using GMS location provider
### + Advantages
* scalability, mostly all the Android phones have integrated GMS
* fast implementation, due to GMS and AOSP services usage
* no specific hardware required
### - Disadvantages
* accurate only when you are on the ground
* does not work if you are at the floor in the building

## using phone barometric sensor
### + Advantages
* scalability, mostly all the Android phones have a barometric sensor and integrated GMS
* fast implementation, due to GMS and AOSP services usage
### - Disadvantages
* one-time internet connection is required to calibrate barometric sensor (one per weather change)
* accuracy depends on the weather changes, but mostly 99% of hardware altimeter sensor values
