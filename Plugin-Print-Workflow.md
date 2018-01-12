Plugin authors can provide a separate, custom print workflow for each plugin they develop. The framework provides a button to initiate the plugin print process, a modal that can be customized by the plugin, and a print-only sandbox element for the plugin to arrange elements for the printed page.

An example of a plugin print workflow can be found in the [identify point](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/develop/src/GeositeFramework/sample_plugins/identify_point/main.js) plugin. This plugin manipulates the position of the map before printing and asks for user input in a modal. Depending on the value of the user input, certain elements are hidden or displayed on the printed page. After printing is done, the plugin restores the map to the position it was at before printing commenced. 

##### Options

The following options configure the plugin print workflow.

* `hasCustomPrint`: `true | *false*` - If set to true, a button will be added to the plugin header which, when clicked, will activate the plugin print workflow.
* `usePrintModal`: `true | *false*` - If set to true, a modal will appear after the plugin print button is clicked. The content of this modal is configured by the plugin. 
* `printModalSize `: `[500, 400]` - The [width, height] of the print modal.

The following functions should be overwritten in the plugin to customize the plugin print workflow.

`prePrintModal`: `function (preModalDeferred, $printSandbox, $modalSandbox, mapObject)`
* `preModalDeferred`: deferred object to resolve when the printing can commence
* `$printSandbox`: DOM element which the framework provides for printable element arrangement
* `$modalSandbox`: DOM element which gets rendered in the print modal
* `mapObject`: an ESRI map object referencing the main map

A function which is called on the plugin object prior to printing, allowing the plugin developer the chance to provide content for the print modal and to modify the map. Modal content should be rendered to the `modalSandbox` DOM element. For instance, if you'd like to seek user input before printing, you can add a form element to the sandbox. If there are elements that will be rendered to the printed document outside the map (for instance, a logo or graphic), those elements should be added to the `$printSandbox` now (even if these elements may not appear due to user input in the modal, add them here and hide them to ensure they make it into the DOM before printing is started). When you are done, resolve the `preModalDeferred` object to allow the print process to proceed.

`postPrintModal`: `function (postModalDeferred, $printSandbox, $modalSandbox, mapObject)`
* `postModalDeferred`: deferred object to resolve after the print modal has been dismissed
* `$printSandbox`: DOM element which the framework provides for printable element arrangement
* `$modalSandbox`: DOM element which gets rendered in the print modal. Plugins can now check the value of inputs/form elements
* `mapObject`: an ESRI map object referencing the main map

A function which is called on the plugin object after the "Ok" button has been clicked by the user on the print modal. `modalSandbox` will contain the DOM elements of the print modal. If you previously rendered a form to the modal, you can now read through the elements and find the value of those form fields. Resolve the `postModalDeferred` object to commence with printing. It's best to resolve this object in a `setTimeout` to push it to the end of the callback and ensure any adjustments to the DOM are rendered before printing. See an [example](https://github.com/CoastalResilienceNetwork/GeositeFramework/blob/36444eda3342c756c257bcf8de6fe24689257ed9/src/GeositeFramework/sample_plugins/identify_point/main.js#L130-L132).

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

##### Using a custom print button
A custom print button can be used in addition to the header print button by creating a button element in the plugin body and giving it a class of `plugin-print`. In single plugin mode, adding a print button to the plugin body is required for users to be able to activate the plugin print process.

##### Other tips
- If you need to override the styles of the legend for printing, add rules to the plugin's `print.css` stylesheet with `!important` flags.
- To style the contents of the print modal, developers should utilize CSS classes, and should consider wrapping their content in div with a class specific to their plugin.