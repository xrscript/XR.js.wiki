# `Sky()`

Create a [skybox](https://en.wikipedia.org/wiki/Skybox_(video_games)).

```js
var options = {
   mode: 'skybox',
   source: '/assets/movie.mp4'
}
var skybox = new XR.Sky()
```

### `mode`
`skybox`, `cubemap`, `depth`

* `skybox` (equirectangular representation, single image)
* `cubemap` (2D representation of a box, six images)
* `depth` (uses a  depth map)

## skybox  ([demo](https://xrjs.dev/examples/objects/sky/skybox.html))
a single image 

![skybox](https://upload.wikimedia.org/wikipedia/commons/thumb/1/18/Rheingauer_Dom%2C_Geisenheim%2C_360_Panorama_%28Equirectangular_projection%29.jpg/320px-Rheingauer_Dom%2C_Geisenheim%2C_360_Panorama_%28Equirectangular_projection%29.jpg)
```js
new XR.Sky({
  type: 'skybox',
  file : '/assets/img/earth.jpg'
});

```
## cubemap ([demo](https://xrjs.dev/examples/objects/sky/cubemap.html))

![skybox](https://upload.wikimedia.org/wikipedia/commons/thumb/0/09/Women%27s_Cross_Country_5KM_Relay_CubeMap_360.png/320px-Women%27s_Cross_Country_5KM_Relay_CubeMap_360.png)
 

#### `file`

can be an array of images, or the path to a folder of images.

in your folder, include 6 files
`nx.jpg` `ny.jpg` `nz.jpg` `px.jpg` `py.jpg` `pz.jpg`

```js
new XR.Sky({
  type: 'cubemap',
  file : [
    '/assets/img/px.jpg',
    '/assets/img/nx.jpg',
    '/assets/img/py.jpg',
    '/assets/img/ny.jpg',
    '/assets/img/pz.jpg',
    '/assets/img/nz.jpg',
  ]
});
```

## depth ([demo](https://xrjs.dev/examples/objects/sky/depth.html))
use 360 panoramas with depth maps to apply vertex displacement and create 6 degrees of freedom 360 panoramic environment.

![depth](https://raw.githubusercontent.com/mrdoob/three.js/d7eaacd26cea9aa7df30a448be9112975e57bf3f/examples/textures/kandao3.jpg)

![depth](https://raw.githubusercontent.com/mrdoob/three.js/d7eaacd26cea9aa7df30a448be9112975e57bf3f/examples/textures/kandao3_depthmap.jpg)
```js
new XR.Sky({
  type: 'depth',
  file : ['image.jpg', 'depthmap.jpg']
})
```
