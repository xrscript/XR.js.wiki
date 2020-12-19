# `Animate()`

XR.js uses [**Tween.js**](https://github.com/tweenjs/tween.js/) for animations. 

See the [live demos](https://xrjs.dev/examples/animation/).

## Example
**Rotation** ([demo](https://xrjs.dev/examples/animate/rotation.html))
```js
var box = new XR.Box();
new XR.Animate({
    at: box,
    rotation: { x: 0,  y: 0,  z: Math.PI },
    duration: 1000
});
```
**Scale**  ([demo](https://xrjs.dev/examples/animate/scale.html))
```js
var myBox = new XR.Box();
new XR.Animate({
    at: myBox,
    scale: {x: -3, y: -3, z: -3},
    repeat: Infinity,
    yoyo: true,
    delay:1000
});
```
**Opacity** ([demo](https://xrjs.dev/examples/animate/opacity.html))
```js
var myBox = new XR.Box();
new XR.Animate({
    at: myBox,
    opacity: 0,
    duration:1000
});
```

## Parameters
| Name | Type | Options | Default | Description |
| :- | :-: | :-: | :-: | :-: |
| [**`type`**](#type) |  `string`| `absolue` `relative`| `0`| see below|
| [**`velocity`**](#velocy) | `bool`| | `false`| if true, object will continue moving after the transofrmation |
| [**`at`**](#at) |  `object` or `array`| | | which object(s) to apply the animation |
| [**`repeat`**](#repeat) | int| | `0`| number of times to repeat |
| [**`yoyo`**](#yoyo) |  bool| | `false`| repeat animation yoyo style |
| [**`delay`**](#delay) | int| | `0`| on-set delay (ms) |
|  |  |  |  |  |
| [**`ease`**](#ease)           | string| `back` `bounce` `circ` `cubic` `elastic` `exponential` `linear` `quad` `quart` `quint` `sine` | `linear`| ease type |
| [**`direction`**](#direction) | string| `in` `out` `inout` | `intout`| ease direction |
|  |  |  |  |  || [**`color`**](#color)       | color  | | `null` | end color |
| [**`position`**](#position) | vector | | `null` | end position |
| [**`rotation`**](#rotation) | vector | | `null` | end rotation |
| [**`opacity`**](#opacity)   | vector | | `null` | end opacity |

## Parameters


#### `type`
Options: `absolute` `relative`
##### `absolute`

this would move an object to (4,0,0) coordinates
```
type: 'absolute'
position:{ x: 4, y: 0, z: 0 }
```
##### `relative`
this would move an object right 4 units, reguardles of its starting position
```
type: 'relative',
position:{ x: 4, y: 0, z: 0 }
```

#### `velocity`
if true, object will continue moving after the transofrmation according to linear & angular velocity

#### `ease`
Options: `back` `bounce` `circ` `cubic` `elastic` `exponential` `linear` `quad` `quart` `quint` `sine`

see [TweenJS easing graphs](https://sole.github.io/tween.js/examples/03_graphs.html)

#### `direction`
Options: `in` `out` `inout`  
See the [easing functions](https://www.createjs.com/demos/tweenjs/tween_sparktable)