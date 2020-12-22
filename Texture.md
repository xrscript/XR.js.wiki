Add texture to an object


## types of texture maps
* alpha
* ambient
* bump
* color 
* displacement
* emisssive(glow)
* environment (reflection)
* roughness (reflection sharpness, inverse of glossiness)

## Example
to import textures, add a folder to your file directory
```
assets
└─ textures
│   └─ gravel
│   │   │ ambient.png
│   │   │ color.png
│   │   │ displacement.png
│   │   │ id.png
│   │   │ normal.png
│   │   │ roughness.png
│   └─ wood
│       │ bump.png
│       │ color.png
│       │ roughness.png
```

create a box, and add the gravel texture
```js
new XR.Box({
    texture:'/assets/textures/gravel'
})
```
---

See [CC0 Textures](https://cc0textures.com/) for free textures!