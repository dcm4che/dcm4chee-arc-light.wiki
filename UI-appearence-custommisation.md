# UI appearance customization

There is a limited possibility to customize the appearance of the UI. One can change the Background Image, Logo Image or can define a custom CSS file ( the last one is in a experimental phase ).

## Changing the Background Image and Logo

The UI would expect the new Background-Image or/and Logo-Image to be in `<ui-host>/resources/img/` with the names: `bg.jpg` for the background and `logo.png` for the new Logo. ( `<ui-host>/resources/img/bg.jpg` and `<ui-host>/resources/img/logo.png` ). If there is no images there, it will take the default background and logo Images. 
If you are using the [dockerized version of the Archive and UI](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Running-on-Docker), you have the possibility to paste those images in a sub-folder ( `ui/configuration/resources/img` ) of the mounted folder of the archive UI ( default defined as `var/local/dcm4chee-arc` ) respectively in `/var/local/dcm4chee-arc/ui/configuration/resources/img`.

### Resolutions
- The expected Resolution for the Logo-Image is 148x42px ( You could overwrite this using the custom CSS, see 'Adding a custom CSS file' below).
- The recommended Resolution for the Background-Image is 1200 x 800px ( The size should be capt as small as possible ) . There is a blur filter ( 5px ) applied to the background image, that's why there is not a bigger Resolution needed.

## Adding a custom CSS file

As we have described for the background and logo images, you could also define your own CSS file in a similar way. The custom CSS file with the name `style.css` is expected to be in the `css` instead of the `img` folder as follows: `/var/local/dcm4chee-arc/ui/configuration/resources/css/style.css` respectively in `<ui-host>/resources/css/style.css`. 
The custom defined CSS will be loaded as the last style, so that it will have a pretty high priority regarding the [Specificity algorithm](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity) so that the CSS styles defined in there will be able to overwrite most of the styles of the UI.