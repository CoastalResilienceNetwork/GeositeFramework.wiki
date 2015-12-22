The Geosite Framework uses a custom, bundled version of ESRI JavaScript (JS) API that includes Dojo and many of the modules that are used throughout the core framework and site plugins.

This bundle was created with the [ArcGIS API for JavaScript Web Optimizer](http://jso.arcgis.com/). Using the bundle instead of the standard version of the ESRI JS API file significantly reduces the number of requests that are made for ESRI JS API and Dojo modules. This results in faster loading for framework sites.

The bundle only includes modules that are explicitly added to the bundle. If a component that isn't the bundle is used in the framework, the code should still work. This is because in addition to the bundled file, all of the Dojo and ESRI JS API components are made available on the the same CDN that the bundle is served from.

However, the bundle should be updated each time new libraries are used in the framework or any of the it's plugins. Additionally, there are some [coding patterns](#coding-patterns-to-avoid) that should be avoided to keep the number of requests down.

## When to update the bundle

When developing new functionality in the framework or it's plugins, keep an eye on the number of JS requests that are made to arcgis.com, using the Chrome Developer Tools network tab. If you start to see new modules being requested, compared to what was being requested when you started development, you should update the bundle.

## Bundle update procedure

The [instructions](https://developers.arcgis.com/javascript/jshelp/inside_web_optimizer.html) provided by ESRI for the JS optimizer cover the basics of how to use the tool. Please read that document before reading this guide. Only the steps specific to the Geosite Framework bundle will be documented here.

Go to the [optimizer tool](http://jso.arcgis.com/) and start a new build.

The format of the bundle name is `geosite-vX.X.X`. This follows [Semantic Versioning](http://semver.org/). Check the version currently used in the Geosite Framework by looking at the line in [Index.cshtml](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/master/src/GeositeFramework/Views/Home/Index.cshtml) that imports the the API, increment the bundle version, and use this as the bundle name.

Select version 3.15 of the ESRI JS API. Click the tab titled "Upload Module List". Upload the [js_requirements.txt](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/master/js_requirements.txt) file that is stored at the root of the Geosite Framework repoistory.

![screen shot 2015-12-22 at 9 49 27 am](https://cloud.githubusercontent.com/assets/1042475/11957834/0edcda2c-a892-11e5-840e-df2f00b16231.png)

When the text file is uploaded, a modal will likely appear with a message that indicates some of the modules couldn't be added. Ignore this (these are modules that are listed as dependencies from the previous build, but for some reason can't be found). It does not seem to impact the build.

On the next screen, search for and add the new modules that are needed. The easiest way to find the correct modules is to use the Chrome Developer Tools network tab. Filter for only "JS" files that are requested from "arcgis.com". Use the name of the module and the request path to find the correct module(s) to include in the bundle.

![screen shot 2015-12-22 at 10 03 12 am](https://cloud.githubusercontent.com/assets/1042475/11958058/7fdf4dd0-a893-11e5-9cd2-6cdc9b4e7372.png)

Once you had added all of the new modules, click the "Advanced Optimizations" link. **Important**: Uncheck "Strip Legacy Loader Support". Leaving this checked with remove the ability to do  `dojo.require(moduleName)`, which is needed to support older plugins. Check "Omit Unused Packages" to keep the size of the bundle to a minimum. Do not check the other two checkboxes under "Optimizations". Uncheck the "All" checkbox next to "Select locales to build", and only check the boxes for "English (en)" and "Spanish (es)". After verifying that you've completed the above steps, click "Build".

![screen shot 2015-12-21 at 4 40 29 pm](https://cloud.githubusercontent.com/assets/1042475/11958267/d44f0602-a894-11e5-941e-236d6a30847b.png)

When the build is finished, click the button to upload the bundle to the ESRI CDN. When the upload is finished, use the provided URL to update the bundle used in the framework. This involves editing `Index.cshtml` and updating the path to the JavaScript **and CSS**. The CSS follows the same URL structure, except replace `dojo/dojo.js` with `esri/css/esri.css`. See this [example commit](https://github.com/caseypt/GeositeFramework/commit/23c2007a348b2ad5fa19da5238ece54f2f5116e9) that updates the bundle.

Reload the Geosite Framework and verify that the site functions and the number of JS requests to arcgis.com have been reduced. If there are still extra requests being made, try following this procedure again and adding the remaining modules to the bundle. If the requests were reduced, go back to the JS optimizer. We'll use the output from the tool to update the `js_requirements.txt` file.

On the page where the bundle URL was provided, click the "View Layer Dependencies" link.

![screen shot 2015-12-22 at 10 23 02 am](https://cloud.githubusercontent.com/assets/1042475/11958651/f908931c-a896-11e5-965c-635463bc7069.png)

In the modal that opens, copy the list of modules and paste them over the contents of the requirements file.

![screen shot 2015-12-22 at 10 23 10 am](https://cloud.githubusercontent.com/assets/1042475/11958663/0d02f416-a897-11e5-8ebf-4881d29ee65f.png)

To verify the changes to this file, look at the diff using git. There should only be additional modules added, and no modules removed (unless of course, you removed some modules from the bundle that were no longer needed).

Add a commit that captures the changes to the requirements file.

## Coding patterns to avoid

By avoiding the coding patterns highlighted below, you ensure that the required modules are loaded from the bundled file and are not requested individually.

#### dojo.require

Requiring this module relies on the legacy Dojo loader, which is deprecated. Required modules should be added to the top-level `define` or `require` statement in each file the requires the module. An example is below.

Before
```js
define(["esri/map"], function() {
  dojo.require("esri.layers.wms");
  
  ...
});
```

After
```js
define(["esri/map", "esri/layers/WMSLayer"], function() {
  ...
});

```

#### esri.nameSpace.method()

Don't use the global `esri` or `dojo` objects. Require the specific module in the file's `define` or `require` statement and the module should be used directly. An example is below.

Before
```js
require(["esri/map"], function(Map) {
  var layer = new esri.layers.WMSLayer('http://example.com/layer/url');
  
  ...
});
```

After
```js
require(["esri/map", "esri/layers/WMSLayer"], function(Map, WMSLayer) {
  var layer = new WMSLayer('http://example.com/layer/url');
  
  ...
});

```

## Common bundle problems

#### Error: dojo.require is not a function

The option to remove legacy loader support was not unchecked. You can verify this by searching for `dojo/_base/loader` in the list of layer dependencies for the bundle. If this module is not included, rebuild the bundle and make sure to uncheck the option to remove to remove legacy loader support under "Advanced Optimizations".