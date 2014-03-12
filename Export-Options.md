The GeositeFramework supports custom ESRI PrintTask templates.  

Best practices for printing are:

1. Set the export.printServerUrl in your region.json to be your own AGS print task
2. Set up your print service to by asynchronous, this will help mitigate timeout errors
   (enable: ArcGIS Server Manager > Printing Tools > Parameters > Execution Mode)
3. Copy the print templates from this repo (/mxds/print_layouts/) to your ExportWebMapTemplates directory on the AGS
4.You must restart the PrintTask service after changing the contents of that directory, since the template names are cached.
5. Add a customPrintTemplatePrefix value to the export setting in region.json.  If you are using the default names of the MXDs in this repo, this value should be "Letter ANSI A GeositeFramework"

and example default export category would be:

```javascript
"export": {
        "printServerUrl": "http://yourserver.com/arcgis/rest/services/Utilities/PrintingTools/GPServer/Export%20Web%20Map%20Task",
        "customPrintTemplatePrefix": "Letter ANSI A GeositeFramework"
 }
```