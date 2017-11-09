# Root `<svg>`

## Attribute `xmlns:swf`
Namespace for SWF-specific metadata attributes and elements.

## Attribute `swf:version`
The required version number specified in the original file. Note that you should never need to consult this value to make any decisions about how to interpret any of the data inside.

## Attribute `width`, `height`, `viewBox`
The `viewBox` attribute corresponds directly to the SWF **frame rect**. It describes the top-left and bottom-right corner of the viewable area, in **twips** (1/20th of a pixel). The `width` and `height` are the same as the width and height of the viewBox, but converted from twips to pixels by dividing by 20.
