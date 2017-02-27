# Theme customisation

__Liquid variables as theme settings:__ In order to support customisation of a theme, we introduce liquid variables in stylesheets. Thus, our stylesheets can have format scss or scss.liquid. Settings variables also can be used in liquid html templates. Now, every theme can be supplied with the set of settings, which can be modified by the end-user.

__Settings schema:__  In order to add settings to the theme, a theme should be supplied with file _settings_schema.json_, which describes available settings, their type, possible values, limitations and others. More information about settings schema is described in the next chapter.

__Presets:__ Along with the settings schema a designer should provide the set of default values for all defined settings. This set of default values creates the "default preset". Only one preset can be defined as 'default'. In addition, if theme creator wishes to create several possible customisations, which would be available for end-users, he can provide the set of other presets with other settings values. All presets, which are not default, can cover only a part of settings, not necessarily all of them. If a preset lacks some defined setting, then the theme will fallback to the default preset setting. More detailed description of preset can be found in a chapter below.

__Spec:__ Another configuration file, which should be present inside the theme, is _spec.json_. This file provides general information about the theme (name, author). More information about this file can be found in a chapter below.

__Schema translations folder__: Folder containing translations only for data, required in theme editor: presets names, settings names, categories names.

__Preview image:__ The theme must also be supplied with a _preview.png_ image, which is used theme selection page, and other additional preview images for different presets/screens (optionally). These images should be located in assets/images folder.

## Theme folder structure

The structure of a theme folder looks as follows:
- assets
  - javascripts
  - stylesheets
  - fonts
  - images
- config
  - schema_translations
     - en-US.json
     - et-EE.json
  - settings_schema.json
  - spec.json
- emails
- layouts
- presets
- templates
- translations
- sources (internal folder, which is created automatically by RTE)

### Intermal shoperb info:
When the theme is pushed to shoperb, 'sources' folder contains all uncompiled files (which might be .sass, .coffee, .haml or other extensions, which need to be compiled). All other folders contain only compiled version of its source.
If the file doesn't need any compilation (like .json, or .html.liquid), then the 'sources version' is just a symlink.

## Settings schema

Settings schema should be located in the folder /config and have a filename 'settings_schema.json'.
Settings schema also allows to categorise available settings, so in theme editor they are beautifully places in the customisation bar and are convenient for end-user.
The format of a file is JSON. File has the following scheme:

```ruby
{
  "categories": [
    {
       "name_key": "some_category_name_key", # translation key for the display name
       "settings": [
         {
           "name_key": "some_setting_name_key", # display name of a setting has this name_key as translation key. Required!
           "type": ["color", "select", "number", "text", "image", "range"], # Required!
           "info_key": "name_key_of_some_info", # some additional information below the setting
           "options": {
             "min": 20, # Optional, if type == "number"
             "max": 30, # Optional, if type == "number"
             "step": 0.1, # Optional, if type == "number"
             "max-width": 400, # Optional, if type == "image"
             "max-height": 400, # Optional, if type == "image"
           }, # Optional
           # or
           options: [
             {
               "name_key": "option_name_key", # translation key for display name
               "value": "whatever-value"
             }
           ] # Optional, if type == "select"
         },
         #... another setting
       ],
       "categories": [
         # sub-categories
       ]
    },
    #... another category
  ]
}
```

This should provide all the necessary data about settings theme-editor should know about.

### Settings naming rules
Setting name key must contain only alphanumeric characters, underscores, and dashes.
NB: It is important that all name keys are unique!

### Defining name_keys

You are free to define any name keys as you wish. They serve as translation keys.
Translations for all of them you can define in schema_translations files.

### Defining font-size setting
Right now it is possible to define font-size setting via 'select' setting. Example:

```ruby
{
  "name_key": "example",
  "type": "select",
  "info_name_key": "font_size_in_px", # here we display to the user that font size goes in px
  "options": [
    {
      "name_key": "font_size.16", #translation gives "16" for example
      "value": "16px"
    },
    {
      "name_key": "font_size.18", #translation gives "18" for example
      "value": "18px"
    },
    {
      "name_key": "font_size.20", #translation gives "20" for example
      "value": "20px"
    }
  ]
}
```

