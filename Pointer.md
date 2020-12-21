# `Pointer()`
track what use is pointing at

in VR, it creates a raycaster on their controller  
in 2D, it tracks the mouse location

See the [live demo](https://xrjs.dev/examples/gamepad/pointer.html).

## Parameters
| Name | Type | Options | Description | 
| :-: | :-: | :-: | :-: | 
| **`type`** |  `string`| `2D` `3D`  |  type of pointer |
| **`length`** |  `float`|   |  length of pointer |
| **`action`** |  `functions `|   | function to call on click |

## Example
```js
// setup controller
var controller = new XR.Gamepad();

// setup pointer
new XR.Pointer({
   type: '3D',
   length: 10,
   action: myFunction,
   bind: controller.right
});
```

![](https://cs-wordpress-static-assets.s3.amazonaws.com/uploads/2019/09/1-RaycastInputHeader-small.jpg)