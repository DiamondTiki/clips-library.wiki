There are several differences between Chrome and Firefox's implementation of JavaScript APIs for extensions. Check with this page and consider the differences between Chrome and Firefox before porting functionality between the master (Firefox) and the Chrome branch.

# List of source material for this article
* [MDN Page](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Chrome_incompatibilities) ([archive.org](https://web.archive.org/web/*/https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Chrome_incompatibilities))
* [Browser support for MDN APIs](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Browser_support_for_JavaScript_APIs) ([archive.org](https://web.archive.org/web/*/https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Browser_support_for_JavaScript_APIs))
* [manifest.json browser support](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json) ([archive.org](https://web.archive.org/web/*/https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json))

# API namespaces
Chrome uses the "chrome.\*" namespace for Javascript APIs. Firefox uses the "browser.\*" namespace, but currently also provides the "chrome.\*" namespace for _partial_ compatibility. 

Firefox's "chrome.\*" namespace APIs seek to emulate Chrome's implementation. The most notable difference is that Firefox "browser.\*" event listeners use promises rather than callbacks.

Mozilla has developed a polyfill for using the "browser.*" namespace in extensions running in Chrome ([GitHub](https://github.com/mozilla/webextension-polyfill)), but it doesn't add Firefox-exclusive functionality to Chrome extensions, only allows promise-based use of some APIs in Chrome.

# manifest.json differences
Chrome does not support the following manifest.json keys:
* `applications`
* `developer`
* `protocol_handlers`
* `sidebar_action`

Chrome differences in keys implementation
* `background` - the "persistent" key is required. 
* `version` - Chrome-compatible version formatting must be used - integers between 0 and 65535, both inclusive, separated by periods.

# Current Chrome-incompatible programming
The following elements of the Clips Library extension are not compatible with Chrome.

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


# Miscellaneous differences

## Individual API differences
###  `notifications.create()`
This is not used in our extension

### `proxy`
Chrome and Firefox implementations are different and should be considered incompatible with each other.

### `tabs.executeScript()` and `tabs.insertCSS()`
These are not used in our extension. 

Chrome requires absolute extension URLs for these. To avoid the issue, absolute extension URLs must be used in Firefox as well. 

`tabs.insertCSS()` may be used in this extension in the future to style the XML Editor for a "dark mode" implementation. `tabs.executeScript()` may be used for a re-implementation of window.decipher.__editor__ access via an injected page script and messaging, rather than the Firefox-only [wrappedJSObject](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Content_scripts#Accessing_page_script_objects_from_content_scripts).

### `webRequest`
This is not used in our extension.

Firefox has differences in public URL redirection, some system web requests don't fire events, and redirects to extensions pages require a Chrome-incompatible manifest.json entry.


### 'windows.onFocusChanged`
This is not used in our extension. 

Fires multiple times for a single focus change on Firefox.

## Minor differences
### Injected CSS URLs
* URLs in injected CSS files are resolved absolutely in Firefox, relatively to the CSS file in Chrome. 
* `web_accessible_resources` resources in Firefox use a randomized UUID and not the extension ID
* Requests in content scripts are relative to the extension in Firefox, the content page in Chrome
* There are differences in native messaging between brosers.

None of these are currently used in our extension.



# Firefox API elements unsupported in Chrome
The following specific Firefox API implementations are not compatible with Chrome and should be avoided when possible
* `browserAction.openPopup`
* `browsingData.RemovalOptions.hostnames`
* `clipboard.setImageData`
* `devtools.panels.onThemeChanged`
* `downloads.download.incognito`
* `extensionTypes.CSSOrigin`
* `history.addUrl.title`
* `history.addUrl.transition`
* `history.addUrl.visitTime`
* `history.onTitleChanged`
* `management.uninstallSelf.dialogMessage`
* `menus.ContextType.bookmark`
* `menus.ContextType.password`
* `menus.ContextType.tab`
* `menus.ContextType.tools_menu`
* `menus.OnClickData.bookmarkId`
* `menus.OnClickData.linkText`
* `menus.OnClickData.modifiers`
* `menus.create.command`
* `menus.create.command`
* `menus.create.icons`
* `notifications.onShown`
* `pageAction.openPopup`
* `privacy.network.peerConnectionEnabled`
* `privacy.websites.firstPartyIsolate`
* `privacy.websites.resistFingerprinting`
* `privacy.websites.trackingProtectionMode`
* `runtime.Port.error`
* `runtime.getBrowserInfo`
* `sessions.forgetClosedTab`
* `sessions.forgetClosedWindow`
* `sessions.getTabValue`
* `sessions.getWindowValue`
* `sessions.removeTabValue`
* `sessions.removeWindowValue`
* `sessions.setTabValue`
* `sessions.setWindowValue`
* `tabs.PageSettings`
* `tabs.Tab.cookieStoreId`
* `tabs.Tab.isArticle`
* `tabs.Tab.isInReaderMode`
* `tabs.Tab.lastAccessed`
* `tabs.insertCSS.cssOrigin`
* `tabs.print`
* `tabs.printPreview`
* `tabs.toggleReaderMode`
* `webNavigation.onCreatedNavigationTarget.windowId`
* `webRequest.ResourceType.*` (various resource types are not supported)
* `webRequest.StreamFilter`
* `webRequest.filterResponseData`
* `windows.Window.title`
* `windows.update.titlePreface`

The following APIs are specific to Firefox and not supported in Chrome
* `browserSettings`
* `contextualIdentities`
* `find`
* `pkcs11`
* `proxy`
* `sidebarAction`
* `theme`

