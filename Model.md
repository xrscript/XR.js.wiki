# `Model()`

Add a 3D model.  See the [live demo](https://xrjs.dev/examples/objects/model/gltf.html)

```js

var beethoven = new XR.Model({
   file: '/assets/models/beethoven.obj',
   scale: [3,3,3],
   position:[0,5,0]
});
```

## Parameters
| Name | Type | Default | Description | 
| :-: | :-: | :-: | :-: | 
| **`file`** |  `string`| `obj` `fbx` `dae` `gltf` `3ds`  |  file path  |
| **`mtl`** | `string`|   | path to .mtl file (required for some .obj files) |
| **`scale`** | `float`| `float` or [x,y,z] `array` | scale the size |
| **`position`** | `array`| `[0,0,0]` | scale the size |
| **`rotation`** | `array`| `[0,0,0]` | rotate the object |


Supported file types  
[`3ds`](https://xrjs.dev/examples/objects/model/3ds.html) 
[`3mf`](https://xrjs.dev/examples/objects/model/3mf.html) 
[`amf`](https://xrjs.dev/examples/objects/model/amf.html) 
[`dae`](https://xrjs.dev/examples/objects/model/dae.html) 
[`fbx`](https://xrjs.dev/examples/objects/model/fbx.html) 
[`gltf`](https://xrjs.dev/examples/objects/model/gltf.html) 
[`obj`](https://xrjs.dev/examples/objects/model/obj.html) 
[`stl`](https://xrjs.dev/examples/objects/model/stl.html) 
[`vrm`](https://xrjs.dev/examples/objects/model/vrm.html) 
[`x`](https://xrjs.dev/examples/objects/model/x.html) 
[`xyz`](https://xrjs.dev/examples/objects/model/xyz.html) 