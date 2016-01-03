Generally speaking, there are two ways to handle shortcuts in an Electron application. 

***

First option is to use Electron's [global-shortcut](https://github.com/atom/electron/blob/master/docs/api/global-shortcut.md) module to register global shortcuts. 

```
const electron = require("electron"); 
const app = electron.app; 
const globalShortcut = electron.globalShortcut; 

app.on("ready", function() {
  var ret = globalShortcut.register("CommandOrCtrl+n", function() {
    // open a new window here
  }); 
});
```

Globally registered shortcuts will be captured no matter what window a user is at. 


***
