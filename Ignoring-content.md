## Ignoring elements

To ignore some of the elements exported from Webflow, the following custom attributes can be used:

`af-empty=`

Omits the content of the element from the output. The element itself will still be preserved.
The value of the attribute is ignored.

`af-ignore=`

Omits the element including its content from the output.
The value of the attribute is ignored.

## Ignoring pages

Pages placed in a folder called `af-ignore` (the slug name in page settings, not the title) will be ignored and not turned into views during migration. This can be a root folder or any sub-folder.
