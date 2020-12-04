# XR.js 🥽  GitHub Wiki
**XR.js** seeks to make VR/AR web development easy.  

It wraps [Three.js](https://github.com/mrdoob/three.js/), [WebXR Device API](https://github.com/immersive-web/webxr#readme), [Gamepad API](https://github.com/w3c/gamepad), [Physijs](https://chandlerprall.github.io/Physijs/), [TweenJS](https://github.com/tweenjs/tween.js/) and [Socket.IO](https://github.com/socketio/socket.io) into one framework.  

The goal is to create a single framework to keep things simple for developers.  

# Table of Contents

## Introduction
* [About](About)
* [Getting Started](Getting-Started)
* [Installation](Install)
* [Examples](Examples)
* [Debugging](Debugging)

## General
* [Reality()](Reality) create a reality
* [Physics()](Physics) physics simulation
* [Animate()](Animate) animate objects
* [Locomotion()](Locomotion) move user

## Objects
* [Geometry](Geometry) basic objects
* [Model()](Loaders) load models
* [Light()](Light) lighting objects
* [Fog()](Fog) add fog to scene
* [Sky()](Sky) add a sky
* [Floor()](Floor) add a floor

## User Interface
* [Menu](Menu) menu UI objects
* [Text()](Text) render text
* [Splash()](Splash) show a splash screen
* [Button()](Button) single button
* [Dropdown()](Dropdown) dropdown menu

## Media
* [Audio()](Audio) create an audio source
* [Video()](Video) display a video
* [Image()](Image) display an image
* [SVG()](SVG) display an SVG

## Input
* [Gamepad()](Gamepad) gamepad controllers
* [Hands()](Hands) hand tracking
* [AudioIn()](AudioIn) audio input
* [Pointer()](Pointer) get when user is pointing at

## Multiplayer
* [Server()](https://github.com/joshstovall/XR.js/wiki/Server) start a server
* [Room()](https://github.com/joshstovall/XR.js/wiki/Room) create a room


# Getting Started 
To get things set up, first create a [`Reality()`](Reality). 
```js
// create a reality
var myReality = new XR.Reality();
```

Lets add a few [objects](objects) to our reality.
```js
// add objects
var floor = new XR.Floor();
var box   = new XR.Box();
```
To interact with the user, add a [`User()`](User).
```js
var user = new XR.User();
```
Now we can give them controllers, hands, or move them around the reality.

We can add controllers with [`Gamepad()`](Gamepad) or hands with [`Hands()`](Hands).
```js
// setup controllers
var controller = new XR.Gamepad();

// setup hands
var hand = new XR.Hands();
```