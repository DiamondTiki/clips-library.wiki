There are several differences between Chrome and Firefox's implementation of JavaScript APIs for extensions. Check with this page and consider the differences between Chrome and Firefox before porting functionality between the master (Firefox) and the Chrome branch.

# List of source material for this article
* [MDN Page](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Chrome_incompatibilities) ([archive.org](https://web.archive.org/web/*/https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Chrome_incompatibilities))
* [Browser support for MDN APIs](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Browser_support_for_JavaScript_APIs) ([archive.org](https://web.archive.org/web/*/https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Browser_support_for_JavaScript_APIs))
* [manifest.json browser support](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json) ([archive.org](https://web.archive.org/web/*/https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json))

# General API differences
## Namespace
Chrome uses the "chrome.\*" namespace for Javascript APIs. Firefox uses the "browser.\*" namespace, but currently also provides the "chrome.\*" namespace for _partial_ compatibility. 

Firefox's "chrome.\*" namespace APIs seek to emulate Chrome's implementation. The most notable difference is that Firefox "browser.\*" event listeners use promises rather than callbacks.

Mozilla has developed a polyfill for using the "browser.*" namespace in extensions running in Chrome ([GitHub](https://github.com/mozilla/webextension-polyfill)), but it has issues and doesn't add Firefox-exclusive functionality to Chrome extensions.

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

# manifest.json differences
Chrome does not support the following manifest.json keys:
* `applications`
* `developer`
* `protocol_handlers`
* `sidebar_action`

Chrome differences in keys implementation
* `background` - the "persistent" key is required. Since Firefox does not support event pages, "persistent" should be present with a value of `true`
