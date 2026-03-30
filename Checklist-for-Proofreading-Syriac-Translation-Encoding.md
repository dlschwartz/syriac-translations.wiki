## Check the title in the header
- Find the title located at the XML path `TEI/teiHeader/fileDesc/titleStmt/title`
- This `<title>` element should have a `@ref` attribute with a Syriaca.org URL
- Cut and paste that URL into a web browser and make sure the two titles match (small differences of phrasing are okay).
- If they don't, I've made a mistake I should investigate further. Please leave me a note: `<!-- [your note here] -->`.

## Check pointers and footnotes
I should only give you documents to work on that have properly formatted `<ptr>` elements but the schema will throw an error if a `<ptr>` element does not have the following attributes: `@type`, `@xml:id`,  `@target`, and `@n` so just be aware of that.

Also, it will help to remember that an `@xml:id` attribute gives the element that contains it an identifier while a `@target` attribute points to an identifier on a different element.

The `<ptr>` and `<note>` elements have gone through a lot of batch processing using scripts that can allow errors to go unnoticed. I would like you to check each footnote against the pdf or online version of the text to ensure that the anchor in the text and the note match each other. This will probably be the most time consuming part of your work for each file.

Please check the following: 
- The `@target` attribute on a `<ptr>` element should point to the `@xml:id` attribute on the correct `<note>` element at the end of the document. Likewise, the `@target` attribute on that `<note>` element should point back to the `@xml:id` attribute on the `<ptr>` element in the body.
- Also, when doing this work, please make sure that the `<ptr>` elements are located in the right position. Some of our published translations put them inside the punctuation but they belong outside the punctuation: `lorem ipsum.<ptr>` instead of `lorem ipsum<ptr>.`.

## Check foreign languages
- Anything not in English should be wrapped in a `<foreign>` element. If you know the language, please add an `@xml:lang` attribute with the abbreviation for the appropriate language.
- If you see something not in English but do not know the language or the schema does not allow the correct value, still wrap the text in a `<foreign>` element. Without an @xml:lang attribute it will throw an error. That's fine. Seeing the error will let me know it needs to be fixed.
- Often words in the published translation appear in italics when they are a foreign word transliterated into English. In this case, you want to wrap the text in a `<foreign>` element but instead of an `@xml:lang` attribute it should be `<foreign rend="italics">`. 
- CAVEAT! Please do not mark up proper nouns as `<foreign>`. That would include text inside `<persName>` and `<placeName>` elements but also things like the names of months.
- If you are uncertain how to encode something not in English, please leave me a note `<!-- [your note here] -->`. 

## Check for Titles
- Some italics or bold, esp. in footnotes, are used for titles. Please mark these up in a `<title>` element.

## Check for quotation marks (single and double)
We do not want to use quotation marks, single or double, in our encoding. Instead, we want to wrap quoted text in a `<quote>` element. You want to find quotation marks and replace them with open and close `<quote>` tags. The easiest way to find quotations in a text is to use find find feature in oXygen.
- Open the search window [crtl/cmd + f] or `Find > Find/Replace`.
- In the center of the window you will find a box labeled "XPath". Enter the following in that box: "text()". This is XPath indicating that oXygen should only search text nodes, not inside XML tags where attribute values are wrapped in quotation marks.
- Then you want to find all of the double quotes (") and replace them.
     - Most of these will be quotations of text and will be replaced by `<quote>`. 
     - In some cases, you might decide that these are quotation marks intended to highlight some piece of text rather that to indicate a quotation. If so, you can wrap that text in `<hi rend="doubleQuote">`. 
- Then you want to find all of the single quotes (').
     - This is a little bit trickier since there is no distinction between the characters for a single quote and an apostrophe. 
     - You want to leave apostrophes but wraps strings of text enclosed in single quotes in a `<quote>` element.
     - As with double quotes, if you think the intent is to highlight a piece of text rather than to identify a quotation you can use `<hi rend="singleQuote">`.

## Skim for missing person and place names
- And finally, please skim the text for any proper names of persons or places. If you find any, please wrap them in a `<persName>` or `<placeName>` element as appropriate.

