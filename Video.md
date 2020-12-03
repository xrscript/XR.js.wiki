# `Video()`
Add a video to the reality.


## Parameters
| Name | Type | Options | Default | Description |
| :- | :-: | :-: | :-: | :-: |
| [**`type`**](#type) |`string`|`2D` `360`  | `2D` | type of video |
| **`file`** |  `string`| .mp4 or .webm file |  |  source file |
| **`scale`** |  `float`| | `1`  |  scale of screen |
| **`side`**|  `string`| `front` `back` `both`| `both` |  render video on which side |
| **`position`** |  `array`| [x,y,z] position | `[0,0,0]` | position of video |
| **`rotation`** |  `array`| [x,y,z] rotation | `[0,0,0]` | rotation of video |

#### `type`
`2D` will create a flat-screen TV  
`3D` will create a [`Sky()`](Sky) that surrounds the reality

## Example
**2D video** [live demo](https://xrjs.dev/examples/media/video.html)
```js
var options = {
   type:  '2D',
   file:  '/assets/video/movie.mp4',
   scale: 0.5,
   side:  'front'
}

var video = new XR.Video(options);
```
**360 video** [live demo](https://xrjs.dev/examples/media/video360.html)
```js
var options = {
   type:  '360',
   file:  '/assets/video/movie.mp4'
}

var video = new XR.Video(options);
```