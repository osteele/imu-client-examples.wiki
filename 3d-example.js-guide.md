In `3d-example.js`:

This code, inside the `setup` function:

```javascript
imuConnection.onSensorData((device) => {
  sensorData = device.data;
});
```

configures the IMU connection software so that whenever new data is received, it this:

```javascript
(device) => {
  sensorData = device.data;
}
```

is run in a context where `device` whose properties describes the device and its sensor values.

See [this page](https://github.com/osteele/imu-client-examples/wiki/sensor-data) for documentation of the values of `sensorData`. 

This code assigns a value to `sensorData`, which is a global variable. Code anywhere else in the program – for example, in the `draw` function – can read the value of this variable.

`draw` can be called before any sensor data is received. In this case the value of `sensorData` will be the special JavaScript value [`undefined`](https://developer.mozilla.org/en-US/docs/Glossary/undefined). It would in that case be an error to reference its properties, for example `sensorData.euler`. You can use an `if` statement to "guard" against this condition:

```javascript
if (sensorData) {
  // code that reads properties of sensorData
}
```

Alternatively, you can use an "early return":

```javascript
if (!sensorData) { return; }
// code that reads properties of sensorData
```