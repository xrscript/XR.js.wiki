# Intalling XR.js

To use **XR.js** in your project,  I reccomend you start by [cloning this repository](#clone-the-repo) and trying the examples.

It is installable via [npm](https://npmjs.com/package/@xrscript/XR.js), though I am not certain importing the library would correctly at this stage.

## Clone the repo
Clone the (latest) repository to a new folder named `XR`
```
git clone --depth 1 https://github.com/XRscript/XR.js XR
```

or intall via npm
`npm install @xrscript/XR.js`

## Basics
It import **XR.js** into HTML, add this script to your page
> Make sure to use `type="module"`
```js
<script type="module">
   import * as XR from '/XR.js';

   var myReality = new XR.Reality();
</script>

```