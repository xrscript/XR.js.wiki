# `Animate()`

XR.js uses [**Tween.js**](https://github.com/tweenjs/tween.js/) for animations. (See the [Tween.js User Guide](https://github.com/tweenjs/tween.js/blob/master/docs/user_guide.md))


### Basic Use
## Example
**Rotation** [live demo](https://xrjs.dev/examples/animate/rotation.html)
```js
var box = new XR.Box();
new XR.Animate({
    at: box,
    rotation: { x: 0,  y: 0,  z: Math.PI },
    duration: 1000
});
```
**Scale**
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
**Opacity**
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
| [**`color`**](#color)       | color  | | `null` | end color |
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


#### `ease `

Options: `back` `bounce` `circ` `elastic` `cubic` `linear` `quad` `quart` `quint` `sine`

ease type
`in` `out` `inout`

See the [easing functions](https://www.createjs.com/demos/tweenjs/tween_sparktable)
https://www.createjs.com/docs/tweenjs/classes/Ease.html   

___ 
See the [live demo](https://xrjs.dev/examples/animation/).
