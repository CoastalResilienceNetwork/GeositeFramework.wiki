#### A plugin `launchpad` is included by default in the framework with a few special properties.

* If there is a `launchpad` key in the region.json config, this app will open by default.
* When closed, this app does not remain "active" in the sidebar


##### Configuration
The launchpad can be configured in two ways in the region.json, which can also be mixed together.  A pure configuration based approach can involve any of the following keys, which are all optional.  If they don't exist, those particular sections will not render.

* `title` (string): The main header in the launchpad
* `description` (string): A block of text or HTML that in rendered as the main body of the launchpad
* `plugins` (array): A list of plugins that get special call-outs to be launched.  The `plugins` list contains objects with `title`, `description` and `pluginName`, where `pluginName` is the name of the directory that the plugin resides in.
* `scenarios` (array): Just like `plugins` above but will execute a `saveCode` instead of a single pluginName
* `partners` (array): A list of objects which will render as partner logos.  Objects have the keys 
    * `logoPath`: A URL to the image of the logo 
    * `link`: A URL that will be loaded when clicking on the logo
    * `title`: Text to be displayed as a tooltip on the logo when hovering

Alternatively, you can add a key `html: true`, which will supersede any values in the `title` and `description` fields.  Instead, it will load up HTML content from the local path `Views/Shared/CustomLaunchPadContent.cshtml`.  Simply add a file in that directory of your region repo, and set `html: true` in the config and it will be loaded.  This can be coupled with `plugins`, `scenarios` and `partners` as well.

For truly custom launchpad implementations, remove the `launchpad` key from the configuration and implement a custom app to replace it. See https://github.com/CoastalResilienceNetwork/nyadaptation-region/blob/master/Views/Shared/CustomLaunchPadContent.cshtml for an example.

#### Overrides
Further customization can be supplied to a Launchpad instance by overriding some plugin settings.  Add any of the following keys to an `overrides.json` file in the region repo `plugins/launchpad` directory to set custom properties: `toolbarName`, `fullname`, `size` and `width`.

#### Create "Go To" maps

1. Open the app and navigate to the area of interest, set the preferred scenario, and add regional planning as necessary. 2. Once finished, click the Wrench icon on the right side of the screen below the zoom buttons 
3. Click Save & Share
4. Copy the contents from the line “Need the save code for this map? Get it here”
5. Open the region.json, remove the "pluginName", add the`scenarios` (array), and paste the save code as shown below:
               
               "plugins": [               
                   { 
                       "title": "<img src='img/flood_slr.png' hspace=10>Flood and Sea Level Rise",
                       "description": "Shows flooding potential",
                       "scenarios": "URL for Save Code"
                   }, 
