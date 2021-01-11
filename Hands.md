# `Hands()`
Hand Tracking
```js
new XR.Hands();
```
See the [live demo](https://xrjs.dev/examples/hands/).



### Fingers

address a specific bone

```js
var bone1 = hand.left.pinky.metacarpal
var bone2 = hand.left.pinky.proximal
var bone3 = hand.left.pinky.intermediate
var bone4 = hand.left.pinky.distal
var bone5 = hand.left.pinky.tip
```



## bones

|thumb |index |middle|ring|pinky| |
|:-:   |:-:|:-:|:-:|:-:|:-:|
| |1|2|3|4| tip|
|0|1|2|3|4|distal |
|0|1|2|3|4|intermediate |
|0|1|2|3|4| Proximal |
|0|1|2|3|4| Metacarpal |



![](https://www.w3.org/TR/webxr-hand-input-1/images/hand-layout.svg)


Getting the Hand Characteristics
A hand is described by its handedness, position, orientation, posture, and motion:

isRight, isLeft — Whether the hand is a left or a right hand.
Palm Position — The center of the palm measured in millimeters from the Leap Motion origin.
Palm Velocity — The speed and movement direction of the palm in millimeters per second.
Palm Normal — A vector perpendicular to the plane formed by the palm of the hand. The vector points downward out of the palm.
Direction — A vector pointing from the center of the palm toward the fingers.
grabStrength, pinchStrength — Describe the posture of the hand.
Motion factors — Provide relative scale, rotation, and translation factors for movement between two frames.



or
https://www.w3.org/TR/webxr-hand-input-1/#skeleton-joints-section
Skeleton joint	Skeleton joint index
Wrist	0
Thumb	Metacarpal	1
Proximal Phalanx	2
Distal Phalanx	3
Tip	4
Index finger	Metacarpal	5
Proximal Phalanx	6
Intermediate Phalanx	7
Distal Phalanx	8
Tip	9
Middle finger	Metacarpal	10
Proximal Phalanx	11
Intermediate Phalanx	12
Distal Phalanx	13
Tip	14
Ring finger	Metacarpal	15
Proximal Phalanx	16
Intermediate Phalanx	17
Distal Phalanx	18
Tip	9
Little finger	Metacarpal	20
Proximal Phalanx	21
Intermediate Phalanx	22
Distal Phalanx	23
Tip	24


https://www.w3.org/TR/webxr-hand-input-1/#xrhand-interface