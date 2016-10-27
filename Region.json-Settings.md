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

#### regionLinks
An array of outbound links to other regional GeositeFramework deployments, displayed in a Regions dropdown menu displayed on the top bar of the site. Links are defined with "text" and "url" attributes. The URL should be absolute, and the link will open in a new window.

Example:
```javascript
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
string such as "UA-11110260-0" for the google Analytics property ID that this application is tracked by.

```javascript
"googleAnalyticsPropertyId": "UA-11110260-0"
```
#### googleUrlShortenerApiKey
To generate and include an API Key to allow the Google URL shortner to continue to work, follow these instructions:

1. Visit https://console.developers.google.com
1. To to the "APIs & auth > apis" section
1. Under "Other Popular APIs" go to the "URL Shortner" link
1. Click the Blue Button "Enable API"

Now you have to generate your API key:

1. Under "APIs & auth > Credentials" section
1. Public API access
1. Key for Browser applications. If one exists, copy the API key value, otherwise "Create New Key"
1. Select the option for Browser Key and leave the next text box blank. Hit Create and then copy the API key

In region.json, you have to enter is like this:

`"googleUrlShortenerApiKey": "[your API Key]",`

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
        "secondary": "#26648E",
        "tertiary": "#333333" // sidebar
    }
````

#### identifyBlacklist
A global setting for the framework "Identify" features.  All identify results for any layer will have the attributes with the given names removed from the ID popup.

Example:
```javascript
"identifyBlacklist": ["OBJECTID", "OBJECTID_1"]
```

#### identifyEnabled (`false` by default)
The framework will not interpret map mouse clicks as a request to identify features from layers currently loaded to the map.  Adding `identifyEnabled: true` will restore this functionality to the instance.
