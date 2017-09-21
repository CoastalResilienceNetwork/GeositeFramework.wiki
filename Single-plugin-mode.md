**Note: Single plugin mode is still being actively developed. Currently, it is only available on the `develop` branch, and may break from time to time. Framework installations with single plugin mode activated should not yet be deployed to production.**

## Overview

Single plugin mode (also known as “super web app” mode) is a version of the framework in which only one plugin is available. This plugin will function as a standalone web app within a framework instance adapted specifically for this use case.

![image](https://user-images.githubusercontent.com/1042475/30707863-d7b904cc-9eca-11e7-906d-99a517b92ed3.png)

### Activating single plugin mode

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

### Setting the app title

In single plugin mode, the app title is set using the same configuration property as in normal mode, [titleMain](https://github.com/CoastalResilienceNetwork/GeositeFramework/wiki/Region.json-Settings#titlemain).

```json
"titleMain": {
    "text": "Single plugin mode sample title",
    "url": "http://www.nature.org"
},
```

### Detecting single plugin mode within a plugin

A plugin can determine if single plugin mode is active by checking the `singlePluginMode` app parameter available in a plugin's `initialize` function. Below is sample code from the [`main.js`](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/develop/src/GeositeFramework/sample_plugins/identify_point/main.js) file of the Identify Point plugin.

```js
...

initialize: function(frameworkParameters) {
    declare.safeMixin(this, frameworkParameters);

    if (frameworkParameters.app.singlePluginMode) {
        $(this.container).append('<h2>Welcome to single plugin mode!</h2>');
    }

    ...
```

### Configuring the help pane contents

Setting the contents of the help pane works much like [providing custom content for the launchpad](https://github.com/CoastalResilienceNetwork/GeositeFramework/wiki/Launchpad-(Get-Started)#configuration). Simply add a file at `Views/Shared/SinglePluginModeHelp.cshtml` in your region repo. This file be used to populate the help pane in Single Plugin mode.