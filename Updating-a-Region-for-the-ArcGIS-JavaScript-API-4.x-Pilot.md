A few updates are required to build a region against the [GeositeFramework's ArcGIS JavaScript API 4.x Pilot branch](https://github.com/CoastalResilienceNetwork/GeositeFramework/tree/js-api-4x-pilot).

#### Vector Tile Basemap Shortcodes

In addition to configuring basemaps from MapServer URLs, the pilot branch supports using shortcodes for several ArcGIS vector basemaps. To use them update the `basemaps` array in `region.json` to add the vector basemaps with a shortcode in place of the URL.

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

You can also include both basemaps with MapServer URLs and basemaps with shortcodes in the `basemaps` configuration, as was done in the [Puget Sound region pilot demo](https://github.com/CoastalResilienceNetwork/pugetsound-region/blob/js-api-4x-pilot/region.json#L33)

#### Enabling dynamic layers for regional planning

#### Build instructions

#### Sample pilot region
You can see a sample pilot region build on the `js-api-4x-pilot` branch of the [Puget Sound region repository](https://github.com/CoastalResilienceNetwork/pugetsound-region/tree/js-api-4x-pilot).