# Objects


# Functions

show/hide object
```js
// create a box
var object = new XR.Box();

// show the box
object.show();

// hide the box
object.hide();
````


# Display
### `show()` show the object
```js
object.show();
```	
### `hide()` hide the object
```js
object.hide();
```	

# Color
### `color()` set the object color
```js
object.color('red');
```	

### `getColor()` get the object color
```js
object.getColor();
// {r: 1, g: 0, b: 0}
```	



# Position
### `position()` set object position
```js
object.position([0,4,0]);
```	

### `getPosition()` get object position
```js
object.getPosition();
// {x: 0, y: 4, z: 0}
```	

