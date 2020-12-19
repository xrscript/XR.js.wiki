# `Compass()`

Uses phone magnetometer as a compass.  See the [live demo](https://xrjs.dev/examples/input/compass.html).

tracks orientation of the device as compared to the Earth coordinate frame

see [DeviceOrientationEvent](https://developer.mozilla.org/en-US/docs/Web/API/Window/deviceorientation_event) and [Orientation and motion data explained
](https://developer.mozilla.org/en-US/docs/Web/Guide/Events/Orientation_and_motion_data_explained)
## Example

```js
var compass = new XR.Compass();
```

## Parameters
| Name | Type | Default | Description | 
| :-: | :-: | :-: | :-: | 
| **`range`** | `array`| `0` to `1` | range |