There are several differences between Chrome and Firefox's implementation of JavaScript APIs for extensions. Check with this page and consider the differences between Chrome and Firefox before porting functionality between the master (Firefox) and the Chrome branch.

# List of source material for this article
* [MDN Page](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Chrome_incompatibilities) ([archive.org](https://web.archive.org/web/*/https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Chrome_incompatibilities))
* [Browser support for MDN APIs](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Browser_support_for_JavaScript_APIs) ([archive.org](https://web.archive.org/web/*/https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Browser_support_for_JavaScript_APIs))

# Major differences
## Namespace
Chrome uses the "chrome.\*" namespace for Javascript APIs. Firefox uses the "browser.\*" namespace, but currently also provides the "chrome.\*" namespace for _partial_ compatibility. Firefox's "chrome.\*" namespace APIs seek to emulate Chrome's implementation.

Mozilla has developed a polyfill for using the "browser.*" namespace in extensions running in Chrome ([GitHub](https://github.com/mozilla/webextension-polyfill)), but it has issues and doesn't add Firefox-exclusive functionality to Chrome extensions.

## Individual API differences
###  `notifications.create()`
This is not used in our extension
### `tabs.executeScript()` and `tabs.insertCSS()`
This is not used in our extension. To avoid the issue absolute extension URLs must be used. tabs.insertCSS() may be used in this extension in the future to style the XML Editor for a dark mode. tabs.executeScript() may be used for a re-implementation of window.decipher.__editor__ access via an injected page script rather than the Firefox-only wrappedJSObject.