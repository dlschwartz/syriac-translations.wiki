## Check the title in the header
- Find the title located at the XML path `TEI/teiHeader/fileDesc/titleStmt/title`
- This `<title>` element should have a `@ref` attribute with a Syriaca.org URL
- Cut and paste that URL into a web browser and make sure the title at that URI matches the title in your document.

## Check pointers and footnotes
I should only give you documents to work on that have properly formatted `<ptr>` elements but the schema will throw an error if a `<ptr>` element does not have the following attributes: `@type`, `@xml:id`,  `@target`, and `@n` so just be aware of that.

Also, it will help to remember that an `@xml:id` attribute gives the element that contains it an identifier while a `@target` attribute points to an identifier on a different element.
- Make sure that the `<ptr>` elements are located in the right position. Some of our published translations put them inside the punctuation but they belong outside the punctuation: `lorem ipsum.<ptr>` instead of `lorem ipsum<ptr>.`.
- The `@target` attribute on a `<ptr>` element should point to the `@xml:id` attribute on the correct `<note>` element at the end of the document. Likewise, the `@target` attribute on that `<note>` element should point back to the `@xml:id` attribute on the `<ptr>` element in the body.


## Check foreign languages

## Check pointers and footnotes

## Check quotations (single and double)

## Skim for missing person and place names

