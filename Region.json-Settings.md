## Region.json
Contains settings which personalize a "Geosite Framework" instance for a particular region.

### Selected Options
The best source of information on settings available in region.json is to look at the reference implementation 
[region.json](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/master/src/GeositeFramework/region.json) and the corresponding [regionSchema.json](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/master/src/GeositeFramework/App_Data/regionSchema.json) file which describes allowable attributes and their types.

#### titleMain
An object containing `'text'` and `'url'` keys whose values are strings used to configure the site's main header and link.

Example:
```javascript
"titleMain": {
    "text": "Geosite Framework Sample",
    "url": "http://azavea.com"
}
```

#### titleDetail
An object containing `'text'` and `'url'` keys whose values are strings used to configure the site's region header and link.

Example:
```javascript
"titleDetail": {
    "text": "Sample Region",
    "url": "http://azavea.com"
}
```

#### headerLinks
An array of links to display in an overflow dropdown menu in the upper left corner of the site, near the `titleMain` output.  Links are defined with `text` and `url` attributes.

Example:
```js
"headerLinks": [
        { "text": "Azavea", "url": "http://www.azavea.com/" },
        { "text": "GIS", "url": "http://en.wikipedia.org/wiki/Geographic_information_system" }
    ]
```

#### regionLinks
An array of outbound links to other regional GeositeFramework deployments, displayed in a Regions dropdown menu displayed on the top bar of the site. Links are defined with `text` and `url` attributes. The URL should be absolute, and the link will open in a new window.

Example:
```json
"regionLinks": [
        { "text": "California", "url": "http://maps.coastalresilience.org/california/" },
        { "text": "Connecticut", "url": "http://maps.coastalresilience.org/connecticut" },
        { "text": "Global", "url": "http://maps.coastalresilience.org/global/" },
        { "text": "Grenada, St. Vincent & the Grenadines", "url": "http://maps.coastalresilience.org/gsvg/" },
        { "text": "MesoAmerican Reef", "url": "http://maps.coastalresilience.org/mar/" },
        { "text": "New York", "url": "http://maps.coastalresilience.org/newyork" },
        { "text": "New Jersey", "url": "http://maps.coastalresilience.org/newjersey" },
        { "text": "Southeast Florida", "url": "http://maps.coastalresilience.org/seflorida/" },
        { "text": "United States", "url": "http://maps.coastalresilience.org/unitedstates/" },
        { "text": "U.S. Virgin Islands", "url": "http://maps.coastalresilience.org/usvi/" },
        { "text": "Washington", "url": "http://maps.coastalresilience.org/pugetsound" }
    ],
```

#### googleAnalyticsPropertyId
As of 5/24/19, the former googleAnalyticsPropertyId in region.json is no longer considered during a build. A universal google Analytics property ID that all regions and applications are tracked by is hard coded in the geosite framework src/template_index.html 

var gaId = "UA-7401895-56";  is automatically assigned to any region built to dev and is connected to the "Universal Dev" Google Analytics Property ID.

var gaId = "UA-7401895-54";   is only assigned when a region is built to production. This prevents the "Overall Network" Google Analytics Property from tracking activity on dev.

#### googleUrlShortenerApiKey
The Google URL shortener service has been deprecated so this property is no longer used by the framework.  URL shortening is now provided by Re.brandly and is hard coded at the framework level.  The service is only used on production sites to prevent dev and sandbox builds from using limited service requests.  If included it will be ignored by the framework, otherwise it can be removed from region.json altogether.

#### initialExtent
The coordinates for the map extent when the regoin site loads initially

Example:
```json
    "initialExtent": [
        -74.45,
        40.41,
        -71.7,
        41.27
    ],
```

#### basemaps
List of ESRI basemaps to include in the base map selector control

Example:
```json
    "basemaps": [
        { "name": "Topographic"        , "url": "http://server.arcgisonline.com/ArcGIS/rest/services/World_Topo_Map/MapServer" },
        { "name": "National Geographic", "url": "http://server.arcgisonline.com/ArcGIS/rest/services/NatGeo_World_Map/MapServer" },
        { "name": "Ocean"              , "url": "http://server.arcgisonline.com/ArcGIS/rest/services/Ocean_Basemap/MapServer" },
    ],
```

#### pluginFolders
An array of strings which list folders that include plugins to load for this application.  Folders are relative to app root.

Example: 
```javascript
"pluginFolders": ["plugins", "otherPluginFolder"]
```

#### pluginOrder
You can specify the order in which plugins appear in the sidebar by including their folder name in an ordered list. This list is optional and plugins added to the `pluginFolders` will still show up in the sidebar.

Example:
```json
 "pluginOrder": [
	"launchpad",
	"regional-planning",
	"community_planning",
	"flood_slr",
 ]
```

#### print
Special styling is loaded to the framework to allow the browser print feature to work reasonably well with the map and legend layout.  This feature is always enabled, but takes a configuration option to include a logo in the printed page.

Example:
```json
    "print": {
	"headerLogoPath": "http://maps.coastalresilience.org/network/img/TNCLogoPrimary_RGB2.jpg"
    }
```
#### colors
Defines the color scheme that the app will utilize in its user interface.

Example:
```javascript
    "colors": {
        "primary": "#26648E",   // Main header of site and popups
        "secondary": "#26648E", // Active app sidebar and overflow menu
        "tertiary": "#333333",  // Sidebar background
        "active": "#3b91be"     // Open app sidebar color
    }
````

#### identifyBlacklist
A global setting for the framework "Identify" features.  All identify results for any layer will have the attributes with the given names removed from the ID popup.

Example:
```js
"identifyBlacklist": ["OBJECTID", "OBJECTID_1"]
```

#### identifyEnabled (`false` by default)
The framework will not interpret map mouse clicks as a request to identify features from layers currently loaded to the map.  Adding `identifyEnabled: true` will restore this functionality to the instance.

#### launchpad
Extensive configuration is available for the launchpad "Get Started" app.  Documentation can be referenced [here](https://github.com/CoastalResilienceNetwork/GeositeFramework/wiki/Launchpad-(Get-Started))

#### legend
The framework legend can be customized and has documentation [here](https://github.com/CoastalResilienceNetwork/GeositeFramework/wiki/Legend) 

#### singlePluginMode
Indicates whether or not single plugin mode is active. More documentation is available [here](https://github.com/CoastalResilienceNetwork/GeositeFramework/wiki/Single-plugin-mode).

#### appIntro
Indicates wether or not the region contains components for app intro mode (a.k.a story mode) and should be built as such. The [resilient-coastal-cities-region](https://github.com/CoastalResilienceNetwork/resilient-coastal-cities-region) is a good example to see what is required for app intro mode. If this attribute is set to `true` in the region.json file, the build tool will build the site so that the app intro components become the homepage of the region, and the framework site is embedded in the app intro page.