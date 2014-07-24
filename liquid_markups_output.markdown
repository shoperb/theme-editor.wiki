# Markup outputs
## Calling variable
```
{{variable}} or {{variable.variable_method}}
```

Example
```
{{categories['pluusid'].url}}
```



## Translation
```
{{ "string" | t}} or {{"string" | translate}} 
```
They are equalents and return both the same result. Translation will be taken from files trasltions/lang.json.

Example:
```
{{ 'frontpage.hero.cta' | t}}
```

## Assets
Asset is datatype which is connected to the theme and is fetched by browser separately. For example, stylesheet, javascript or image. Once you set it this way we will handle them dynamically.
```
{{ "filename" | asset_url }}
```

Example
```
{{ 'frontpage-3.jpg' | asset_url | image_tag }}
```


## Image
Converts image tag to dynamic file path
```
{{"image.jpg" |image_tag }}
```

Example:
```
{{ 'frontpage-3.jpg' | asset_url | image_tag }}
```



## For pagination
{{ paginate | default_pagination: 'prev:<span class="icon-left"></span>', 'next:<span class="icon-right"></span>' }}