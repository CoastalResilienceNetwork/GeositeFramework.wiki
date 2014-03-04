The [Geosite Layer Selector](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/master/src/GeositeFramework/plugins/layer_selector/layers.json) plugin defines most examples of configuration options.  

A few new additions:

#### isNew 
Folders, Services, WMS sources and Layers can specify an "isNew" attribute which will give that folder/layer (and its parents or children) special styling in the layer selector.  You can provide dates for when the styling should be turned on and off.  An example usage:

```javascript
"agsSource": {
            "url": "http://services.coastalresilience.org:6080/arcgis/rest/services",
            "folderTitle": "Coastal Resilience (National)",
            "isNew": { "startDate": "1/15/2014", "endDate": "1/1/2100" },
            "folders": [
                {
                ...
```

#### downloadUrl
You can specify arbitrary urls for where a data source can be downloaded for a given layer. A download icon is added to a the layer in the selector plugin. These urls can be specified directly on a layer definition, or when specifying just a service, using the layer Ids:

This example shows a download url specified for an AGS layer that is within a defined service.  The Id is the layer ID and parent ID is that service ID as defined in ArcGIS Server.  Url can be relative or absolute.
```javascript
    "services": [
        { "name": "Coastal_Hazards", "type":"dynamic", "opacity": 0.5,
            "layerMetadata": [
                {"id":4, "parentLayerId":3, "downloadUrl": "/static/global_cy_econ1.json"}
             ]
         }
         ...
```

This example shows how you attach a downloadUrl directly to an explicitly defined layer:
```javascript
    "services": [
        { "name": "NACCH_water_level", "displayName": "Water levels (m, NAVD88)", "type":"dynamic", "opacity": 0.5,
            "showLayers": [
                {"id":0, "parentLayerId":-1 },
                {"id":4, "parentLayerId":0, "downloadUrl": "http://coastal.er.usgs.gov/hurricanes/erosionhazards" },
                {"id":5, "parentLayerId":0 },
```

WMS Sources can have a URL defined as well, also shows the `isNew` property being used:

```javascript
"wmsSource": {
            "url": "http://nowcoast.noaa.gov/wms/com.esri.wms.Esrimap/obs",
            "folderTitle": "Near Real-Time Observations",
            "groupFolder": "NOAA/nowCOAST",
            "description": "The nowCOAST 'obs' Web Map Service (WMS) provides layers.",
            "opacity": 0.5,
            "resourceInfo": true,  // Use configured layer info instead of asking the server for it
            "isNew": { "startDate": "1/15/2014", "endDate": "1/1/2100" },
            "layerIds": [
                { 
                    "name": "RAS_RIDGE_NEXRAD",
                    "displayName": "Radar Mosaic", 
                    "description": "Radar Mosaic for CONUS, Puerto Rico, Hawaii, Alaska and Guam", 
                    "extent": { "xmin": -130, "ymin": 20, "xmax": -60, "ymax":55 , "sr": 4326  },
                    "downloadUrl": "http://nowcoast.noaa.gov/help/mapservices.shtml"
                 }
                 ...
```
                