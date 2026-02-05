This page lists known issues with the ACX Tweaks extension and possible fixes. If you find a bug not listed here, please [raise an issue](https://github.com/Pycea/ACX-tweaks/issues).

### The extension only works when I click on the icon
If you are using Firefox, then by default extensions need to be explicitly enabled to automatically run. Right click the icon, then under "Extension Can Read and Change Data", choose "Always Allow on www.astralcodexten.com".

### Dark Reader doesn't work for old styling
In Firefox, the Dark Reader extension doesn't properly detect the application of old styling. This can be somewhat fixed by clicking the extension popup, clicking the More tab, and the setting the Theme generation mode to something else. The results aren't ideal, but are better than nothing.

### Everything is broken (< 2.0)
Over the years, Substack has changed significantly, and so the old version lost much of its functionality. Check your version in the bottom right corner of the popup. You may have to accept new permissions to update the extension, or you can force an update by removing and reinstalling it.

The new "host" permission is needed for www.astralcodexten.com to block the site from loading comments itself and build the comments manually, as well as affect the layout in other ways. This prevents a lot of the slow and laggy processing Substack does. The new permission will say something like "Access your data for www.astralcodexten.com". No data is gathered, and the extension code is unobfuscated (see the [Privacy Policy](https://github.com/Pycea/ACX-tweaks/wiki/Privacy-policy)).

### Individual comment threads don't work on Android (< 2.2)
Fixed in version 2.2.