### Settings categories
When the settings are displayed in the theme-editor view, they are grouped by the category. Every category has its own icon. Right now we provide different icons for some set of categories, namely:
- colors
- typography
- header
- footer
- checkout

Categories with aforementioned name keys have their icons (in future we are planning to have many more). If theme developer wants to have some other category (with a different name, consequently, purpose), then no icon will be displayed.

## Settings schema translations
 
Settings schema translations folder (which is located under /config) is a folder, which contains translations for data, required only inside theme editor: presents names, settings names, categories names. If some key is not defined in the translations file or these translations files are absent at all, then the default value would be placed. Files in this folder should be named accordingly with a language: en-US.json, et-EE.json, ru-RU.json.

The content of a translations file should look like the following:

```
{ "en-US": 
  {
    "presets": {
      "default_preset": "My first default preset"
      #... in this sections we have all names for all defined presets
    },
    "settings": {
      "general_font": "General Font",
      "body_background": "General background",
      "body_color": "Background color",
      # ... in this section we have all translations for all settings keys
    },
    "categories": {
      "general": "General category",
      "titles": "General titles",
      # ... in this category we have all translations for all categories or subcategories names 
    },
    "info": {
      "pixels_font_size": "Font size provided in pixels"
      # ... here we have all translations for all "info_name_key" keys if they are used anywhere
    }
  }
}
```

## Spec translations

