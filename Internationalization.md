## Introduction
The Geosite Framework supports on the fly internationalization of text, meaning it can substitute arbitrary values in the display of the app with values from a *pre-translated list of text items*, it does not provide _translation_ as a service. We use the [i18next](http://i18next.com/) library to facilitate internationalization in the app. From the library's host of plugins, we use the following three:

 * [i18next-xhr-backend](https://github.com/i18next/i18next-xhr-backend): This allows us to specify a pattern for finding `.json` files on the server, and the `i18next` instance on the front-end to request it dynamically.
 * [i18next-jquery](https://github.com/i18next/jquery-i18next): Allows the use of internationalization in HTML templates in the form of `data-i18n` attributes. In addition to the attribute, the tags should have a `.i18n` class applied to them.
 * [i18next-sprintf-postProcessor](https://github.com/i18next/i18next-sprintf-postProcessor): Provides a `printf` like syntax, allowing the translation to have parameters in different positions given the language's grammar.

## Usage

Using this library, we can translate strings to other languages in the following ways:

 * In JavaScript, using `i18next.t('source phrase')`: Once the app is loaded and `i18next` has been initialized, it is attached to the `window` object and thus available everywhere. Within JavaScript, we can simply use `i18next.t('source phrase')` to translate strings. This will look up the `source phrase` in the supplied translation file, and return the found value. If the phrase is not found in the translation file, it will return `source phrase` itself.
 For strings with dynamic parameters, we can use the `printf` syntax:

  ```js
  i18next.t('Longitude %f, Latitude %f', lng, lat);
  ```

 And the translation file should have corresponding markers:

  ```json
  {
      "Longitude %f, Latitude %f": "Länge %f, Breite %f"
  }
  ```
 * In HTML, using the `data-i18n` attribute: This allows the specification of internationalization text right within the templates themselves. At the end of the first render, we go through all the marked tags in the entire app and localize them:

  ```js
  $('.i18n').localize();
  ```

 This replaces the contents of those tags with the translated value of the contents of `data-i18n`. If we wish to replace the value of another attribute, instead of the tag itself, then we prefix the string with the attribute's name in brackets. For example:

  ```html
  <a href="#" class="i18n" data-i18n="[title]source phrase">Text</a>
  ```

 Which outputs:

  ```html
  <a href="#" class="i18n" data-i18n="[title]source phrase" title="translated phrase">Text</a>
  ```

 The `.i18n` class is used by the `.localize()` call above to find and replace the value in these tags. It must also be called on the view's `$el` every time the view renders, since the replacements in the HTML template will have reset. An example of this can be seen in the `renderSidebar` method in `Pane.js`.

## Translations

The translations themselves are stored as simple JSON files, each named for the locale it translates to. There are three locations for them:

 * `/locales/{{ locale }}.json`: The translations for the core app.
 * `/{{ plugin_path }}/locales/{{ locale }}.json`: Translations for the plugin

Translations for English are not technically necessary, since we fallback to the phrase if we don't find the key, and the phrases are already in English. However, for the purpose of creating a guide to be used for translating to other languages, we maintain an English translation file which simply translates each phrase to itself. For example, `/locales/en.json` has entries like:

```json
{
    "Map Legend": "Map Legend",
    "Hide Legend": "Hide Legend",
    "View Only Map 1": "View Only Map 1",
    "View Only Map 2": "View Only Map 2",
    "Full Map": "Full Map",
    
}
```

The framework decides which locale file to use based on the `language` setting in `region.json`, as shown in this [example region](https://github.com/CoastalResilienceNetwork/nj-spanish-region/blob/development/region.json#L2).    

Plugins must provide their own translations. As an example, we have supplied them for the [Regional Planning](https://github.com/CoastalResilienceNetwork/regional-planning) plugin in its [locales/en.json](https://github.com/CoastalResilienceNetwork/regional-planning/tree/master/locales):

```json
{
    "Regional Planning": "Planificación Regional",
    "Layers": "Capas",
    "Draw & Report": "Draw & Informe",
    "Filter Map Layers": "Filtro de mapa de capas",
    "Reset Layers": "Reset Capas",
    "Download": "Descargar",
    "Zoom to Extent": "Zoom a la",
    "Opacity": "Opacidad",
    "Draw area of interest": "Área de interés Dibujo",
    "Redraw area of interest": "Zona de Interés Volver a dibujar",
    "Double-click to complete": "Haga doble clic para completar",
    "Unknown": "Desconocido",
    "Cancel": "Cancelar"
}
```

When the app starts, we go through each plugin's locale files and add them to a master list. Finally, we add the core translations. In case of collisions, later additions will overwrite earlier ones. This ensures that no one plugin's translation can override the presentation of the entire app.

The combined files are stored in memory at app start, similar to how region information is stored, and requested by the front end when the application loads from `App.js`.  Since the translations are cached, making edits to plugin or core translation files while the server is running won't result in the new values being providied to the app.  The IIS App Pool or Website will need to be restarted in order for the new translations to be read and included.

## Plugin Developer Guide
The best guide for translating text may be studying an existing plugin, like [Regional Planning](https://github.com/CoastalResilienceNetwork/regional-planning) that has had translation support implemented.  The following are basic steps that should allow a plugin developer to retrofit or design translation support in their code. 

#### Identify where text appears in your code 
This may not be as simple as it appears.  Text can appear from a number of sources, such as:
* Static text directly in html
* Static text included in rendered templates
* Dynamically inserted text based on plugin workflow (new pages or tabs)
* Dynamically inserted text from 3rd party libraries (JSAPI or other)
* Text supplied from web services (ex: AGS REST Layers or metadata)
* Text from plugin main.js or configuration

It's important to find all the sources of text in your plugin and accommodate the translation process in different ways.  Any text you want translated will ultimately need to be replaced with a token (usually the actual English phrase) and have the translated text put as a value in the locale file described above.

##### Static Text
This is the most straightforward text to translate. The framework will replace tokens with the selected locale values when the plugin is first rendered. Include the `i18n` class and data attribute as described above for any initial static text to be translated. [Example](https://github.com/CoastalResilienceNetwork/regional-planning/blob/241e32795e889b356daf1fe83ed06a90e4c8139b/templates.html#L6).

##### Templated & Inserted Text
When text is generated from a template or inserted into the DOM, you can also use the same approach as static text.  The difference is that because the plugin JS code is choosing when to insert/update the text in the DOM, the framework is unable to know that the translations should be updated.  You must write code which does this after the DOM is updated.  It's good practice to scope your jQuery selector as close to the updated text as possible so that the fewest number of translations that need to be made are captured [Example](https://github.com/CoastalResilienceNetwork/regional-planning/blob/b46801d8511ad9b0d0ac598b14298da2249232d1/draw_report/main.js#L363-L365). 
 
##### Assigning Text from JS
Sometimes certain libraries have elements that require assigning text through code, but without access to the DOM to add the appropriate class and data attribute.  In this case, you can programatically get the lookup value for a text key in JS.  Example:

```javascript
var continueText = i18next.t("Continue");
var continueButton = new Button({ text: continueText });
```

##### Configuration Text
Text that is provided directly from configuration is not usually tokenized for translation, because it can simply be translated in the source config.  This includes text for main.js and region.json for the region.  It's best to bring in plugin text from a configuration file as opposed to directly in the `main.js` source, so that each region can provide its own values per region.  [Example](https://github.com/CoastalResilienceNetwork/future_habitat/blob/0f663ba51406c3bffc2a66df5e5a7c9f85271309/main.js#L207).
#### Best Practices
* It's best to pull out all English Translations into an en.json locale file, which should make it easy for a translator to create alternate language versions of that file.
* Use the full English phrase you want translatable as the key.  This helps in translating keys but also helps reduce possible collisions for generic keys like "helpText".
* Include text values in the normal HTML elements, this ensures that there will still be text in place even if javascript is disabled.
* Don't overlook other text attributes on HTML elements like `title` and `placeholder`, which can be translated using the `[attribute]` syntax described above.


#### List of Translated Plugins
* [Regional Planning](https://github.com/CoastalResilienceNetwork/regional-planning)
* [Measure](https://github.com/CoastalResilienceNetwork/GeositeFramework/tree/develop/src/GeositeFramework/plugins/measure)
* [Zoom To/Address Search](https://github.com/CoastalResilienceNetwork/GeositeFramework/tree/develop/src/GeositeFramework/plugins/zoom_to)
* [Full Extent](https://github.com/CoastalResilienceNetwork/GeositeFramework/tree/develop/src/GeositeFramework/plugins/full_extent)
* The entire GeositeFramework has also had all of its text translated