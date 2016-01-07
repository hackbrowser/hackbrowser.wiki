**Hackbrowser** is an open source, hackable browser that runs on [Electron](http://electron.atom.io/). Under the hood, it's using Node.js, Chromium, and V8 engine. The purpose of this application is simple - to let anyone hack the browser in any way. 

Although Selenium (with WebDriver) already enables browser automation, HackBrowser attempts to provide the full flexibility. Every part of logic is written in Javascript, and hacking the browser is as easy as opening the files in {hackbrowser-directory}/resources/app and editing them. When I say hacking, I'm not talking about customizing the theme of the browser. I mean 

Some example usages of this application may be:
* Track users' browsing data in a lab environment for research. 
* Automatically save images in a specific `<div>` element to local file. 
* Inject custom Javascript on every page. 