# `Locomotion()`
Move the [`User()`]() around their [`Reality()`]().
```js
// create a user
var user = new XR.User();

// add locomotion
new XR.Locomotion({
    at: user,
    type:'fly',
    direction: controller[0].orientation(),
    speed:     controller[0].grip(), 
});
```
# Parameters
| Name | Type | Options | Description | 
| :-: | :-: | :-: | :-: | 
| **`at`**        | object |             | object to move |
| **`type`**      | string |  [`fly`](#fly) [`teleport`](#teleport) [`walk`](#walk) | mode of transport |
| **`direction`** | object |   | object to bind direction  |
| **`speed`**     | object |   | object to bind speed |

# Options
#### `fly`
move in 3 dimensions
```js
new XR.Locomotion({
    type:'play',
    bind: controller.right.trigger,
});
```
#### `teleport`
point & click style 
```js
new XR.Locomotion({
    type:'teleport',
    bind: controller.right.trigger,
});
```
#### `walk`
move along a plane
```js
new XR.Locomotion({
    type: 'walk',
    bind: controller.left.joystick
});
```

# Links
* [Animal Locomotion](https://en.wikipedia.org/wiki/Animal_locomotion)
* [Do the Locomotion: The 19 Ways You Walk and Run in VR Games](https://tomshardware.com/picturestory/807-virtual-reality-games-locomotion-methods.html)
* [Lessons Learned From Five Years of VR Locomotion Experiments](https://www.gamasutra.com/blogs/PaulWhite/20180420/316170/Lessons_Learned_From_Five_Years_of_VR_Locomotion_Experiments.php)
* [Locomotion Methods](https://xinreality.com/wiki/Locomotion)
[VR Locomotion in the New Era of Virtual Reality: An Empirical Comparison of Prevalent Techniques](https://doi.org/10.1155/2019/7420781)


See the [live demo](https://xrjs.dev/examples/locomotion/walk.html).
