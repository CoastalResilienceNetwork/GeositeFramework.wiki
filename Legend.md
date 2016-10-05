### Legend

## Legend types

The framework supports three different layer legend types. To specify the legend type for a layer, add the layer to the `layers` array of the `legend` property in `region.json`

Sample:

```
"legend": {
    "layers": [
        {
            "serviceUrl": "http://services.coastalresilience.org/arcgis/rest/services/New_Jersey/New_Jersey/MapServer",
            "layerName": "Social Vulnerability Index",
            "legendType": "multiple"
        },
    ]
}
```

- `serviceUrl` - For AGS services, the URL to the services folder. For WMS services, the URL to the root WMS service (it should end in `wms`). **This must match the `url` defined for the layer in the `layers.json` file for the `regional-planning` plugin.**
- `layerName` - The name of the layer as defined in `layers.json` for the `regional-planning` plugin.
- `legendType` - The type of legend to use. The three supports options are displayed below.

`single`

![image](https://cloud.githubusercontent.com/assets/1042475/18957214/49157848-862c-11e6-9b69-6dcff2b37615.png)

`multiple`

![image](https://cloud.githubusercontent.com/assets/1042475/18957264/7c70848a-862c-11e6-886f-3faba442a9c1.png)

`scale`

![image](https://cloud.githubusercontent.com/assets/1042475/18957174/18e8b46e-862c-11e6-916c-6c9bbddd3f65.png)

## Interacting with the legend through a plugin

The latest version of the framework has a dynamic legend that resizes itself based on the content it contains. It will also hide itself if no layers are active on the map. Because of this plugins with custom legend content might have to manually tell the legend to update when custom legend content is changed. To do this, after each update of the legend content, developers should call the following method:

```
this.map.resize()
```
