Most aspects of the lightbox can be configured through the plugin's [`lightbox-config.php`](https://github.com/dodecastudio/craft-lightbox/blob/main/lightbox-config.php) settings, or through [templating customisation](https://github.com/dodecastudio/craft-lightbox/wiki/Templating).

To customise the settings, copy the `lightbox-config.php` file over to your projects `config/` directory, and rename to `lightbox.php`.

For a complete list of all available settings, please see the [`lightbox-config.php`](https://github.com/dodecastudio/craft-lightbox/blob/main/lightbox-config.php) example.

## Core settings


| Setting                   | Type     | Default             | Description                                                                                                                                                                                                                                                                                                                     |
| ------------------------- | -------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `identifier`              | `string` | `lightbox`          | An identifier to prepend to the `ID` attributes of HTML elements in the Lightbox.                                                                                                                                                                                                                                               |
| `launchLightboxCssClass`  | `string` | `lightbox-launcher` | The CSS Class that identifies links to launch the lightbox.                                                                                                                                                                                                                                                                     |
| `includeEssentialCss`     | `bool`   | `true`              | Whether or not to include the minimum CSS required to make the lightbox functional (recommended).                                                                                                                                                                                                                               |
| `includeDecorativeCss`    | `bool`   | `true`              | Whether or not to include CSS required to make the lightbox look nice (see additional settings below for details on how to set your own styles).                                                                                                                                                                                |
| `showImageCounter`        | `bool`   | `true`              | Whether or not to display the image counter in the Lightbox.                                                                                                                                                                                                                                                                    |
| `showImageCaptions`       | `bool`   | `true`              | Whether or not to display image captions in the Lightbox.                                                                                                                                                                                                                                                                       |
| `titleAsCaption`          | `bool`   | `true`              | Use the title of an Asset as the default caption, if an `alt` field does not exist on the Asset resource.                                                                                                                                                                                                                       |
| `responsiveTransforms`    | `string` | `true`              | Whether or not to apply transforms to images in the Lightbox in order to use [Responsive Image](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images) markup.                                                                                                                         |
| `responsiveTransformsWebp`    | `string` | `false`              | Whether or not to apply render additional transforms to images in the Lightbox in WebP format.                                                                                                                         |
| `transformSizeSm`         | `int`    | 320                 | The maximum width or height for the smallest image transform, applied to an image in the Lightbox.                                                                                                                                                                                                                              |
| `transformSizeMd`         | `int`    | 640                 | The maximum width or height for the medium image transform, applied to an image in the Lightbox.                                                                                                                                                                                                                                |
| `transformSizeLg`         | `int`    | 1200                | The maximum width or height for the large image transform, applied to an image in the Lightbox.                                                                                                                                                                                                                                 |
| `transformSizeXl`         | `int`    | 2400                | The maximum width or height for the extra large image transform, applied to an image in the Lightbox.                                                                                                                                                                                                                           |
| `useAverageColorThemeing` | `bool`   | `true`              | If [Craft Blurhash](https://plugins.craftcms.com/blur-hash?cmsConstraint=%5E4.0) is installed, enabling this will use an image's [average color](https://github.com/dodecastudio/craft-blurhash/tree/main#returning-average-color-for-an-image) as the background-color of the Lightbox when that image is being displayed. |

## CSS Settings

Every element used in the lightbox markup can have its CSS classes renamed and changed. For every element in the generated markup, there is a single core CSS class, plus an additional list of CSS classes that can be provided. Lists of classes are useful for applying atomic classes with utilities and frameworks such as Unocss or Tailwind.

### Disabling decorative styles

The Lightbox comes with pre-existing styles which can be easily disabled in the config like so:

```php
return [
  'includeDecorativeCss' => false,
];
```

You can then create your own classes to style the Lightbox however you wish.

### Disabling essential styles

The essential styles are recommended as they provide the bare minimum for the Lightbox to function. However, if you want to start completely from scratch, you can disable them easily enough:

```php
return [
  'includeEssentialCss' => false,
];
```

**Warning**: Unsurprisingly, this will prevent the lightbox from functioning in the expected way.


### Customising CSS classnames

| Setting                   | Type     | Default             | Description                                                                                                                                                                                                                                                                                                                     |
| ------------------------- | -------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cssClassLightboxModal` | `string` | `clb-modal` | CSS class for the lightbox modal itself. |
| `cssClassesLightboxModal` | `string` | | List of CSS class for the lightbox modal itself. |
| `cssClassLightboxContainer` | `string` | `clb-container` | CSS class for the lightbox modal's first child, the container. |
| `cssClassesLightboxContainer` | `string` | | List of CSS classes for the lightbox modal's first child, the container. |
| `cssClassLightboxControlClose` | `string` | `clb-control-close` | CSS class for the close control within the lightbox. |
| `cssClassesLightboxControlClose` | `string` | | List of CSS classes for the close control within the lightbox. |
| `cssClassLightboxControlCloseSvg` | `string` | `clb-control-close-svg` | CSS class for the SVG icon in the close control within the lightbox. |
| `cssClassesLightboxControlCloseSvg` | `string` | | List of CSS classes for the SVG icon in the close control within the lightbox. |
| `cssClassLightboxControlPrevious` | `string` | `clb-control-previous` | CSS class for the "previous image" control within the lightbox. |
| `cssClassesLightboxControlPrevious` | `string` | | List of CSS classes for the "previous image" control within the lightbox. |
| `cssClassLightboxControlPreviousSvg` | `string` | `clb-control-previous-svg` | CSS class for the SVG icon in the "previous image" control within the lightbox. |
| `cssClassesLightboxControlPreviousSvg` | `string` | | List of CSS classes for the SVG icon in the "previous image" control within the lightbox. |
| `cssClassLightboxControlNext` | `string` | `clb-control-next` | CSS class for the "next image" control within the lightbox. |
| `cssClassesLightboxControlNext` | `string` | | List of CSS classes for the "next image" control within the lightbox. |
| `cssClassLightboxControlNextSvg` | `string` | `clb-control-next-svg` | CSS class for the SVG icon in the "next image" control within the lightbox. |
| `cssClassesLightboxControlNextSvg` | `string` | | List of CSS classes for the SVG icon in the "next image" control within the lightbox. |
| `cssClassLightboxContent` | `string` | `clb-content` | CSS class for the content wrapper, which contains the frame and info elements. |
| `cssClassesLightboxContent` | `string` | | List of CSS classes for the content wrapper, which contains the frame and info elements. |
| `cssClassLightboxFrame` | `string` | `clb-frame` | CSS class for the frame, which contains the image. |
| `cssClassesLightboxFrame` | `string` | | List of CSS classes for the frame, which contains the image. |
| `cssClassLightboxPicture` | `string` | `clb-picture` | CSS class for the img tag for the picture element for the lightbox image being displayed. |
| `cssClassesLightboxPicture` | `string` | | List of CSS classes for the img tag for the picture element for the lightbox image being displayed.  |
| `cssClassLightboxImage` | `string` | `clb-image` | CSS class for the img tag for the lightbox image being displayed. |
| `cssClassesLightboxImage` | `string` | | List of CSS classes for the img tag for the lightbox image being displayed. |
| `cssClassLightboxImageLoading` | `string` | `clb-image--loading` | List of CSS Classes applied to the lightbox image whilst it is loading |
| `cssClassLightboxInfoTotal` | `string` | `clb-total` | CSS class for the image counter, which displays the current image number and the total number of images in the lightbox. |
| `cssClassesLightboxInfoTotal` | `string` | | List of CSS classes for the image counter in the lightbox. |
| `cssClassLightboxInfoCaption` | `string` | `clb-caption` | CSS class for the image caption. |
| `cssClassesLightboxInfoCaption` | `string` | | List of CSS classes for the image caption.  |
| `cssClassGallery` | `string` | `clb-gallery` | CSS class for the gallery container. |
| `cssClassesGallery` | `string` | | List of CSS classes for the gallery container. |
| `cssClassGalleryLink` | `string` | `clb-gallery-link` | CSS class for the links that wrap gallery images. |
| `cssClassesGalleryLink` | `string` | | List of CSS classes for the links that wrap gallery images.  |
| `cssClassGalleryImage` | `string` | `clb-gallery-image` | CSS class for the images in a gallery. |
| `cssClassesGalleryImage` | `string` | | List of CSS classes for the images in a gallery. |
| `cssClassScreenReaderOnly` | `string` | `clb-sr-only` | CSS class for the images in a gallery. |
| `cssClassesScreenReaderOnly` | `string` | | List of CSS classes for the images in a gallery. |
| `cssClassDisableScroll` | `string` | `clb-disablescroll` | CSS class for the `body` tag when document scroll is disabled. |
| `cssClassesDisableScroll` | `string` | | List of CSS classes for the `body` tag when document scroll is disabled. |
| `cssClassVideoContainer` | `string` | `clb-videocontainer` | CSS class for a video content container. |
| `cssClassesVideoContainer` | `string` | | List of CSS classes for a video content container. |
| `cssClassVideo` | `string` | `clb-video` | CSS class for a lightbox video content element. |
| `cssClassesVideo` | `string` | | List of CSS classes for a lightbox video content element. |
| `cssClassIframe` | `string` | `clb-iframe` | CSS class for an embedded content iframe (YouTube or Vimeo). |
| `cssClassesIframe` | `string` | | List of CSS classes for an embedded content iframe (YouTube or Vimeo). |

