# Craft Lightbox Docs

Craft Lightbox renders a simple and lightweight image Lightbox that is both responsive and accessible. It may be suitable for anyone seeking a plug-and-play lightbox solution without much setup required.

## Requirements

### Lightbox version 2.X (_default branch_)
- Craft CMS 4.x
- PHP 8.0.2+

### Lightbox version 1.X
- Craft CMS 3.x
- PHP 7.4+

## Installation

Install the plugin as follows:

1. Open your terminal and go to your Craft project:

       cd /path/to/project

2. Then tell Composer to load the plugin:

       composer require dodecastudio/craft-lightbox

   or, with a version:

       composer require dodecastudio/craft-lightbox "^1.0"

3. In the Control Panel, go to **Settings** → **Plugins** and click the **Install** button for Craft Lightbox.

## Getting started

The fastest way to take a look at the lightbox in action, is to copy the [demo.twig](https://github.com/dodecastudio/craft-lightbox/blob/main/resources/demo.twig) file in to your project and view it in a browser. So long as you have some assets in your project, you should see some content on that page.

Otherwise, create an `AssetQuery` and give it to lightbox's `gallery` method. Then include lightbox's `render` method like so:

```twig
{# Fetch some images #}
{% set myAssetQuery = craft.assets().limit(20) %}

{# Display the images in a gallery #}
{{ craft.lightbox.gallery(myAssetQuery) }}

{# Embed the Lightbox on the page #}
{{ craft.lightbox.render() }}
```

See the [Templating page](https://github.com/dodecastudio/craft-lightbox/wiki/Templating) for more examples and the [Configuration page](https://github.com/dodecastudio/craft-lightbox/wiki/Configuration) a full guide to available settings.