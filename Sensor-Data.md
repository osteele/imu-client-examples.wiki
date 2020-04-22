`imuConnection.onSensorData(callback)` expects an argument whose value is a function that is called whenever the connected device sends a new value.

The function is called with a single argument, whose value is a [JavaScript Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_Objects) (also see [this page](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Basics)) 

For example, `imuConnection.onSensorData((device) => console.log(device))` would cause each value to be printed to the Developer Console.

`device` has a value that looks like this:

```javascript
{
  "receivedAt": 1587565770350,
  "calibration": 0,
  "euler": [-175.12678252246425,25.522694631555034,21.2841209384548],
  "quaternion": [0.22454833984375,-0.95941162109375,-0.17071533203125,0],
  "orientationMatrix": […],
}
```

`receivedAt` is the time, in milliseconds, when the value was received. You can compare this to the value of `new Date` to see how old the data is. For example, if `new Date - data.receivedAt > 1000`, the data is more than a second old.

`calibration` is a number from 0 (uncalibrated) to 3 (fully calibrated). There is some more information about calibration [here](https://learn.adafruit.com/adafruit-bno055-absolute-orientation-sensor/device-calibration#interpretting-data-6-3).

The properties `euler`, `quaternion`, and `orientationMatrix` are three different ways of describing the sensor's orientation (how it has been rotated relative to a reference position):

`euler` is an Array of three values that represent, in degrees of rotation, the [Euler angles](http://www.chrobotics.com/library/understanding-euler-angles) (pitch, roll, and yaw) of the sensor.

`quaternion` is an Array of four values that describe the same rotation. Three of these are the x, y, and z values of a three-dimensional vector from the center of the sensor to another point. This vector specifies an axis of rotation. Unlike the Euler angles, that specify rotation relative to axes that traverse the width, length, and height of the sensor chip, this quaternion vector may point in any direction. The fourth value is the angle, in radians, that the sensor has been rotated around this axis, relative to a reference position. (This is a simplification of these numbers and the "rotation" angle is actually half the object rotation, because using this representation this makes some math come out amazingly well.)

`orientationMatrix` is an Array that represents a mathematical `[matrix](https://en.wikipedia.org/wiki/Matrix_(mathematics))`. A matrix is the third way to represent an object's orientation. This value is suitable as the argument to the p5.js function [applyMatrix](https://p5js.org/reference/#/p5/applyMatrix).