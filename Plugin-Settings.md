Plugins can implement a number of properties and functions to configure how the framework interacts with it.

**toolbarName**: The name that will appear in the sidebar.

**fullName**: The text that will appear when hovering over the plugin icon

**hasHelp**: (optional) `true` or `false`, does the app provide in-app help?  If so, the framework will add a help icon to the app container.  See [In App Help](#In App Help)

**allowIdentifyWhenActive**: `true|false`, Should the framework call an `identify()` function on the plugin to get info back for a map click?

**size**: (optional) `'small'`, `'large'`, or `'custom'`, a string which specifies the width of the plugin. If the `size` property is not provided, plugin will default to `'small'`. If `'custom'` is provided, the plugin should specify a `width` property.

**width**: (optional, used for plugins with size of `'custom'`) number in pixels for the width of a plugin with a `custom` size. Ignored if `size` is set to `'small'` or `'large'`.  This can be be changed dynamically when then app is executing by calling the `app.resize.setWidth(newSize)` method.  It takes the string `'small'` or `'large'` or in integer supplied width, which implies `'custom'`.

**hasCustomPrint**: (optional) `true` or `false`, specifies if the plugin has it's own print workflow. If true, a print button will be added to the plugin title bar that, when clicked, will launch a custom print workflow provided by the plugin. Other print related options are documented below.

**hideMinimizeButton**: (optional) `true` or `false`, specifies if the plugin minimize button is shown. 

*Deprecated* **resizable**: (optional) `true` or `false`, specifies if the plugin can be resized by the user by clicking and dragging the bottom-right corner of the plugin container.

#### Duplicating an existing plugin
Plugins can duplicate other plugins without having to copy the source code to new directories.  The example ["custom_layer_selector"](https://github.com/CoastalResilienceNetwork/GeositeFramework/tree/master/src/GeositeFramework/sample_plugins/custom_layer_selector) plugin shows how to configure a new plugin that uses the existing layer selector plugin, but with a new name, settings and icon.

#### In App Help
If `hasHelp` is is set to `true` and the framework has displayed the help button the toolbar, it will invoke a the `showHelp` method on the plugin.  The plugin is then responsible for arranging its UI to provide the help appropriate for that app.  See an example implementation [Sample Identify Point plugin](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/develop/src/GeositeFramework/sample_plugins/identify_point/main.js)
 
#### Show or Hide help on start
A method on the `app` object, `supressHelpOnStartup(bool)` can be called in response to the in-app help wanting to suppress the display of help on startup.  This affects the value of the `showHelp` argument given to the `activate` method.  Each time the `activate` method is called, you can check `showHelp` to see if the plugin should show the help screen.  See an example implementation [Sample Identify Point plugin](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/develop/src/GeositeFramework/sample_plugins/identify_point/main.js#L36-L45)

#### Export Text
Plugins can use two export as text options from the ``app`` object that is passed in during initialization.

  * ``app.downloadAsCSv`` takes a JSON array of arrays (ex: ```[["one", 2, "thrice"], ["blue", "red", true]]```) and a file name (ex: "my_download.csv") and initiates a download of that data as CSV.
  * ``app.downloadAsPlainText`` takes a string and a filename, and returns the string unchanged as a file download.

See [Draw & Report](https://github.com/CoastalResilienceNetwork/draw-and-report/blob/master/main.js#L138) for an example implementation.

#### Custom Plugin Print
Plugin authors can provide a separate, custom print workflow for each plugin they develop. The framework provides a button to initiate the plugin print process, a modal that can be customized by the plugin, and a print-only sandbox element for the plugin to arrange elements for the printed page.

An example of a plugin print workflow can be found in the [identify point](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/develop/src/GeositeFramework/sample_plugins/identify_point/main.js) plugin. This plugin manipulates the position of the map before printing and asks for user input in a modal. Depending on the value of the user input, certain elements are hidden or displayed on the printed page. After printing is done, the plugin restores the map to the position it was at before printing commenced. 

##### Options

The following options configure the plugin print workflow.

* `hasCustomPrint`: `true | *false*` - If set to true, a button will be added to the plugin header which, when clicked, will activate the plugin print workflow.
* `usePrintModal`: `true | *false*` - If set to true, a modal will appear after the plugin print button is clicked. The content of this modal is configured by the plugin. 
* `printModalSize `: `[500, 400]` - The [width, height] of the print modal.

The following functions should be overwritten in the plugin to customize the plugin print workflow.

`prePrintModal`: `function (preModalDeferred, $printSandbox, mapObject, modalSandbox)`
* `preModalDeferred`: deferred object to resolve when the printing can commence
* `$printSandbox`: DOM element which the framework provides for printable element arrangement
* `mapObject`: an ESRI map object referencing the main map
* `modalSandbox`: DOM element which gets rendered in the print modal

A function which is called on the plugin object prior to printing, allowing the plugin developer the chance to provide content for the print modal and to modify the map. Modal content should be rendered to the `modalSandbox` DOM element. For instance, if you'd like to seek user input before printing, you can add a form element to the sandbox. If there are elements that will be rendered to the printed document outside the map (for instance, a logo or graphic), those elements should be added to the `$printSandbox` now (even if these elements may not appear due to user input in the modal, add them here and hide them to ensure they make it into the DOM before printing is started). When you are done, resolve the `preModalDeferred` object to allow the print process to proceed.

`postPrintModal`: `function (postModalDeferred, modalSandbox, mapObject)`
* `postModalDeferred`: deferred object to resolve after the print modal has been dismissed
* `modalSandbox`: DOM element which gets rendered in the print modal. Plugins can now check the value of inputs/form elements
* `mapObject`: an ESRI map object referencing the main map

A function which is called on the plugin object after the "Ok" button has been clicked by the user on the print modal. `modalSandbox` will contain the DOM elements of the print modal. If you previously rendered a form to the modal, you can now read through the elements and find the value of those form fields. Resolve the `postModalDeferred` object to commence with printing.

`postPrintCleanup`: `function (mapObject)`
* `mapObject`: an ESRI map object referencing the main map

A function which is called after printing is complete. If the map was manipulated by the plugin during the printing process, now is the time to restore it to it's original position, and do any other map related clean-up.

##### Page orientation
If you want to lock the user into a particular print orientation (landscape or portrait), you can use the `@page size` directive in your `print.css` file, like so (may only work in chrome):

```css
    @page { 
        size: landscape;
    }
```

##### Controlling when the print button is displayed
A reference to the container print button can be had from the plugin `initialize` argument as `printButton`.  A plugin can control when this button is visible based on its own workflow.

#### Displaying a modal image on clicking a thumbnail
To display a full-sized image modal on clicking a thumbnail, you can use a `TINY.box` modal already available in the framework. The [Identify Point sample plugin](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/develop/src/GeositeFramework/sample_plugins/identify_point/main.js) has a sample implementation.

First create a [clickable thumbnail in the plugin's initialize function](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/develop/src/GeositeFramework/sample_plugins/identify_point/main.js#L29):

```js
$(this.container)
    .append('<p>Click the thumbnail to see a sample modal image popup</p>')
    .append('<img src="sample_plugins/identify_point/FutureHabitat_c.jpg"' +
            'id="sample-plugin-thumbnail" style="cursor: pointer" width="300" height="195" />');
```

Next add an [event listener to call a function to render the modal on click](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/develop/src/GeositeFramework/sample_plugins/identify_point/main.js#L70):

```js
$(this.container).find('#sample-plugin-thumbnail').on('click', function() {
    var modalImageSource = 'sample_plugins/identify_point/FutureHabitat_c.jpg';
    self.renderSampleImageModal(modalImageSource);
});
```

Last create a [render function to display the modal using TINY.box](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/develop/src/GeositeFramework/sample_plugins/identify_point/main.js#L120):

```js
renderSampleImageModal: function(imageSourcePath) {
    TINY.box.show({
        animate: false,
        html: '<img src="' + imageSourcePath + '"/>',
        fixed: true,
    });
}
```

#### Sample implementation
A sample implementation can be found in the [Identify Point sample plugin](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/develop/src/GeositeFramework/sample_plugins/identify_point/main.js#L35-L44).
