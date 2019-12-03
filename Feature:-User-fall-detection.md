The user fall detection feature is designed to track current user three-dimensional position to determine user fall and additional help is required.

The methods which can be used to detect user fall are listed below.

# Hardware sensor
| Sensor  | Advantages | Disadvantages | Details |
| ------- | ---------- |-------------- | ------- |
| **_phone accelerometer_** | <ul><li>scalability, mostly all the Android phones have accelerometer</li><li>no specific hardware required</li></ul> | <ul><li>does not work if phone is not in you pocket/hand</li></ul> | override [onSensorChanged()](https://developer.android.com/reference/android/hardware/SensorEventListener.html#onSensorChanged(android.hardware.SensorEvent)) like in the [example](https://stackoverflow.com/questions/33705240/android-detect-phone-fall-using-accelerometer) |
| _**smartwatch accelerometer**_ | <ul><li>accurate</li></ul> | <ul><li>vendor specific, smartwatch has to have accelerometer</li><li>proprietary API can be an impediment</li></ul> | <ul><li>vendor specific, request accelerometer data from smartwatch</li><li>for example for garmin devices override _**onDataUpdate()**_ and check _**RealTimeResult**_ value</li></ul> |

Software methods are the same for both of the hardware sensors.

# Software method
| Method  | Details | Sources |
| ------- | ---------- |-------------- |
| **_simple algorithm_** | <ul><li>if vector sum of x,y,z <= 3 m/s than detect a free fall</li><li>![](https://i.imgur.com/hGXREUf.png)</li></ul> | <ul><li>[Detection of falls using accelerometers and mobile phone technology](https://academic.oup.com/ageing/article/40/6/690/46456)</li></ul> |
| _**machine learning**_ | <ul><li>collect accelerometer datasets with the different physical activity and build your own model</li><li>![](https://i.imgur.com/HhxiPSJ.png)</li><li>![](https://i.imgur.com/lPL5Xf7.png)</li><li>![](https://i.imgur.com/t58cI3H.png)</li></ul> | <ul><li>[Detecting Falls Using Accelerometers by Adaptive Thresholds in Mobile Devices](http://www.jcomputers.us/vol9/jcp0907-07.pdf)</li></ul> |

Additional references:

* [Automatic Fall Detection using Smartphone Acceleration Sensor](https://thesai.org/Downloads/Volume7No12/Paper_16-Automatic_Fall_Detection_using_Smartphone_Acceleration_Sensor.pdf)

* [Analysis of Android Device-Based Solutions for Fall Detection](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4570297/)