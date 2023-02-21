## Ignoring elements

To exclude some of the exported content from [migration](Migration), add the following attributes to elements before exporting:

`af-empty=`

Omits the content of the element from the output. The element itself will still be present.

The value of the attribute is ignored.

`af-ignore=`

Omits the element including its content from the output.

The value of the attribute is ignored.

## Ignoring pages

Pages placed in a folder called `af-ignore` (the slug name in page settings, not the title) will be ignored and not turned into views. This can be a root folder or any sub-folder.
