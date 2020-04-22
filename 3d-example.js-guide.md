In `3d-example.js`:

## Sensor Data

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

## `draw`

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

[`orbitControl()`](https://p5js.org/reference/#/p5/orbitControl) causes the mouse or trackpad to move the camera around the 3D model.

The value of `sensorData.orientationMatrix` is an Array with 16 values. The p5.js `applyMatrix` function accepts 16 values. (Or four values, or nine values – but in this code, we have sixteen values.) It accepts them as an sixteen different values `applyMatrix(0.1, 0.2, 0.3, …)`, not as one Array value `applyMatrix([0.1, 0.2, 0.3, …])`. We could write out `applyMatrix(sensorData.orientationMatrix[0], sensorData.orientationMatrix[1], …)` but this is fragile and tedious. Instead, use `applyMatrix.call`, which converts an Array into a list of arguments.

## Fading the Model

The next code stanza (sequence of related lines of code) *fades* the model, if it stops sending data. `new Date - sensorData.receivedAt` is a Number that measures the number of milliseconds since the last data were received. `new Date - sensorData.receivedAt - 250` will be 250 less than this. It will have a value less than zero if data were received within the last quarter second (250 milliseconds); after that, it measures how much older than a quarter second old the data is.

`age = max(0, currentTime - sensorData.receivedAt - 250)` the value 0 if the data were received within the last quarter second; otherwise, it counts how much older the data is.

If `age` is the number of milliseconds (older than a quarter of a second), `age / 10` grows at one tenth this rate. (It counts the number of tens of milliseconds.) It is used so that the bunny fades more slowly.

`age` starts at 0, and increases indefinitely. `255 - age / 10` reverses the direction: it starts at 255 (and stays at 255 so long as the data is recent), and then decreases indefinitely. `max(5, 255 - age / 10)` is like `255 - age / 10`, except that it only decreases to a value of 5. No matter how old the data is, this expression never has a value less than 5.

`fill(…, alpha)` sets the fill color *and opacity* (the opposite of transparency) of the model. alpha = 255 is fully opaque; if the data is recent, the bunny is drawn with full opacity. alpha = 5 is 5 / 255 ≅ 20% opaque (or 80% transparent). The bunny slowly fades to this degree of transparency, once data stops arriving.