# `Gamepad()`
Interact with the user controllers.  This is a way to interact with the [Gamepad API](https://developer.mozilla.org/docs/Web/API/Gamepad_API/Using_the_Gamepad_API).

Right now, it works with the Oculus controllers.  Evenutally would like to add support for non-VR controllers as well.


## Use
create controller
```js 
var controller = new XR.Gamepad();
```


get the right or left controller
```js
var leftController  = controller.left;
var rightController = controller.right;
```

get joystick
```js
// left joystick
var joystick = controller.left.joystick;
```

get the buttons
```js
var aButton  = controller.button.a;
var bButton  = controller.button.b;
var xButton  = controller.button.x;
var yButton  = controller.button.y;
```

get the trigger or grips
```js
// get the left grip
var grip = controller.left.grip;
var trig = controller.left.trigger;
```
