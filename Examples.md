### A few quick examples.

**Adding objects** [live demo](https://xrjs.dev/examples/objects/)
```js
import * as XR from '/XR.js';

var reality = new XR.Reality();

// add objects
var floor = new XR.Floor();
var box   = new XR.Box();
```

**Hand Tracking** [live demo](https://xrjs.dev/examples/hands/)
```js
import * as XR from '/XR.js';

var reality = new XR.Reality();

// setup hands
var hand = new XR.Hands();

// left hand
var left = hand[0];

// right hand
var right = hand[1];
```

**Lighting** [live demo](https://xrjs.dev/examples/objects/light/)
```js
import * as XR from '/XR.js';

var reality = new XR.Reality();

// basic light
var light1 = new XR.Light();

// green spotlight
var light1 = new XR.Hands({
    color:'green',
    type:'spotlight'
});
```

### Live demo
Go to https://xrjs.dev/examples/ to try the live demos.
