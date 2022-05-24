# Craft Lightbox Docs

Craft Lightbox renders a simple and lightweight image Lightbox that is both responsive and accessible. It may be suitable for anyone seeking a plug-and-play lightbox solution without much setup required.

## Requirements

- Craft CMS 4.x
- PHP 8.0.2+

## Installation

Install the plugin as follows:

1. Open your terminal and go to your Craft project:

       cd /path/to/project

2. Then tell Composer to load the plugin:

       composer require dodecastudio/craft-lightbox

3. In the Control Panel, go to **Settings** → **Plugins** and click the **Install** button for Craft Lightbox.

## Getting started

To get started quickly, create an `AssetQuery` and provide it to the gallery method. Then include lightbox's render` method:

```twig
{# Embed a gallery of images that will all launch the Lightbox #}
{% set myAssetQuery = craft.assets().limit(20) %}
{{ craft.lightbox.gallery(myAssetQuery) }}

{# Embed the Lightbox on the page #}
{{ craft.lightbox.render() }}
```

See the [Templating page](https://github.com/dodecastudio/craft-lightbox/wiki/Templating) for more examples and the [Configuration page](https://github.com/dodecastudio/craft-lightbox/wiki/Configuration) a full guide to available settings.