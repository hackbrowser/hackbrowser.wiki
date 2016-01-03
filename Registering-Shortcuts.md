Generally speaking, there are two ways to handle shortcuts in an Electron application. First option is to capture global shortcut keypress events using Electron's [global-shortcut](https://github.com/atom/electron/blob/master/docs/api/global-shortcut.md) module. The other option is to handle keypress events in each [BrowserWindow](https://github.com/atom/electron/blob/master/docs/api/browser-window.md). 

***
HackBrowser captures all shortcut events and calls appropriate handler from the main process using ipc messaging. Globally registered shortcuts will be captured no matter what window the user is focused at. 


```javascript
const electron = require("electron"); 
const app = electron.app; 
const globalShortcut = electron.globalShortcut; 

app.on("ready", function() {
  var ret = globalShortcut.register("CommandOrCtrl+n", function() {
    // open a new window here
  }); 
});
```
***
