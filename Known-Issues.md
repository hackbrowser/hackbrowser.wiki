Known issues

* Protected contents from Netflix can't be played due to missing Widevine plugin.


> Chrome needs the Widevine Content Decryption Module (CDM) to play protected audio and video content using HTML5 media elements. 

Source: https://support.google.com/chrome/answer/6072728?hl=en
* Focusing on elements inside browser tabs is not functional due to multiple webContents in a single BrowserWindow. For example, navigating to [Google](http://www.google.com) with Chrome will immediately focus on the search input box. However, HackBrowser will not focus on the input box as expected. 
