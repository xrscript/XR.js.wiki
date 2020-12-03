# `Audio()`
Create an audio source.
```js
var options = {
     file:'/assets/audio/mahsiv.mp3',
     gain: 1,
     loop: true,
     detune: 1200
}
var audio = new XR.Audio(options);
```

See the [live demo](https://xrjs.dev/examples/media/audio.html).

## Parameters
| Name | Type | Default | Options | Description | 
| :-: | :-: | :-: | :-: |  :-: | 
| **`analyser`** |  `bool`|  `false` | |  analyser on or off |
| **`file`** |  `string`|   | mp3, wav, ogg |  source file |
| **`gain`** |  `float`| `1`  | `0` to `1`|  audio gain |
| **`loop`** |  `bool `|  `false` |  | loop on or off |
| **`detune`** |  `int `|  `1200` |  | detune amount (100 is a semitone, 1200 is an octave) |
| **`rate`** |  `int `|  `1` |  | playback speed (`2` is twice as fast) |
| **`distance`** |  `float `|  |  | distace the audio will emit |
| **`rolloff`** |  `float `|   |  | amount of curve on the frequency roll off |
| **`type`** |  `string `| `spatial`| `spatial` or `omni` | type of audio source |

