## Overview

Single plugin mode (also known as “super web app” mode) is a version of the framework in which only one plugin is available. This plugin will function as a standalone web app within a framework instance adapted specifically for this use case.

### Configuration

This mode is activated by adding configuration to the [region.json](https://github.com/CoastalResilienceNetwork/GeositeFramework/wiki/Region.json-Settings) file.

A sample configuration looks like this:

```json
"singlePluginMode": {
    "active": true,
    "pluginFolderName": "identify_point"
}
```

If `active` is set to `true`, the framework will attempt to launch single plugin mode when a user accesses the site.

`pluginFolderName` must be set to one of the values in the [`pluginFolder`](https://github.com/CoastalResilienceNetwork/GeositeFramework/wiki/Region.json-Settings#pluginfolders) setting. If `pluginFolderName` is not set or is set to a value not present in the `pluginFolder` setting, single plugin mode will fail to load.