## Available variables

**`craft.lightbox.render(closeButton, previousButton, nextButton)`**

Renders the markup for lightbox. See [Adding the lightbox to your templates](#adding-the-lightbox-your-templates).

**`craft.lightbox.gallery(assetsQuery, galleryTitle)`**

Renders a gallery of images that launch the lightbox. See [Embedding a gallery](#embedding-a-gallery).

**`craft.lightbox.linkAttrs(asset, galleryTitle)`**
 
Returns an array of attributes required for generating a link to launch the lightbox. See [Launching the lightbox](#launching-the-lightbox).

**`craft.lightbox.galleryAttrs(asset, galleryTitle)`**
 
Returns an array of attributes required for generating a gallery of images. See [Creating your own gallery](#creating-your-own-gallery).

**`craft.lightbox.getSettingValue(settingName)`**
 
Returns the loading setting value for a given setting. See [Accessing settings from templates](#accessing-settings-from-templates).

**`craft.lightbox.getSettings()`**
 
A shortcut for returning a copy of the loaded plugin config object. See [Accessing settings from templates](#accessing-settings-from-templates).


## Basic usage

### Adding the lightbox your templates

Lightbox must be embedded in to your page templates, on every page you intend to use it, like so:

```twig
{# Embed the Lightbox on the page #}
{{ craft.lightbox.render() }}
```

### Launching the lightbox

#### Image assets

With the lightbox embedded in your page, a trigger is needed to launch the lightbox. 
To do this, you will need an `Asset` resource and the plugin's `linkAttrs` method to generate a link e.g:

```twig
{# Display a link that launches an image in the lightbox #}
{% set myAsset = craft.assets().kind("image").one() %}
<a href="{{myAsset.url}}" {{ attr(craft.lightbox.linkAttrs(myAsset)) }}>Launch {{myAsset.filename}} in Lightbox</a>
```

#### Video assets

Video assets can also be launched in the lightbox, embedded with the HTML5 `video` element.

```twig
{# Display a link that launches a video in the lightbox #}
{% set myAsset = craft.assets().kind("video").one() %}
<a href="{{myAsset.url}}" {{ attr(craft.lightbox.linkAttrs(myAsset)) }}>Launch {{myAsset.filename}} in Lightbox</a>
```

#### Video URLs

In addition to video assets, it's also possible to launch the lightbox with a URL to YouTube, Vimeo or video file. With this option, it's also possible to set the title and caption by defining a `data-title` attribute on the element that launches the lightbox.

```twig
{# Display a link that launches a YouTube URL as an embedded video in the Lightbox #}
<a href="https://www.youtube.com/watch?v=dQw4w9WgXcQ" {{ attr(craft.lightbox.linkAttrs("https://www.youtube.com/watch?v=dQw4w9WgXcQ")) }} data-title="A timeless classic">Launch YouTube video in Lightbox</a>
```

#### HTML content

HTML content can also be launched in the lightbox by supplying an ID (`#my-html`) or CSS selector (`.myclass`) as a string to the `linkAttrs` method. The first element found on the page that matches the query will be placed inside the lightbox. Once again, the caption can be set by defining `data-title` on the element that launches the lightbox.

```twig
{# Display a link that launches HTML inside the Lightbox #}
<button {{ attr(craft.lightbox.linkAttrs("#my-html")) }} data-title="Custom HTML content">Launch HTML content in Lightbox</button>
<div id="my-html"><p>Some HTML content.</p></div>
```

### Embedding a gallery

The plugin can easily generate markup for an image gallery. This is essentially a group of images that all launch the lightbox when clicked. To create a gallery, simply pass an `AssetQuery` to the gallery method:

```twig
{# Embed a gallery of images that will all launch the Lightbox #}
{% set myAssetQuery = craft.assets().kind("image").limit(20) %}
{{ craft.lightbox.gallery(myAssetQuery) }}
```
_Note: Because the `gallery` method requires an `AssetQuery`, do not execute the query with `.all()`._

To improve accessibility, give the gallery a title like so:

```twig
{{ craft.lightbox.gallery(myAssetQuery, "Craft Assets Gallery") }}
```

The gallery title will be read out by assistive technologies.

#### Embedding multiple galleries

To keep multiple images on the same page in separate galleries, simply assign them different gallery names:

```twig
{# Launch a single image in the first gallery #}
{% set myAsset = craft.assets().kind("image").one() %}
<a href="{{myAsset.url}}" {{ attr(craft.lightbox.linkAttrs(myAsset, "Gallery one")) }}>Launch {{myAsset.filename}} in Lightbox</a>
{# Embed a second gallery that launches in a separate Lightbox  #}
{% set myAssetQuery = craft.assets().kind("image").limit(20) %}
{{ craft.lightbox.gallery(myAssetQuery, "Gallery two") }}
```


## Advanced usage


### Creating your own gallery

To fully customise the markup of a gallery, it is straightforward enough to generate your own markup in the way that you'd expect.

```twig
{# Embed a gallery of images #}
{% set myAssetQuery = craft.assets().kind("image").limit(20).all() %}
{% for myAsset in myAssetQuery %}
   <button {{ attr(craft.lightbox.linkAttrs(myAsset, "Craft Assets Gallery")) }}><img src="{{myAsset.url}}" alt="{{myAsset.alt}}"/></button>
{% endfor %}
```

### Editing gallery and link attributes

Sometimes you might want to tweak gallery or link attributes directly. You can do this as you'd expect, using Twig's `merge` filter.
			
```twig	
{% set defaultGalleryAttrs = craft.lightbox.galleryAttrs("Craft Assets Gallery") %}
{% set newGalleryAttrs = defaultGalleryAttrs|merge({ 
  "class": ["grid", "grid-cols-2", "lg:grid-cols-4", "gap-5"]
}) %}
<div {{ attr(newGalleryAttrs) }}>
```

### Customising the lightbox controls

There are three `button` elements that are used to control the lightbox: Close, Previous and Next. You can change the HTML contents of each `button` element by passing in your own markup to the main `render` method.
				
```twig	
{# If you don't wish to change any control, pass a null value #}
{% set closeButton = null %}
					
{% set previousButton %}
   <strong>Previous</strong>
{% endset %}
					
{% set nextButton %}
   <strong>Next</strong>
{% endset %}
			
{# Embed the Lightbox on the page #}
{{ craft.lightbox.lightbox(closeButton, previousButton, nextButton) }}
```

_Note: You can control the appearance of all the buttons using the available [CSS Class config](https://github.com/dodecastudio/craft-lightbox/wiki/Configuration) options: `cssClassLightboxControlClose`, `cssClassesLightboxControlClose`, `cssClassLightboxControlPrevious`, `cssClassesLightboxControlPrevious`, `cssClassLightboxControlNext`, `cssClassesLightboxControlNext`._

### Using rich captions

A data attribute called `captioncontent` exists for using HTML based captions in the lightbox, helpful for basic markup and formatting. To use this, you will need a customise the link attributes, or simply add a `data-captioncontent` attribute to your link. The value must be a valid selector, the HTML contents of which will be placed inside the lightbox caption. There's a reference example in the [Demo template](https://github.com/dodecastudio/craft-lightbox/blob/main/resources/demo.twig).


### Accessing settings from templates

Sometimes it's helpful to access settings from within a twig template. Some helper variables enabled this, so that you can fetch a single variable by passing a setting handle to the `getSettingValue` method:

```twig
{{ craft.lightbox.getSettingValue('launchLightboxCssClass') }}
```

Or, to check the loaded config, you can fetch the entire settings object with the shorthand `getSettings` method:

```twig
{{ dump(craft.lightbox.getSettings()) }}
```