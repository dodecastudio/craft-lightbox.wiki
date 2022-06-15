Lightbox can easily be localized by replacing the default strings found in the [lightbox.php](https://github.com/dodecastudio/craft-lightbox/blob/craft-v4/src/translations/en/lightbox.php) translations file. 

First, within your project's `translations` folder, inside the language folder you're adding, create a `lightbox.php` file, e.g:

```
/translations
└── /en-GB
    └── lightbox.php
```

Then, in the lightbox.php file, copy over the strings from the project's [lightbox.php](https://github.com/dodecastudio/craft-lightbox/blob/craft-v4/src/translations/en/lightbox.php) and replace them with the their localized values.

```php
<?php

return [
    "Lightbox plugin loaded" => "Lightbox plugin loaded",
    // etc
];
```

That's it!
If you wish to render any strings in your front end, simply pass the key name to twig's `|t` filter, along with the handle of the translation section, `lightbox`, like so:

```twig
{{"UNSUPPORTED_FILETYPE"|t("lightbox")}}
```

For more information, see the Craft Documentation [Sites & Localization](https://craftcms.com/docs/3.x/sites.html#setting-up-a-localized-site).