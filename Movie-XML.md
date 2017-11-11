# Root `<svg>`

## Attribute `xmlns:swf`
Namespace for SWF-specific metadata attributes and elements.

## Attribute `swf:version`
The required version number specified in the original file. Note that you should never need to consult this value to make any decisions about how to interpret any of the data inside.

## Attribute `width`, `height`, `viewBox`
The `viewBox` attribute corresponds directly to the SWF **frame rect**. It describes the top-left and bottom-right corner of the viewable area, in **twips** (1/20th of a pixel). The `width` and `height` are the same as the width and height of the viewBox, but converted from twips to pixels by dividing by 20.

# SVG Tags

`<g class="frame">...</g>`
+ This element has an implicit `<swf:ShowFrame/>` at the end of it.

`<rect class="bg" fill="#000"/>`
+ SetBackgroundColor

`<g class="sprite" id="_5">...</g>`
+ DefineSprite container. Only certain elements should be included inside this:
  + `<swf:ShowFrame/>`
  + `<g class='frame'>...</g>`
  + (TODO: rest)

# Custom Tags

    <swf:ShowFrame/>
    <swf:ShowFrame count="10"/>

    <swf:Protect/>
    <swf:Protect password-md5="d41d8cd98f00b204e9800998ecf8427e"/>

    <swf:EnableDebugger/>
    <swf:EnableDebugger password-md5="d41d8cd98f00b204e9800998ecf8427e"/>

    <swf:End/> <!-- added implicitly at the end of <g class="sprite"> and the root <svg> -->

    <swf:ExportAssets>
      <export href='#_1' name='export1'/>
      <export href='#_2' name='export2'/>
    </swf:ExportAssets>

    <swf:ImportAssets>
      <import name='import1' id='_101'/>
      <import name='import2' id='_102'/>
    </swf:ImportAssets>
