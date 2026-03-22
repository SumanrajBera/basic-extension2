# Basic components of extension
- **Mainfest file**: This is the most important file which contains the metadata and is compulsory for an extension. The manifest file must be in the root folder as when loading the package chrome searches for it first.
```
For chrome based extension these are required:
{
  "manifest_version": 3,
  "name": "Reading time",
  "version": "1.0",
  "description": "Add the reading time to Chrome Extension documentation articles"
}
Here the required keys are manifest_version, name and version.
```
- Icons: There are different icon sizes so we need to have in order for it to be properly visible on various pages

| Size | Reason                                             |
| ---- | -------------------------------------------------- |
| 16   | This size is for favicon and context menu          |
| 32   | This size is for window's version                  |
| 48   | This size is for extension's page                  |
| 128  | This size is for installation and chrome web store |
- Content Script: These live in an isolate world so that it doesn't interfere with the host page or other extensions.
```
"content_scripts":[ {
        "js": [
            "scripts/content.js"
        ],
        "matches": [
            "https://developer.chrome.com/docs/extensions/*",
            "https://developer.chrome.com/docs/webstore/*"
        ]
    }]
Here, js is for scripts and matches is for webpages where it can inject the scripts.
```
