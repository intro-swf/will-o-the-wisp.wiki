This page describes the component files that a SWF file is transformed into by this project.

# Design Principles

## Lower-Case ASCII-7 Filenames With Extensions
Filenames should only have lower-case Latin characters (`a-z`), decimal digits (`0-9`), period (`.`) and underscore (`_`).

All filenames should have appropriate extensions. `.dat` is the extension to use for arbitrary binary data.

## Flat Structure
There is no use of folders, so all files are at the root level.

## Aim for Lossless Reconstruction (But Don't Over-Do It)
Ideally, the data should be structured so you could reconstruct the original SWF by converting the component files back without losing anything. Because of this, there may be some redundant information in the results that could arguably be removed or simplified, but this would mean that the original form could not be reconstructed.

In practice, though, there *are* aspects where perfect reconstruction would add too much overhead, for questionable benefit:
+ In a compressed file (where the first bytes are `'FWC'` instead of `'FWS'`), all specific details and encoding quirks of the deflated stream are lost.
+ Every chunk in the chunk stream can have either a single-byte header (where the data body is less than 63 bytes long) or a five-byte header with a 32-bit length field (if it is any longer than that). If a chunk was encoded in the original file using a five-byte header, but has a data body of less than 63 bytes, this is not preserved.

## Canonical Forms
In JavaScript, a canonical set of component files would be a **plain object** or an **IndexedDB object store** containing a set of key/value pairs in which the key is the filename and the value is a `File` object, which should have its `.name` and `.type` properties set appropriately.

For storage, a canonical set of component files would be a `.zip` file.

# The Files

## `movie.svg`
`movie.svg` is an XML file containing all extracted information that is not more appropriately stored as its own separate file. The file is also a valid SVG, but viewing this file in a standard SVG viewer will not play the movie: much of the information stored here is custom metadata that requires a specialized viewer program.

The basic structure of the file is a series of `<swf:SomeTag .../>` elements which correspond to chunks in the original file. However, there are various quirks and special cases. For example, the `ShowFrame` chunk marks the end of a series of frame-specific chunks (starting from the previous `ShowFrame`, or from the start of the chunk stream if this is the first to appear). Instead of encoding this end-marker directly as `<swf:ShowFrame/>`, all of the frame-specific chunks before it are moved inside an SVG group element with class name "frame", as in: `<g class="frame">...</g>`. (Another way of thinking about this is that an element of class `"frame"` has an implicit `<swf:ShowFrame/>` at the end of it.) Note that `<swf:ShowFrame/>` is still valid, and may be especially useful where there were a series of many `ShowFrame`s in a row using the optional `count` parameter -- for example, you can use `<swf:ShowFrame count="10"/>` to mean ten "empty" frames.

For full details, see page: [[Movie XML]]

## `tables.jpg`
_Corresponds to:_ `<swf:JPEGTables href="tables.jpg"/>`

In early versions of SWF, instead of storing JPEGs normally their contents are split in two: encoding tables and actual image content. The encoding tables would only be defined once, meaning all JPEGs in a movie would share the same set.

This is a JPEG, but not a valid image, because it only contains the encoding tables.
