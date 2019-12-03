The user altitude feature is designed to track current user altitude to determine the exact location when user can be on the different floors of the building.

The methods which can be used to determine user altitude are listed below.

# With no internet connection
| Method  | Advantages | Disadvantages |
| ------- | ---------- |-------------- |
| **_phone GPS sensor_** | <ul><li>accurate</li></ul> | <ul><li>doesn't work if you have roof/impediment above you</li><li>slow, takes time for GPS sensor to catch at least 10 satellites</li><li>high battery drain</li></ul> |
| _**phone barometric sensor**_ | <ul><li>scalability, mostly all the Android phones have a barometric sensor and integrated GMS</li><li>fast implementation, due to GMS and AOSP services usage</li></ul> | <ul><li>accuracy is about 70% because sensor shows absolute values with no geolocation binding</li></ul> |
| _**smartwatch altimeter**_ | <ul><li>accurate</li><li>fast integration, cause already implemented in smartwatch by vendor</li><li>low battery drain</li></ul> | <ul><li>only high-end smartwatch devices have altimeter sensor</li><li>vendor specific and proprietary API can be the impediment for scalability</li></ul> |


# With internet connection
| Method  | Advantages | Disadvantages |
| ------- | ---------- |-------------- |
| **_GMS location provider_** | <ul><li>scalability, mostly all the Android phones have integrated GMS</li><li>fast implementation, due to GMS and AOSP services usage</li><li>no specific hardware required</li></ul> | <ul><li>accurate only when you are on the ground</li><li>does not work if you are on a floor in the building</li></ul> |
| _**phone barometric sensor**_ | <ul><li>scalability, mostly all the Android phones have a barometric sensor and integrated GMS</li><li>fast implementation, due to GMS and AOSP services usage</li></ul> | <ul><li>one-time internet connection is required to calibrate barometric sensor (one per weather change)</li><li>accuracy depends on the weather changes, but mostly 98% of hardware altimeter sensor values</li></ul> |