These are translations for theme store page. They should be located under /config/spec_translations/* and have a filename according to its language code (en-US).

```
{
  "en-US": {
      "summary": "A simple, clean, minimal theme, that keeps focuse on your products",
      "description": "<p>Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae dicta sunt explicabo. Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem.</p>",
      "features": [
        {
          "title": "Related Products",
          "description": "Display product on the same collection on the product page, so customers can continue shopping"
        }
      ]
    }
}

```


## Presets

As it was already mentioned, presets store possible values for introduced settings. The default preset should contain all settings. Only 1 preset can be a default one.

Presets should be store in the folder /presets.

### How to create a preset
Preset file has format JSON and can have any filename.
Preset file has the following schema:

```ruby
{
  "name_key": "some_preset_name_key", # the translation key for preset display name
  "default": [true, false], # 1 preset should have value 'true' in here
  "settings": {
    "first_setting_name_key": "some its value",
    #...  other values  
  }
}
```

## Spec

Spec.json file should be located under /config directory of a theme. This file provides general information about the theme, such as: name, author, description and so on. It also gives the information about which exactly assets should be compiled. This information is necessary for the  assets compilation part in a theme editor.
The structure of spec.json is following:

```ruby
{
  "handle": "some_handle", # the translation key for theme name as well
  "name": "some theme name",
  "author": "Author name",
  "author_url": "google.com",
  "documentation_url": "google.com",
  "version": "1.0.1",
  "year": "some year",
  "compile": {
    "stylesheets": [ "application.css", "some_anouther_styles.css", ...],
    "javascripts": [ "application.js", ...]
  }
}
```

## Theme Preview Image

Each theme should be supplied with a preview image, which will be displayed on theme selection page.
Preview image should be located in a folder /assets/images and have (case-insensitive) filename "preview" and have an extension png/jpg/jpeg.

This preview image will be primary preview image, which will be displayed in admin, tab "Themes". 
Also, it will be the first preview image displayed in theme store.

Theme can be supplied with a bigger set of preview images. Under assets/images/preview it is possible to put unlimited number of images (preferably 3-6), so the end-user will have full vision of how his shop might look like. These preview images will be displayed in the theme store.

[
        /^(?<name>\S+)_(?<mode>(#{modes}))_(?<order_number>\d+)\.(?<extension>\S+)$/,
        /^(?<name>\S+)_(?<order_number>\d+)\.(?<extension>\S+)$/,
        /^(?<name>\S+)\.(?<extension>\S+)$/
      ]

It is possible also to define some preview images as preview images of a specific preset. Their filenames just simply should follow simple convention: its filename should be the same as preset filename (except extension of course). So, if theme creator supplies his theme with 3 presets, say, default.json, default_1.json, blue.json, orange.json, then he also can provide preview images for them with following names: default.(png|jpeg|jpg), blue.(png|jpeg|jpg), orange.(png|jpeg|jpg). These images are put under /assets/images/preview as well.

It is also possible to define preview images for different screen types: desktop, tablet and mobile. Just add the type after the filename in the following way:

```
<preset-name>_<screen|tablet|mobile>_<order_number>.png
```

Example:

```
blue_tablet_1.png
blue_tablet_2.png
red_mobile.png
```

## Adding settings to stylesheets

All stylesheet settings are stored in the liquid object 'settings'. Thus, accessing the particular settings possible the following way:

```scss
{{ settings.some_setting_name_key }}
```

## Special variables in a liquid template

There is some set of liquid variables, which is passed to every theme. Currently, the list is following:

| Variable name | Description |
| ------------- | ----------- |
| __preview__   | Boolean, which indicates whether the theme is opened in preview (it is either preview in iframe in theme editor or just regular preview) |
| __editor_preview__ | Boolean, which indicates whether the theme is opened exactly in theme editor iframe |

## Special snippets for a liquid theme layout

Shoperb provides set of snippets, which should be used within the theme. These snippets are described in the table below:

| Snippet name | Description | Location of inlusion |
| ------------ | ----------- | -------------------- |
| __shoperb_header__ | Auto-includes selected plugins (inside the head) | inside _head_ tag |
| __shoperb_footer__ | Auto-includes selected plugins (inside the body) | inside _body_ tag |
| __shoperb_stylesheets__ | Includes stylesheets | inside _head_ tag |

NB! __Stylesheets (with settings!) MUST be included excusively using snippet _shoperb_stylesheets_.__
(Small explanation why: because they are included in a different way for a regular view and preview mode. And this snippet handles it the way it should be handled. )

Example:

```html
<html>
  <head>
    {% include 'shoperb_stylesheets', stylesheets: 'application.css' | split: '|' %}
    {% include 'shoperb_header' %}
  </head>
  
  <body>
     {% include 'shoperb_footer' %}
  </body>
</html>
```
As it is seen from example, _shoperb_stylesheets_ accepts an array of stylesheets. Since one cannot initialize the array in liquid, the approach of using filter 'split' is the most often-used.

### Settings limitations
Unfortunately, it is not possible to use settings in _all_ sass functions (e.g. lighten, darken, lightness, rgba etc). So expression like

```scss
darken({{ settings.setting_name_key}}, xx%)
```

will generate an exception on assets compilation.
This also applies to variables, which hold a value, taken from settings, and are used in aforementioned sass functions. The expression:

```scss
$color: {{ settings.setting_name_key}};
darken($color, xx%)
```

will also generate an exception on assets compilation.

### Other limitations for customized stylesheets:

Unfortunately, at this point it is not allowed to use native css directive @import url(/path/to/css) inside the stylesheet, which includes settings (here we mean only importing "css", not "scss"!). There are several reasons for that:

1) Aforementioned including slows down loading of styles in general.
2) Especially it is important for theme editor, where stylesheets loading (or reloading) should be instant.
3) Considering that inside theme editor we include customized styles inside <styles> tag (inline), relative path to the imported css will become incorrect.

# Merging all css and js assets into 1 file

You may find it convenient to merge all css files into 1 file and merge all js files into 1 as well. This way, all necessary assets on the web page will be loaded faster, since they will be loaded in 1 request only.

## Merging files
You can reach it very easily, using special directives:

### JS:

```
//= require jquery
//= require path/to/other_file
//= require_tree path/to/whole/directory
//= require_tree .
```

where ```require``` includes the content of specified file into current one. ```require_tree``` includes content of all files in a specified directory to the current file.

### COFFEE
Exactly same function, but a bit different notation:

```
#= require jquery
#= require path/to/other_file
#= require_tree path/to/whole/directory
#= require_tree .
```

### CSS
Exactly same function, but a bit different notation:

```
*= require nouislider
*= require jquery-ui
*= require relative/path/to/any/other/css
*= require jquery-ui/datepicker
*= require_self

```

where ```require_self``` simply includes content of current file. With this function you can define the order of included content. Please, use ```require_self``` always, when you have some content in you file. Otherwise, this content is not going to be included into the result compiled file. 

### SCSS/SASS
Same notation as for .css files. You can also use here "@import" directives, provided by Sass.

## Including merged files to the html layout

Let's assume that your main css file is called application.(css|scss|sass) and your main js file is called 'application.(js|coffee)'. Using directives, mentioned above, you successfully combined all your assets in those 2 files. 
Now you need to take care that you mentioned these 2 result files in your spec as 'compilable':

```
{
  "handle": "some-handle",
  "compile": {
    "stylesheets": [ "application.css" ],
    "javascripts": [ "application.js" ]
  }
}

```

because starting from this point only these 2 files will be attached to your page and they will need to recompile and user changes some source files or theme settings.

And finally, in 'layout.liquid' you can attach those files as:

```
{{ "stylesheets/application.css" | asset_url | stylesheet_tag }}
{{ "javascripts/application.js"  | asset_url | javascript_tag }}
```

## Some small notes:

At this state it is important for .css file to get compiled fast. User experience in admin theme editor depends on that. So, if you include to your project some other massive css files (e.g. semantic.css), then please, better leave it as a separate file, do not include its content to application.css. Because 1 single 'semantic.css' file needs whole 10 secs to get recompiled (and most probably it will be unnecessary wasting of time, if you don't have theme settings in this file).

# From user perspective

Currently besides the selection of presets and settings properties user has buttons:
- __Save__: saves current changes to currently selected preset
- __Save as__: saves current changes to a new preset 
- __Revert to current__: assigns to currently selected preset settings, which are current (from which current assets were compiled). Doesn't save anything!
- __Revert to default__ _(not implemented yet)_: factory reset

# A bit from dev perspective

First of all, since user can always change any kind of settings and never __publish__ them, in order to still have those settings, from which current assets are compiled, such settings are stored in Theme#settings:json field.
Secondly, when person navigates from page to page in the preview, all currently selected settings should, of course, be used. An important thing to mention is that settings can be used in liquid 'html' templates as well, so server also should know those _selected settings_. Since the number of such settings is completely unlimited and might not fit into a request, temporary selected settings are also sent to the server (every time they are changed) and stored in a model ThemeEditorPreview. More description about ThemeEditorPreview can be found in a chapter below.
In addition, since user has the possibility to store his theme settings, but never publish them, server stores compiled assets for those saved settings as well. These assets as used for theme preview mode and have type ThemePreviewAsset. So, when the theme is just imported, preview assets are similar to actual assets. Later on, when user changes settings and saves them, preview assets are recompiled. If user wants to publish his changes, then the preview assets become actual assets.


## ThemeEditorPreview

Model, which stores reference to a theme and iframe UUID, where such settings take place. It has also a field #settings:json, which is a hash a currently selected settings. Every time when server knows that a request is coming from a preview (params[:theme_id] and params[:iframe_uuid] are set), it finds (or creates, depending on a request) such ThemeEditorPreview and uses its settings as the current ones. Of course, such data is temporary and should be removed after the iframe is closed, however IMHO i really don't want to rely on onbeforeunload/onunload events, since they won't fire in case of any force browser termination (and in any case, i don't believe in their reliability). SO, i'd better have some single generic approach, which would always work, such as: removing old records (lets say week (or two) old records on everyday basis). 

PS: If to consider such situation when a person had this editor opened for a week and after we removed the corresponding record in db, this person decides to continue editing, then it would make sense to send some notification to a client upon record deleting like: "Session has been expired." with button 'Reload the page'. However, this would require some websockets, which are a bit more then MVP right now. So exactly in such situation user's editing process will a bit break)

# Assets compilation

Currently we compile assets on ruby side using [Artisans](http://code.perfectline.co/shoperb/artisans) gem, but in future we are planning to compile assets of a different server.

## [Artisans gem](http://code.perfectline.co/shoperb/artisans)

[README](http://code.perfectline.co/shoperb/artisans/blob/master/README.md)