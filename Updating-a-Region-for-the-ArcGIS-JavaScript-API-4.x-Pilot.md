The [GeositeFramework's ArcGIS JavaScript API 4.x Pilot branch](https://github.com/CoastalResilienceNetwork/GeositeFramework/tree/js-api-4x-pilot) includes updates to make the framework compatible with [Version 4 of the ArcGIS JavaScript API](https://developers.arcgis.com/javascript/).

The new ArcGIS JS API features support for 3D maps. It also adjusts the names of some modules and deprecates a few features previously supported in Version 3. You can find [Version 4's documentation on the ArcGIS Developers' site](https://developers.arcgis.com/javascript/latest/guide/index.html).

Here's a summary of the changes required to build a region against the GeositeFramework pilot branch:

#### Updating Plugins for API Compatibility

Version 4 of the ArcGIS JS API includes significant breaking changes from Version 3, including both updates to module names and deprecation of support for some Version 3 features.

Plugins which use ArcGIS API methods and modules renamed or removed in 4.x are incompatible with the pilot branch and must be updated in order to work. The ArcGIS JS API documentation [summarizes API differences and outlines the migration path from Version 3 to Version 4](https://developers.arcgis.com/javascript/latest/guide/migrating/index.html) and also offers a [Functionality matrix comparing modules in Version 3 and Version 4 side-by-side](https://developers.arcgis.com/javascript/latest/guide/functionality-matrix/index.html).

#### Enabling Dynamic Map Layer Support for Regional Planning

To enable per-layer opacity settings on map layers used in the `regional-planning` plugin, the AGS service must be configured to turn on the "Supports Dynamic Layers" option for the service. This option is available on ArcGIS Server 10.1 or greater.

Dynamic layer support can be enabled on the map service's "Manage Services" screen in ArcGIS Server Manager. From that screen:

* select the "Capabilities" tab
* find the "Dynamic Workspaces" header 
* select the option to "Allow per request modification of layer order and symbology"

#### Using Shortcodes for Vector Tile Basemaps

In addition to configuring basemaps from MapServer URLs, the pilot branch supports using shortcodes for several ArcGIS vector tile basemaps.

To use them update the `"basemaps"` array value in `region.json` and add the vector basemaps with a shortcode as the value for the `"url"` key.

Valid vector basemap options are:

```json
"basemaps": [
    { "name": "Dark Gray Vector", "url": "dark-gray-vector" },
    { "name": "Gray Vector", "url": "gray-vector" },
    { "name": "Streets Vector", "url": "streets-vector" },
    { "name": "Streets Night Vector", "url": "streets-night-vector" },
    { "name": "Streets Relief Vector", "url": "streets-relief-vector" },
    { "name": "Streets Navigation Vector", "url": "streets-navigation-vector" },
    { "name": "Topo Vector", "url": "topo-vector" }
]
```

You can also include both basemaps with MapServer URLs and basemaps with shortcodes in the `basemaps` configuration, as was done in the [Puget Sound region pilot demo](https://github.com/CoastalResilienceNetwork/pugetsound-region/blob/js-api-4x-pilot/region.json#L33).

#### Building a Pilot Region

To build a region from the pilot branch using the [GeositeFramework build tool](https://github.com/CoastalResilienceNetwork/geosite-framework-build) run the build script using the `--framework-branch=js-api-4x-pilot` argument. 

For example, to build the [pilot branch of the Puget Sound region](https://github.com/CoastalResilienceNetwork/pugetsound-region/tree/js-api-4x-pilot) run:

```sh
python build.py pugetsound-region --framework-branch=js-api-4x-pilot --region-branch=js-api-4x-pilot
```

#### Sample Pilot Region
You can see a sample pilot region build on the `js-api-4x-pilot` branch of the [Puget Sound region repository](https://github.com/CoastalResilienceNetwork/pugetsound-region/tree/js-api-4x-pilot).