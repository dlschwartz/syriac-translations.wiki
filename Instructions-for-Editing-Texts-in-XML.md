## Open GitHub desktop
- Current repository = `syriac-translations`
- Current branch = `[your first name]_edits`
- Click "`Fetch origin`" to see if there are changes to pull down and "`pull origin`" to pull down and changes. This ensures that you have the latest version of the data. Do this at the beginning of each work session.

## Open oXygen
- Open the file you will edit. It will be in a folder indicating the author and/or collection. The file will have a name that is an abbreviation of what you see in the pdf/print publication for that specific work.

## Required Work

### Proofread all text, body and footnotes
- For characters not on your keyboard, see the [Special Characters page](https://github.com/dlschwartz/syriac-translations/wiki/Special-Characters-for-Transliteration,-Romanization,-and-Vocalization).
- However, please remove ligatures; i.e. change “Addæus” to “Addaeus”, etc.

### Quotes
- Replace quotation marks with the `<quote>` element. 
   - A quote inside of a quote, usually denoted with single quotes, should be replaced with the `<quote>` element as well. Be careful to make sure that the quotes nest properly.
- If denoting speech, use `<quote>[text goes here]</quote>`.
- If quoting a text, use `<quote>[text goes here]</quote>`.
- If a quotation is denoted by a means other than quotation marks, i.e. italics, etc., still use `<quote>[text goes here]</quote>` without any indication of the italics in the markup.
- If the quotation merely highlights a word/phrase, use `<hi rend="[singleQuote/doubleQuote]">[text goes here]</hi>`.

### Foreign Words/Phrases
- Wrap in `<foreign xml:lang="[grc/la/syr/fr/ge]">[foreign text goes here]</foreign>`.
- If an unknown language or a script you don’t know, just create a comment: `<!-- -->`.

### Footnotes
- Proofread text of footnotes as above
- N.b., in oXygen you can go to `Window` > `Split Editor` to see two places in your document at once.
- Add/check `@xml:id` attribute values that correspond to the appropriate footnote pointer in the text.
   - If the footnote number in the main text has been replaced with `<ptr type="noteAnchor" target="#n1"/>`
   - Then the `@xml:id` attribute on the `note` element should correspond: `<note xml:id="n1">[note text here]</note>`

### Persons, Places, and Titles
- Wrap titles in a `<title>` element; don’t worry about italics
- Wrap place names in a `<placeName>` element.
- Wrap personal names in a `<persName>` element. 
   - Only do this for proper names, not text that refers to a person or group but is not a proper name. 
   - For a name like "Severus of Antioch" you would mark it up as follows: `<persName>Severus of <placeName>Antioch</placeName></persName>`.
   - If a name has something like a possessive apostrophe + s attached at the end, only wrap the name itself; `<persName>John</persName>'s`.

#### Caveats
- In oXygen you can highlight text and hit `ctrl/cmd + e` and it will automatically wrap the text in the element you indicate.
- In footnotes, just mark up the `title` elements, you do not need to mark up `persName` and `placeName` elements in the footnotes.

### Questions and/or Uncertainties
- Simply drop a comment into the text using `<!-- [comment goes here] -->`

## Save your work often!
- Save to your hard drive frequently with `ctrl/cmd + s`.
- If you complete work on a file or at least at the end of every work session, commit your changes in GitHub Desktop and push them to GitHub.
   - Type a short summary; click the blue "Commit to [repo name]" button; click the "push origin" button.
   - Please DO NOT use "Create Pull Request"!
