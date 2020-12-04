#  Debug via USB
Set up port forwarding to run and debug the Oculus Browser on your desktop.  

> First, turn on Developer mode from the Oculus mobile app

## Google Chrome (desktop)
  Go to **`chrome://inspect/#devices`**
 
 Check *Discover USB devices* & *Discover network targets*

Click ***Port forwarding...***
  * Add  `9999`   `localhost:8888`
  *  Check `Enable port forwarding`
  
Click ***Configure...***
  *  Add `localhost:9999`
    
# Oculus

*  Open *Oculus Browser*
* Go to `localhost:9999`
> Now the Oculus should appear in the Chrome window under *Remote Target*.  Click  ***inspect*** to debug the Oculus Browser window.

For more info, see [Debug Your Browser Content](https://developer.oculus.com/documentation/oculus-browser/browser-remote-debugging/#start-a-remote-debugging-session-with-chrome-developer-tools)