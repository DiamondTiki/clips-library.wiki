# Current Chrome-incompatible programming
The following elements of the Clips Library extension are not compatible with Chrome.

For general information on the differences between Chrome and Firefox see: [General Chrome incompatibilities](https://github.com/DiamondTiki/clips-library/wiki/General-Chrome-incompatibilities)

All incompatibilities stemming from the fact that Firefox APIs are promise-based and Chrome ones are call-back based may be resolved using Mozilla's polyfill developed for that purpose

## Namespace
The extension uses the "browser.\*" namespace. Chrome compatibility may be achieved by either changing line 1 of background.js from `var api = browser;` to `var api = chrome;` or using Mozilla's polyfill. ([GitHub](https://github.com/mozilla/webextension-polyfill))

## background.js 

### event listeners
The context menu and runtime listeners currently use sendResponse. They should be converted to async respond using Promises. Chrome compatibility would be achieved using the Mozilla's polyfill or by rewriting the listeners to use callbacks instead

### `storage` API
Firefox's storage API uses promises, while Chrome's uses callbacks. Chrome compatibility would be achieved using the Mozilla's polyfill or by rewriting the change listeners and options setters to use callbacks instead.


### `clipboard` API
Clipboard reading, which is due to be re-implemented in Clips Library very soon, is only available in Firefox. There is an experimental implementation in Chrome's dev branch, so it may be possible to use there in the future.

### Sidebar
Sidebars are only available in Firefox. For maximum compatibility in Chrome, the sidebar logic should be disabled and relevant manifest.json keys removed from the Chrome branch.

### `replaceTabText`
`replaceTabText`'s text getting is written with `tabs.sendMessage` promises in mind, rather than callbacks.

### `windows.create`
The panel opener uses the promise-based `.catch` to log any errors in opening a panel.

## selection.js
### Event listener
The `runtime` message listener also uses sendResponse. It should be re-written to resolve the returned promise instead, with the message.

### `window.wrappedJSObject`
The text getter function uses `window.wrappedJSObject` to access the CodeMirror editor instance in the XML Editor case. `window.wrappedJSObject` is not available in Chrome. 

For maximum Chrome compatibility, the script should be written to inject a page script into the XML Editor page, have the page script access window.decipher.__editor__ and message it to the content script ([MDN Article](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Content_scripts#Communicating_with_the_web_page))

## options.js
Getting and setting options is promise-based in Firefox.


## panel.js

### Command information
Clip command information is passed to the panel via `runtime.sendMessage` and is promise-based. Getting the extension options is also promise-based

### Closing the panel
closing the various panels (currently in individual .js files for each types) is done using the `tabs` API, where getting the current tab is promise-based.

## Sidebar
Sidebars are not supported in Chrome. Sidebar logic should be disabled in the Chrome branch




