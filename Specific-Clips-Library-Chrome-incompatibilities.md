# Current Chrome-incompatible programming
The following elements of the Clips Library extension are not compatible with Chrome.

For general information on the differences between Chrome and Firefox see: [General Chrome incompatibilities](https://github.com/DiamondTiki/clips-library/wiki/General-Chrome-incompatibilities)

All incompatibilities stemming from the fact that Firefox APIs are promise-based and Chrome ones are callback based may be resolved using Mozilla's polyfill developed for that purpose. Otherwise messaging and storage interactions need to be re-written with callbacks.

# Namespace
The extension uses the "browser.\*" namespace. Chrome compatibility may be achieved by either changing line 1 of background.js from `var api = browser;` to `var api = chrome;` or using Mozilla's polyfill. ([GitHub](https://github.com/mozilla/webextension-polyfill))

# manifest.json
`sidebar_action` should be removed for the Chrome branch

`background` - the "persistent" key should be present and set to `true` so it works identically in both Chrome and Firefox (Firefox does not support Chrome's event pages)

# background.js 

### event listeners
The context menu and runtime listeners currently use `sendResponse`. They should be converted to async respond using Promises. sendResponse works kind of like a callback, but not sufficiently for it to work on Chrome. (This may be polyfill specific - [Mozilla polyfill issue](https://github.com/mozilla/webextension-polyfill/issues/16))

### `storage` API
Firefox's storage API uses promises, while Chrome's uses callbacks.

### Context menus
The context menu API has been renamed `menus` in a divergence from the Chrome APIs. It is currently still available as `contextMenus` in Firefox, for now.

Icons for submenus and items in the context menu, due to be re-implemented into the extension soon, are not compatible with Chrome. It remains to be seen whether `icons` in `contextMenus.create` would cause a problem in Chrome.

### `clipboard` API
Clipboard reading, which is due to be re-implemented in Clips Library very soon, is only available in Firefox. There is an experimental implementation in Chrome's dev branch, so it may be possible to use there in the future.

### Sidebar
Sidebars are only available in Firefox. For maximum compatibility in Chrome, the sidebar logic should be disabled and relevant manifest.json keys removed from the Chrome branch.

### `replaceTabText`
`replaceTabText`'s text getting is written with `tabs.sendMessage` promises in mind, rather than callbacks.

### `windows.create`
The panel opener uses the promise-based `.catch` to log any errors in opening a panel.

# options.js
Getting and setting options is promise-based in Firefox.

# selection.js
### Event listener
The `runtime` message listener also uses sendResponse. It should be re-written to resolve the returned promise instead, with the message.

### `window.wrappedJSObject`
The text getter function uses `window.wrappedJSObject` to access the CodeMirror editor instance in the XML Editor case. `window.wrappedJSObject` is not available in Chrome. 

For maximum Chrome compatibility, the script should be written to inject a page script into the XML Editor page, have the page script access `window.decipher.__editor__` and message it to the content script ([MDN Article](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Content_scripts#Communicating_with_the_web_page))




# panel.js

### Command information
Clip command information is passed to the panel via `runtime.sendMessage` and is promise-based. Getting the extension options is also promise-based

### Closing the panel
closing the various panels (currently in individual .js files for each types) is done using the `tabs` API, where getting the current tab is promise-based.

## Sidebar
Sidebars are not supported in Chrome. Sidebar logic should be disabled in the Chrome branch




