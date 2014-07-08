## Region.json
Contains settings which personalize a "Geosite Framework" instance for a particular region.

### Selected Options
The best source of information on settings available in region.json is to look at the reference implementation 
[region.json](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/master/src/GeositeFramework/region.json) and the corresponding [regionSchema.json](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/master/src/GeositeFramework/App_Data/regionSchema.json) file which describes allowable attributes and their types.

#### headerLinks
An array of links to display on the top bar of the site.  Links are defined with "text" and "url" attributes.  They can also contain `"popup": true` which will open a model dialog with the contents of `url` embedded in an iframe.  Can be a relative or absolute URL.  A special header link is available to engage the site's tour feature, just add: `{ "text": "Tour", "url": "javascript:;", "elementId": "help-overlay-start"}` to the link array.

Example:
```javascript
"headerLinks": [
        { "text": "Azavea", "popup": true, "url": "http://www.azavea.com/" },
        { "text": "GIS", "url": "http://en.wikipedia.org/wiki/Geographic_information_system" },
        { "text": "Tour", "url": "javascript:;", "elementId": "help-overlay-start"}
    ]
```

To convert a menu item into a dropdown menu, add an array of links to an `item` attribute:

```javascript
    "headerLinks": [
        { "text": "Azavea", "url": "#", "items": [
           { "text": "Azavea", "url": "http://www.azavea.com/" },
           { "text": "GIS", "popup": true, "url": "http://gis.com" }
          ]
        },
```
#### googleAnalyticsPropertyId
string such as "UA-11110260-0" for the google Analytics property ID that this application is tracked by.

```javascript
"googleAnalyticsPropertyId": "UA-11110260-0"
```

#### pluginFolders
array of strings which list folders that include plugins to load for this application.  Folders are relative to app root.

Example: 
```javascript
"pluginFolders": ["plugins", "otherPluginFolder"]
```

#### export
see [Export Options](https://github.com/CoastalResilienceNetwork/GeositeFramework/wiki/Export-Options) for detailed export options.

Example 
```javascript
"export": {
        "printServerUrl": http://lr13:6080/arcgis/rest/services/Utilities/PrintingTools/GPServer/Export%20Web%20Map%20Task",
        "customPrintTemplatePrefix": "Letter ANSI A GeositeFramework"
    }
```

#### colors
Defines the color scheme that the app will utilize in its user interface.

Example:
```javascript
    "colors": {
        "primary": "#26648E",
        "secondary": "#26648E"
    }
````

#### identifyBlacklist
A global setting for the framework "Identify" features.  All identify results for any layer will have the attributes with the given names removed from the ID popup.

Example:
```javascript
"identifyBlacklist": ["OBJECTID", "OBJECTID_1"]
```
